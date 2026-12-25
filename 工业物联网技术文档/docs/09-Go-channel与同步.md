# 09 · channel 与同步原语

> channel 是「带锁的环形队列 + 两个等待队列」。它慢的地方不是锁，而是**每一次跨 goroutine 传递都意味着一次调度**。
> 本章拆开 hchan、Mutex 状态机、RWMutex 写饥饿、context 取消传播。

## 0. 本章地图

- `hchan` 结构：一个环形缓冲 + 两个 sudog 队列 + 一把锁
- 发送/接收的四条路径：直传、入队、阻塞、唤醒
- `select` 的实现：pollorder 打乱 + lockorder 防死锁
- close 语义与三个必记规则
- 常见模式与反模式（泄漏、重复关闭、nil channel）
- `sync.Mutex` 状态机：正常/饥饿模式、自旋
- `RWMutex` 写饥饿与适用边界
- WaitGroup / Once / sync.Map / atomic
- context 取消传播
- 自检

## 1. hchan 结构

![channel 内部结构](../assets/20-go-channel.png)

| 字段 | 含义 |
|---|---|
| `qcount` | 当前缓冲元素数 |
| `dataqsiz` | 缓冲容量（make 的第二个参数） |
| `buf` | 环形缓冲指针（无缓冲时为 nil） |
| `elemsize` | 元素大小 |
| `closed` | 关闭标志 |
| `sendx` / `recvx` | 环形读写下标 |
| `recvq` | 等待接收的 sudog 队列 |
| `sendq` | 等待发送的 sudog 队列 |
| `lock` | 互斥锁 |

`sudog` 是「被阻塞的 goroutine + 数据指针 + 在队列中的位置」，它让阻塞的 goroutine 能把数据**直接交给**对方，不必经过缓冲。

### 1.1 发送的四条路径

```
chansend(c, v):
  1. 有等待的接收者（recvq 非空）→ 直接拷贝给 sudog，唤醒它   ← 零缓冲拷贝
  2. 缓冲未满 → 写入 buf，sendx++                          ← 无唤醒
  3. 缓冲已满 → 当前 G 打包成 sudog 入 sendq，阻塞（gopark）
  4. channel 已关闭 → panic: send on closed channel
```

接收对称：有等待发送者 → 直接取；缓冲非空 → 取 buf；否则入 recvq 阻塞。

这解释了为什么无缓冲 channel 的收发是一次**直接握手**（rendezvous），也解释了「无缓冲 channel 的发送必须等到接收方就绪」这个语义。

## 2. select

```go
select {
case v := <-a:
case b <- 1:
case <-time.After(time.Second):
default:
}
```

实现要点：

- 把所有 case 收集成 `scase` 数组
- **pollorder 随机打乱**：保证公平，避免固定优先级饿死
- **lockorder 按 channel 地址排序**：按序加锁，防死锁
- 先统一尝试一次非阻塞收发；全部失败且无 default 才阻塞
- 有 default 时永不阻塞

代价：case 数 n 时每次 select 是 O(n) 加锁；热路径上少用大 select。

## 3. close 与三条铁律

| 操作 | nil channel | 已关闭 channel | 正常 |
|---|---|---|---|
| 发送 | 永久阻塞 | **panic** | 正常 |
| 接收 | 永久阻塞 | 立即返回零值 + `ok=false` | 正常 |
| 关闭 | **panic** | **panic** | 正常 |

推论（必须记住）：

1. **只有发送方关闭**，接收方永远不关
2. 多发送者时用额外的信号 channel 或 `sync.Once` 协调，不要各自 close
3. 关闭是广播：所有阻塞的接收者同时被唤醒（这是「退出信号」模式的原理）

## 4. 模式与反模式

### 4.1 有用模式

| 模式 | 骨架 | 用途 |
|---|---|---|
| done 信号 | `close(done)` | 广播退出，比发 N 次值便宜 |
| 信号量 | `sem <- struct{}{}` / `<-sem` | 限制并发 |
| 流水线 | `stage(in <-chan T) <-chan T` | 分阶段处理，可背压 |
| fan-out/in | N 个 worker + 结果聚合 | 并行处理 |
| or-done | 用 select 包一层 done | 让任意 channel 可取消 |
| 超时 | `select { case <-time.After(d): }` | 注意 `time.After` 泄漏（1.23 已优化为可回收） |

### 4.2 反模式

| 反模式 | 后果 | 正确做法 |
|---|---|---|
| 发送方不关、接收方等 | goroutine 泄漏 | 明确所有权：谁创建谁关闭 |
| 在 select 里用 `time.After` 高频循环 | 定时器堆积 | 用 `time.NewTicker` 复用 |
| 无缓冲 channel 做高吞吐管道 | 每步都同步握手 | 加小缓冲 |
| 用 channel 传大结构体 | 拷贝开销 | 传指针或分批 |
| 用 channel 做计数器 | 比 atomic 慢 10 倍+ | `atomic.Int64` |
| 关闭后仍有发送者 | panic | 用 `sync.Once` 或单独 done |

## 5. Mutex

![Mutex 状态机与 context](../assets/21-go-sync-context.png)

`sync.Mutex` 的两个字段：`state`（32 位）+ `sema`（信号量）。

`state` 位布局：

| 位 | 含义 |
|---|---|
| bit0 | locked |
| bit1 | woken（已唤醒一个等待者） |
| bit2 | starving（饥饿模式） |
| bit3~31 | 等待者数量 |

### 5.1 两种模式

| 模式 | 行为 | 何时进入 |
|---|---|---|
| 正常模式 | 唤醒的等待者要和新来的 goroutine 竞争；新来的有优势（已在 CPU 上） | 默认 |
| 饥饿模式 | 锁直接交给队首等待者，新来的不去抢 | 等待超过 1ms |

饥饿模式保证 **FIFO 与有界等待**；队列清空或等待时间 < 1ms 时退回正常模式。这就是「为什么 Mutex 不会无限饿死」的答案。

### 5.2 自旋

单核不自旋；多核且临界区很短时，等待者会自旋若干次（`active_spin = 4`）尝试抢锁，避免立刻陷入内核。

### 5.3 使用要点

- 零值可用，不要拷贝（`go vet` 会查）
- 临界区尽量短，不要在持锁时做 IO / 调用外部服务
- 读写都频繁且读远多于写 → `RWMutex`；否则普通 `Mutex` 更快

## 6. RWMutex 与写饥饿

| 场景 | 行为 |
|---|---|
| 读多写少 | 读并发，性能好 |
| 写多 | 写者排队，读者可能长期占着 |
| 读者持续到来 | 写者被饿死（Go 的实现里写者优先：`RLock` 在有待写者时阻塞） |

所以 Go 的 RWMutex 实际是「写者优先」，能防写饥饿，但会让读延迟变大。经验：临界区极短时，普通 Mutex 往往比 RWMutex 更快（RWMutex 的原子操作更多）。

## 7. 其他同步原语

| 原语 | 适用 | 注意 |
|---|---|---|
| `sync.WaitGroup` | 等待一组任务 | `Add` 必须在 `Wait` 之前；不要在 goroutine 内 `Add` 后忘了 `Done` |
| `sync.Once` | 单次初始化 | 内部有 `done` 原子标志 + Mutex，失败也会标记完成（不会重试） |
| `sync.Map` | 读多写少、键集合稳定 | 常规场景 `RWMutex + map` 更快 |
| `atomic` | 计数器、标志位 | 1.19+ 有类型化 API；注意内存序（Go 的 atomic 是顺序一致） |
| `errgroup` | 并发任务 + 错误聚合 + 取消 | `WithContext` 会自动取消 |

## 8. context 取消传播

```go
ctx, cancel := context.WithTimeout(parent, 3*time.Second)
defer cancel() // 必须调用，否则泄漏定时器

select {
case <-ctx.Done():
	return ctx.Err() // context.DeadlineExceeded / Canceled
case v := <-ch:
	return v, nil
}
```

传播机制：

- 父 ctx 取消 → 关闭内部 done channel → 所有子 ctx 的 `Done()` 同时就绪
- 取消是**广播**，不是逐个通知
- `WithValue` 只用于请求域数据（trace-id、用户），不要传业务参数
- 不要在结构体里存 ctx，把它作为第一个参数显式传递

常见错误：

| 错误 | 后果 |
|---|---|
| 忘记 `cancel()` | 定时器与 goroutine 泄漏 |
| 用 `context.Background()` 断链 | 上游取消传不下来 |
| 把 ctx 存进 struct | 生命周期混乱 |
| 检查 `ctx.Err()` 而不 select `Done()` | 阻塞点无法及时退出 |

## 9. 自检

1. 无缓冲 channel 的发送在什么条件下返回？数据是拷贝了几次？
2. `select` 为什么要打乱 pollorder、又为什么要按地址排序 lockorder？
3. 从已关闭的 channel 接收，第二次接收返回什么？
4. Mutex 饥饿模式的触发条件与退出条件是什么？
5. 为什么说「RWMutex 在临界区极短时可能比 Mutex 慢」？
6. `context.WithTimeout` 忘记 cancel 会泄漏什么？

## 10. 实验

1. 用无缓冲 channel 实现一个「必须双方就绪才继续」的同步点，验证阻塞语义。
2. 用 `select` + `default` 实现非阻塞发送，观察丢弃行为。
3. 写一个多发送者场景，故意让两个 goroutine 都 close，观察 panic 栈。
4. 用 `pprof` 抓一个 channel 阻塞导致的 goroutine 泄漏。

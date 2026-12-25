# 07 · Go 调度器：GMP 模型

> GMP 解决的是「几十万 goroutine 怎么在几个核上跑起来，且每个都不贵」。
> 三件套分工：G 是任务，M 是线程，P 是「执行许可 + 本地队列 + 内存缓存」。理解 P 的存在理由，就理解了整个模型。

## 0. 本章地图

- G / M / P 的结构与数量关系
- 为什么必须引入 P（而不是 GM 两件套）
- goroutine 状态机：`_Gidle` → `_Grunnable` → `_Grunning` → `_Gwaiting`
- 一次调度：`schedule()` → `findrunnable()` → `execute()`
- 本地队列 256 / 全局队列 / work stealing
- 阻塞系统调用、netpoll、handoff
- 抢占：协作式 → 基于信号的异步抢占（1.14+）
- 栈增长：2KB 起步，按需复制
- GOMAXPROCS 与容器环境
- 排障：goroutine 泄漏、调度延迟、M 爆炸
- 自检

## 1. 三件套

![G / M / P 结构](../assets/16-go-gmp.png)

| 结构 | 是什么 | 关键字段 |
|---|---|---|
| G | goroutine，用户态任务 | 栈指针、状态、`goid`、`waitreason`、绑定的 M |
| M | 内核线程，真正执行代码 | 当前运行的 g0（调度栈）、绑定的 P |
| P | 执行许可，数量 = GOMAXPROCS | 本地 runq（256）、`runnext`、mcache、timer 堆 |

关系：

- M 必须拿到 P 才能执行用户 G（系统调用除外）
- 同一时刻一个 P 只被一个 M 持有
- M 数量上限默认 10000（`debug.SetMaxThreads`），P 数量默认 = CPU 核数

### 1.1 为什么需要 P

如果只有 G 和 M（Go 1.1 之前）：

| 问题 | 现象 |
|---|---|
| 全局队列一把大锁 | 核数多时锁竞争严重，扩展性差 |
| 每个 M 都要抢 mcache | 内存分配竞争 |
| 无法限制并行度 | M 可以无限多，调度抖动 |

P 把这三件事都本地化了：本地队列 + 本地 mcache + 固定并发度。

## 2. 状态机

| 状态 | 含义 |
|---|---|
| `_Gidle` | 刚分配，未初始化 |
| `_Grunnable` | 在队列里等 P |
| `_Grunning` | 正在 M 上跑 |
| `_Gsyscall` | 正在执行系统调用 |
| `_Gwaiting` | 阻塞中（channel、锁、netpoll、sleep） |
| `_Gdead` | 结束，待复用 |
| `_Gcopystack` | 正在扩栈 |

`Gwaiting` 的 `waitreason` 是排障金矿：`chan receive`、`select`、`IO wait`、`sync.Mutex.Lock`、`semacquire`。

## 3. 一次调度

![调度流程](../assets/17-go-scheduler-flow.png)

```
schedule()
  → 每 61 次调度去全局队列取一个（防饿死）
  → runqget(p)：优先 runnext，再本地队列
  → findrunnable()：本地 → 全局 → netpoll → 偷
  → execute(g, inheritTime)
```

`findrunnable()` 的顺序：

1. 本地 runq
2. 全局 runq（加锁，一次取一批）
3. netpoll（非阻塞取就绪的 goroutine，即网络 IO）
4. 从其他 P 偷一半（`runqsteal`）
5. 都没有 → 进入自旋/休眠（`stopm`）

### 3.1 work stealing 细节

- 偷的目标是**随机**其他 P，偷其本地队列的**一半**
- 偷不到会重试 4 次，仍失败则 M 休眠
- `runnext` 是 P 上「下一个必定执行」的槽位，只有 1 个，作用是让 `go f()` 后立刻 `f` 抢先，提高父子局部性

### 3.2 runnext 的坑

一个 goroutine 里连续 `go f()` 大量任务时，`runnext` 只保留最后一个，前面的都进本地队列。这会导致「刚 go 出去的 goroutine 反而后执行」的错觉，但不是错误。

## 4. 阻塞与让出

| 场景 | 行为 | 是否交出 P |
|---|---|---|
| channel 阻塞 | G → `_Gwaiting`，M 继续找别的 G | 否（P 还在） |
| `time.Sleep` | G 入 timer 堆，M 继续 | 否 |
| 网络 IO（netpoll） | G 挂到 poller，M 继续 | 否 |
| 文件 IO / 慢 syscall | M 进入 `_Gsyscall`，P 被 handoff | **是** |
| `runtime.Gosched()` | G 回本地队列尾部 | 否 |
| 抢占信号 | G 被标记，回到 `_Grunnable` | 否 |

### 4.1 系统调用的 handoff

```
M 进入 syscall → P 与 M 解绑（P 交给其他 M 或新建 M）→ syscall 返回 → M 尝试抢回 P，抢不到则把 G 放全局队列，M 休眠
```

这就是「大量阻塞式文件 IO 会导致线程数暴涨」的原因。文件读写走 syscall 而非 netpoll，Go 无法用它自己的 poller 接管。

对策：

- 文件密集场景限制并发（信号量）
- 用 `io_uring` 的第三方库
- 观察 `runtime.NumCgoCall` / `ThreadCreate` profile

## 5. 抢占

### 5.1 协作式（1.13 及以前）

只在函数调用处检查 `stackguard0`，纯计算循环（无函数调用）**永远不会被抢占**，导致：

- GC 的 STW 等一个死循环
- 调度不公平，一个 goroutine 饿死其他

### 5.2 异步抢占（1.14+）

机制：`sysmon` 发现 G 运行超过 10ms → 发 `SIGURG` → 信号处理函数把 G 标记为可抢占 → 在安全点（安全点由编译器插入）让出。

副作用：

- `SIGURG` 与某些 C 库/运行时冲突（cgo 场景注意）
- 信号处理有开销，极端高频抢占会掉性能

## 6. 栈

- 初始 2KB（1.4 之前是 4KB/8KB）
- 栈满时 `morestack` → 分配 2 倍 → **复制** → 调整所有指针 → 释放旧栈
- 栈最大 1GB（64 位）
- 指针调整需要精确的栈地图，因此 **cgo 指针不能长期存在 Go 栈上**

实践：深递归、大数组局部变量（`var buf [1<<20]byte`）都会触发扩栈与复制；大对象应上堆或用 `sync.Pool`。

## 7. GOMAXPROCS

| 场景 | 建议 |
|---|---|
| 纯 CPU 密集 | = 物理核数 |
| IO 密集 | 可适当大于核数（但收益有限） |
| 容器 CPU limit | **必须**手动设，1.24 之前不感知 cgroup 配额 |
| 与 cgo 混用 | 注意 cgo 调用会占用 P 的时间片 |

```go
// 容器内显式设置，避免读到宿主机核数
runtime.GOMAXPROCS(int(cpuQuota))
```

Go 1.25 起默认支持容器感知（`GOMAXPROCS` 会自动跟随 cgroup），但混部场景仍建议显式设置。

## 8. 排障

| 现象 | 可能原因 | 手段 |
|---|---|---|
| goroutine 数持续上涨 | 泄漏（channel 未关闭、http body 未读） | `pprof goroutine`，看 `waitreason` |
| 线程数暴涨 | 阻塞 syscall、cgo、`LockOSThread` | `pprof threadcreate` |
| 调度延迟高 | P 太少 / 长任务不 yield / GC 频繁 | `GODEBUG=schedtrace=1000` |
| 单核跑满其他核闲 | 全局锁、单 channel 热点 | 分片、`sync.Pool` |
| `runtime: program exceeds 10000-thread limit` | 线程泄漏 | 检查阻塞 IO 与 cgo |

`schedtrace` 输出关键列：

```
SCHED 1000ms: gomaxprocs=8 idleprocs=2 threads=12 spinningthreads=1 needspinning=0 idlethreads=3 runqueue=0 [1 2 0 0 0 0 1 0]
```

`runqueue` 是全局队列长度，方括号是各 P 本地队列长度。持续非零说明有 P 忙不过来。

## 9. 自检

1. 一个 M 能同时持有几个 P？一个 P 能同时被几个 M 持有？
2. 本地队列容量是多少？`runnext` 的作用是什么？
3. `findrunnable` 的查找顺序是什么？为什么 netpoll 排在工作窃取之前？
4. 阻塞系统调用为什么要 handoff P？文件 IO 与网络 IO 的区别在哪？
5. 异步抢占解决了什么问题？为什么需要信号？
6. goroutine 栈复制时，为什么必须能精确识别栈上的指针？

## 10. 实验

1. `GODEBUG=schedtrace=1000` 跑一个混合负载程序，观察 `runqueue`、`threads` 变化。
2. 写一个纯计算死循环，在 1.13 与 1.22 下对比 GC 是否能完成。
3. 用 `pprof` 抓一个 goroutine 泄漏的程序，定位泄漏点。
4. 设置 `GOMAXPROCS=1` 与 `=8`，对比同一 CPU 密集任务的耗时与调度开销。

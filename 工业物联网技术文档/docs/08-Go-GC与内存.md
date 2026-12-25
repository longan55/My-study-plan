# 08 · Go GC 与内存分配

> Go 的 GC 是「并发三色标记 + 混合写屏障」，目标不是「不暂停」，而是**把 STW 压到百微秒级，让延迟可预测**。
> 另一半是分配：`mcache → mcentral → mheap` 三级结构，加上逃逸分析，决定了你的程序到底在堆上分配多少。

## 0. 本章地图

- 三色标记的不变式，以及为什么需要写屏障
- 混合写屏障（Dijkstra 插入 + Yuasa 删除）解决了什么
- 一次 GC 的完整阶段与两个 STW 点
- 辅助标记（mutator assist）与 GC pacer
- GOGC 与 GOMEMLIMIT 的调优
- 内存分配三级结构：mcache / mcentral / mheap
- 对象大小分级（size class）、tiny allocator
- 逃逸分析：什么会上堆
- 常见内存问题：对象太多、大对象、碎片、ballast
- 排障命令与自检

## 1. 三色标记

![Go GC 三色标记与写屏障](../assets/18-go-gc.png)

| 颜色 | 含义 |
|---|---|
| 白 | 未访问，结束后仍是白 ⇒ 回收 |
| 灰 | 已发现，其子对象未扫描完 |
| 黑 | 自身与子对象都已扫描 |

不变式：**黑对象不能指向白对象**。破坏它就会漏标（把还在用的对象回收）。

并发标记时，用户代码还在改指针，所以必须靠写屏障维持不变式：

| 屏障 | 时机 | 作用 |
|---|---|---|
| Dijkstra 插入屏障 | 写入新指针时 | 新指向的对象涂灰 |
| Yuasa 删除屏障 | 覆盖旧指针时 | 旧指向的对象涂灰 |
| **混合屏障（Go 1.8+）** | 两者都做 | 栈不需要重新扫描 |

混合屏障的关键收益：GC 启动时把**所有栈涂黑**（栈上对象视为存活），这样栈就不必在标记期间重扫，STW 时间大幅缩短。代价是「本轮栈上的临时对象会被保活一轮」。

### 1.1 一次 GC 的阶段

| 阶段 | 是否 STW | 内容 |
|---|---|---|
| Sweep Termination | 是（极短） | 确保上一轮清扫完成 |
| Mark Setup | 是（极短） | 开启写屏障 |
| Concurrent Mark | 否 | 并发标记，用户代码配合 assist |
| Mark Termination | 是（短） | 关闭屏障、统计、决定下一轮目标 |
| Concurrent Sweep | 否 | 并发清扫，按 span 惰性清扫 |

两个 STW 点加起来通常在 10~500µs，与**栈数量、goroutine 数**正相关。

## 2. 辅助标记与 pacer

标记速度跟不上分配速度时，分配内存的 goroutine 会被强制「帮忙标记」，这就是 mutator assist。

- 每次分配按比例扣除「信用额度」（gcCredit）
- 额度为负时阻塞在 `gcAssistAlloc`
- 表现：CPU 升高、分配变慢，但不增加 STW

GC pacer 决定何时开始下一轮：目标是让「标记完成」与「堆达到目标大小」同时发生。目标大小 = 存活堆 × (1 + GOGC/100)。

## 3. 调优：GOGC 与 GOMEMLIMIT

| 参数 | 含义 | 默认 |
|---|---|---|
| `GOGC` | 堆增长百分比触发 GC | 100（堆翻倍时 GC） |
| `GOMEMLIMIT` | 软内存上限（1.19+） | 无（math.MaxInt64） |
| `GODEBUG=gctrace=1` | 打印每轮 GC | 关闭 |

`gctrace` 读法：

```
gc 12 @3.451s 2%: 0.021+1.2+0.003 ms clock, 0.17+0.4/0.9/0.02+0.024 ms cpu, 45->46->23 MB, 47 MB goal, 8 P
```

| 字段 | 含义 |
|---|---|
| `@3.451s` | 程序启动后时间 |
| `2%` | GC 占用 CPU 比例 |
| `0.021+1.2+0.003` | STW1 + 并发标记 + STW2（ms） |
| `45->46->23 MB` | GC 前堆、标记后堆、存活堆 |
| `47 MB goal` | 本轮目标堆大小 |

调优策略：

| 场景 | 做法 |
|---|---|
| 延迟敏感、内存充足 | 调大 GOGC（200~400）减少 GC 频率 |
| 内存受限（边缘设备） | 设 `GOMEMLIMIT`，让 GC 在接近上限时更积极 |
| 频繁 GC 但存活集小 | 检查是否有大量短命小对象（日志、字符串拼接） |
| GC CPU 占比高 | 降低分配速率，优先复用 buffer |

> `GOMEMLIMIT` 不是硬限制：它不会阻止堆超过上限，只是让 GC 更早开始。真正超了还是 OOM。

## 4. 内存分配

![内存分配三级结构](../assets/19-go-memory-alloc.png)

### 4.1 三级结构

| 层 | 粒度 | 作用 |
|---|---|---|
| mcache | 每 P 一个，无锁 | 小对象快速分配 |
| mcentral | 每种 size class 一个，有锁 | 跨 P 的 span 供给 |
| mheap | 全局，有锁 | 向 OS 申请内存（arena / span） |

分配路径：

```
小对象（<32KB）→ mcache 的 size class → 空则找 mcentral → 再空则找 mheap
大对象（≥32KB）→ 直接从 mheap 分配 span
超大对象（≥1MB 可调）→ 直接 mmap，不经过 span 复用
```

### 4.2 size class

- 共 68 个 size class（8B 到 32KB）
- 分配 33B 实际给 48B（内部碎片）
- 微小对象（<16B 且无指针）走 tiny allocator，多个小对象挤在一个 16B 块里

这就是「`struct{}{}` 也要占 1 字节」以及「小对象多时内存放大」的根源。

### 4.3 span 与页

- 页大小 8KB
- span 是连续页，按 size class 切成等大对象
- `mheap` 用 radix tree 管理 span 的位置

## 5. 逃逸分析

编译器决定对象放栈还是堆，规则简单说：**能在编译期证明不逃出函数，就放栈**。

常见「意外上堆」：

| 写法 | 为什么上堆 |
|---|---|
| 返回局部变量指针 | 指针逃逸 |
| 存入 interface{} | 类型不确定 |
| 闭包捕获并逃逸 | 生命周期超过函数 |
| 发送到 channel | 可能被其他 goroutine 持有 |
| 大小在编译期未知的数组 | 栈帧大小必须固定 |
| `defer` 中引用大对象 | 1.14+ 已优化，但仍可能 |

查看：

```bash
go build -gcflags='-m -m' ./... 2>&1 | grep "escapes to heap"
```

## 6. 常见内存问题

| 问题 | 表现 | 解法 |
|---|---|---|
| 小对象过多 | GC 频繁、CPU 高 | 复用 buffer、`sync.Pool`、批量处理 |
| 大对象频繁创建 | 峰值内存高、span 碎片 | 池化、流式处理 |
| 切片只取一小段却持有大数组 | 内存不释放 | 用 `copy` 截断（`s = append([]T(nil), s...)`） |
| map 长期增长 | 内存只增不减 | 定期重建 map（1.24 有优化但仍需注意） |
| 全局缓存无淘汰 | 缓慢 OOM | 加 LRU/容量上限 |
| 字符串与 `[]byte` 反复转换 | 双份内存 | `unsafe` 零拷贝（谨慎）或复用 |

`sync.Pool` 注意：

- 对象可能在任意 GC 被清空，**不能存有状态的长连接**
- 取出的对象必须 `Reset`
- 适合「固定大小 buffer」这类无状态对象

## 7. 排障

| 手段 | 用途 |
|---|---|
| `GODEBUG=gctrace=1` | 看频率、STW、堆曲线 |
| `pprof heap`（`inuse_space` / `alloc_objects`） | 谁在占内存 / 谁在疯狂分配 |
| `pprof allocs` | 分配热点 |
| `runtime.ReadMemStats` | 程序内埋点，看 `HeapInuse`、`Mallocs`、`Frees` |
| `GODEBUG=madvdontneed=1` | 让释放的内存更快归还 OS（默认已是 dontneed） |
| `debug.FreeOSMemory()` | 强制归还（别在生产频繁调） |

读 `MemStats` 的关键指标：

| 指标 | 含义 |
|---|---|
| `HeapAlloc` | 当前存活对象占用 |
| `HeapSys` | 向 OS 要的总量 |
| `HeapIdle` | 空闲可归还 |
| `HeapReleased` | 已归还 OS |
| `NumGC` | GC 次数 |
| `PauseTotalNs` | 累计 STW |

## 8. 自检

1. 三色标记的不变式是什么？破坏它会怎样？
2. 混合写屏障为什么能让栈不重扫？代价是什么？
3. 两个 STW 点分别在做什么？为什么与 goroutine 数量相关？
4. `GOGC=100` 意味着什么？`GOMEMLIMIT` 与它是如何配合的？
5. 分配 33 字节的对象实际占多少？为什么？
6. 返回局部变量的指针一定会逃逸吗？举一个不逃逸的例子。

## 9. 实验

1. 写一个每秒分配 1GB 短命对象的程序，开 `gctrace` 观察 pacer 与 assist。
2. 用 `pprof` 找出一个「切片截断但持有大数组」的泄漏并修复。
3. 设 `GOMEMLIMIT=256MiB` 跑内存密集程序，对比不设时的表现。
4. 用 `-gcflags='-m'` 检查一个结构体方法是否让接收者逃逸。

# 01 · TCP 协议与网络编程

> TCP 提供的是「**有序的字节流**」，不是「消息」。所有粘包、半包、40ms 时延、半开连接，都源于这句话。
> 本章目标：看着 pcap 能讲清每个字段，写着 Go 能控住超时、重连与分帧。

## 0. 本章地图

- 头部 20 字节固定字段：每个字段解决什么问题
- 三次握手 / 四次挥手：为什么是 3 和 4，TIME_WAIT 为什么必须存在
- 流控（rwnd）与拥塞控制（cwnd）：两个窗口，两种目标
- Nagle + 延迟 ACK：40ms 固定时延的成因与消除
- 粘包/半包：三种分帧法与 Go 实现
- keepalive vs 应用心跳
- 排障对照表：SYN 无响应 / RST / 假死 / 重传率高

## 1. 头部：20 字节固定 + 选项

| 字段 | 长度 | 作用 | 工程含义 |
|---|---|---|---|
| 源/目的端口 | 2+2 | 多路复用 | 端口耗尽会导致 connect 失败（NAT 场景常见） |
| 序号 seq | 4 | 字节流编号 | 回绕处理影响重传判断 |
| 确认号 ack | 4 | 期望收到的下一个字节 | 累积确认；SACK 才有选择性 |
| 数据偏移/标志 | 1+1 | 头长、SYN/FIN/RST/PSH/ACK/URG | RST 是「立即终止」，不是优雅关闭 |
| 窗口 | 2 | 接收窗口 rwnd | 通告 0 会触发零窗口探测 |
| 校验和 | 2 | 端到端校验 | 网卡 offload 时抓包会看到「错」的校验和 |
| 紧急指针 | 2 | 基本不用 | — |
| 选项 | 0~40 | MSS、窗口扩大、SACK、时间戳 | MSS 在 SYN 里协商，决定单段大小 |

> 抓包提示：本机发出的包出现 `[TCP CHECKSUM INCORRECT]`，通常是 checksum offload，不是真错误。

## 2. 握手与挥手

![TCP 三次握手与四次挥手](../assets/01-tcp-handshake.png)

### 2.1 为什么是三次

1. 客户端 → 服务端：SYN（我能发，我的序号是 x）
2. 服务端 → 客户端：SYN+ACK（我能收也能发，序号 y，确认 x+1）
3. 客户端 → 服务端：ACK（我确认 y+1）

两次不够：服务端无法确认「客户端收到了我的 SYN」，且网络中滞留的旧 SYN 会让服务端单方面建立错误连接。

### 2.2 两个队列（「连不上但服务正常」的元凶）

| 队列 | 作用 | 溢出行为 |
|---|---|---|
| SYN queue（半连接） | 收到 SYN、已回 SYN+ACK，等最后一个 ACK | Linux 默认丢弃，客户端表现为**超时** |
| accept queue（全连接） | 握手完成，等应用 `accept()` | 由 `tcp_abort_on_overflow` 决定：丢弃或 RST |

Go 的 `net.Listen` 用默认 backlog；高并发接入要么调 `somaxconn`，要么让 accept 循环足够快（不要在 accept 后做重活）。

### 2.3 四次挥手与 TIME_WAIT

| 状态 | 谁 | 含义 |
|---|---|---|
| FIN_WAIT_1 | 主动关闭方 | 已发 FIN |
| FIN_WAIT_2 | 主动关闭方 | 收到 ACK，等对端 FIN（半关闭：还能收数据） |
| CLOSE_WAIT | 被动关闭方 | 收到 FIN，应用还没 close（**大量 CLOSE_WAIT = 应用忘了关连接**） |
| LAST_ACK | 被动关闭方 | 发完 FIN，等最后 ACK |
| TIME_WAIT | 主动关闭方 | 等 2MSL（Linux 固定 60s） |

TIME_WAIT 的两个作用：

1. 最后一个 ACK 丢失时能重传（否则对端卡在 LAST_ACK）；
2. 让旧报文在网络中消亡，避免污染下一个相同四元组的连接。

> 排查口诀：**CLOSE_WAIT 多是代码问题，TIME_WAIT 多是设计问题（短连接太多）**。

## 3. 两个窗口：流控与拥塞控制

![滑动窗口与拥塞控制](../assets/02-tcp-flow-congestion.png)

| 概念 | 控制什么 | 由谁决定 | 满了会怎样 |
|---|---|---|---|
| rwnd（接收窗口） | 不压垮**对端** | 接收方通告 | 发送方停发，发零窗口探测 |
| cwnd（拥塞窗口） | 不压垮**网络** | 发送方按丢包/延迟估计 | 降速（减半或回到 1） |

实际可发量 = `min(cwnd, rwnd)`。

### 3.1 拥塞控制四阶段（Reno 视角）

| 阶段 | 触发 | 行为 |
|---|---|---|
| 慢启动 | 连接建立、超时重传 | cwnd 从 1 MSS 起每 RTT 翻倍，到 ssthresh 止 |
| 拥塞避免 | cwnd ≥ ssthresh | 每 RTT +1 MSS（线性） |
| 快重传 | 收到 3 个重复 ACK | 不等 RTO，立刻重传丢失段 |
| 快恢复 | 快重传后 | ssthresh = cwnd/2，cwnd = ssthresh |
| 超时重传 | RTO 到期 | cwnd 回到 1，重新慢启动（惩罚最重） |

现代内核默认 **CUBIC**：以「距上次拥塞的时间」为自变量做三次函数增长，长肥管道优于 Reno。**BBR** 不依赖丢包，估计瓶颈带宽与最小 RTT，在 4G/跨境链路优势明显。

### 3.2 对边缘数采的三个影响

1. **长连接优于频繁重连**：每次重连都要重新慢启动，前几个 RTT 吞吐很低。
2. **弱网丢包会腰斩 cwnd**：QoS1 的激进重发在弱网里雪上加霜，要做发送限速与批量。
3. **服务端要防「同步重连风暴」**：设备重连必须指数退避 + 随机抖动。

## 4. Nagle、延迟 ACK 与 40ms 之谜

![Nagle 与保活](../assets/03-tcp-nagle-keepalive.png)

| 机制 | 行为 | 单独看 | 叠加后 |
|---|---|---|---|
| Nagle | 有未确认小包时攒着不发 | 减少小包，提升效率 | 等 ACK |
| 延迟 ACK | 收到数据后最多等 40ms 再确认 | 减少纯 ACK 包 | 对方等 ACK，40ms 固定时延 |

**连续两次小写入 → 第二次被推迟 40ms**。工业指令下发、心跳、小报文采集都会中招。

```go
// Go 默认已开启 TCP_NODELAY
if tc, ok := conn.(*net.TCPConn); ok {
    _ = tc.SetNoDelay(true)   // 显式声明，避免被中间件改回
}

// 高频采集不要靠 Nagle 攒批，自己批量写
buf := encodeBatch(points)     // 一次 Write 多个点位，减少系统调用
_, err := conn.Write(buf)
```

## 5. 粘包与半包：本质是「字节流没有边界」

| 方法 | 适用协议 | 优点 | 代价 |
|---|---|---|---|
| 长度前缀 | Modbus MBAP / MQTT / MC 4E | 无歧义、支持任意长度 | 协议必须自带长度 |
| 分隔符 / 静默间隔 | Modbus RTU、AT 命令 | 老协议零开销 | 高速/抖动时不可靠，需 CRC 兜底 |
| 定长 / 类型自描述 | S7、IEC104 | 解析简单 | 扩展性差 |

```go
func readFrame(r io.Reader, headLen int) ([]byte, error) {
    head := make([]byte, headLen)
    if _, err := io.ReadFull(r, head); err != nil {   // 半包：ReadFull 会继续读
        return nil, err
    }
    n := int(binary.BigEndian.Uint16(head[4:6]))      // Modbus: Length = 单元ID + PDU
    if n < 2 || n > 254 {
        return nil, errors.New("bad length")
    }
    body := make([]byte, n-1)
    if _, err := io.ReadFull(r, body); err != nil {
        return nil, err
    }
    return append(head, body...), nil
}
```

三条铁律：

1. **永远不要**假设一次 `Read` 等于一条消息；
2. 读完头要校验长度上限（防恶意/错位导致 OOM）；
3. 同一连接上的请求必须能**关联回响应**（事务ID/序列号），否则并发就串包。

## 6. keepalive vs 应用心跳

| 机制 | 默认值 | 能发现 | 不能发现 |
|---|---|---|---|
| TCP keepalive | 7200s / 75s × 9 次 | 对端主机彻底消失（约 2h） | 进程卡死、业务死锁、NAT 会话仍在 |
| 应用心跳 | 自定（如 5s） | 业务无响应、订阅静默、半开连接 | 物理断链（要靠重连兜底） |

```go
conn.SetKeepAlive(true)
conn.SetKeepAlivePeriod(30 * time.Second)      // 缩短默认 7200s

ticker := time.NewTicker(5 * time.Second)
for range ticker.C {
    if time.Since(lastOK) > 15*time.Second {     // 3 个周期无响应
        conn.Close()                             // 主动重建，别等读超时
        break
    }
    conn.SetWriteDeadline(time.Now().Add(2 * time.Second))
    if _, err := conn.Write(ping); err != nil { break }
}
```

## 7. 排障对照表

| 现象（pcap） | 归因 | 处理 |
|---|---|---|
| SYN 重传 3 次无 SYN+ACK | 防火墙/安全组/NAT 未映射/服务未监听 | 查端口与路由；`telnet ip port` |
| SYN → 立即 RST | 端口未监听（内核回 RST） | 确认服务 bind 的地址（0.0.0.0 vs 127.0.0.1） |
| 建连成功但无数据 | 应用层没发（或发了空包） | 看应用日志与 `ss -ti` 的 send-q |
| 大量 CLOSE_WAIT | 应用没 close | 检查 defer conn.Close() / 连接池泄漏 |
| ESTABLISHED 但收不到对端数据 | 半开连接（NAT/4G 超时） | 应用心跳 + 读超时 |
| 重传率 > 1% | 链路质量差、拥塞、双工不匹配 | `netstat -s`、`ss -ti`、查网线与光衰 |
| 吞吐上不去但无丢包 | 窗口受限（BDP 不足）、Nagle | 开窗口扩大、`TCP_NODELAY`、批量写 |

## 8. 自检题

1. 为什么服务端 `accept queue` 满了，客户端看到的是超时而不是 refused？
2. TIME_WAIT 为什么出现在主动关闭方？去掉它会出什么故障？
3. cwnd 与 rwnd 的上限分别由谁决定？在哪一侧能看到？
4. 一次 2 字节的写入为什么可能延迟 40ms？如何在不改协议的前提下消除？
5. 长连接 + 应用心跳方案里，为什么不能只依赖 `SetReadDeadline`？
6. 如果 `Length` 字段被中间设备改错，你的解析器会怎样失败？如何防御？

## 9. 实验

- 用 `nc -l 9000` + 自写客户端，抓包观察 Nagle（连续两次小写是否合并）。
- 用 `tc qdisc add dev lo root netem delay 100ms loss 2%` 模拟弱网，观察重传与 cwnd。
- 手写一个「不发 ACK」的假服务端（收到后 sleep 5s），观察 RTO 与重传。

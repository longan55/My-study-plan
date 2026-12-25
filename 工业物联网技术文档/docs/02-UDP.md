# 02 · UDP、组播与 PubSub

> UDP 只做四件事：多路复用、校验、保边界、可组播。剩下的（可靠、有序、拥塞控制）都交给你。
> 在工业场景里，UDP 的价值不是「快」，而是「一对多、无会话、低状态」。

![UDP 报文与对比](../assets/04-udp.png)

## 0. 本章地图

- 8 字节头部的每个字段
- MTU / IP 分片：为什么 1472 是魔法数字
- 与 TCP 的七个维度对比：什么时候该选 UDP
- 在 UDP 上自建可靠层：seq / NACK / 重传 / FEC
- 组播与 IGMP：交换机到底复制到哪些口
- OPC UA PubSub over UDP：UADP 帧结构
- Go 实现：ListenUDP / 组播加入 / 批量收

## 1. 头部只有 8 字节

| 字段 | 长度 | 说明 |
|---|---|---|
| 源端口 | 2 | 可为 0（无需回包时） |
| 目的端口 | 2 | — |
| 长度 | 2 | **含 8 字节头** |
| 校验和 | 2 | IPv4 可置 0（不校验），IPv6 强制 |

与 TCP 的差异不只是「少了很多字段」，而是**没有连接状态**：

- 无法知道对端是否存活（除非应用层心跳）；
- 无法知道包是否到达（除非应用层确认）；
- 无法做拥塞控制（除非自己实现）；
- 但也不需要握手、TIME_WAIT、为每个对端维护缓冲区。

## 2. MTU 与分片

```
1500 (MTU) − 20 (IP 头) − 8 (UDP 头) = 1472 字节可用载荷
```

超过 1472 会被 **IP 分片**：任一分片丢失，整包丢弃且**无法只重传单片**。

| 场景 | 建议载荷 |
|---|---|
| 局域网组播 | ≤ 1400（留余量给 VLAN/QinQ） |
| 跨公网/VPN | ≤ 1200（避免 PMTUD 黑洞） |
| 大数据 | 应用层自己分片（每片带 seq，可单独重传） |

## 3. TCP vs UDP

| 维度 | TCP | UDP |
|---|---|---|
| 连接 | 三次握手 | 无连接 |
| 可靠性 | 确认 + 重传 + 排序 | 无 |
| 边界 | 字节流，需分帧 | 保边界，一次收一个包 |
| 头开销 | 20~60B | 8B |
| 拥塞控制 | 有（cwnd） | 无 |
| 传输方式 | 点对点 | 单播/广播/组播 |
| 典型用途 | 控制指令、文件、MQTT | 高频遥测、PubSub、视频、DNS |

选型：需要「一次都不能错」且量不大 → TCP；需要「一对多/极低时延/可丢」→ UDP + 应用层策略；需要「可靠 + 一对多」→ MQTT 或 QUIC。

## 4. 在 UDP 上自建可靠层

| 机制 | 做法 | 适用 |
|---|---|---|
| 序号 + 重排 | 每包带单调 seq，接收侧排序去重 | 所有场景 |
| ACK | 收到就回 ACK，超时重传 | 1:1 |
| NACK | 发现缺口才索要 | 1:N 组播（省带宽） |
| FEC | 每 N 包附 1 个冗余包 | 高丢包、低时延 |
| 限速 | 按估计带宽发送 | 跨公网 |

> 组播不要用 ACK：N 个接收者会形成 ACK 风暴。用 NACK + 周期性「全量关键帧」。

## 5. 组播与 IGMP

![组播与 PubSub](../assets/05-udp-multicast-pubsub.png)

| 概念 | 说明 |
|---|---|
| 组播地址 | IPv4 224.0.0.0/4（239.0.0.0/8 为管理范围），IPv6 FF00::/8 |
| IGMP | 主机告诉路由器/交换机「我要加入某组」 |
| IGMP snooping | 交换机只在有成员的口复制，否则泛洪 |
| TTL | 组播包生存跳数，1 = 只在本网段 |
| 回环 | 默认不接收自己发的组播（`IP_MULTICAST_LOOP` 可开） |

三个坑：

1. **绑错网卡**：多网卡机器必须显式指定出口/入口；
2. **TTL=1**：跨网段收不到（需组播路由 PIM）；
3. **交换机泛洪**：没开 snooping 时组播变广播。

## 6. OPC UA PubSub（UADP over UDP）

| 字段 | 含义 |
|---|---|
| UADP 版本/标志 | 编码版本、是否含扩展头 |
| PublisherId | 发布者标识（类型 + 值） |
| WriterGroupId | 写入组 |
| DataSetWriterId | 数据集写入器 |
| SequenceNumber | 序号，接收侧检测丢包 |
| DataSetFlags | 字段编码（Variant / Raw）、是否含时间戳 |
| Payload | 按 DataSetMetaData 编码的字段序列 |

- **Raw 编码**需预先交换 DataSetMetaData（字段顺序、类型），省掉每字段类型信息，带宽最优；
- **Variant 编码**自带类型，灵活但更大；
- 没有会话：发布者不知道有几个人订阅 —— 这是 1:N 低时延的根本；
- 需要可靠性时用 PubSub over MQTT（借 broker 的 QoS）。

## 7. Go 实现

```go
// 单播接收：一个 UDP 包 = 一个数据报
conn, err := net.ListenUDP("udp4", &net.UDPAddr{IP: net.IPv4zero, Port: 4840})
if err != nil { return err }
defer conn.Close()
_ = conn.SetReadBuffer(4 << 20)     // 高频场景必须加大内核缓冲

buf := make([]byte, 2048)
for {
    n, src, err := conn.ReadFromUDP(buf)
    if err != nil { return err }
    handle(buf[:n], src)            // buf 会被下次读覆盖，要保留就 copy
}
```

```go
// 组播接收：加入组 + 指定网卡
group, _ := net.ResolveUDPAddr("udp4", "239.0.0.1:4840")
iface, _ := net.InterfaceByName("eth0")
c, err := net.ListenMulticastUDP("udp4", iface, group)
if err != nil { return err }
c.SetReadBuffer(8 << 20)
```

注意：

- `ListenMulticastUDP` 会禁用回环，需要时用 `ListenPacket` + `ipv4` 包自行设置；
- 高频小包要批量处理，每次 `ReadFromUDP` 都是一次系统调用；
- 缓冲区数据复用，跨 goroutine 必须 `copy`。

## 8. 排障对照表

| 现象 | 原因 | 处理 |
|---|---|---|
| 完全收不到 | 地址/端口错、TTL=1、绑错网卡 | `tcpdump -i any host 239.x` |
| 只有本机能收 | 交换机未开 snooping/无组播路由 | 开 snooping；跨网段配 PIM |
| 大包丢失率高 | IP 分片、MTU 不匹配 | 降到 1200/1400 |
| 收到 ICMP port unreachable | 目标端口没监听 | UDP 也会回 ICMP |
| 时延抖动大 | 内核缓冲溢出、CPU 抢占 | 加大 SO_RCVBUF、绑核、批量 |

## 9. 自检题

1. 为什么 UDP 的长度字段包含 8 字节头，而 TCP 头部没有长度字段？
2. 1472 怎么算出来的？什么时候用 1200？
3. 组播为什么用 NACK 而不是 ACK？
4. `ReadFromUDP` 返回的 `buf` 为什么不能直接塞进 channel？
5. PubSub 为什么可以「不知道有多少订阅者」？代价是什么？

## 10. 实验

- 两个终端用 `nc -u` 互发，抓包看「无连接」。
- 1ms 定时发送 UDP，用 `tcpdump -c 1000` 观察丢包与缓冲溢出（对比加大 SO_RCVBUF）。
- `iperf -u -b 10M` 打流，观察丢包率与 MTU 的关系。

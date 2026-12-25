# 04 · MQTT 5.0 与 Sparkplug B

> MQTT 是「发布订阅 + 最少字节数」的组合体：固定头只有 2 字节起，剩余长度用变长整数，14 种报文撑起整套语义。
> 本章按「报文结构 → QoS 与状态 → 会话与遗愿 → 5.0 特性 → Sparkplug B → Go 实现」拆开。

## 0. 本章地图

- 固定头：报文类型 + 标志位 + 变长整数剩余长度（最多 4 字节，上限 268435455）
- CONNECT 的 11 个字段与 MQTT 5.0 属性
- 14 种报文类型与各自的最小长度
- QoS 0/1/2 的完整交互与「至少一次」的代价
- 会话：Clean Start、Session Expiry、离线消息、消息顺序
- 遗愿、保留消息、主题通配符、共享订阅
- 5.0 新增：原因码、用户属性、主题别名、接收最大值、请求响应
- Sparkplug B：出生/死亡证书、指标编码、序号与状态
- Go 实现：paho / mochi 选型、重连、背压
- 排障表与自检题

## 1. 报文结构

![MQTT 报文结构](../assets/09-mqtt-packet.png)

固定头 2~5 字节：

| 位 | 内容 |
|---|---|
| byte0 bit7-4 | 报文类型（1~15） |
| byte0 bit3-0 | 标志位（PUBLISH 用，其余固定） |
| byte1~ | 剩余长度：每字节低 7 位有效，最高位为续位 |

剩余长度编码（变长整数）：

| 字节数 | 最大可表示 |
|---|---|
| 1 | 127 |
| 2 | 16383 |
| 3 | 2097151 |
| 4 | 268435455（协议上限） |

```go
// 解变长整数：注意最多 4 字节，且不能用最高位做符号
func readVarint(r io.ByteReader) (int, error) {
	var v, shift int
	for i := 0; i < 4; i++ {
		b, err := r.ReadByte()
		if err != nil {
			return 0, err
		}
		v |= int(b&0x7F) << shift
		if b&0x80 == 0 {
			return v, nil
		}
		shift += 7
	}
	return 0, errors.New("malformed remaining length")
}
```

### 1.1 十四种报文

| 类型 | 值 | 方向 | 最小内容 |
|---|---|---|---|
| CONNECT | 1 | C→S | 协议名、级别、标志、KeepAlive、负载 |
| CONNACK | 2 | S→C | 会话标志、原因码 |
| PUBLISH | 3 | 双向 | 主题、PacketId（QoS>0）、负载 |
| PUBACK | 4 | 双向 | PacketId |
| PUBREC | 5 | 双向 | PacketId |
| PUBREL | 6 | 双向 | PacketId（固定头标志必须为 0010） |
| PUBCOMP | 7 | 双向 | PacketId |
| SUBSCRIBE | 8 | C→S | PacketId + 过滤表（标志必须 0010） |
| SUBACK | 9 | S→C | PacketId + 原因码表 |
| UNSUBSCRIBE | 10 | C→S | PacketId + 过滤表 |
| UNSUBACK | 11 | S→C | PacketId + 原因码表 |
| PINGREQ | 12 | C→S | 空 |
| PINGRESP | 13 | S→C | 空 |
| DISCONNECT | 14 | 双向 | 5.0 带原因码与属性 |

> 固定头标志位错（如 PUBREL 不是 0010）会被 broker 直接断链，且不给原因码——这是自研客户端最常见的「连上就被踢」。

### 1.2 CONNECT 字段

| 字段 | 说明 |
|---|---|
| 协议名 | `MQTT`（3.1.1）或 `MQTT`+级别 5（5.0） |
| 协议级别 | 4 = 3.1.1，5 = 5.0 |
| 连接标志 | 用户名、密码、遗愿 QoS/Retain、Clean Start 各占一位 |
| KeepAlive | 秒；0 表示关闭（不推荐） |
| 属性（5.0） | 会话过期时间、接收最大值、最大报文长度、请求响应信息、用户属性 |
| 客户端 ID | 为空时由 broker 分配（5.0 返回 Assigned Client Identifier） |
| 遗愿主题/负载 | 异常断线时由 broker 代发 |
| 用户名/密码 | 明文传输，必须配 TLS |

## 2. QoS：可靠性、状态与代价

![MQTT QoS 与会话](../assets/10-mqtt-qos-session.png)

| QoS | 交互 | 语义 | 代价 |
|---|---|---|---|
| 0 | PUBLISH → | 至多一次，可能丢 | 无状态，最快 |
| 1 | PUBLISH → PUBACK | 至少一次，可能重复 | 需要去重（按应用语义） |
| 2 | PUBLISH → PUBREC → PUBREL → PUBCOMP | 恰好一次 | 4 次往返，broker 要存状态 |

要点：

- QoS 是**端到端取小**：发布 QoS2 + 订阅 QoS0，最终仍是 0。
- QoS1 的重复来自「PUBACK 丢失后重发」，去重只能靠业务字段（如 `seq`、时间戳）。
- QoS2 保证的是「不重复投递」，不是「不丢」——broker 重启且未持久化仍会丢。
- 工业场景实践：遥测 QoS1 + 应用层序号去重；控制指令 QoS1 + 幂等；QoS2 少用（吞吐损失大）。

## 3. 会话、遗愿、保留

### 3.1 会话状态

| 概念 | 3.1.1 | 5.0 |
|---|---|---|
| 连接时清空 | `CleanSession=true` | `Clean Start=true` |
| 断线后保留多久 | `CleanSession=false` 永久 | `Session Expiry Interval` 秒 |
| 离线队列 | 由 broker 实现 | 同上，受 `Receive Maximum` 与队列上限约束 |

会话保留的内容：订阅列表、未确认的 QoS1/2 消息、离线期间到达的 QoS1/2 消息。

### 3.2 遗愿（Will）

设备侧配置：`will topic = devices/{id}/status`，`payload = offline`，`retain = true`，`will delay = 5s`。

- 只有在**非正常断开**（TCP 断、KeepAlive 超时）时才发；正常 DISCONNECT（原因码 0x00）不发
- 5.0 的 Will Delay 避免「网络抖一下就报离线」
- 遗愿消息本身也可能丢，不能作为唯一在线判据；配合心跳时间戳更稳

### 3.3 保留消息与通配符

| 项 | 规则 |
|---|---|
| 保留消息 | 每个主题只保留最后一条，新订阅者立即收到 |
| `+` | 单层通配，`sensors/+/temp` |
| `#` | 多层通配，只能放末尾，`plant/#` |
| `$SYS/` | 系统主题，`#` 不匹配，必须显式订阅 |
| 共享订阅 | `$share/group/topic`，多消费者负载均衡（非广播） |

## 4. MQTT 5.0 关键特性

| 特性 | 解决的问题 | 工程用法 |
|---|---|---|
| 原因码 | 3.1.1 只有 0/1，排障困难 | 记录 CONNACK/SUBACK/DISCONNECT 的原因码 |
| 用户属性 | 无 schema 的元数据 | 传 `trace-id`、`device-model`，可被 broker 规则引擎读取 |
| 主题别名 | 长主题重复占带宽 | 首次发全名 + 别名，后续只发 2 字节 |
| 接收最大值 | 无流控 | 控制未确认消息窗口，防止弱设备被打爆 |
| 请求/响应 | 无 RPC 语义 | `Response Topic` + `Correlation Data` 实现点对点调用 |
| 消息过期 | 离线消息过期 | 控制指令设 30s，避免过期指令被重放 |
| 订阅标识 | 一个连接区分多个订阅 | 回调里区分来源规则 |

## 5. Sparkplug B

MQTT 只定义了传输，没定义「设备长什么样」。Sparkplug B 补上这一层，核心是**状态机 + 统一编码**。

### 5.1 主题命名

```
spBv1.0/{group_id}/NBIRTH/{edge_node_id}
spBv1.0/{group_id}/NDEATH/{edge_node_id}
spBv1.0/{group_id}/DBIRTH/{edge_node_id}/{device_id}
spBv1.0/{group_id}/DDEATH/{edge_node_id}/{device_id}
spBv1.0/{group_id}/NDATA/{edge_node_id}
spBv1.0/{group_id}/DDATA/{edge_node_id}/{device_id}
spBv1.0/{group_id}/NCMD/{edge_node_id}
spBv1.0/{group_id}/DCMD/{edge_node_id}/{device_id}
spBv1.0/{group_id}/STATE/{scada_host_id}
```

### 5.2 出生证书与死亡证书

| 报文 | 内容 | 作用 |
|---|---|---|
| NBIRTH | 全部指标 + `bdSeq` + `Node Control/Rebirth` | 宣告在线与全量元数据 |
| NDEATH | 仅 `bdSeq`，作为遗愿注册 | 网关掉线时由 broker 代发 |
| DBIRTH | 设备指标清单 | 新设备上线全量 |
| DDEATH | 空 | 设备下线 |
| NDATA/DDATA | 只发变化值 + 序号 | 增量上报 |

关键规则：

- 所有指标带 `timestamp`（毫秒），平台据此刻画数据新鲜度
- `seq` 0~255 循环，用于检测丢包（不是去重）
- 指标可以是 `is_null`（表示该点位失效，而不是 0）
- `bdSeq` 每次网关重启 +1，平台据此判断是重启还是网络恢复
- 别名（alias）首次 NBIRTH 分配，之后 DATA 只发别名，省带宽

## 6. Go 实现要点

### 6.1 选型

| 库 | 特点 | 适用 |
|---|---|---|
| eclipse/paho.mqtt.golang | 成熟、API 简单 | 常规客户端 |
| mochi-co/mqtt | 支持 v5 全特性、可做 broker | 需要 5.0 特性 |
| 自研 | 可控 | 嵌入式、字节数敏感 |

### 6.2 连接与重连骨架

```go
opts := mqtt.NewClientOptions().
	AddBroker("ssl://broker:8883").
	SetClientID("gw-01").
	SetKeepAlive(30 * time.Second).
	SetConnectTimeout(5 * time.Second).
	SetAutoReconnect(true).
	SetMaxReconnectInterval(30 * time.Second).
	SetConnectRetry(true).
	SetCleanSession(false).
	SetOrderMatters(false)

opts.SetWill("devices/gw-01/status", `{"online":false}`, 1, true)
opts.SetOnConnectHandler(func(c mqtt.Client) {
	// 重连后必须重新订阅：CleanSession=false 的 broker 也可能丢订阅
	c.Subscribe("cmd/gw-01/#", 1, onCommand)
	// 重连后补发离线期间缓存的数据
	flushBacklog()
})

client := mqtt.NewClient(opts)
if tok := client.Connect(); !tok.WaitTimeout(10*time.Second) || tok.Error() != nil {
	log.Fatalf("connect: %v", tok.Error())
}
```

### 6.3 背压与离线缓存

- 采集线程 → 有界环形缓冲 → 发布协程。禁止在采集协程里直接 `Publish().Wait()`（broker 慢会拖死采集）。
- 缓冲满时按策略丢：遥测丢最旧、报警不丢（落盘）。
- 上线后按时间顺序补发，并带上原始时间戳，不要用补发时刻。

### 6.4 安全

| 项 | 做法 |
|---|---|
| 传输 | TLS 1.2+，禁用 1.0/1.1 |
| 认证 | 每设备独立证书（mTLS），或用户名 + 短期 token |
| 授权 | ACL 限定 `devices/{id}/#`，禁止跨设备通配 |
| 审计 | 记录连接 IP、客户端 ID、断开原因码 |

## 7. 排障对照表

| 现象 | 原因 | 定位 |
|---|---|---|
| 连上立刻断开 | 固定头标志错、ClientID 冲突 | broker 日志看原因码 |
| 订阅成功收不到 | 主题层级错、`#` 未覆盖 `$SYS` | 用 `mosquitto_sub -v -t '#'` 对照 |
| 消息重复 | QoS1 重发 | 检查 PUBACK 是否超时；加业务序号 |
| 大量离线消息堆积 | 会话未过期 + 消费者慢 | 检查 Session Expiry、队列上限 |
| 延迟越来越大 | 单连接发布排队 | 增加发布协程、开主题别名 |
| 弱设备被打爆 | 无流控 | 设 Receive Maximum、降 QoS |
| 保留消息污染 | 测试残留 | broker 侧清理 retained |

## 8. 自检

1. 剩余长度 `0xE5 0x8E 0x26` 是多少？为什么不能超过 4 字节？
2. QoS2 的四个报文分别由谁发给谁？哪一步失败会导致重复？
3. CleanSession=false 时 broker 必须为客户端保存哪三类状态？
4. Sparkplug B 为什么需要 `bdSeq`？只看 NDEATH 不够吗？
5. 为什么不能在采集协程里同步 Publish？
6. 主题别名能省多少字节？什么情况下不能用？

## 9. 实验

1. 用 `mosquitto` 起 broker，`mosquitto_sub -d` 观察完整握手字节。
2. 断网 5 分钟后恢复，验证 QoS1 离线消息是否到达、顺序是否保持。
3. 把 KeepAlive 设为 5s，用 `iptables` 丢包模拟假死，观察遗愿触发的延迟。
4. 用 Wireshark 打开 MQTT 解析器，抓一次 QoS2 完整流程并标注四个报文。

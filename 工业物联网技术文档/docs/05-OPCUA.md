# 05 · OPC UA：四层栈、建链八步与地址空间建模

> OPC UA 不是「一个协议」，而是「一套自描述的信息模型 + 一个可分层的二进制协议」。
> 抓包看到的是一层，调 SDK 摸到的是另一层，中间隔着传输、安全通道、会话三层——排障必须知道错在哪一层。

## 0. 本章地图

- 四层栈：UA-TCP → 安全通道 → 会话 → 服务集
- 八步建链：HEL/ACK → OpenSecureChannel → GetEndpoints → CreateSession → ActivateSession → Read/Subscription → 保活 → CloseSession
- 消息分块（Chunk）与 64KB 限制
- 安全策略与证书：None / Basic256Sha256 / Aes256Sha256RsaPss
- 地址空间：NodeId、命名空间、引用、Object/Variable/Method
- 信息建模：类型、实例化、Companion 规范、建模规则
- 订阅：采样间隔、队列、死区、发布间隔
- 性能与排障：Bad 码表、证书错误、超时
- Go 实现与自检

## 1. 四层栈

![OPC UA 四层栈](../assets/11-opcua-stack.png)

| 层 | 职责 | 出错表现 |
|---|---|---|
| UA-TCP | 端口 4840，先把 `HEL`/`ACK` 协商缓冲区与端点 URL | 连不上、`BadTcpEndpointUrlInvalid` |
| 安全通道 | 非对称握手换出对称密钥，之后所有消息加密签名 | `BadSecurityChecksFailed`、证书不受信 |
| 会话 | 认证身份、超时、续期 | `BadSessionIdInvalid`、`BadSessionClosed` |
| 服务集 | 具体服务：Read/Write/Browse/Subscribe/Call | 具体 `Bad*` 码 |

### 1.1 与老 OPC 的区别

| 维度 | OPC DA（COM） | OPC UA |
|---|---|---|
| 平台 | Windows COM/DCOM | 跨平台，纯 TCP |
| 安全 | 依赖 DCOM 配置 | 内建证书与加密 |
| 发现 | 注册表 | Discovery Server / GetEndpoints |
| 建模 | 扁平 Item | 面向对象地址空间 |
| 传输 | 二进制 | 二进制 / HTTPS / WebSocket |

## 2. 建链八步

![OPC UA 建链时序](../assets/12-opcua-timeline.png)

| 步 | 报文 | 关键参数 | 失败码 |
|---|---|---|---|
| 1 | `HEL` | 协议版本、接收缓冲 65536、发送缓冲 65536、最大消息大小 | — |
| 2 | `ACK` | 服务端回自己的缓冲参数 | 缓冲区过小会协商成小值 |
| 3 | `OPN`(OpenSecureChannel) | SecurityPolicy、证书、Nonce、请求生存期 | `BadSecurityPolicyRejected` |
| 4 | `GetEndpoints` | 可选，列出全部端点与策略 | — |
| 5 | `CreateSession` | 应用名、语言、超时、客户端 Nonce | `BadTooManySessions` |
| 6 | `ActivateSession` | 用户身份令牌 + 签名（用会话密钥） | `BadUserAccessDenied` |
| 7 | `Read` / `CreateSubscription`+`CreateMonitoredItems` | 节点、属性、采样、死区 | 各节点单独返回状态码 |
| 8 | `CloseSession` + `CloseSecureChannel` | 删除订阅、释放会话 | — |

要点：

- 安全通道有独立生存期（默认 1 小时），到期前要 `Renew`，否则会话突然全部 `BadSecureChannelClosed`
- 会话超时（默认 60s）靠客户端发 `Read` 或 `Publish` 保活；**订阅场景下 Publish 本身就是保活**
- 会话 ID 与认证令牌是两个东西：会话 ID 用于路由，令牌用于权限
- `ActivateSession` 必须用会话密钥签名 Nonce，签名算法与证书密钥类型匹配（RSA-SHA256 / ECC）

### 2.1 消息分块

UA 二进制消息结构：`消息头 + 安全头 + 序列头 + 分块体`。

| 字段 | 说明 |
|---|---|
| 消息类型 | `OPN`/`MSG`/`CLO` + 分块类型 `F`(终) / `C`(中间) / `A`(中止) |
| 分块大小 | 受 HEL/ACK 协商值限制，常见 64KB |
| 序列号 | 每块 +1，接收方校验连续性 |
| 请求 ID | 同一请求的所有块相同 |

单次 Read 请求超过分块大小会被拆成多块；服务端按 `C...C F` 重组。现象：大数组读取时偶发 `BadTcpMessageTooLarge`，需要调大协商缓冲或改成分批读。

## 3. 安全策略与证书

| 策略 | 对称算法 | 非对称 | 评价 |
|---|---|---|---|
| None | 无 | 无 | 仅调试，生产禁用 |
| Basic256Sha256 | AES-256-CBC + HMAC-SHA256 | RSA-SHA256 | 兼容性最好，推荐起步 |
| Aes128_Sha256_RsaOaep | AES-128 | RSA-OAEP | 部分旧设备 |
| Aes256_Sha256_RsaPss | AES-256 | RSA-PSS | 更现代，需两端支持 |

证书要求（最常踩）：

- `SubjectAltName` 必须包含 **URI = 应用实例 URI**（如 `urn:host:server`），否则 `BadCertificateUriInvalid`
- 有效期、密钥用途（digitalSignature / keyEncipherment）、密钥长度 ≥ 2048
- 双向信任：客户端证书要进服务端信任列表，反之亦然
- 自签证书在 Java 栈上还要注意 `BasicConstraints` 与 keyUsage 严格校验

```bash
# 生成一套自签证书（服务端）
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout server.key -out server.crt \
  -subj "/CN=opcua-server" \
  -addext "subjectAltName=URI:urn:opcua:server,IP:192.168.1.10"
```

## 4. 地址空间建模

![OPC UA 地址空间建模](../assets/13-opcua-model.png)

### 4.1 NodeId

```
ns=2;s=Machine.Line1.Temperature     // 字符串标识
ns=2;i=1234                          // 数字标识
ns=2;g=09087e75-...                  // GUID
ns=2;b=base64                        // 不透明
```

- `ns=0` 是 OPC UA 规范定义的节点（如 `i=2253` = Server 对象）
- `ns=1` 通常是服务端自定义起点；Companion 规范会约定命名空间 URI
- NodeId 是**不透明**的：不要假设数字 ID 稳定，跨重启可能变（除非厂商文档承诺）

### 4.2 核心节点类

| 类型 | 用途 | 例子 |
|---|---|---|
| Object | 实体 | `Machine1`、`Server` |
| Variable | 值 + 数据类型 + 访问级别 | `Temperature` |
| Method | 可调用 | `StartBatch(in RecipeId)` |
| ObjectType | 类型定义 | `BoilerType` |
| VariableType | 变量类型 | `AnalogItemType`（带工程单位、量程） |
| ReferenceType | 关系 | `HasComponent`、`Organizes`、`HasProperty` |
| DataType | 数据类型 | `Double`、自定义结构 |

### 4.3 建模步骤（把设备变成 MES 能懂的对象）

1. 定命名空间 URI：`http://yourcompany.com/ua/machine/`
2. 定 ObjectType：把设备共有的属性/组件抽成类型
3. 定实例：每台设备一个 Object，`TypeDefinition` 指向上面的类型
4. 变量用 `AnalogItemType` 包装，暴露 `EURange`（量程）、`EngineeringUnits`（单位）
5. 报警用 `ConditionType` 派生，不要自己造字符串
6. 方法暴露有限动词（Start/Stop/Reset），参数用结构体
7. 加 `DeviceType`、`SerialNumber`、`Manufacturer` 等 `DeviceHealth` 属性
8. 用 `HasComponent` / `HasProperty` / `Organizes` 组织层级，避免全平铺

反例（常见错误）：

| 错误 | 后果 | 正确做法 |
|---|---|---|
| 所有点位平铺在 Objects 下 | 客户端无法按设备过滤 | 按设备建 Object |
| 变量名 `Tag001` | 无语义 | 用有意义的 BrowseName |
| 数值不带单位 | 上层要写死换算 | `EngineeringUnits` 属性 |
| 用字符串传布尔 | 带宽浪费、易错 | 用 Boolean |
| 类型与实例混用 | 客户端遍历出错 | 严格区分 TypeDefinition |

## 5. 订阅：OPC UA 的性能核心

| 参数 | 含义 | 典型值 |
|---|---|---|
| PublishingInterval | 发布周期 | 1000ms（默认）~100ms |
| SamplingInterval | 采样周期 | 与发布间隔相近或更小 |
| QueueSize | 每个监控项缓存 | 1（只要最新）~10 |
| DataChangeTrigger | 触发条件 | Status/StatusValue/StatusValueTimestamp |
| DeadbandType | 死区 | None / Absolute / Percent |
| LifetimeCount | 发布存活计数 | 默认 3×maxKeepAlive |

调优经验：

- 1000 个点、发布间隔 1s、采样 500ms、队列 1：网络稳态约 20~60 KB/s
- 点很多时**不要**把采样设得比发布更密，队列为 1 时中间值直接丢
- 模拟量必开死区（绝对值 0.1 或百分比 1%），否则噪声会把带宽吃满
- 服务端 `MaxNotificationsPerPublish` 会截断单次发布，客户端要处理「一次发布分多批」

## 6. Go 实现

常用库：`github.com/gopcua/opcua`。

```go
ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
defer cancel()

client, err := opcua.NewClient("opc.tcp://192.168.1.10:4840",
	opcua.SecurityMode(ua.MessageSecurityModeSignAndEncrypt),
	opcua.SecurityPolicy(ua.SecurityPolicyURIBasic256Sha256),
	opcua.AuthCertificate(certDER),      // 客户端证书
	opcua.PrivateKey(keyPEM),
	opcua.AutoReconnect(true),
	opcua.SessionTimeout(60*time.Second),
)
if err != nil {
	return err
}
if err := client.Connect(ctx); err != nil {
	return fmt.Errorf("connect: %w", err)
}
defer client.Close(ctx)

node := client.Node("ns=2;s=Machine1.Temperature")
v, err := node.Value(ctx)
if err != nil {
	return err
}
fmt.Println(v.Value, v.Status)
```

订阅：

```go
sub, err := client.Subscribe(&opcua.SubscriptionParameters{
	Interval: 500 * time.Millisecond,
})
if err != nil {
	return err
}
defer sub.Cancel(ctx)

// 每个监控项独立回调，注意回调里不要做阻塞 IO
id, err := sub.Monitor(ctx, ua.NewNumericNodeID(2, 1201),
	opcua.AttributeIDValue, opcua.DataChangeFilter(opcua.Absolute, 0.1),
	func(v *opcua.PublishNotificationData) {
		if mv, ok := v.Value.(*ua.DataChangeNotification); ok {
			for _, item := range mv.MonitoredItems {
				handle(item.Value.Value.Value())
			}
		}
	})
```

## 7. 排障对照表

| 状态码 / 现象 | 原因 | 处理 |
|---|---|---|
| `BadTcpEndpointUrlInvalid` | 端点 URL 与本机解析不一致 | 端点用 IP，不要用主机名；检查 NAT |
| `BadSecurityChecksFailed` | 证书不受信、Nonce 不匹配、策略不一致 | 双方信任列表；确认 policy URI 完全一致 |
| `BadCertificateUriInvalid` | SAN 缺应用 URI | 重签证书加 `URI:urn:...` |
| `BadIdentityTokenInvalid` | 用户名/密码错、token 过期 | 检查 token 有效期 |
| `BadSessionIdInvalid` | 会话超时后仍用旧 ID | 开 AutoReconnect / 重连重建会话 |
| `BadSecureChannelClosed` | 通道生存期到 | 定期 Renew，或缩短请求间隔 |
| `BadNodeIdUnknown` | 命名空间索引变了 | 用 URI 反查索引，别硬编码 ns 数字 |
| `BadNotReadable` / `BadUserAccessDenied` | 权限不足 | 检查 UserAccessLevel |
| `BadTooManyOperations` | 单请求节点数超限 | 分批读，每批 ≤ 服务端上限 |
| `BadTimeout` | 服务端处理慢 / 网络抖动 | 加大超时、拆请求、减少点 |
| 订阅收到但值不变 | 死区过大 / 采样过疏 | 调小死区、减小采样间隔 |

> 命名空间索引陷阱：`ns=2` 中的 2 是服务端启动时分配的数组下标，不同服务端/不同版本可能不同。稳妥做法是 `GetNamespaceArray` 拿到 URI 再反查索引。

## 8. 自检

1. HEL/ACK 协商的是什么？协商值过小会有什么后果？
2. 安全通道的 Renew 与会话的保活是同一件事吗？
3. `CreateSession` 与 `ActivateSession` 分别验证了什么？
4. 为什么生产环境禁用 SecurityPolicy=None？
5. 队列大小 1 与 10 在什么场景下差异明显？
6. 一个 NodeId 里 `ns` 数字为什么不能硬编码？

## 9. 实验

1. 用 `open62541` 或 `prosys` 模拟服务端起一个端点，用本章 Go 客户端连上并读 10 个点。
2. 故意把客户端证书从服务端信任列表移除，记录返回的精确错误码。
3. 把发布间隔从 1000ms 改到 100ms，观察 CPU 与带宽变化。
4. 用 Wireshark 过滤 `opcua`，逐条对应本章的八步。

# 06 · Protobuf 线格式与 gRPC

> Protobuf 的本质：**用字段号代替字段名，用线类型代替括号语法**。序列化后没有字段名、没有类型自描述（除 schema），所以它快，也正是它「不能乱改字段号」的原因。

## 0. 本章地图

- tag = `field_num << 3 | wire_type`，五种线类型
- varint / zigzag / 定长 / 长度前缀四种编码
- packed repeated、map、oneof 的线格式
- 未知字段保留与 proto3 optional / 显式存在性
- Schema 演进规则：能改什么、绝对不能改什么
- gRPC：HTTP/2 帧、状态码、四种调用、超时与流控
- Go 代码生成与实践
- 体积对比与排障
- 自检

## 1. 线格式

![Protobuf 线格式](../assets/14-protobuf-wire.png)

每个字段由 `tag` 开头，`tag` 是一个 varint：

```
tag = (field_number << 3) | wire_type
```

| wire_type | 名称 | 用途 | 长度 |
|---|---|---|---|
| 0 | Varint | int32/int64/uint/bool/enum/sint | 1~10 字节 |
| 1 | 64-bit | fixed64/sfixed64/double | 固定 8 |
| 2 | Length-delimited | string/bytes/message/**packed repeated** | 前缀长度 + 内容 |
| 3 | Start group | 已废弃 | — |
| 4 | End group | 已废弃 | — |
| 5 | 32-bit | fixed32/sfixed32/float | 固定 4 |

### 1.1 示例：逐字节拆解

```proto
message Person {
  string name = 1;
  int32  id   = 2;
  bool   vip  = 3;
}
```

`Person{name:"Ada", id:150, vip:true}` 编码后：

| 字节 | 解释 |
|---|---|
| `0A` | tag：field 1 << 3 \| 2 = 0x0A |
| `03` | 长度 3 |
| `41 64 61` | "Ada" |
| `10` | tag：field 2 << 3 \| 0 = 0x10 |
| `96 01` | varint 150（150 = 0b10010110 → 低 7 位 0x16 带续位 0x96，高 7 位 0x01） |
| `18` | tag：field 3 << 3 \| 0 = 0x18 |
| `01` | true |

总共 11 字节。同样内容的 JSON `{"name":"Ada","id":150,"vip":true}` 是 34 字节。

> proto3 默认不序列化「零值」：`id=0`、`vip=false` 不会出现在字节流里。这就是「无法区分未设置与设置为零」的根源。

### 1.2 varint 与负数

varint 每字节低 7 位存数据、最高位表示续位。负数用 **64 位补码** 编码，所以 `int32 x = -1` 会占 **10 字节**（全 1 的 64 位）。int32 负数必须改用 `sint32`：

| 类型 | -1 编码 | 长度 |
|---|---|---|
| int32 | `FF FF FF FF FF FF FF FF FF 01` | 10 |
| sint32 | `01` | 1 |

`sint` 用 zigzag：`n>=0 → 2n`，`n<0 → -2n-1`，把小的负数映射到小的正整数。

```go
func zigzag32(n int32) uint32 { return uint32(n<<1) ^ uint32(n>>31) }
func unzigzag32(u uint32) int32 { return int32(u>>1) ^ -int32(u&1) }
```

### 1.3 packed repeated

proto3 中数值型 `repeated` 默认 packed：所有元素拼成一个 length-delimited 字段。

```proto
repeated int32 nums = 4;   // [1,2,3]
```

```
22 03 01 02 03
│  │  └─ 三个元素
│  └─ 长度 3
└─ tag：field 4 << 3 | 2 = 0x22
```

字符串/字节/嵌套消息的 repeated 天然是「一个元素一个 tag + length」。

### 1.4 map 与 oneof

- `map<K,V>` 编码为 repeated 的「键值对消息」，每个元素是 `{1:key, 2:value}`，**顺序不保证**
- `oneof` 只是在同一个消息里共用字段号区间，设置多个时后者覆盖前者，序列化只保留最后一个

## 2. Schema 演进

![Schema 演进与 gRPC](../assets/15-protobuf-evolution.png)

### 2.1 安全变更

| 变更 | 安全性 | 说明 |
|---|---|---|
| 新增字段 | 安全 | 旧端当未知字段保留 |
| 删除字段（并 `reserved`） | 安全 | 但必须保留编号，防复用 |
| 新增枚举值 | 有风险 | 旧端遇到未知枚举值会保留为数字（proto3） |
| int32 → int64 | 安全 | 兼容（varint 同一编码） |
| int32 → sint32 | **不安全** | 编码方式变了 |
| string ↔ bytes | 有风险 | UTF-8 校验差异 |
| 单值 → repeated（非 packed 场景） | 有风险 | 需 packed=false 技巧 |

### 2.2 绝对禁止

| 操作 | 后果 |
|---|---|
| 复用已删除的字段号 | 新旧端互相解析成错误类型 |
| 改字段类型（跨类型族） | 静默错误或解析失败 |
| 改字段号 | 同上 |
| 用 `required`（proto2） | 无法演进 |

规范做法：

```proto
message Device {
  reserved 4, 6 to 8;
  reserved "old_name", "legacy_id";
}
```

### 2.3 存在性

| 形式 | 能区分「未设置」与「零值」 | 线格式 |
|---|---|---|
| proto3 标量 | 否 | 零值不发送 |
| `optional`（proto3） | 是 | 显式发送，用字段存在性 |
| message 字段 | 是 | 有则发 |
| `google.protobuf.Int32Value` 等 wrapper | 是 | 嵌套消息（已不推荐） |

## 3. gRPC

### 3.1 传输结构

| 层 | 内容 |
|---|---|
| TCP | 长连接 |
| HTTP/2 | 多路复用流，帧：HEADERS / DATA / RST_STREAM / PING / GOAWAY |
| gRPC 帧 | 5 字节前缀：1 字节压缩标志 + 4 字节大端长度 + protobuf 体 |
| metadata | HTTP/2 header，小写键，`-bin` 后缀表示二进制 |

### 3.2 状态码

| 码 | 名称 | 常见原因 |
|---|---|---|
| 0 | OK | — |
| 1 | CANCELLED | 客户端取消 |
| 2 | UNKNOWN | 服务端 panic/未处理错误 |
| 3 | INVALID_ARGUMENT | 参数校验失败（可重试=否） |
| 4 | DEADLINE_EXCEEDED | 超时（可重试，需幂等） |
| 5 | NOT_FOUND | — |
| 7 | PERMISSION_DENIED | 鉴权失败 |
| 8 | RESOURCE_EXHAUSTED | 限流 / 队列满 |
| 12 | UNIMPLEMENTED | 方法未实现 |
| 13 | INTERNAL | 服务端内部错 |
| 14 | UNAVAILABLE | 连接不可用（可重试，需退避） |
| 16 | UNAUTHENTICATED | 缺少凭证 |

重试原则：只对 `UNAVAILABLE` / `DEADLINE_EXCEEDED` / `RESOURCE_EXHAUSTED` 重试，且必须带**幂等键**与指数退避 + 抖动。

### 3.3 四种调用

| 类型 | 流方向 | 典型场景 |
|---|---|---|
| Unary | 1 请求 1 响应 | 读点位、下发指令 |
| Server streaming | 1 请求 N 响应 | 订阅遥测 |
| Client streaming | N 请求 1 响应 | 批量上报 |
| Bidirectional | N↔N | 双向控制通道 |

### 3.4 超时、流控、保活

- 超时通过 `grpc-timeout` header 传递，**服务端也会被取消**（context 传播）
- HTTP/2 流控窗口默认 64KB，大消息时客户端要 `WithInitialWindowSize`
- 服务端 `keepalive.EnforcementPolicy` 与客户端 `keepalive.ClientParameters` 必须匹配，否则服务端发 GOAWAY
- 压缩：`gzip`（通用）、`zstd`（Go 需自注册），小消息压缩反而更大

## 4. Go 实践

```go
// 生成
// protoc --go_out=. --go-grpc_out=. --go_opt=paths=source_relative device.proto

conn, err := grpc.NewClient("dns:///gw:50051",
	grpc.WithTransportCredentials(creds),
	grpc.WithDefaultCallOptions(
		grpc.MaxCallRecvMsgSize(16<<20),
		grpc.MaxCallSendMsgSize(16<<20),
	),
	grpc.WithKeepaliveParams(keepalive.ClientParameters{
		Time:                30 * time.Second,
		Timeout:             10 * time.Second,
		PermitWithoutStream: true,
	}),
)
if err != nil {
	return err
}
defer conn.Close()

client := pb.NewDeviceServiceClient(conn)
ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
defer cancel()

resp, err := client.ReadPoints(ctx, &pb.ReadRequest{
	NodeIds: []string{"ns=2;s=T1", "ns=2;s=P1"},
})
if err != nil {
	st, _ := status.FromError(err)
	switch st.Code() {
	case codes.Unavailable, codes.DeadlineExceeded:
		// 可重试路径
	default:
		return err
	}
}
```

工程要点：

| 项 | 做法 |
|---|---|
| 连接 | 全局复用一个 `*grpc.ClientConn`，不要每次调用新建 |
| 拦截器 | 统一注入 trace-id、记录耗时、转换错误 |
| 大小 | 默认 4MB 上限，遥测批量上报容易超 |
| 序列化 | 避免 `proto.Clone` 热路径；用 `proto.MarshalOptions{Deterministic:true}` 只在需要哈希时开 |
| 池化 | `proto.Message` 复用需谨慎（字段残留），优先靠 `sync.Pool` + `Reset` |

## 5. 体积与性能参考

| 场景 | JSON | Protobuf | 比例 |
|---|---|---|---|
| 小对象（3 字段） | ~34B | ~11B | 1/3 |
| 100 点位遥测（含浮点） | ~6KB | ~2.2KB | ~1/3 |
| 大数组（1000 个 int32） | ~7KB | ~3KB（packed varint 视值大小） | ~1/2 |

注意：字段值大（比如每个 int32 都接近 2^31）时 varint 优势消失，甚至比 fixed32 更差——这类数据用 `fixed32`。

## 6. 排障对照表

| 现象 | 原因 | 定位 |
|---|---|---|
| 解析出乱码字段 | 字段号复用 / 类型改了 | 用 `protoc --decode_raw` 看原始 tag |
| 数值巨大或为负 | int32 传了负数 | 改 sint32/sint64 |
| repeated 只有最后一个 | 用了非 packed 写入但声明 packed | 统一 packed 或声明 `[packed=false]` |
| 服务端收不到字段 | proto3 零值不发送 | 改 `optional` 或显式哨兵值 |
| gRPC `ResourceExhausted` | 消息超 4MB | 调 `MaxCallRecvMsgSize` 或分片 |
| 周期性 `Unavailable` | 服务端 GOAWAY（keepalive 策略） | 对齐两端 keepalive 参数 |
| 偶发 `DeadlineExceeded` | 下游慢 + 无超时传递 | 全链路 context 传递 |

调试命令：

```bash
# 不依赖 .proto 查看字节流结构
echo -n '\x0a\x03Ada\x10\x96\x01' | protoc --decode_raw
# 输出：1: "Ada"   2: 150
```

## 7. 自检

1. `tag` 的公式是什么？field 5、wire type 2 的 tag 字节是多少？
2. 为什么 `int32 = -1` 占 10 字节？`sint32` 怎么解决？
3. packed repeated 的线格式与普通 repeated 有何不同？
4. 为什么「删除字段后复用字段号」是最危险的变更？
5. gRPC 帧头 5 字节分别是什么？
6. 哪些 gRPC 状态码可以安全重试？前提是什么？

## 8. 实验

1. 写一个 3 字段消息，用 `protoc --encode` 生成字节，再手工按本章规则验证。
2. 把 `int32` 改成 `sint32`，对比负数编码长度。
3. 起一个 gRPC 服务，注入 5s 延迟，客户端设 2s 超时，观察两端日志与状态码。
4. 用 `grpcurl` 调自己的服务，对比 `curl` + JSON 的报文大小。

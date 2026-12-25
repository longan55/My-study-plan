# 工业物联网全链路技术手册（Go 视角）

> 面向「边缘数采 + 协议栈 + 平台链路」的工程化学习资料。
> 每章配 Excalidraw 原生画布（可编辑）与 PNG（可直接看/分享）。

## 目录

| 章 | 主题 | 核心问题 | 图 |
|---|---|---|---|
| 01 | [TCP 协议与网络编程](docs/01-TCP.md) | 握手/挥手、流控拥塞、粘包、Nagle、半开连接 | 3 |
| 02 | [UDP 与组播](docs/02-UDP.md) | 无连接、MTU、自建可靠层、PubSub over UDP | 2 |
| 03 | [Modbus 与三菱 MC](docs/03-Modbus与MC.md) | 字节布局、地址模型、RTU 时序、MC 小端 | 3 |
| 04 | [MQTT 5.0 与 Sparkplug B](docs/04-MQTT.md) | 报文、QoS、会话、属性、工业载荷规范 | 2 |
| 05 | [OPC UA 与信息建模](docs/05-OPCUA.md) | 四层栈、八步建链、地址空间、订阅与死区 | 3 |
| 06 | [Protobuf 与 gRPC](docs/06-Protobuf与gRPC.md) | 线格式、schema 演进、四种调用模式 | 2 |
| 07 | [Go 并发：GMP 调度](docs/07-Go-GMP.md) | G/M/P、findrunnable、抢占、netpoll | 2 |
| 08 | [Go 内存：GC 与分配器](docs/08-Go-GC与内存.md) | 三色标记、写屏障、mcache/mcentral/mheap、逃逸 | 2 |
| 09 | [Go 同步：channel 与 context](docs/09-Go-channel与同步.md) | hchan、select、Mutex 状态机、取消传播 | 2 |
| 10 | [Go 反射与泛型](docs/10-Go-反射与泛型.md) | 三定律、GCshape+字典、何时别用 | 1 |
| 11 | [SQLite：边缘存储](docs/11-SQLite.md) | 页/B 树、WAL、并发模型、掉电安全 | 2 |
| 12 | [PostgreSQL：平台存储](docs/12-PostgreSQL.md) | 进程模型、MVCC、膨胀、索引与执行计划 | 3 |
| 13 | [网关架构与平台链路](docs/13-网关与平台.md) | 五段管道、可靠性、容量、时序选型 | 2 |

## 目录结构

```
工业物联网技术文档/
├── README.md                 # 本文件
├── docs/                     # 13 章 Markdown
├── assets/                   # 29 张 PNG（Excalidraw 官方导出器生成）
└── diagrams/                 # 29 个 .excalidraw 原生文件
```

## 怎么用

1. **画布**：把 `diagrams/*.excalidraw` 拖进 [excalidraw.com](https://excalidraw.com)（菜单 → Open）即可编辑；也可直接用 `assets/*.png` 贴进 PPT/文档。
2. **阅读顺序**：01 → 02 → 03/04/05（协议）→ 06（数据契约）→ 07~10（Go 运行时）→ 11/12（存储）→ 13（系统集成）。协议与 Go 可并行。
3. **动手**：每章末尾有「自检题」与「实验」，能答上 80% 才算掌握；03/04/05 章的代码骨架可直接抄进项目。

## 版本基线

| 组件 | 版本 | 说明 |
|---|---|---|
| Go | 1.22+ | 调度器/GC 以 1.21~1.22 为准（1.14 异步抢占、1.19 GOMEMLIMIT） |
| MQTT | 5.0 | 3.1.1 差异单独标注 |
| OPC UA | 1.04 / 1.05 | Part 3/4/6/14 |
| SQLite | 3.40+ | WAL、mmap、UPSERT 均可用 |
| PostgreSQL | 15/16 | 声明式分区、pg_stat_statements |

## 约定

- 图中**红/橙**=风险与代价，**蓝/青**=机制与路径，**绿**=推荐做法，**紫**=抽象层。
- 所有字节示例均为**线上真实顺序**（大端/小端在图中标注）。
- 代码为**可编译的最小实现**，省略错误包装与日志，重点在协议/运行时行为。

---

每章配「原理图 + 排障表 + 自检题 + 实验」。建议按「阅读顺序」走一遍，再挑一张不熟的画布在 Excalidraw 里改一改——改图比读图更容易暴露理解漏洞。

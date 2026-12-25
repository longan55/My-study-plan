# 12 · PostgreSQL：进程、MVCC 与执行计划

> PG 的架构是「一连接一进程 + 共享缓冲 + WAL」。一条 UPDATE 不是改原地数据，而是写一个新版本——理解这点，才能理解膨胀、VACUUM 与索引为什么长这样。

## 0. 本章地图

- 进程模型：postmaster、backend、bgwriter、checkpointer、walwriter、autovacuum
- 一条 UPDATE 的完整路径（含 HOT）
- MVCC：xmin / xmax / 快照 / 隔离级别
- 膨胀、VACUUM、FREEZE 与 XID 回绕
- 索引类型与选择，覆盖索引、部分索引
- EXPLAIN：三个数字与三类连接
- 慢查询的五大原因与修复
- Go 接入：pgx、连接池、pgbouncer
- 排障视图与自检

## 1. 进程与内存

![PostgreSQL 架构](../assets/25-pg-arch.png)

| 组件 | 职责 |
|---|---|
| postmaster | 监听端口，fork 出 backend |
| backend | 每连接一个进程，执行 SQL |
| shared buffers | 共享页缓存（通常 25% 内存） |
| WAL buffers | WAL 写缓冲 |
| bgwriter | 后台把脏页刷盘，平滑 IO |
| checkpointer | 定期做 checkpoint，推进 redo 点 |
| walwriter | 把 WAL 从缓冲写到磁盘 |
| autovacuum launcher + workers | 清理死元组、更新统计 |
| replication slots / walsender | 逻辑/物理复制 |

关键点：**每连接一个进程**。1000 个连接 = 1000 个进程，上下文切换与内存开销会先把你压垮。所以生产必须上连接池（pgbouncer 或应用侧池），而不是靠调大 `max_connections`。

## 2. 一条 UPDATE 走过的路径

![MVCC 与 UPDATE](../assets/26-pg-mvcc.png)

```
UPDATE devices SET status='off' WHERE id=42;

1. 解析 → 重写 → 生成执行计划（选索引扫描）
2. 通过索引找到 id=42 的 heap TID（ctid）
3. 读 heap 页，检查可见性（快照判断 xmin 是否已提交、xmax 是否为空）
4. 在页内插入新元组：xmin = 当前事务 ID，旧元组 xmax = 当前事务 ID
5. 若更新的列不在任何索引里 → HOT 更新（页内指针链，不新增索引项）
6. 否则为新版本插入新的索引项
7. 写 WAL（redo 记录）
8. COMMIT → WAL 刷盘（synchronous_commit=on 时）→ 事务可见
```

### 2.1 HOT 更新

| 条件 | 效果 |
|---|---|
| 更新的列未被索引覆盖，且页内有空间 | HOT：只改 heap，不动索引 |
| 更新了索引列 | 每个索引都要新增一项 |
| 页内无空间 | 新页 + 索引更新（即使 HOT 条件满足） |

工程含义：**索引越多，更新越慢**。`fillfactor`（默认 100）调低到 80~90 能给 HOT 留空间，显著减少索引写入。

## 3. MVCC

| 字段 | 含义 |
|---|---|
| `xmin` | 创建该版本的事务 |
| `xmax` | 删除/更新该版本的事务（0 表示未被删） |
| `ctid` | 物理位置（页号, 项号），更新后会变 |
| 快照 | 记录「哪些事务已提交可见」 |

可见性判断简化版：`xmin` 已提交且早于快照，`xmax` 未提交或晚于快照 → 该版本可见。

### 3.1 隔离级别

| 级别 | PG 实现 | 现象 |
|---|---|---|
| Read Committed（默认） | 每条语句取新快照 | 不可重复读、幻读可见 |
| Repeatable Read | 事务内固定快照 | 无不可重复读；写冲突报 `could not serialize` |
| Serializable | SSI（可串行化快照隔离） | 冲突时回滚，需重试 |

注意：PG 的 RR 实际是「快照隔离」，比 SQL 标准的 RR 更强（无幻读）。

### 3.2 膨胀与 VACUUM

- 死元组不会立刻回收，只标记 `xmax`
- `VACUUM` 扫描并标记空间可复用；`VACUUM FULL` 重写整表（锁表，慎用）
- autovacuum 依赖 `autovacuum_vacuum_scale_factor`（默认 0.2）触发，大表可能太晚
- 长事务会**阻止** vacuum 回收，是膨胀的头号原因

```sql
-- 找出膨胀最严重的表
SELECT relname,
       n_live_tup, n_dead_tup,
       ROUND(n_dead_tup * 100.0 / GREATEST(n_live_tup + n_dead_tup, 1), 2) AS dead_pct,
       last_autovacuum, last_autoanalyze
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC LIMIT 20;
```

### 3.3 XID 回绕

事务 ID 是 32 位，约 21 亿后回绕。PG 用「冻结」把老元组标记为永久可见。若 `age(datfrozenxid)` 接近 20 亿，数据库会拒绝写入。

```sql
SELECT datname, age(datfrozenxid) FROM pg_database ORDER BY 2 DESC;
```

监控告警阈值建议：> 15 亿就人工介入。

## 4. 索引

| 类型 | 适用 | 说明 |
|---|---|---|
| B-tree | 等值、范围、排序 | 默认，99% 场景 |
| Hash | 仅等值 | 比 B-tree 小，无范围 |
| GIN | 数组、JSONB、全文 | 倒排索引，写入慢 |
| GiST | 几何、范围、近邻 | 可扩展 |
| BRIN | 超大表、按时间顺序写入 | 极小体积，适合时序 |

### 4.1 两种「特殊」索引

```sql
-- 覆盖索引：把查询需要的列放进索引，避免回表
CREATE INDEX idx_dev_ts_val ON telemetry (device_id, ts) INCLUDE (value);

-- 部分索引：只索引热数据
CREATE INDEX idx_dev_active ON devices (id) WHERE status = 'active';
```

### 4.2 索引选择原则

| 原则 | 说明 |
|---|---|
| 等值列在前、范围列在后 | `(a, b)` 支持 `a=? AND b>?`，不支持 `b>?` 单独用 |
| 高选择性列优先 | 性别这种低基数列单独建索引没意义 |
| 避免冗余索引 | `(a)` 与 `(a,b)` 中前者冗余 |
| 索引也要维护 | 每个索引都增加写放大 |
| 表达式索引要匹配查询写法 | `WHERE lower(name)=?` 需要 `ON (lower(name))` |

## 5. EXPLAIN

![索引与执行计划](../assets/27-pg-index-plan.png)

```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT * FROM telemetry WHERE device_id='d1' ORDER BY ts DESC LIMIT 10;
```

三个数字（每行）：

```
Limit  (cost=0.43..8.12 rows=10 width=32) (actual time=0.021..0.045 rows=10 loops=1)
  ->  Index Scan using idx_dev_ts on telemetry  (cost=... rows=1000 width=32)
```

| 项 | 含义 | 异常信号 |
|---|---|---|
| `cost` 第一值 | 启动成本（拿到第一行） | 很高说明要排序/聚合 |
| `cost` 第二值 | 总成本 | — |
| `rows`（估计） | 优化器估计行数 | 与实际差 100 倍 ⇒ 统计过期 |
| `actual time` | 实际耗时（含 loops） | 乘 loops 才是总耗时 |
| `Buffers` | shared hit / read | read 多说明缓存不足 |

### 5.1 扫描与连接方式

| 节点 | 何时出现 | 好坏 |
|---|---|---|
| Seq Scan | 无合适索引或返回比例高（>5~10%） | 大表 + 高选择性条件时是坏信号 |
| Index Scan | 少量行、需要回表 | 通常最优 |
| Index Only Scan | 覆盖索引 + visibility map 干净 | 最优 |
| Bitmap Heap Scan | 行数中等、需要排序规避 | 比 Seq 好，比 Index 差 |
| Nested Loop | 外表小、内表有索引 | 外表大时灾难 |
| Hash Join | 大表连接、等值 | 需要内存（`work_mem`） |
| Merge Join | 两侧已排序 | 大结果集友好 |

### 5.2 五个必须记住的坑

1. **函数/隐式转换导致索引失效**：`WHERE ts::date = '2024-01-01'` 走不了 `ts` 的索引。改成范围条件。
2. **统计过期**：大批量导入后没 `ANALYZE`，优化器估错行数，选错计划。
3. **`work_mem` 不足**：Hash Join 溢出到磁盘（`Batches > 1`），慢 10 倍。
4. **`LIMIT` 与排序**：没有匹配索引时，`ORDER BY ... LIMIT 10` 也要全表排序。
5. **参数化查询的计划缓存**：极端倾斜数据下，通用计划可能很差，需要 `plan_cache_mode` 或 `PREPARE` 调优。

## 6. Go 接入

```go
// pgx 原生接口（推荐，性能与功能都更好）
cfg, err := pgxpool.ParseConfig("postgres://app:pwd@db:5432/iot?sslmode=require")
if err != nil {
	return err
}
cfg.MaxConns = 20
cfg.MinConns = 5
cfg.MaxConnLifetime = 30 * time.Minute
cfg.MaxConnIdleTime = 5 * time.Minute
cfg.HealthCheckPeriod = 30 * time.Second

pool, err := pgxpool.NewWithConfig(ctx, cfg)
if err != nil {
	return err
}
defer pool.Close()

rows, err := pool.Query(ctx,
	`SELECT ts, value FROM telemetry
	  WHERE device_id = $1 AND ts >= $2
	  ORDER BY ts DESC LIMIT $3`, devID, since, 100)
```

要点：

| 项 | 做法 |
|---|---|
| 池大小 | `MaxConns` ≈ 核数 × 2~4，超过收益递减 |
| 批量插入 | `CopyFrom`（COPY 协议）比多行 INSERT 快 5~20 倍 |
| 事务 | 短事务；不要在事务里等外部 IO |
| 超时 | 语句级 `statement_timeout`，应用侧 context 也要设 |
| JSONB | 用 `jsonb` 而非 `json`（可索引、去重键） |
| 分区 | 时序表按月/日分区，配合 `BRIN` 与分区裁剪 |

## 7. 排障

| 现象 | 排查 |
|---|---|
| CPU 高 | `pg_stat_activity` 看慢 SQL；`pg_stat_statements` 排序 `total_exec_time` |
| IO 高 | 检查 `Buffers read`、checkpoint 频率、`bgwriter` 参数 |
| 锁等待 | `pg_locks` + `pg_blocking_pids()` |
| 表膨胀 | 上面的死元组查询；检查长事务 `xact_start` |
| 连接打满 | `pg_stat_activity` 按 `state` 分组；上 pgbouncer |
| 突然变慢 | 最近是否有 DDL、统计信息、参数变更 |

```sql
-- 当前阻塞链
SELECT pid, state, wait_event_type, wait_event,
       now() - xact_start AS xact_age, left(query, 80)
FROM pg_stat_activity
WHERE state <> 'idle'
ORDER BY xact_age DESC NULLS LAST;
```

## 8. 自检

1. 为什么 PG 用「一连接一进程」？这对连接数意味着什么？
2. UPDATE 为什么会产生死元组？HOT 更新避免了什么？
3. 长事务为什么会造成表膨胀？
4. `Index Only Scan` 在什么条件下才真的不回表？
5. `rows` 估计与实际差 100 倍，最可能的原因是什么？
6. XID 回绕会带来什么后果？如何监控？

## 9. 实验

1. 建 100 万行表，执行一次全表 UPDATE，观察 `n_dead_tup` 与表大小变化。
2. 对比 `fillfactor=100` 与 `80` 在频繁更新下的 HOT 比例。
3. 故意写 `WHERE ts::date = ...`，用 EXPLAIN 看 Seq Scan，再改成范围条件对比。
4. 用 `pgbench` 压测，逐步调 `shared_buffers` / `work_mem`，观察 TPS 曲线拐点。

# 11 · SQLite：一个库就是一台数据库

> SQLite 没有服务器进程，它把「数据库」压缩进一个文件：解析器、字节码虚拟机、B 树、页缓存、日志全在进程内。
> 理解页与 WAL，才能回答「为什么我的写总是 `database is locked`」。

## 0. 本章地图

- 五层架构：接口 → 解析 → 字节码生成 → VDBE → B 树 / Pager / OS
- 文件格式：页、页头、B+ 树、freelist
- 日志模式：DELETE / TRUNCATE / PERSIST / WAL 的取舍
- WAL：多读一写、`-wal` / `-shm`、checkpoint
- 关键 PRAGMA：`journal_mode`、`synchronous`、`busy_timeout`、`cache_size`
- 并发模型与 Go 连接池设置
- 批量写入、事务、prepared statement 的性能差异
- 常见错误与修复
- 自检

## 1. 架构与文件格式

![SQLite 架构与页结构](../assets/23-sqlite-arch.png)

| 层 | 职责 |
|---|---|
| 接口层 | `sqlite3_prepare` / `step` / `finalize`，C API |
| 词法/语法 | 生成语法树 |
| 代码生成 | 把语法树编译成 VDBE 字节码 |
| VDBE | 虚拟机执行字节码（`EXPLAIN` 看到的就是它） |
| B 树 | 表与索引的存储结构，表用 B+ 树（数据在叶子） |
| Pager | 页缓存、事务、日志、崩溃恢复 |
| OS 层 | 文件读写、锁（`fcntl` / `LockFileEx`） |

### 1.1 页

- 默认页大小 4096 字节（`page_size`）
- 文件第 1 页的前 100 字节是数据库头：魔数 `SQLite format 3\0`、页大小、文件版本、编码、`page_count`、`freelist` 头等
- 表与索引都是 B+ 树，每个节点占一页
- 大记录溢出到 overflow 页链

页类型（第 1 字节）：

| 值 | 含义 |
|---|---|
| 0x0D | 表叶子页 |
| 0x05 | 表内部页 |
| 0x0A | 索引叶子页 |
| 0x02 | 索引内部页 |

`sqlite3_analyzer` 或 `dbstat` 虚表可以直接看每页属于哪棵树、利用率多少：

```sql
SELECT name, SUM(pgsize) AS bytes, COUNT(*) AS pages
FROM dbstat GROUP BY name ORDER BY bytes DESC;
```

## 2. 日志模式与 WAL

![SQLite WAL 与并发](../assets/24-sqlite-wal.png)

| 模式 | 写机制 | 读写并发 | 崩溃恢复 |
|---|---|---|---|
| DELETE（默认回滚日志） | 写前把原页复制到 `-journal` | 写阻塞读 | 回滚日志恢复 |
| TRUNCATE / PERSIST | 同上，日志文件不删 | 同上 | 同上 |
| WAL | 追加到 `-wal`，不覆盖原页 | **读不阻塞写，写不阻塞读** | 从 WAL 重放 |
| MEMORY | 日志在内存 | 快但断电丢 | 不安全 |

### 2.1 WAL 的工作方式

- 写操作追加到 `-wal` 文件，页的多个版本共存
- `-shm`（共享内存）保存 WAL 索引，多进程读靠它
- 读事务持有一个「读标记」（mark），看到的是该标记之前的版本
- **同一时刻只有一个写者**，这是 WAL 也无法突破的限制
- checkpoint 把 WAL 内容写回主库，默认在 WAL 达到 1000 页时自动触发

```sql
PRAGMA journal_mode = WAL;       -- 持久生效，写入文件头
PRAGMA synchronous = NORMAL;     -- WAL 下推荐；FULL 更安全但更慢
PRAGMA wal_autocheckpoint = 1000;
```

### 2.2 `database is locked` 的四种成因

| 成因 | 现象 | 修复 |
|---|---|---|
| 写-写冲突 | 两个连接同时写，后者立刻/超时失败 | 写串行化 + `busy_timeout` |
| 读事务太老 | 长读事务阻止 checkpoint，WAL 膨胀 | 缩短读事务，别在事务里做 IO |
| 未提交事务持有 | 忘了 commit/rollback | 用 `defer tx.Rollback()` |
| 网络文件系统 | NFS/SMB 上锁不可靠 | 不要在共享盘上跑 SQLite |

```sql
PRAGMA busy_timeout = 5000;  -- 等待 5s 而不是立刻返回 SQLITE_BUSY
```

## 3. 关键 PRAGMA 速查

| PRAGMA | 推荐值 | 说明 |
|---|---|---|
| `journal_mode` | `WAL` | 读写并发 |
| `synchronous` | `NORMAL`（WAL）/ `FULL`（记账类） | 掉电最多丢最后一个事务 |
| `busy_timeout` | `5000` | 避免立刻 BUSY |
| `foreign_keys` | `ON` | 默认关闭，必须每个连接开 |
| `cache_size` | `-64000`（64MB，负数为 KB） | 页缓存 |
| `temp_store` | `MEMORY` | 临时表放内存 |
| `mmap_size` | `268435456`（256MB） | 只读映射，减少拷贝 |
| `auto_vacuum` | `INCREMENTAL` | 需在建库时设置才生效 |

## 4. 索引与查询

| 场景 | 做法 |
|---|---|
| 等值 + 范围 | 复合索引顺序：等值列在前，范围列在后 |
| 覆盖查询 | 索引包含所有列（SQLite 无 `INCLUDE`，靠复合索引） |
| 排序 | 让索引顺序与 `ORDER BY` 一致，避免临时 B 树 |
| LIKE 前缀 | `LIKE 'abc%'` 可用索引（`case_sensitive_like` 影响） |
| 全文检索 | FTS5 虚表 |
| JSON 查询 | `json_extract` + 表达式索引 |

```sql
-- 表达式索引
CREATE INDEX idx_dev_ts ON telemetry(json_extract(payload,'$.dev'), ts);
```

看执行计划：

```sql
EXPLAIN QUERY PLAN
SELECT * FROM telemetry WHERE device_id = 'd1' ORDER BY ts DESC LIMIT 10;
-- SEARCH telemetry USING INDEX idx_dev_ts (device_id=?)
```

`SCAN` 是坏信号，`SEARCH ... USING INDEX` 才是好的。

## 5. Go 实践

### 5.1 驱动选型

| 驱动 | 特点 |
|---|---|
| `mattn/go-sqlite3` | cgo，最快，交叉编译麻烦 |
| `modernc.org/sqlite` | 纯 Go，无 cgo，性能略低 |
| `zombiezen.com/go/sqlite` | 基于 modernc，API 更贴近 C |

边缘设备（ARM、Alpine）优先纯 Go，避免 cgo 与 glibc 依赖。

### 5.2 连接池设置

```go
db, err := sql.Open("sqlite", "file:data.db?_pragma=journal_mode(WAL)&_pragma=busy_timeout(5000)&_pragma=synchronous(NORMAL)")
if err != nil {
	return err
}
db.SetMaxOpenConns(1)      // 单写者：写路径必须串行
db.SetMaxIdleConns(1)
db.SetConnMaxLifetime(0)   // 不主动回收，避免反复打开文件
```

要点：

- SQLite 的写只有一个，`MaxOpenConns(1)` 能彻底消除写-写冲突（代价：读也要排队）
- 若读多，可开两个池：读池 `MaxOpenConns=N` + 写池 1
- 每个连接都要执行 `PRAGMA foreign_keys=ON`（DSN 里带上最省事）

### 5.3 批量写入

```go
tx, err := db.Begin()
if err != nil {
	return err
}
defer tx.Rollback()

stmt, err := tx.Prepare(`INSERT INTO telemetry(device_id, ts, value) VALUES(?,?,?)`)
if err != nil {
	return err
}
defer stmt.Close()

for _, p := range points {
	if _, err := stmt.Exec(p.Dev, p.Ts, p.Value); err != nil {
		return err
	}
}
return tx.Commit()
```

性能对比（经验值，单机 SSD）：

| 方式 | 10 万行耗时 |
|---|---|
| 逐条自动提交 | 数十秒 |
| 单事务逐条 | 1~3 秒 |
| 单事务 + prepared | 0.5~1 秒 |
| 多行 `VALUES (...),(...)` 批量 | 更快，注意 SQL 长度上限 |

## 6. 运维与备份

| 任务 | 命令 |
|---|---|
| 在线备份 | `VACUUM INTO 'backup.db'`（3.27+），或 backup API |
| 整理空间 | `VACUUM`（需 2× 空间）或 `PRAGMA incremental_vacuum` |
| 完整性检查 | `PRAGMA integrity_check` |
| 查看锁状态 | `PRAGMA lock_status`（调试版） |
| 统计信息 | `ANALYZE` |

注意：`VACUUM` 期间会独占写锁；大库要挑窗口，或用 `VACUUM INTO` 复制到新文件再替换。

## 7. 排障对照表

| 现象 | 原因 | 处理 |
|---|---|---|
| `database is locked` | 写-写冲突 / 长事务 / 缺 busy_timeout | 单写池 + busy_timeout + 缩短事务 |
| `disk I/O error` | 文件权限、磁盘满、NFS | 检查挂载与空间 |
| `database disk image is malformed` | 掉电 + synchronous=OFF、坏页 | `integrity_check`，从备份恢复 |
| WAL 文件持续变大 | checkpoint 被长读事务阻塞 | 缩短读事务；手动 `wal_checkpoint(TRUNCATE)` |
| 写入越来越慢 | 索引过多 / 页碎片 | 精简索引；`VACUUM` |
| 查询突然变慢 | 统计信息过期 / 索引没命中 | `ANALYZE`，看 `EXPLAIN QUERY PLAN` |

## 8. 自检

1. SQLite 的 VDBE 是什么？`EXPLAIN` 输出的字节码由谁执行？
2. 表用 B+ 树，数据存在内部节点还是叶子节点？
3. WAL 模式下为什么读不阻塞写？为什么写仍然只有一个？
4. `synchronous=NORMAL` 在 WAL 下最多丢什么？
5. `MaxOpenConns(1)` 解决了什么问题？代价是什么？
6. 为什么 `VACUUM` 需要额外一倍空间？

## 9. 实验

1. 建一个 100 万行表，对比「逐条提交 / 单事务 / prepared」三种写入耗时。
2. 两个进程同时写，观察 `busy_timeout=0` 与 `=5000` 的差异。
3. 开一个长读事务，持续写入，观察 `-wal` 文件增长曲线。
4. 用 `dbstat` 找出占用最大的表与索引。

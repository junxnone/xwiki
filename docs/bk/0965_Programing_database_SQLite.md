-----

| Title     | Programing database SQLite                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:21:00Z`                               |
| Updated @ | `2026-12-17T10:21:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/965) |

-----

# SQLite

SQLite 是一个**嵌入式、零配置**的关系数据库：整个数据库就是一个文件，没有独立服务进程，Python 标准库 `sqlite3`
直接可用。适合个人分析、小型应用、脚本的本地存储，也是学习 SQL 的最佳起点。SQL 语法见 [SQL
基础](0964_Programing_database_SQL.md)，数据库总览见
[数据库概览](0254_Programing_database.md)。

## 特点

| 优点                               | 限制                     |
| -------------------------------- | ---------------------- |
| 零安装、零配置、单文件，易备份                  | 并发写入弱（同一时刻只有一个写者）      |
| 跨平台，被浏览器、手机 App 广泛使用             | 不适合多机网络访问              |
| 事务（ACID）、支持索引、JSON、窗口函数、FTS 全文搜索 | 类型系统宽松（动态类型）           |
| 读性能优秀                            | 超大规模（TB 级）数据、复杂权限管理不适合 |

## Python 基本用法

``` python
import sqlite3

conn = sqlite3.connect("demo.db")             # 文件不存在则创建；":memory:" 用内存数据库
cur = conn.cursor()

cur.execute("""
    CREATE TABLE IF NOT EXISTS users (
        id   INTEGER PRIMARY KEY,
        name TEXT NOT NULL,
        age  INTEGER
    )
""")

cur.execute("INSERT INTO users (name, age) VALUES (?, ?)", ("Alice", 25))      # 用 ? 占位符传参
cur.executemany("INSERT INTO users (name, age) VALUES (?, ?)", [("Bob", 30), ("Cathy", 22)])
conn.commit()                                  # 写操作需要提交

for row in cur.execute("SELECT * FROM users WHERE age > ?", (23,)):
    print(row)

conn.close()
```

**永远用 `?` 占位符传参，不要用 f-string 拼接**，否则有 SQL 注入风险。

### 用 with 管理事务

``` python
with sqlite3.connect("demo.db") as conn:       # 成功自动 commit，异常自动 rollback（注意：不会自动 close）
    conn.execute("UPDATE users SET age = age + 1 WHERE name = ?", ("Alice",))
```

### 行对象

``` python
conn.row_factory = sqlite3.Row                 # 行可以按列名访问
r = conn.execute("SELECT * FROM users").fetchone()
r["name"], dict(r)
```

## 与 pandas 配合

``` python
import pandas as pd

df = pd.read_sql("SELECT * FROM users WHERE age > ?", conn, params=(23,))
df.to_sql("users_copy", conn, if_exists="replace", index=False)
```

`pandas.read_sql` / `to_sql` 直接支持 `sqlite3` 连接，不需要 SQLAlchemy。参数详见
[读写数据库 SQL](0914_Pandas_UseCase_IO_SQL.md)。

典型用法：**把大 csv 导入 SQLite，再按需查询**，避免每次都把整个文件读进内存：

``` python
for chunk in pd.read_csv("big.csv", chunksize=100_000):       # 见 read_csv 常用参数
    chunk.to_sql("big", conn, if_exists="append", index=False)
conn.execute("CREATE INDEX IF NOT EXISTS idx_big_id ON big (id)")
sub = pd.read_sql("SELECT * FROM big WHERE id = ?", conn, params=(123,))
```

## 类型亲和性

SQLite 是**动态类型**：列类型只是「亲和性」建议，不强制。

| 声明类型      | 亲和性 | 说明 |
| --------- | --- | -- |
| `INTEGER` | 整数  |    |
| `REAL`    | 浮点  |    |
| `TEXT`    | 文本  |    |
| `BLOB`    | 二进制 |    |
| `NUMERIC` | 数值  |    |

  - 没有专门的日期类型：存 ISO 字符串（`'2024-01-05 10:00:00'`）、Unix 时间戳或 Julian 日；用
    `strftime`、`datetime()` 函数处理；
  - 布尔存为 0 / 1；
  - 要严格类型可以建表时加 `STRICT`（3.37+）。

读回来的时间列是字符串，在 pandas 里转换：`pd.read_sql(sql, conn,
parse_dates=["created_at"])`，见 [datetime 解析
to\_datetime](0942_Pandas_TimeSeries_to_datetime.md)。

## 性能与可靠性

``` sql
PRAGMA journal_mode = WAL;        -- 写前日志：读写不再互相阻塞，推荐
PRAGMA synchronous = NORMAL;      -- 配合 WAL，兼顾安全与速度
PRAGMA foreign_keys = ON;         -- 外键约束默认关闭，需要手动开启（每个连接）
PRAGMA cache_size = -64000;       -- 64MB 页缓存
```

| 做法              | 效果                                   |
| --------------- | ------------------------------------ |
| 批量写入放在**一个事务**里 | 插入速度可提升数十倍到上百倍                       |
| `executemany`   | 比循环 `execute` 快                      |
| 为过滤 / 连接列建索引    | 查询加速；用 `EXPLAIN QUERY PLAN` 检查是否用到索引 |
| 定期 `VACUUM`     | 回收删除后的空间                             |

## 命令行工具

``` bash
sqlite3 demo.db
sqlite> .tables
sqlite> .schema users
sqlite> .mode column
sqlite> .headers on
sqlite> SELECT * FROM users;
sqlite> .import data.csv users --csv
sqlite> .quit
```

图形界面：DB Browser for SQLite、VS Code 的 SQLite 扩展。

## 并发注意

  - 多线程中共享连接需 `check_same_thread=False` 并自行加锁；更好的做法是每个线程一个连接；
  - 并发写入时会遇到 `database is locked`：缩短事务、启用 WAL、设置
    `timeout=30`：`sqlite3.connect("x.db", timeout=30)`；
  - 需要多人同时写入、网络访问，换 PostgreSQL / MySQL。

## 选择

| 场景                            | 选择                                               |
| ----------------------------- | ------------------------------------------------ |
| 个人分析、单机脚本、小应用的本地存储            | SQLite                                           |
| 分析型大数据、列式扫描、直接查 csv / Parquet | [DuckDB](0966_Programing_database_DuckDB.md)     |
| 多用户服务、高并发写入                   | PostgreSQL / MySQL                               |
| 时间序列指标                        | [InfluxDB](0255_Programing_database_InfluxDB.md) |

## 常见问题

| 现象                                             | 处理                                |
| ---------------------------------------------- | --------------------------------- |
| `sqlite3.OperationalError: database is locked` | 有未提交 / 未关闭的连接；用 WAL，缩短事务          |
| 写入后别的程序看不到                                     | 忘了 `commit()`                     |
| 中文乱码                                           | SQLite 内部是 UTF-8，检查读写时的编码处理       |
| 外键没有生效                                         | 每个连接执行 `PRAGMA foreign_keys = ON` |
| 日期比较结果不对                                       | 统一用 ISO 8601 字符串，才能按字典序比较大小       |

## Reference

  - [SQLite Documentation](https://www.sqlite.org/docs.html)
  - [Python sqlite3](https://docs.python.org/3/library/sqlite3.html)
  - [Appropriate Uses For SQLite](https://www.sqlite.org/whentouse.html)

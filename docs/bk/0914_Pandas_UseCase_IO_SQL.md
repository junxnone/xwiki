-----

| Title     | Pandas UseCase IO SQL                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:00:46Z`                               |
| Updated @ | `2026-12-17T10:00:46Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/914) |

-----

# 读写数据库 SQL

pandas 可以直接从关系型数据库读取查询结果为 DataFrame，也能把 DataFrame 写回数据库。核心函数是 `read_sql`
与 `to_sql`，连接层推荐使用 **SQLAlchemy**。数据库本身的介绍见
[数据库概览](0254_Programing_database.md)。

## 建立连接

``` bash
pip install sqlalchemy
pip install pymysql psycopg2-binary    # 按数据库选驱动
```

``` python
from sqlalchemy import create_engine

engine = create_engine("sqlite:///demo.db")                              # SQLite
# engine = create_engine("mysql+pymysql://user:pwd@host:3306/dbname")   # MySQL
# engine = create_engine("postgresql+psycopg2://user:pwd@host:5432/db") # PostgreSQL
```

| 数据库        | URL 格式                                | 驱动       |
| ---------- | ------------------------------------- | -------- |
| SQLite     | `sqlite:///文件路径`                      | 内置       |
| MySQL      | `mysql+pymysql://用户:密码@主机:端口/库`       | pymysql  |
| PostgreSQL | `postgresql+psycopg2://用户:密码@主机:端口/库` | psycopg2 |
| SQL Server | `mssql+pyodbc://...`                  | pyodbc   |

密码中含 `@`、`:` 等特殊字符时要先 URL 编码，且不要把密码写死在代码里，用环境变量读取。

只用 SQLite 时，pandas 也支持直接传标准库 `sqlite3` 连接：

``` python
import sqlite3
conn = sqlite3.connect("demo.db")
```

## 读取

``` python
import pandas as pd

df = pd.read_sql("SELECT * FROM users WHERE age > 18", engine)
df = pd.read_sql_query("SELECT id, name FROM users", engine)    # 只接收 SQL
df = pd.read_sql_table("users", engine)                         # 整表（需要 SQLAlchemy）
```

### 参数化查询

**不要用字符串拼接构造 SQL**，容易造成 SQL 注入。用绑定参数：

``` python
from sqlalchemy import text

df = pd.read_sql(
    text("SELECT * FROM users WHERE age > :age AND city = :city"),
    engine,
    params={"age": 18, "city": "Beijing"},
)
```

### 类型与日期

``` python
df = pd.read_sql("SELECT * FROM orders", engine,
                 parse_dates=["created_at"],
                 index_col="id")
```

数据库返回的整数列若含 NULL 会变成 `float64`，处理方式见 [dtype
与类型系统](0909_Pandas_dtype.md)。

### 分块读取

``` python
for chunk in pd.read_sql("SELECT * FROM big_table", engine, chunksize=50_000):
    process(chunk)
```

## 写入

``` python
df.to_sql("users", engine, if_exists="append", index=False)
```

| 参数               | 说明                                               |
| ---------------- | ------------------------------------------------ |
| `if_exists`      | 表已存在时：`fail`（默认，报错）、`replace`（删除重建）、`append`（追加） |
| `index`          | 是否把索引也写成一列，通常用 `False`                           |
| `dtype`          | 指定列的 SQL 类型，如 `{"name": sqlalchemy.String(50)}`  |
| `chunksize`      | 分批写入，大表建议设置                                      |
| `method="multi"` | 一条 INSERT 带多行，加快速度                               |

``` python
df.to_sql("big", engine, if_exists="replace", index=False,
          chunksize=10_000, method="multi")
```

`replace` 会**删除整张表再创建**，会丢失原有的索引、主键、约束；要保留结构应先建好表，再用 `append`。

## 常见流程：SQL 做筛选，pandas 做分析

``` python
sql = """
SELECT city, COUNT(*) AS n, AVG(price) AS avg_price
FROM orders
WHERE created_at >= '2024-01-01'
GROUP BY city
"""
summary = pd.read_sql(sql, engine)
```

数据库擅长过滤、聚合和连接，**在 SQL 里先把数据量缩小，再读进 pandas**，比读全表再筛选快得多。pandas 端的分组聚合可以用
`groupby`。

## 管理连接

``` python
with engine.connect() as conn:
    df = pd.read_sql(text("SELECT 1"), conn)

engine.dispose()        # 程序结束时释放连接池
```

## 常见问题

| 现象                                                                                | 处理                                             |
| --------------------------------------------------------------------------------- | ---------------------------------------------- |
| `ModuleNotFoundError: No module named 'pymysql'`                                  | 安装对应驱动                                         |
| 中文乱码                                                                              | MySQL 连接串加 `?charset=utf8mb4`                  |
| `to_sql` 很慢                                                                       | 设置 `chunksize` 和 `method="multi"`，或用数据库原生的批量导入 |
| `read_sql` 报 `Textual SQL expression ... should be explicitly declared as text()` | SQLAlchemy 2.0 要求用 `text()` 包装原生 SQL           |
| 时间被当成字符串                                                                          | `parse_dates` 指定                               |

## 时序数据库

对于时间序列类的指标数据，通常选用专门的数据库，例如
[InfluxDB](0255_Programing_database_InfluxDB.md)，查询结果同样可以转成 DataFrame
进行分析。

## Reference

  - [pandas.read\_sql](https://pandas.pydata.org/docs/reference/api/pandas.read_sql.html)
  - [pandas.DataFrame.to\_sql](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.to_sql.html)
  - [SQLAlchemy](https://docs.sqlalchemy.org/)

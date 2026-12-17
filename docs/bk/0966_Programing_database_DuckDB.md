-----

| Title     | Programing database DuckDB                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:21:02Z`                               |
| Updated @ | `2026-12-17T10:21:02Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/966) |

-----

# DuckDB

DuckDB 是**嵌入式的分析型（OLAP）数据库**，常被称为「分析界的
SQLite」：进程内运行、无需服务、单文件或纯内存，但采用**列式存储
+ 向量化执行**，擅长聚合、连接、窗口函数等分析查询。它最大的便利是：**直接对 DataFrame、csv、Parquet 写
SQL**。事务型小数据存储见 [SQLite](0965_Programing_database_SQLite.md)。

## 安装

``` bash
pip install duckdb
```

## 直接查询 DataFrame

``` python
import duckdb
import pandas as pd

df = pd.DataFrame({"city": ["BJ", "BJ", "SH"], "sales": [10, 20, 30]})

duckdb.sql("SELECT city, SUM(sales) AS total FROM df GROUP BY city").df()
```

DuckDB 会按**变量名**找到当前作用域里的 DataFrame（`df`），零拷贝读取，不需要先导入。`.df()` 把结果转回
pandas DataFrame；还有
`.pl()`（Polars）、`.arrow()`、`.fetchall()`、`.fetchnumpy()`。

对应的 pandas 写法见 [groupby](0938_Pandas_UseCase_groupby.md)，SQL 语法见 [SQL
基础](0964_Programing_database_SQL.md)。

## 直接查询文件

``` python
duckdb.sql("SELECT * FROM 'data.csv' LIMIT 5").df()
duckdb.sql("SELECT * FROM read_csv('data.csv', header=true, delim=';')").df()
duckdb.sql("SELECT city, COUNT(*) FROM 'logs/*.parquet' GROUP BY city").df()     # 通配符一次读多个文件
duckdb.sql("SELECT * FROM 'https://example.com/data.parquet'").df()               # 直接读远程（需 httpfs 扩展）
```

| 能力                  | 说明                                                                           |
| ------------------- | ---------------------------------------------------------------------------- |
| 自动推断 csv 的分隔符、表头、类型 | 通常无需像 `pd.read_csv` 那样调参，见 [read\_csv 常用参数](0910_Pandas_UseCase_read_csv.md) |
| **只读需要的列和行组**       | Parquet 的列裁剪与谓词下推，见 [读写 Parquet](0913_Pandas_UseCase_IO_Parquet.md)          |
| **大于内存的数据**         | 流式、分块处理，能在笔记本上查询几十 GB 的 Parquet                                              |
| 多线程                 | 自动并行，用满 CPU 核心                                                               |

## 持久化数据库

``` python
con = duckdb.connect("analytics.duckdb")         # 文件数据库；不写参数则为内存数据库
con.execute("CREATE TABLE sales AS SELECT * FROM 'sales.parquet'")
con.execute("INSERT INTO sales SELECT * FROM df")
con.sql("SELECT * FROM sales WHERE sales > 100").show()
con.close()
```

写出结果：

``` python
con.execute("COPY (SELECT * FROM sales WHERE year = 2024) TO 'out.parquet' (FORMAT PARQUET)")
con.execute("COPY sales TO 'out.csv' (HEADER, DELIMITER ',')")
```

## 与 pandas 的分工

``` python
con.sql("""
    SELECT city,
           SUM(sales)                                   AS total,
           AVG(sales) OVER (PARTITION BY city)          AS city_avg,
           RANK() OVER (ORDER BY SUM(sales) DESC)       AS rnk
    FROM df
    GROUP BY city, sales
""").df()
```

| 适合 DuckDB（SQL）          | 适合 pandas        |
| ----------------------- | ---------------- |
| 大表的过滤、聚合、多表连接、窗口函数      | 小到中等数据的灵活加工、逐步探索 |
| 数据量超过内存                 | 与可视化、机器学习库衔接     |
| 数据已经在 csv / Parquet 文件里 | 复杂的自定义 Python 逻辑 |
| 团队更熟悉 SQL               | 链式方法写法           |

常见流程：**用 DuckDB 把大数据缩小成可放进内存的结果，再交给 pandas 分析**。

## 实用 SQL 扩展

DuckDB 的 SQL 方言有不少便利语法：

``` sql
SELECT * EXCLUDE (id) FROM t;                    -- 排除某些列
SELECT * REPLACE (sales * 2 AS sales) FROM t;    -- 替换某列的表达式
SELECT city, sales FROM t QUALIFY ROW_NUMBER() OVER (PARTITION BY city ORDER BY sales DESC) = 1;   -- 窗口函数后过滤
SELECT * FROM t USING SAMPLE 10%;                -- 抽样，对应 pandas 的 sample
PIVOT t ON city USING SUM(sales) GROUP BY year;  -- 透视，见 pivot 与 pivot_table
FROM t SELECT city;                               -- FROM 开头，省略 SELECT *
GROUP BY ALL                                     -- 自动按所有非聚合列分组
```

`PIVOT` 与 pandas 的 [pivot 与 pivot\_table](0933_Pandas_UseCase_pivot.md)
作用相同；`SAMPLE` 对应 [抽样](0203_Pandas_UseCase_sampling.md)。

## 与其他系统交互

| 方向                             | 做法                                                                                                                           |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| 读取 SQLite / PostgreSQL / MySQL | `ATTACH 'x.db' (TYPE sqlite)`、`postgres_scanner` 扩展                                                                          |
| 与 Arrow / Polars               | 零拷贝：`.arrow()`、`.pl()`；见 [Parquet 与 Arrow](0968_Programing_Python_FileFormat_ParquetArrow.md)、[Polars](0974_Tools_Polars.md) |
| 读 JSON                         | `read_json_auto('x.json')`                                                                                                   |
| 读 Excel                        | `read_xlsx`（`excel` 扩展）或先转 csv                                                                                               |

## 与 SQLite 对比

|        | SQLite         | DuckDB                 |
| ------ | -------------- | ---------------------- |
| 定位     | OLTP（事务型，逐行读写） | OLAP（分析型，批量扫描 / 聚合）    |
| 存储     | 行式             | 列式                     |
| 大批量聚合  | 慢              | 快一到两个数量级               |
| 高频单行更新 | 好              | 不擅长                    |
| 并发     | 多读单写           | 单进程多线程；多进程写同一文件受限      |
| 成熟度    | 极其成熟           | 年轻但发展很快（API 偶有变化，固定版本） |

## 常见问题

| 现象                                                 | 处理                                                                                                        |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `Catalog Error: Table with name df does not exist` | 变量名与 SQL 中的表名不一致，或在函数里调用（用 `con.register("df", df)` 显式注册）                                                 |
| csv 类型推断错误（编号被当成整数）                                | `read_csv(..., all_varchar=true)` 或 `types={...}`，见 [CSV 与编码问题](0967_Programing_Python_FileFormat_CSV.md) |
| 内存不足                                               | `SET memory_limit='4GB'; SET temp_directory='/tmp/duck'`，允许溢写到磁盘                                          |
| 多进程同时写同一个 `.duckdb` 文件失败                           | 只允许一个写进程；读时可 `read_only=True`                                                                             |
| 结果顺序随机                                             | SQL 本身无序保证，需要 `ORDER BY`                                                                                  |

## Reference

  - [DuckDB Documentation](https://duckdb.org/docs/)
  - [DuckDB Python API](https://duckdb.org/docs/api/python/overview)
  - [Friendly SQL](https://duckdb.org/docs/sql/dialect/friendly_sql)

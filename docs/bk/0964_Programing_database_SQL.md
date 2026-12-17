-----

| Title     | Programing database SQL                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:20:58Z`                               |
| Updated @ | `2026-12-17T10:20:58Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/964) |

-----

# SQL 基础

SQL（Structured Query Language）是操作**关系型数据库**的标准语言。数据分析中最常用的是 `SELECT`
查询。会写 SQL，就可以在数据库里先完成过滤、聚合，再把小得多的结果读入 pandas，见 [读写数据库
SQL](0914_Pandas_UseCase_IO_SQL.md)。数据库概览见
[数据库概览](0254_Programing_database.md)。

## 基本概念

| 术语        | 含义                   |
| --------- | -------------------- |
| 表（table）  | 数据的集合，由行（记录）和列（字段）组成 |
| 主键（PK）    | 唯一标识一行的列（如 `id`）     |
| 外键（FK）    | 引用另一张表主键的列，表示关系      |
| 索引（index） | 加快查询的数据结构            |
| 视图（view）  | 保存下来的查询，像表一样使用       |

示例表：

``` sql
-- users(id, name, city, age)
-- orders(id, user_id, amount, created_at)
```

## SELECT 基本结构

``` sql
SELECT   列表达式
FROM     表
WHERE    行过滤条件
GROUP BY 分组列
HAVING   分组过滤条件
ORDER BY 排序列
LIMIT    行数;
```

**书写顺序与执行顺序不同**：执行顺序是 `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER
BY → LIMIT`。因此 `WHERE` 里不能用 `SELECT` 里定义的别名，聚合函数不能写在 `WHERE` 中（用
`HAVING`）。

## 查询与过滤

``` sql
SELECT name, age FROM users;
SELECT * FROM users WHERE age >= 18 AND city = 'Beijing';
SELECT * FROM users WHERE city IN ('Beijing', 'Shanghai');
SELECT * FROM users WHERE age BETWEEN 18 AND 30;
SELECT * FROM users WHERE name LIKE 'Zh%';          -- % 匹配任意长度，_ 匹配单个字符
SELECT * FROM users WHERE city IS NULL;             -- 判断空值必须用 IS NULL，不能用 = NULL
SELECT DISTINCT city FROM users;
```

对应 pandas 的 [条件筛选](0201_Pandas_UseCase_condition.md)；`NULL` 对应缺失值，见
[缺失值与特殊值](0187_Pandas_UseCase_SpecialValue.md)。

## 排序与限制

``` sql
SELECT * FROM users ORDER BY age DESC, name ASC LIMIT 10;
```

## 聚合与分组

``` sql
SELECT COUNT(*) FROM users;                          -- 行数
SELECT city, COUNT(*) AS n, AVG(age) AS avg_age
FROM users
GROUP BY city
HAVING COUNT(*) >= 10
ORDER BY n DESC;
```

| 函数                        | 含义        |
| ------------------------- | --------- |
| `COUNT(*)` / `COUNT(col)` | 行数 / 非空值数 |
| `COUNT(DISTINCT col)`     | 不同值个数     |
| `SUM` `AVG` `MIN` `MAX`   | 求和、均值、最值  |

`WHERE` 在分组**前**过滤行，`HAVING` 在分组**后**过滤组。对应 pandas 的
[groupby](0938_Pandas_UseCase_groupby.md) 与 [agg
多聚合](0939_Pandas_UseCase_agg.md)。

## 连接 JOIN

``` sql
SELECT u.name, o.amount
FROM users u
INNER JOIN orders o ON o.user_id = u.id;       -- 只保留两边都匹配的

SELECT u.name, COALESCE(SUM(o.amount), 0) AS total
FROM users u
LEFT JOIN orders o ON o.user_id = u.id        -- 保留所有用户，没有订单的 amount 为 NULL
GROUP BY u.id, u.name;
```

连接类型 INNER / LEFT / RIGHT / FULL 的含义与 pandas 的 `merge` 一致，见 [merge 与
join 类型](0932_Pandas_UseCase_MergeJoin.md)。

## 子查询与 CTE

``` sql
-- 子查询
SELECT * FROM users WHERE id IN (SELECT user_id FROM orders WHERE amount > 100);

-- CTE（WITH）：把复杂查询拆成可读的步骤
WITH big_orders AS (
    SELECT user_id, SUM(amount) AS total FROM orders GROUP BY user_id
)
SELECT u.name, b.total
FROM users u JOIN big_orders b ON b.user_id = u.id
WHERE b.total > 1000;
```

## 窗口函数

在**不折叠行**的前提下做组内计算（排名、累计、前后行比较）：

``` sql
SELECT
    user_id, created_at, amount,
    SUM(amount)  OVER (PARTITION BY user_id ORDER BY created_at) AS running_total,
    RANK()       OVER (PARTITION BY user_id ORDER BY amount DESC) AS rnk,
    LAG(amount)  OVER (PARTITION BY user_id ORDER BY created_at)  AS prev_amount
FROM orders;
```

| SQL                             | pandas 对应                                                                                    |
| ------------------------------- | -------------------------------------------------------------------------------------------- |
| `SUM() OVER (PARTITION BY ...)` | `groupby().transform("sum")`，见 [transform 与 filter](0940_Pandas_UseCase_transform_filter.md) |
| `RANK() OVER`                   | [rank](0926_Pandas_UseCase_rank.md)                                                          |
| `LAG` / `LEAD`                  | [shift 与差分](0946_Pandas_TimeSeries_shift_diff.md)                                            |

## 写入与结构

``` sql
CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT NOT NULL, city TEXT, age INTEGER);
INSERT INTO users (name, city, age) VALUES ('Alice', 'Beijing', 25);
UPDATE users SET city = 'Shanghai' WHERE id = 1;
DELETE FROM users WHERE id = 1;
CREATE INDEX idx_orders_user ON orders (user_id);
```

**`UPDATE` / `DELETE` 一定要带 `WHERE`**，否则整张表都会被修改；重要操作先用 `SELECT`
验证条件，再放进事务（`BEGIN; ... COMMIT;`）。

## 日期与字符串

方言不同，思路一致：

``` sql
-- SQLite
strftime('%Y-%m', created_at)
-- MySQL
DATE_FORMAT(created_at, '%Y-%m')
-- PostgreSQL
to_char(created_at, 'YYYY-MM')   或   date_trunc('month', created_at)

CONCAT(a, b)   LENGTH(s)   SUBSTR(s, 1, 3)   UPPER(s)   REPLACE(s, 'a', 'b')
```

## 写好 SQL 的习惯

  - 不用 `SELECT *`，只取需要的列；
  - 用缩进和大写关键字提高可读性，复杂查询拆成 CTE；
  - 给经常过滤 / 连接的列建索引；
  - 用参数化查询防止 SQL 注入，不要拼接字符串，见 [读写数据库
    SQL](0914_Pandas_UseCase_IO_SQL.md)；
  - 先 `LIMIT` 试跑，再全量。

## 练习环境

| 工具                                           | 说明                                                       |
| -------------------------------------------- | -------------------------------------------------------- |
| [SQLite](0965_Programing_database_SQLite.md) | 零配置，Python 内置，最适合学习                                      |
| [DuckDB](0966_Programing_database_DuckDB.md) | 直接对 DataFrame / csv / Parquet 写 SQL                      |
| MySQL / PostgreSQL                           | 生产常用，用 Docker 启动一个，见 [Docker](0044_Hypervisor_Docker.md) |

## Reference

  - [SQL Tutorial (W3Schools)](https://www.w3schools.com/sql/)
  - [SQLite SQL Syntax](https://www.sqlite.org/lang.html)
  - [PostgreSQL
    Tutorial](https://www.postgresql.org/docs/current/tutorial.html)

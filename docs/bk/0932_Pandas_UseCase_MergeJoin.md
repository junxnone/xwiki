-----

| Title     | Pandas UseCase MergeJoin                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:08:00Z`                               |
| Updated @ | `2026-12-17T10:08:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/932) |

-----

# merge 与 join 类型

`merge` 按**键**把两张表的行匹配起来，等价于 SQL 的 `JOIN`；`join` 是 `merge`
的索引版简写。与按位置堆叠的
[concat](0931_Pandas_UseCase_concat.md) 不同，`merge` 关心的是「哪一行对应哪一行」。基础用例见
[合并](0205_Pandas_UseCase_Merge.md)。

## 示例数据

``` python
import pandas as pd

users = pd.DataFrame({"uid": [1, 2, 3, 4], "name": ["a", "b", "c", "d"]})
orders = pd.DataFrame({"uid": [2, 3, 3, 5], "amount": [100, 200, 150, 300]})
```

## 四种连接类型

``` python
users.merge(orders, on="uid", how="inner")   # 内连接
users.merge(orders, on="uid", how="left")    # 左连接
users.merge(orders, on="uid", how="right")   # 右连接
users.merge(orders, on="uid", how="outer")   # 全外连接
```

| how     | 保留的行              | 本例结果的 uid        |
| ------- | ----------------- | ---------------- |
| `inner` | 两边都有的键            | 2, 3, 3          |
| `left`  | 左表所有行；右表无匹配则补 NaN | 1, 2, 3, 3, 4    |
| `right` | 右表所有行；左表无匹配则补 NaN | 2, 3, 3, 5       |
| `outer` | 两边所有行             | 1, 2, 3, 3, 4, 5 |
| `cross` | 笛卡尔积，不需要键         | 4 × 4 = 16 行     |

选择指南：

  - 以「主表」为准、补充信息 → `left`；
  - 只要两边都有的记录 → `inner`；
  - 对账、找差异 → `outer` 配合 `indicator=True`。

### 找差异

``` python
m = users.merge(orders, on="uid", how="outer", indicator=True)
m["_merge"].value_counts()          # both / left_only / right_only
m[m["_merge"] == "left_only"]       # 只在左表：没下过单的用户
```

## 指定键

| 场景      | 写法                                  |
| ------- | ----------------------------------- |
| 两表同名列   | `on="uid"` / `on=["a", "b"]`（多列键）   |
| 两表列名不同  | `left_on="uid", right_on="user_id"` |
| 按索引     | `left_index=True, right_index=True` |
| 一边索引一边列 | `left_on="uid", right_index=True`   |

``` python
users.merge(orders, left_on="uid", right_on="user_id")   # 结果同时保留两个键列，按需 drop
```

## 一对多与行爆炸

上例中 uid=3 在 `orders` 里出现两次，合并后左表的这一行**复制成两行**。键重复时的行数规律：

| 关系  | 结果行数             |
| --- | ---------------- |
| 一对一 | 不变               |
| 一对多 | 增加（以多的一侧为准）      |
| 多对多 | 每个键 m × n 行，容易爆炸 |

用 `validate` 在合并时就检查假设，不成立就报错：

``` python
users.merge(orders, on="uid", validate="one_to_many")   # one_to_one / one_to_many / many_to_one / many_to_many
```

合并后行数明显多于预期，先检查键是否重复，见 [去重
drop\_duplicates](0928_Pandas_UseCase_drop_duplicates.md)：

``` python
orders["uid"].is_unique
orders["uid"].duplicated().sum()
```

## 同名列冲突

``` python
a = pd.DataFrame({"k": [1], "v": [1]})
b = pd.DataFrame({"k": [1], "v": [2]})
a.merge(b, on="k")                              # v_x, v_y
a.merge(b, on="k", suffixes=("_left", "_right"))
```

## 键的类型必须一致

键一边是整数、一边是字符串（`1` vs `"1"`），匹配不上会得到空结果或报错。合并前统一类型，见 [类型转换
astype](0923_Pandas_UseCase_astype.md)；字符串键还要注意首尾空格、大小写。

## NaN 键

NaN 与 NaN 在 pandas 的 `merge` 中**会互相匹配**（与 SQL 不同）。如果不希望，先
`dropna(subset=[key])`。

## join

`DataFrame.join` 默认按**索引**连接，写法更简洁：

``` python
users.set_index("uid").join(orders.set_index("uid"), how="left", lsuffix="_u", rsuffix="_o")
users.join(orders.set_index("uid"), on="uid")        # 左表按列 uid，右表按索引
```

索引见 [set\_index 与 reset\_index](0919_Pandas_UseCase_set_index.md)。可以一次
join 多个表（传列表）。

## merge\_asof

按**最接近**的键匹配（不要求相等），常用于时间序列，如把每笔交易匹配到最近的行情：

``` python
pd.merge_asof(trades.sort_values("time"), quotes.sort_values("time"),
              on="time", by="symbol", tolerance=pd.Timedelta("1s"))
```

两个表都必须按键排序。

## 性能

  - 合并前只保留需要的列，减小数据量；
  - 连接键用整数或 `category` 比长字符串快；
  - 大表与小表合并，让大表在左边（`left`）；
  - 键已是索引时，`join` / `merge(left_index=True, ...)` 更快。

## 与 SQL 对照

| SQL                           | pandas                                       |
| ----------------------------- | -------------------------------------------- |
| `A INNER JOIN B ON A.k = B.k` | `A.merge(B, on="k")`                         |
| `A LEFT JOIN B ON ...`        | `A.merge(B, on="k", how="left")`             |
| `WHERE B.k IS NULL`（反连接）      | `how="left", indicator=True` 后筛选 `left_only` |
| `UNION ALL`                   | `pd.concat`                                  |

在数据库中做 JOIN 往往更高效，只把结果读入 pandas，见 [读写数据库
SQL](0914_Pandas_UseCase_IO_SQL.md)。

## Reference

  - [pandas.DataFrame.merge](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.merge.html)
  - [Merge, join, concatenate and
    compare](https://pandas.pydata.org/docs/user_guide/merging.html)

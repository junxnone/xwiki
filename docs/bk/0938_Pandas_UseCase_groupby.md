-----

| Title     | Pandas UseCase groupby                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:12:20Z`                               |
| Updated @ | `2026-12-17T10:12:20Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/938) |

-----

# groupby

`groupby` 实现「**拆分 → 应用 →
合并**」（split-apply-combine）：按某些列把数据分成若干组，对每组独立计算，再把结果合并。它是
pandas 数据分析的核心，对应 SQL 的 `GROUP BY`。

## 基本用法

``` python
import pandas as pd

df = pd.DataFrame({
    "city":  ["BJ", "BJ", "SH", "SH", "SH"],
    "level": ["A", "B", "A", "A", "B"],
    "sales": [10, 20, 30, 40, 50],
    "qty":   [1, 2, 3, 4, 5],
})

df.groupby("city")["sales"].sum()
# city
# BJ    30
# SH   120
```

三个步骤的对应关系：

| 步骤 | 代码                   | 说明                      |
| -- | -------------------- | ----------------------- |
| 拆分 | `df.groupby("city")` | 得到 `GroupBy` 对象，此时并没有计算 |
| 应用 | `["sales"].sum()`    | 对每组执行聚合 / 变换 / 过滤       |
| 合并 | 自动                   | 结果拼回 Series / DataFrame |

## 常用聚合

``` python
g = df.groupby("city")
g.size()                     # 每组行数（含 NaN）
g["sales"].count()           # 每组非空个数
g["sales"].sum()
g["sales"].mean()
g["sales"].max()
g[["sales", "qty"]].sum()    # 多列
g.agg("sum")                 # 对所有数值列
g["sales"].nunique()         # 组内不同值个数
g["sales"].first()           # 每组第一条 / last()
```

多种函数同时聚合、按列指定不同函数见 [agg
多聚合](0939_Pandas_UseCase_agg.md)；把聚合结果广播回每一行、或过滤整组，见
[transform 与 filter](0940_Pandas_UseCase_transform_filter.md)。

## 多个分组键

``` python
df.groupby(["city", "level"])["sales"].sum()
# city  level
# BJ    A        10
#       B        20
# SH    A        70
#       B        50
```

结果带 MultiIndex，可以用 `unstack` 摊成宽表，或 `reset_index` 变回普通列，见 [stack 与
unstack](0935_Pandas_UseCase_stack_unstack.md)、[MultiIndex](0920_Pandas_UseCase_MultiIndex.md)：

``` python
df.groupby(["city", "level"])["sales"].sum().unstack(fill_value=0)
df.groupby(["city", "level"], as_index=False)["sales"].sum()    # 直接得到普通 DataFrame
```

## 关键参数

| 参数               | 说明                     |
| ---------------- | ---------------------- |
| `as_index=False` | 分组键保留为普通列，不作为索引        |
| `sort=False`     | 不按分组键排序，速度略快，保持首次出现的顺序 |
| `dropna=False`   | 保留键为 NaN 的分组（默认丢弃）     |
| `observed=True`  | 分类型的键只统计实际出现的类别        |

**默认会丢弃键为 NaN 的行**，这是「总数对不上」的常见原因，需要保留时 `dropna=False`。缺失值见
[缺失值与特殊值](0187_Pandas_UseCase_SpecialValue.md)。

## 按其他方式分组

``` python
df.groupby(df["sales"] > 25)["qty"].sum()              # 按布尔条件
df.groupby(pd.cut(df["sales"], [0, 20, 40, 60]))["qty"].sum()    # 按分箱，见分箱 cut qcut
df.groupby(df["city"].str.lower())["sales"].sum()      # 按处理后的值
df.groupby(lambda i: i % 2)["sales"].sum()             # 按索引函数
df.groupby(pd.Grouper(key="date", freq="M"))["sales"].sum()   # 按时间，见 resample
```

分箱见 [分箱 cut qcut](0924_Pandas_UseCase_cut_qcut.md)，按时间分组等价于
[resample](0944_Pandas_TimeSeries_resample.md)。

## 遍历与取单组

``` python
for name, group in df.groupby("city"):
    print(name, len(group))

df.groupby("city").get_group("BJ")
df.groupby("city").groups           # {分组键: 行索引列表}
df.groupby("city").ngroup()         # 每行所属组的编号
df.groupby("city").cumcount()       # 组内序号
```

## 组内排序与取前 N

``` python
df.sort_values("sales", ascending=False).groupby("city").head(2)   # 每组前 2
df.groupby("city")["sales"].nlargest(2)
df.groupby("city")["sales"].rank(ascending=False)
```

见 [nlargest 与 nsmallest](0925_Pandas_UseCase_nlargest.md) 与
[rank](0926_Pandas_UseCase_rank.md)。

## 性能与常见坑

| 问题                          | 建议                                                          |
| --------------------------- | ----------------------------------------------------------- |
| 对 `apply` 里写 Python 函数很慢    | 优先用内置聚合（`sum`、`mean`）或 `agg` / `transform`                  |
| 分组键是字符串，数据量大                | 转 `category`，速度和内存都更好，见 [dtype 与类型系统](0909_Pandas_dtype.md) |
| 结果是 Series，想要 DataFrame     | `as_index=False` 或 `.reset_index()`                         |
| 求均值时每组里有 NaN                | 默认 `skipna=True`，NaN 不参与；`count` 与 `size` 的差别就在于此           |
| 用 `groupby().apply` 后多了一层索引 | `group_keys=False`                                          |

## 与 SQL 对照

| SQL                                            | pandas                                     |
| ---------------------------------------------- | ------------------------------------------ |
| `SELECT city, SUM(sales) FROM t GROUP BY city` | `df.groupby("city")["sales"].sum()`        |
| `HAVING SUM(sales) > 100`                      | `.sum().loc[lambda s: s > 100]` 或 `filter` |
| `COUNT(DISTINCT x)`                            | `.nunique()`                               |
| `ORDER BY ... LIMIT`                           | `.sort_values().head()`                    |

## Reference

  - [Group by:
    split-apply-combine](https://pandas.pydata.org/docs/user_guide/groupby.html)
  - [DataFrame.groupby](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.groupby.html)

-----

| Title     | Pandas UseCase stack\_unstack                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:08:06Z`                               |
| Updated @ | `2026-12-17T10:08:06Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/935) |

-----

# stack 与 unstack

`stack` 和 `unstack` 在**列索引**与**行索引**之间移动层级：`stack` 把列「压」进行索引（宽 →
长），`unstack` 把行索引的某一层「摊」成列（长 → 宽）。它们是多级索引的基本变形工具，也是 `groupby`
多键聚合后常用的整理步骤。多级索引见
[MultiIndex](0920_Pandas_UseCase_MultiIndex.md)。

## unstack：行索引 → 列

``` python
import pandas as pd

df = pd.DataFrame({
    "year": [2023, 2023, 2024, 2024],
    "city": ["BJ", "SH", "BJ", "SH"],
    "sales": [100, 80, 120, 90],
})

s = df.set_index(["year", "city"])["sales"]     # 带两层行索引的 Series
s.unstack()                                     # 默认拆最内层 (city)
# city    BJ  SH
# year
# 2023   100  80
# 2024   120  90

s.unstack("year")                               # 按层名拆
s.unstack(level=0)                              # 按层位置拆
```

对 `groupby` 的结果尤其常用：

``` python
df.groupby(["year", "city"])["sales"].sum().unstack(fill_value=0)
```

| 参数           | 说明                  |
| ------------ | ------------------- |
| `level`      | 要拆的行索引层级，默认最后一层     |
| `fill_value` | 对不出现的组合补什么值（默认 NaN） |

某组合不存在时，`unstack` 会补 NaN，所以整数结果会变成浮点，可用 `fill_value=0` 保持整数，见 [dtype
与类型系统](0909_Pandas_dtype.md)。

## stack：列 → 行索引

``` python
wide = s.unstack()
wide.stack()                  # 回到带两层行索引的 Series
# year  city
# 2023  BJ      100
#       SH       80
# 2024  BJ      120
#       SH       90
```

``` python
wide.stack().reset_index(name="sales")      # 整理成普通长表
```

`stack` 默认**丢弃 NaN**，如果要保留空组合，在 pandas 2.1+ 使用
`future_stack=True`（新实现行为）或在旧版本中 `dropna=False`。

## 多层列

``` python
res = df.groupby("city").agg({"sales": ["sum", "mean"]})   # 列是 MultiIndex
res.stack(level=0)           # 把第一层列（sales）压进行索引
res.stack(level=-1)          # 把 sum / mean 压进行索引
```

`level` 指定压哪一层，行为与 `unstack` 对称。

## 与 pivot / melt 的关系

| 操作    | 借助                                  | 备注                            |
| ----- | ----------------------------------- | ----------------------------- |
| 长 → 宽 | `pivot` / `pivot_table` / `unstack` | `pivot` 自动选择列，`unstack` 依赖行索引 |
| 宽 → 长 | `melt` / `stack`                    | `melt` 用普通列，`stack` 用索引       |

三者等价关系：

``` python
# 以下三者得到同样的宽表
df.pivot(index="year", columns="city", values="sales")
df.set_index(["year", "city"])["sales"].unstack()
df.groupby(["year", "city"])["sales"].sum().unstack()
```

详见 [pivot 与 pivot\_table](0933_Pandas_UseCase_pivot.md) 和
[melt](0934_Pandas_UseCase_melt.md)。

## 使用建议

  - 数据已经带有合适的多级索引，用 `stack` / `unstack` 最简洁；
  - 数据是普通列，用 `pivot` / `melt` 更直观，不必先 `set_index`；
  - 分析时用宽表便于阅读和矩阵计算；存储、绘图、建模前整理回长表。

## 常见问题

| 现象                                                             | 处理                                                                              |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `ValueError: Index contains duplicate entries, cannot reshape` | 要拆的层级组合有重复；先聚合（`groupby().sum()`）再 `unstack`                                    |
| `unstack` 后出现大量 NaN                                            | 有些组合不存在；`fill_value` 或接受 NaN                                                    |
| 结果列还是 MultiIndex                                               | `res.columns = res.columns.droplevel(0)` 或 `["_".join(c) for c in res.columns]` |
| `stack` 后少了行                                                   | NaN 被丢弃，保留请用 `future_stack=True`（2.1+）                                          |

## 在 NumPy 里的对应

NumPy 的 `reshape` / `transpose` 做的是纯数值的形状变换，不带标签，见 [shape 与
reshape](0896_Tools_Numpy_Reshape.md)。`stack` / `unstack`
同时处理**标签**，所以不能简单当作 `reshape`。

## Reference

  - [DataFrame.stack](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.stack.html)
  - [DataFrame.unstack](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.unstack.html)
  - [Reshaping and pivot
    tables](https://pandas.pydata.org/docs/user_guide/reshaping.html)

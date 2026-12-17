-----

| Title     | Pandas UseCase pivot                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:08:02Z`                               |
| Updated @ | `2026-12-17T10:08:02Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/933) |

-----

# pivot 与 pivot\_table

透视（pivot）把「长表」里某一列的取值变成新的列名，形成「宽表」，常用于做交叉汇总。`pivot`
只做**重排**，要求行列组合唯一；`pivot_table`
在重排的同时做**聚合**，能处理重复。反向操作见
[melt](0934_Pandas_UseCase_melt.md)。

## 长表与宽表

``` python
import pandas as pd

df = pd.DataFrame({
    "date": ["01-01", "01-01", "01-02", "01-02", "01-02"],
    "city": ["BJ", "SH", "BJ", "SH", "SH"],
    "sales": [10, 20, 30, 40, 5],
})
```

| 形态       | 特点                         |
| -------- | -------------------------- |
| 长表（tidy） | 每行一个观测，适合存储、`groupby` 与绘图库 |
| 宽表       | 每个类别一列，适合阅读、做矩阵运算、导出报表     |

## pivot

``` python
df2 = df.drop(index=4)       # 去掉重复组合 (01-02, SH)
df2.pivot(index="date", columns="city", values="sales")
# city     BJ    SH
# date
# 01-01  10.0  20.0
# 01-02  30.0  40.0
```

| 参数        | 说明           |
| --------- | ------------ |
| `index`   | 作为行的列        |
| `columns` | 取值变成列名的列     |
| `values`  | 填充单元格的列（可多个） |

**行列组合必须唯一**，否则报 `ValueError: Index contains duplicate entries, cannot
reshape`。原数据有重复（如上面的 `01-02, SH` 有两条）时用 `pivot_table`。

## pivot\_table

``` python
df.pivot_table(index="date", columns="city", values="sales", aggfunc="sum")
# city     BJ    SH
# date
# 01-01  10.0  20.0
# 01-02  30.0  45.0       # 40 + 5
```

| 参数              | 说明                                                                               |
| --------------- | -------------------------------------------------------------------------------- |
| `aggfunc`       | 聚合函数，默认 `mean`；可用 `sum`、`count`、`max`、列表 `["sum", "mean"]`、字典 `{"sales": "sum"}` |
| `fill_value`    | 组合不存在时的填充值（默认 NaN）                                                               |
| `margins=True`  | 增加合计行 / 列，名字用 `margins_name` 指定                                                  |
| `observed=True` | 分类列只显示实际出现的类别                                                                    |
| `dropna`        | 是否删除全为 NaN 的列                                                                    |

``` python
df.pivot_table(index="date", columns="city", values="sales",
               aggfunc=["sum", "count"], fill_value=0, margins=True, margins_name="合计")
```

多个 `aggfunc` 或多个 `values` 时，列会成为 MultiIndex，见
[MultiIndex](0920_Pandas_UseCase_MultiIndex.md)。

### 多个行 / 列维度

``` python
df.pivot_table(index=["date", "region"], columns="city", values="sales", aggfunc="sum")
```

## pivot\_table 与 groupby

`pivot_table` 等价于「`groupby` 聚合后再 `unstack`」：

``` python
df.groupby(["date", "city"])["sales"].sum().unstack("city", fill_value=0)
```

`unstack` 的详细说明见 [stack 与
unstack](0935_Pandas_UseCase_stack_unstack.md)。需要同时按多个函数聚合、或对结果做进一步处理时，直接用
`groupby` 更灵活。

## crosstab

只统计频数 / 占比的交叉表，`crosstab` 更简便：

``` python
pd.crosstab(df["date"], df["city"])                           # 计数
pd.crosstab(df["date"], df["city"], values=df["sales"], aggfunc="sum")
pd.crosstab(df["date"], df["city"], normalize="index")        # 行占比
```

## 整理透视结果

``` python
pt = df.pivot_table(index="date", columns="city", values="sales", aggfunc="sum")
pt.columns.name = None             # 去掉「city」这个列标题名
pt = pt.reset_index()              # 把行索引变回普通列，方便导出，见 set_index 与 reset_index
pt.columns = [str(c) for c in pt.columns]
```

索引的还原见 [set\_index 与 reset\_index](0919_Pandas_UseCase_set_index.md)。

## 常见问题

| 现象                                 | 处理                                                            |
| ---------------------------------- | ------------------------------------------------------------- |
| `Index contains duplicate entries` | 改用 `pivot_table` 并指定 `aggfunc`                                |
| 数据量大时很慢、列太多                        | 先筛选 / 分箱（[分箱 cut qcut](0924_Pandas_UseCase_cut_qcut.md)）降低类别数 |
| 缺失组合显示 NaN                         | `fill_value=0`                                                |
| 默认求均值，结果不对                         | `pivot_table` 默认 `aggfunc="mean"`，求和要显式写 `"sum"`              |
| 想要百分比                              | 透视后 `pt.div(pt.sum(axis=1), axis=0)`                          |

## 使用场景

  - 月度 × 地区的销售汇总表；
  - 用户 × 商品的评分矩阵；
  - 为热力图准备数据：`pt` 直接给 seaborn 的 `heatmap`，见 [Pandas
    可视化](0189_Pandas_Visualization.md)。

## Reference

  - [DataFrame.pivot](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.pivot.html)
  - [DataFrame.pivot\_table](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.pivot_table.html)
  - [Reshaping and pivot
    tables](https://pandas.pydata.org/docs/user_guide/reshaping.html)

-----

| Title     | Pandas UseCase crosstab                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:12:26Z`                               |
| Updated @ | `2026-12-17T10:27:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/941) |

-----

# crosstab

`pd.crosstab`
统计两个（或多个）分类变量的**交叉频数表**，也叫列联表。回答「各城市各等级各有多少人」「性别与是否购买之间是否有关联」这类问题。与
`pivot_table` 功能重叠，但专为频数和占比设计，写法更简洁。

## 基本用法

``` python
import pandas as pd

df = pd.DataFrame({
    "city":  ["BJ", "BJ", "SH", "SH", "SH", "GZ"],
    "level": ["A", "B", "A", "A", "B", "B"],
    "sales": [10, 20, 30, 40, 50, 60],
})

pd.crosstab(df["city"], df["level"])
# level  A  B
# city
# BJ     1  1
# GZ     0  1
# SH     2  1
```

第一个参数是**行**变量，第二个是**列**变量，默认统计每个组合的出现次数。

## 汇总与占比

``` python
pd.crosstab(df["city"], df["level"], margins=True, margins_name="合计")   # 增加合计行列
pd.crosstab(df["city"], df["level"], normalize="all")      # 占总体的比例
pd.crosstab(df["city"], df["level"], normalize="index")    # 每行合计为 1（行内占比）
pd.crosstab(df["city"], df["level"], normalize="columns")  # 每列合计为 1
```

| normalize   | 含义    | 回答的问题       |
| ----------- | ----- | ----------- |
| `"all"`     | 除以总数  | 每个组合占全部多少   |
| `"index"`   | 除以行合计 | 每个城市里，各等级占比 |
| `"columns"` | 除以列合计 | 每个等级里，各城市占比 |

转成百分数显示：

``` python
(pd.crosstab(df["city"], df["level"], normalize="index") * 100).round(1)
```

## 对数值做聚合

``` python
pd.crosstab(df["city"], df["level"], values=df["sales"], aggfunc="sum")
pd.crosstab(df["city"], df["level"], values=df["sales"], aggfunc="mean")
```

指定 `values` 必须同时指定 `aggfunc`。此时它与 `pivot_table` 等价：

``` python
df.pivot_table(index="city", columns="level", values="sales", aggfunc="sum")
```

pivot\_table 见 [pivot 与 pivot\_table](0933_Pandas_UseCase_pivot.md)。

## 多个行 / 列变量

``` python
pd.crosstab([df["city"], df["level"]], df["sales"] > 25, rownames=["城市", "等级"], colnames=["是否>25"])
```

传列表就会得到 MultiIndex，见 [MultiIndex](0920_Pandas_UseCase_MultiIndex.md)。

## 与数据处理搭配

### 先分箱再交叉

``` python
age_group = pd.cut(df_users["age"], [0, 18, 35, 60, 120], labels=["<18", "18-35", "35-60", "60+"])
pd.crosstab(age_group, df_users["bought"], normalize="index")
```

分箱见 [分箱 cut qcut](0924_Pandas_UseCase_cut_qcut.md)。

### 作为 groupby 的快捷方式

``` python
pd.crosstab(df["city"], df["level"])
df.groupby(["city", "level"]).size().unstack(fill_value=0)      # 等价，见 stack 与 unstack
```

计数时 `crosstab` 更简洁；复杂聚合更适合 `groupby`，见
[groupby](0938_Pandas_UseCase_groupby.md)。

## 独立性检验（卡方）

交叉表是卡方检验的输入，检验两个分类变量是否独立：

``` python
from scipy.stats import chi2_contingency

table = pd.crosstab(df_users["gender"], df_users["bought"])
chi2, p, dof, expected = chi2_contingency(table)
```

其中：`chi2` 为卡方统计量；`p` 为 p 值，小于显著性水平（如 0.05）时认为两变量不独立；`dof`
为自由度；`expected` 为独立假设下的期望频数。使用的 SciPy 函数见 [SciPy
stats](0950_Tools_SciPy_stats.md)。

## 与 value\_counts 的关系

| 需求             | 工具                                                                    |
| -------------- | --------------------------------------------------------------------- |
| 一个变量的频数        | `value_counts`，见 [value\_counts](0916_Pandas_UseCase_value_counts.md) |
| 两个变量的交叉频数      | `crosstab`                                                            |
| 多个变量组合的频数（长格式） | `df.value_counts(["a", "b"])`                                         |

## 注意

  - `crosstab` 的输入是 Series / 数组，不是列名，需要写成 `df["col"]`；
  - 默认缺失值被忽略（`dropna=True`）；要统计缺失类别，先 `fillna("缺失")`，见 [fillna 与
    dropna](0927_Pandas_UseCase_fillna_dropna.md)；
  - 组合不存在时单元格为 0（频数模式），而 `pivot_table` 默认是 NaN；
  - 类别过多时表格难以阅读，先合并低频类别。

## Reference

  - [pandas.crosstab](https://pandas.pydata.org/docs/reference/api/pandas.crosstab.html)
  - [scipy.stats.chi2\_contingency](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.chi2_contingency.html)

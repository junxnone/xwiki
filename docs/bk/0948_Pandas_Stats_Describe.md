-----

| Title     | Pandas Stats Describe                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:12:40Z`                               |
| Updated @ | `2026-12-17T10:12:40Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/948) |

-----

# 描述统计

描述统计用少数几个数字概括一批数据的**位置、离散程度和形状**。拿到数据后，先用它回答「数据大概长什么样」，再决定后续分析。快速查看见
[head tail info
describe](0915_Pandas_UseCase_HeadInfoDescribe.md)，本文关注各指标的含义与选择。

## 集中趋势

| 指标   | 函数                              | 特点             |
| ---- | ------------------------------- | -------------- |
| 均值   | `mean()`                        | 用到所有数据，易受极端值影响 |
| 中位数  | `median()`                      | 稳健，不受极端值影响     |
| 众数   | `mode()`                        | 适合类别数据，可能不唯一   |
| 截尾均值 | `scipy.stats.trim_mean(s, 0.1)` | 去掉两端 10% 再求均值  |

``` python
import pandas as pd

s = pd.Series([1, 2, 2, 3, 4, 100])
s.mean()      # 18.67
s.median()    # 2.5
s.mode()      # 2
```

均值与中位数差距大，往往说明分布有偏或存在异常值，见 [异常值处理](0929_Pandas_UseCase_Outliers.md)。

## 离散程度

| 指标     | 函数                              | 说明                 |
| ------ | ------------------------------- | ------------------ |
| 极差     | `s.max() - s.min()`             | 只看两端               |
| 方差     | `var()`                         | 离均值的平方平均           |
| 标准差    | `std()`                         | 方差的平方根，与数据同单位      |
| 四分位距   | `quantile(.75) - quantile(.25)` | 中间 50% 的跨度，稳健      |
| 变异系数   | `std() / mean()`                | 无量纲，用于比较不同量级数据的离散度 |
| 平均绝对偏差 | `(s - s.mean()).abs().mean()`   |                    |

样本方差与标准差的公式：

$$ s^2 = \\frac{1}{n-1}\\sum\_{i=1}^{n}(x\_i-\\bar{x})^2, \\qquad s =
\\sqrt{s^2} $$

其中：$n$ 为样本个数；$x\_i$ 为第 $i$ 个观测值；$\\bar{x}$ 为样本均值；$s^2$ 为样本方差；$s$
为样本标准差。分母用 $n-1$（贝塞尔校正，`ddof=1`）得到总体方差的无偏估计。**pandas 默认
`ddof=1`，NumPy 默认 `ddof=0`**，同一数据两者结果不同，见 [聚合与
axis](0901_Tools_Numpy_Aggregation.md)。

## 分布形状

``` python
s.skew()       # 偏度：>0 右偏（长尾在右），<0 左偏
s.kurt()       # 超额峰度：>0 比正态更尖、尾更重
```

偏度的定义是：

$$ \\text{skew} =
\\frac{1}{n}\\sum\_{i=1}^{n}\\left(\\frac{x\_i-\\bar{x}}{s}\\right)^3 $$

其中：$x\_i$、$\\bar{x}$、$s$、$n$ 含义同上；三次方保留了偏离方向，正值表示右侧长尾。

偏度很大的数据（收入、访问量）通常做 `np.log1p` 变换后再分析。

## 分位数

``` python
s.quantile(0.5)                              # 中位数
s.quantile([0.05, 0.25, 0.5, 0.75, 0.95])
s.describe(percentiles=[.05, .5, .95])
```

分位数对异常值不敏感，常用来描述长尾数据（接口响应时间用 P95、P99，而不是均值）。

## 汇总一张表

``` python
def summary(s):
    return pd.Series({
        "count": s.count(), "missing": s.isna().sum(),
        "mean": s.mean(), "std": s.std(),
        "min": s.min(), "p25": s.quantile(.25), "median": s.median(),
        "p75": s.quantile(.75), "max": s.max(),
        "skew": s.skew(), "kurt": s.kurt(),
    })

df.select_dtypes("number").apply(summary).T
```

## 分组描述

``` python
df.groupby("city")["sales"].describe()
df.groupby("city")["sales"].agg(["count", "mean", "median", "std"])
```

分组统计见 [groupby](0938_Pandas_UseCase_groupby.md) 与 [agg
多聚合](0939_Pandas_UseCase_agg.md)。

## 类别数据

``` python
df["city"].value_counts(normalize=True)     # 频数与占比
df["city"].nunique()
df["city"].mode()
```

见 [value\_counts](0916_Pandas_UseCase_value_counts.md)。

## 指标选择

| 数据特点       | 推荐指标                                                                  |
| ---------- | --------------------------------------------------------------------- |
| 近似对称、无极端值  | 均值 + 标准差                                                              |
| 有偏、有极端值    | 中位数 + 四分位距（或分位数）                                                      |
| 类别         | 频数、占比、众数                                                              |
| 比较不同量纲的离散度 | 变异系数                                                                  |
| 时间序列       | 滚动均值、滚动标准差，见 [rolling 与 expanding](0945_Pandas_TimeSeries_rolling.md) |

## 加权统计

pandas 没有内置加权均值，可以用 NumPy：

``` python
import numpy as np
np.average(df["score"], weights=df["weight"])
```

## 常见问题

| 现象                                      | 处理                                                         |
| --------------------------------------- | ---------------------------------------------------------- |
| 均值算出来是 NaN                              | 数据中有 NaN；pandas 默认跳过，NumPy 的 `np.mean` 不会（改用 `np.nanmean`） |
| `std` 与 Excel / NumPy 结果不同              | `ddof` 不同，Excel 的 `STDEV.S` 是样本标准差（同 pandas）               |
| 对类别列用 `describe` 得到的是 `unique/top/freq` | 正常，`include="all"` 可同时显示                                   |
| 极端值把均值带偏                                | 用中位数，或截尾 / 缩尾后再统计                                          |

## Reference

  - [Computational tools: Descriptive
    statistics](https://pandas.pydata.org/docs/user_guide/basics.html#descriptive-statistics)
  - [scipy.stats.describe](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.describe.html)

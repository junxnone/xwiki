-----

| Title     | Pandas Stats corr                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:12:42Z`                               |
| Updated @ | `2026-12-17T10:12:42Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/949) |

-----

# 相关性 corr

相关性衡量两个变量**一起变化的程度**。`DataFrame.corr()`
一次算出所有数值列两两之间的相关系数矩阵，是探索特征关系、筛选建模变量的常用起点。检验显著性、更多统计方法见
[SciPy stats](0950_Tools_SciPy_stats.md)。

## 基本用法

``` python
import pandas as pd
import numpy as np

rng = np.random.default_rng(0)
x = rng.normal(size=200)
df = pd.DataFrame({
    "x": x,
    "y": 2 * x + rng.normal(scale=0.5, size=200),     # 与 x 强正相关
    "z": rng.normal(size=200),                         # 与 x 无关
})

df.corr()                    # 相关矩阵（默认 pearson）
df["x"].corr(df["y"])        # 两列之间
df.corrwith(df["x"])         # 每一列与 x 的相关系数
```

## 三种相关系数

| `method`      | 衡量            | 适用               |
| ------------- | ------------- | ---------------- |
| `pearson`（默认） | **线性**相关      | 连续变量，近似正态，无明显异常值 |
| `spearman`    | **单调**相关（基于秩） | 有序数据、非线性但单调、有异常值 |
| `kendall`     | 一致对占比（基于秩）    | 小样本、有较多并列        |

``` python
df.corr(method="spearman")
```

Pearson 相关系数为：

$$ r =
\\frac{\\sum\_{i}(x\_i-\\bar{x})(y\_i-\\bar{y})}{\\sqrt{\\sum\_{i}(x\_i-\\bar{x})^2},\\sqrt{\\sum\_{i}(y\_i-\\bar{y})^2}}
$$

其中：$x\_i$、$y\_i$ 为第 $i$ 个观测的两个变量值；$\\bar{x}$、$\\bar{y}$ 为各自均值；$r \\in
\[-1, 1\]$。

Spearman 相关系数就是**对秩（名次）做 Pearson 相关**，名次的计算见
[rank](0926_Pandas_UseCase_rank.md)：

``` python
df["x"].rank().corr(df["y"].rank())         # 等价于 method="spearman"
```

## 如何解读

| |r| 范围    | 常见说法      |
| --------- | --------- |
| 0.0 – 0.2 | 极弱 / 几乎无关 |
| 0.2 – 0.4 | 弱相关       |
| 0.4 – 0.6 | 中等        |
| 0.6 – 0.8 | 强相关       |
| 0.8 – 1.0 | 极强        |

这只是经验划分，不同领域标准不同。符号表示方向：正相关同增同减，负相关此消彼长。

## 可视化

相关矩阵配热力图最直观：

``` python
import seaborn as sns
sns.heatmap(df.corr(), annot=True, fmt=".2f", cmap="coolwarm", vmin=-1, vmax=1)
```

或者散点图矩阵：

``` python
pd.plotting.scatter_matrix(df, figsize=(6, 6))
sns.pairplot(df)
```

绘图方法见 [Pandas 可视化](0189_Pandas_Visualization.md)。

## 找出强相关的变量对

``` python
c = df.corr().abs()
upper = c.where(np.triu(np.ones(c.shape), k=1).astype(bool))     # 只取上三角，去掉自身和重复
pairs = upper.stack().sort_values(ascending=False)
pairs[pairs > 0.8]                                                 # 相关性 > 0.8 的变量对
```

用于特征筛选：强相关的特征互为冗余（多重共线性），线性模型中常只保留一个。`stack` 的用法见 [stack 与
unstack](0935_Pandas_UseCase_stack_unstack.md)。

## 缺失值

`corr` 使用**成对删除**（pairwise）：每一对变量只用同时有值的样本，所以不同变量对的样本量可能不同。

``` python
df.corr(min_periods=30)        # 样本不足 30 对时返回 NaN
df.dropna().corr()             # 先整行删除，所有变量对用同一批样本
```

缺失处理见 [fillna 与 dropna](0927_Pandas_UseCase_fillna_dropna.md)。

## 分组相关与滚动相关

``` python
df.groupby("city")[["x", "y"]].corr()                  # 每组一个相关矩阵
df["x"].rolling(30).corr(df["y"])                      # 30 期滚动相关，观察关系随时间变化
```

滚动见 [rolling 与 expanding](0945_Pandas_TimeSeries_rolling.md)。

## 非数值数据

  - **类别 vs 数值**：不能直接 `corr`；可用组均值差、ANOVA，或把类别做 one-hot 后计算；
  - **类别 vs 类别**：用交叉表 + 卡方检验、Cramér's V，见
    [crosstab](0941_Pandas_UseCase_crosstab.md)。

## 注意事项

1.  **相关不等于因果**：冰淇淋销量与溺水人数正相关，因为共同原因是气温；
2.  **Pearson 只反映线性关系**：$y=x^2$（x 对称分布）的 Pearson 相关接近 0，但两者强相关——一定要画图看；
3.  **异常值**会严重扭曲 Pearson 相关，必要时用 Spearman 或先处理异常值，见
    [异常值处理](0929_Pandas_UseCase_Outliers.md)；
4.  **时间序列**中两个趋势序列常有虚假的高相关，先差分去趋势，见 [shift
    与差分](0946_Pandas_TimeSeries_shift_diff.md)；
5.  小样本的相关系数波动大，要结合 p 值或置信区间判断；
6.  **辛普森悖论**：总体上正相关，分组后可能每组都是负相关，分组检查很重要。

## 显著性检验

pandas 不给 p 值，使用 SciPy：

``` python
from scipy.stats import pearsonr, spearmanr
r, p = pearsonr(df["x"], df["y"])
```

其中：`r` 为相关系数；`p` 为原假设「总体相关系数为 0」下的 p 值，越小说明相关越显著。

## Reference

  - [DataFrame.corr](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.corr.html)
  - [DataFrame.corrwith](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.corrwith.html)
  - [Correlation does not imply
    causation](https://en.wikipedia.org/wiki/Correlation_does_not_imply_causation)

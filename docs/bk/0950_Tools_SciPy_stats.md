-----

| Title     | Tools SciPy stats                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:12:44Z`                               |
| Updated @ | `2026-12-17T10:12:44Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/950) |

-----

# SciPy stats

`scipy.stats` 是 Python 中最常用的统计库：提供各种概率分布、假设检验、相关性和描述统计函数。pandas
负责整理和描述数据，需要**推断**（检验差异是否显著、拟合分布）时就交给 SciPy。pandas
端的指标见 [描述统计](0948_Pandas_Stats_Describe.md)、[相关性
corr](0949_Pandas_Stats_corr.md)。

## 安装与导入

``` bash
pip install scipy
```

``` python
from scipy import stats
import numpy as np
import pandas as pd
```

安装包的整体清单见 [数据科学常用包清单](0886_Programing_Python_DataScience_Packages.md)。

## 概率分布

每个分布是一个对象，统一提供下列方法：

| 方法                       | 含义                   |
| ------------------------ | -------------------- |
| `pdf(x)` / `pmf(x)`      | 概率密度 / 质量函数          |
| `cdf(x)`                 | 累积分布函数 $P(X \\le x)$ |
| `sf(x)`                  | 生存函数 $1-\\text{cdf}$ |
| `ppf(q)`                 | 分位点函数（`cdf` 的反函数）    |
| `rvs(size=n)`            | 随机采样                 |
| `mean()` `std()` `var()` | 理论矩                  |
| `fit(data)`              | 用数据估计参数（连续分布）        |

``` python
norm = stats.norm(loc=0, scale=1)
norm.cdf(1.96)          # 0.975
norm.ppf(0.975)         # 1.96，95% 双侧临界值
norm.rvs(size=5, random_state=0)

stats.binom(n=10, p=0.3).pmf(3)         # 10 次试验恰好成功 3 次的概率
stats.poisson(mu=4).cdf(2)
stats.t(df=10).ppf(0.975)
```

随机数的生成还可以用 NumPy，见 [随机数 random](0903_Tools_Numpy_Random.md)。

### 拟合分布

``` python
data = stats.norm.rvs(loc=5, scale=2, size=1000, random_state=0)
mu, sigma = stats.norm.fit(data)       # 估计均值和标准差
```

## 假设检验

检验的通用步骤：提出原假设 $H\_0$ → 计算统计量与 p 值 → 若 p 值小于显著性水平 $\\alpha$（常用 0.05）则拒绝
$H\_0$。

**p 值**是「假设 $H\_0$ 成立时，观察到当前或更极端结果的概率」，它**不是** $H\_0$ 为真的概率。

| 问题             | 函数                                      | 前提                    |
| -------------- | --------------------------------------- | --------------------- |
| 样本均值是否等于某值     | `ttest_1samp(x, popmean)`               | 近似正态                  |
| 两组均值是否不同（独立样本） | `ttest_ind(a, b, equal_var=False)`      | 近似正态；Welch 版本不要求方差相等  |
| 配对样本（前后对比）     | `ttest_rel(a, b)`                       | 差值近似正态                |
| 两组分布是否不同（非参数）  | `mannwhitneyu(a, b)`                    | 无需正态                  |
| 配对的非参数版本       | `wilcoxon(a, b)`                        |                       |
| 三组及以上均值是否有差异   | `f_oneway(a, b, c)`                     | 近似正态、方差齐              |
| 多组非参数          | `kruskal(a, b, c)`                      |                       |
| 两个分类变量是否独立     | `chi2_contingency(table)`               | 期望频数足够大               |
| 小样本的 2×2 表     | `fisher_exact(table)`                   |                       |
| 是否服从正态         | `shapiro(x)` / `normaltest(x)`          | 样本量 \< 5000 用 shapiro |
| 两样本是否同分布       | `ks_2samp(a, b)`                        |                       |
| 相关系数是否显著       | `pearsonr` / `spearmanr` / `kendalltau` |                       |

### 示例：A/B 测试

``` python
a = df.loc[df["group"] == "A", "revenue"]
b = df.loc[df["group"] == "B", "revenue"]

t, p = stats.ttest_ind(a, b, equal_var=False)
print(f"t={t:.3f}, p={p:.4f}")                  # p < 0.05 认为两组均值差异显著
```

分组取数方法见 [groupby](0938_Pandas_UseCase_groupby.md)。

### 示例：卡方检验

``` python
table = pd.crosstab(df["gender"], df["bought"])
chi2, p, dof, expected = stats.chi2_contingency(table)
```

交叉表见 [crosstab](0941_Pandas_UseCase_crosstab.md)。

### 示例：正态性检验

``` python
stat, p = stats.shapiro(x)       # p > 0.05：没有足够证据否定正态
```

大样本下 p 值对微小偏离也敏感，同时看 Q-Q 图：`stats.probplot(x, plot=plt)`。

## 描述统计

``` python
stats.describe(x)               # 个数、范围、均值、方差、偏度、峰度
stats.zscore(x)                 # 标准化
stats.iqr(x)                    # 四分位距
stats.trim_mean(x, 0.1)         # 截尾均值
stats.mode(x, keepdims=False)
stats.rankdata(x, method="average")      # 排名，对应 pandas 的 rank
stats.sem(x)                    # 标准误
```

## 置信区间

均值的 95% 置信区间：

``` python
m = x.mean()
se = stats.sem(x)
stats.t.interval(0.95, df=len(x) - 1, loc=m, scale=se)
```

公式为：

$$ \\bar{x} \\pm t\_{\\alpha/2,,n-1}\\cdot \\frac{s}{\\sqrt{n}} $$

其中：$\\bar{x}$ 为样本均值；$t\_{\\alpha/2,,n-1}$ 为自由度 $n-1$ 的 t 分布临界值；$s$
为样本标准差；$n$ 为样本量；$s/\\sqrt{n}$ 即标准误。

## 回归

``` python
res = stats.linregress(x, y)
res.slope, res.intercept, res.rvalue, res.pvalue, res.stderr
```

多元回归和更完整的统计报告用 `statsmodels`；机器学习建模用 scikit-learn。

## 使用提示

  - **先画图再检验**：直方图、箱线图、Q-Q 图；
  - 检验有**前提假设**（正态、独立、方差齐），不满足时选非参数检验；
  - 多次检验要做**多重比较校正**（Bonferroni、Benjamini-Hochberg），`statsmodels.stats.multitest.multipletests`；
  - 统计显著 ≠ 实际重要：同时报告**效应量**和置信区间，而不只是 p 值；
  - 样本量很大时，极小的差异也能 p \< 0.05；
  - 缺失值要先处理（`nan_policy="omit"` 参数可跳过），见 [fillna 与
    dropna](0927_Pandas_UseCase_fillna_dropna.md)。

## 常见问题

| 现象                      | 处理                                           |
| ----------------------- | -------------------------------------------- |
| 结果是 `nan`               | 输入含 NaN；`nan_policy="omit"` 或先清洗             |
| `ttest_ind` 与 Excel 不一致 | Excel 默认等方差或 Welch，注意 `equal_var`            |
| `stats.mode` 返回数组形状变化   | 新版本加 `keepdims=False`                        |
| 数据在 DataFrame 里         | 取列再传入：`df["col"].to_numpy()`，pandas 对象也可直接传入 |

## Reference

  - [scipy.stats](https://docs.scipy.org/doc/scipy/reference/stats.html)
  - [SciPy Statistics
    tutorial](https://docs.scipy.org/doc/scipy/tutorial/stats.html)
  - [statsmodels](https://www.statsmodels.org/)

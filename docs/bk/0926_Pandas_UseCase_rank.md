-----

| Title     | Pandas UseCase rank                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:04:17Z`                               |
| Updated @ | `2026-12-17T10:04:17Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/926) |

-----

# rank

`rank` 计算每个值在列中的**名次**。与 `sort_values` 改变行的顺序不同，`rank`
**保持行序不变**，只新增一列名次，适合做「排行榜」「分组内排名」「百分位」。相关的取前
N 名见 [nlargest 与 nsmallest](0925_Pandas_UseCase_nlargest.md)，排序见
[排序](0186_Pandas_UseCase_sort.md)。

## 基本用法

``` python
import pandas as pd

s = pd.Series([88, 95, 70, 95, 60], index=list("abcde"))

s.rank()
# a    3.0
# b    4.5
# c    2.0
# d    4.5
# e    1.0
```

默认是**升序**（最小值名次为 1），并列时取**平均名次**，所以两个 95 都是 4.5（第 4、5 名的平均）。返回浮点数。

## 并列处理：method

| method        | 并列值的名次           | 示例（两个 95） |
| ------------- | ---------------- | --------- |
| `average`（默认） | 平均名次             | 4.5, 4.5  |
| `min`         | 取最小名次（竞赛排名，1224） | 4, 4      |
| `max`         | 取最大名次            | 5, 5      |
| `first`       | 按出现顺序依次排         | 4, 5      |
| `dense`       | 密集排名，名次不跳号（1223） | 3, 3      |

``` python
s.rank(method="min", ascending=False)
# a    3.0
# b    1.0
# c    4.0
# d    1.0
# e    5.0        # 两个并列第 1，下一名是第 3 —— 竞赛式
s.rank(method="dense", ascending=False)
# 两个并列第 1，下一名是第 2
```

常见场景选择：

  - 体育 / 成绩排名（并列后跳号）→ `min`
  - 不允许并列、需要唯一名次 → `first`
  - 等级划分，不想跳号 → `dense`

## 降序与整数名次

``` python
s.rank(ascending=False, method="min").astype(int)
```

`ascending=False` 时最大值是第 1 名。

## 缺失值：na\_option

| na\_option | 行为           |
| ---------- | ------------ |
| `keep`（默认） | NaN 的名次为 NaN |
| `top`      | NaN 排最前      |
| `bottom`   | NaN 排最后      |

## 百分位排名

``` python
s.rank(pct=True)
# 每个值的名次 / 总个数，范围 (0, 1]
```

用于判断「这个值超过了百分之多少的样本」，也能用来做排名归一化。

## DataFrame 与 axis

``` python
df = pd.DataFrame({"math": [90, 80, 70], "eng": [60, 85, 95]})
df.rank(ascending=False)           # 每一列单独排名
df.rank(axis=1, ascending=False)   # 每一行内部排名（比较各科成绩高低）
```

## 分组内排名

``` python
df = pd.DataFrame({
    "city": ["BJ", "BJ", "BJ", "SH", "SH"],
    "sales": [10, 30, 20, 50, 40],
})

df["rank"] = df.groupby("city")["sales"].rank(ascending=False, method="min")
#   city  sales  rank
# 0   BJ     10   3.0
# 1   BJ     30   1.0
# 2   BJ     20   2.0
# 3   SH     50   1.0
# 4   SH     40   2.0
```

在此基础上筛选每组前 N 名：

``` python
df[df["rank"] <= 2]
```

这比分别排序后取 `head` 更直观，也能保留原来的行序。

## 与排序、分箱的关系

| 需求                 | 工具                                                                |
| ------------------ | ----------------------------------------------------------------- |
| 得到一列名次             | `rank`                                                            |
| 按值排列所有行            | `sort_values`                                                     |
| 取前 N 行             | `nlargest` / `head`                                               |
| 按名次分层（前 10%、后 10%） | `rank(pct=True)` 或 [分箱 cut qcut](0924_Pandas_UseCase_cut_qcut.md) |

`qcut(s.rank(method="first"), q=4)` 是处理大量重复值时的常用技巧：先 `rank`
打破并列，再按名次切分，避免分位点重复报错。

## 注意

  - 返回浮点型，需要整数名次要 `astype(int)`（无缺失值时）；
  - 字符串也可以排名（按字典序）；
  - 不同 `method` 对结果影响很大，在文档或代码注释中写明所用口径；
  - `rank` 本身不改变排序，想要「按名次排序」需再 `sort_values("rank")`。

## NumPy 对应

NumPy 没有直接的 `rank`，常用两次 `argsort` 得到名次（无并列处理）：

``` python
import numpy as np
a = np.array([88, 95, 70, 95, 60])
a.argsort().argsort() + 1        # [3 4 2 5 1]，并列按出现顺序
```

SciPy 提供 `scipy.stats.rankdata`，支持与 pandas 相同的并列处理方式。

## Reference

  - [Series.rank](https://pandas.pydata.org/docs/reference/api/pandas.Series.rank.html)
  - [DataFrame.rank](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.rank.html)

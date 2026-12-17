-----

| Title     | Pandas UseCase value\_counts                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:00:50Z`                               |
| Updated @ | `2026-12-17T10:00:50Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/916) |

-----

# value\_counts

`value_counts` 统计 Series 中每个取值出现的次数，按次数从高到低排序，是了解**类别型数据分布**最直接的工具。常与
[head tail info describe](0915_Pandas_UseCase_HeadInfoDescribe.md)
配合，用于数据探索的第一步。

## 基本用法

``` python
import pandas as pd

s = pd.Series(["BJ", "SH", "BJ", "GZ", "SH", "BJ", None])
s.value_counts()
# BJ    3
# SH    2
# GZ    1
# Name: count, dtype: int64
```

返回值是一个以取值为索引、次数为值的 Series，可以继续用索引和切片操作，见
[Series](0184_Pandas_Series.md)。

## 常用参数

| 参数               | 说明        | 示例                               |
| ---------------- | --------- | -------------------------------- |
| `normalize=True` | 返回占比而不是次数 | `s.value_counts(normalize=True)` |
| `dropna=False`   | 把缺失值也计入统计 | `s.value_counts(dropna=False)`   |
| `sort=False`     | 不按次数排序    |                                  |
| `ascending=True` | 升序        |                                  |
| `bins=n`         | 数值分桶后统计   | `df["age"].value_counts(bins=5)` |

``` python
s.value_counts(normalize=True)
# BJ    0.500000
# SH    0.333333
# GZ    0.166667

s.value_counts(dropna=False)     # 多出一行 NaN: 1
```

默认忽略缺失值，因此**各项之和可能小于总行数**；排查缺失时一定加 `dropna=False`，缺失值处理见
[缺失值与特殊值](0187_Pandas_UseCase_SpecialValue.md)。

## 转成 DataFrame

``` python
vc = s.value_counts().rename_axis("city").reset_index(name="n")
#   city  n
# 0   BJ  3
# 1   SH  2
# 2   GZ  1
```

同时看次数和占比：

``` python
n = s.value_counts()
pd.DataFrame({"n": n, "pct": (n / n.sum()).round(3)})
```

## 数值型数据的分布

数值列取值太多，直接统计没有意义，先分桶：

``` python
df["age"].value_counts(bins=[0, 18, 35, 60, 120])
df["age"].value_counts(bins=4, sort=False)
```

需要自定义标签的分桶，使用 `cut` / `qcut`。

## DataFrame 多列组合

DataFrame 也有 `value_counts`（pandas 1.1+），统计列组合出现的次数：

``` python
df.value_counts(["city", "level"])
df.value_counts(["city", "level"], normalize=True)
```

等价于 `df.groupby(["city", "level"]).size().sort_values(ascending=False)`。

## 相关函数

| 需求       | 函数                                       |
| -------- | ---------------------------------------- |
| 不同取值的个数  | `s.nunique()`                            |
| 去重后的取值列表 | `s.unique()`                             |
| 最常见的取值   | `s.mode()` 或 `s.value_counts().idxmax()` |
| 前 N 个最常见 | `s.value_counts().head(N)`               |
| 哪些行是重复的  | `s.duplicated()`                         |
| 交叉统计两列   | `pd.crosstab(df["a"], df["b"])`          |

## 典型场景

### 找出长尾，合并低频类别

``` python
vc = df["city"].value_counts()
rare = vc[vc < 10].index
df["city"] = df["city"].where(~df["city"].isin(rare), "Other")
```

### 检查主键是否唯一

``` python
(df["id"].value_counts() > 1).any()      # True 表示有重复 id
df["id"].is_unique
```

### 验证清洗结果

清洗前后各做一次 `value_counts`，对比大小写、空格带来的「看似不同」的值：

``` python
df["city"].str.strip().str.upper().value_counts()
```

字符串清洗见 [字符串处理](0204_Pandas_UseCase_string.md)。

### 配合可视化

``` python
df["city"].value_counts().plot(kind="bar")
```

绘图见 [Pandas 可视化](0189_Pandas_Visualization.md)。

## 注意

  - 取值是**浮点数**时，因精度问题可能出现看似相同的值被分开统计；
  - 字符串首尾空格、大小写不同会被当作不同的值；
  - 在 pandas 2.0 以前，返回的 Series 名字是原列名，索引名为空；2.0 起索引名为原列名、值列名为 `count`（或
    `proportion`），脚本中依赖列名的代码升级时要注意。

## Reference

  - [Series.value\_counts](https://pandas.pydata.org/docs/reference/api/pandas.Series.value_counts.html)
  - [DataFrame.value\_counts](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.value_counts.html)

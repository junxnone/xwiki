-----

| Title     | Pandas UseCase HeadInfoDescribe                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:00:48Z`                               |
| Updated @ | `2026-12-17T10:00:48Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/915) |

-----

# head tail info describe

拿到一份新数据，第一件事是**快速看一眼**：有多少行列、每列是什么类型、有没有缺失、数值分布如何。本文整理最常用的四个函数。更完整的数据概览用法见
[查看数据概要](0197_Pandas_UseCase_ShowSummaryInfo.md)。

## 示例数据

``` python
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "id": range(1, 11),
    "city": ["BJ", "SH", "BJ", "GZ", "SH", "BJ", "GZ", "SH", "BJ", "GZ"],
    "price": [10.5, 20.0, np.nan, 15.2, 30.1, 12.0, 18.8, np.nan, 22.4, 16.0],
    "date": pd.date_range("2024-01-01", periods=10),
})
```

## head / tail

``` python
df.head()        # 前 5 行
df.head(3)       # 前 3 行
df.tail(3)       # 后 3 行
df.sample(3)     # 随机 3 行，排序过的数据比 head 更能反映全貌
```

`head` 看列名与示例值，`tail` 检查文件末尾是否有汇总行、脏数据。抽样见
[抽样](0203_Pandas_UseCase_sampling.md)。

## shape 与基本属性

``` python
df.shape            # (10, 4)
df.columns          # 列名
df.index            # 索引
df.dtypes           # 每列类型，见 dtype 与类型系统
df.size             # 元素总数
```

## info

输出每列的非空数量、类型和内存占用：

``` python
df.info()
# <class 'pandas.core.frame.DataFrame'>
# RangeIndex: 10 entries, 0 to 9
# Data columns (total 4 columns):
#  #   Column  Non-Null Count  Dtype
# ---  ------  --------------  -----
#  0   id      10 non-null     int64
#  1   city    10 non-null     object
#  2   price   8 non-null      float64
#  3   date    10 non-null     datetime64[ns]
# memory usage: 448.0+ bytes
```

重点看：

  - **Non-Null Count** 小于总行数：该列有缺失值；
  - **Dtype** 是否合理：数字被读成 `object` 说明有脏数据，见 [dtype
    与类型系统](0909_Pandas_dtype.md)；
  - **memory usage** 后带 `+` 表示 `object` 列的内存是估算值，精确值用
    `info(memory_usage="deep")`。

## describe

``` python
df.describe()
#              id      price                 date
# count  10.00000   8.000000                   10
# mean    5.50000  18.125000  2024-01-05 12:00:00
# std     3.02765   6.534...
# min     1.00000  10.500000  2024-01-01 00:00:00
# 25%     3.25000  ...
# 50%     5.50000  ...
# 75%     7.75000  ...
# max    10.00000  30.100000  2024-01-10 00:00:00
```

默认只统计数值列。每一项的含义：

| 指标                | 含义              |
| ----------------- | --------------- |
| `count`           | 非空值个数（不含 NaN）   |
| `mean`            | 平均值             |
| `std`             | 样本标准差           |
| `min` / `max`     | 最小 / 最大值        |
| `25%` `50%` `75%` | 四分位数，`50%` 即中位数 |

### 控制统计范围

``` python
df.describe(include="all")               # 所有列
df.describe(include="object")            # 只看字符串列：count / unique / top / freq
df.describe(percentiles=[.05, .5, .95])  # 自定义分位数
df["price"].describe()                   # 单列
```

对字符串列，`describe` 返回的是
`count`（非空数）、`unique`（不同值个数）、`top`（最常见值）、`freq`（出现次数）。

## 缺失值快速检查

``` python
df.isna().sum()                  # 每列缺失个数
df.isna().mean()                 # 每列缺失比例
df[df["price"].isna()]           # 查看缺失的行
```

缺失值的处理见 [缺失值与特殊值](0187_Pandas_UseCase_SpecialValue.md)。

## 数据体检清单

拿到数据后可以按这个顺序检查：

1.  `df.shape`、`df.head()`、`df.tail()` ——规模与样例；
2.  `df.info()` ——类型与缺失；
3.  `df.describe()` ——数值范围，是否有明显异常（负的年龄、超大的金额）；
4.  `df.describe(include="object")` 与
    [value\_counts](0916_Pandas_UseCase_value_counts.md) ——类别分布；
5.  `df.duplicated().sum()` ——重复行数量。

## 显示设置

输出被截断时调整显示选项：

``` python
pd.set_option("display.max_columns", None)     # 显示所有列
pd.set_option("display.max_rows", 100)
pd.set_option("display.float_format", "{:.2f}".format)
pd.reset_option("all")
```

## Reference

  - [DataFrame.info](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.info.html)
  - [DataFrame.describe](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.describe.html)

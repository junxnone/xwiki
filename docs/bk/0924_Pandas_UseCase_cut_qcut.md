-----

| Title     | Pandas UseCase cut\_qcut                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:04:13Z`                               |
| Updated @ | `2026-12-17T10:04:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/924) |

-----

# 分箱 cut qcut

分箱（binning）把连续数值切成若干区间并打上标签，例如把年龄分成「未成年 / 青年 / 中年 / 老年」，或把成绩分成 ABCD
等级。pandas 提供两个函数：**`cut` 按指定边界分，`qcut` 按分位数分**。

## cut：按区间边界

``` python
import pandas as pd

ages = pd.Series([5, 17, 18, 35, 59, 60, 90])

pd.cut(ages, bins=[0, 18, 60, 120])
# (0, 18], (0, 18], (0, 18], (18, 60], (18, 60], (18, 60], (60, 120]
```

默认区间是**左开右闭**：`(0, 18]`。因此 18 属于第一档，而不是第二档。

| 参数                    | 说明                              |
| --------------------- | ------------------------------- |
| `bins`                | 整数（等宽分成 n 份）或边界列表               |
| `labels`              | 每个区间的名称，数量 = 区间数；`False` 返回区间编号 |
| `right=False`         | 改成左闭右开 `[0, 18)`                |
| `include_lowest=True` | 让最小边界值也被包含在第一个区间里               |
| `ordered=True`        | 结果是有序分类                         |
| `precision`           | 区间标签的小数位数                       |

``` python
pd.cut(ages, bins=[0, 18, 60, 120],
       labels=["少年", "成年", "老年"], right=False)
# 18 → 成年，60 → 老年
```

### 等宽分箱

``` python
pd.cut(ages, bins=3)                  # 把 [min, max] 等宽分成 3 份
pd.cut(ages, bins=3, retbins=True)    # 同时返回边界
```

## qcut：按分位数

每个区间包含**大致相同数量**的样本，区间宽度不等：

``` python
scores = pd.Series(range(1, 101))

pd.qcut(scores, q=4)                                 # 四分位
pd.qcut(scores, q=4, labels=["Q1", "Q2", "Q3", "Q4"])
pd.qcut(scores, q=[0, 0.1, 0.5, 0.9, 1.0])           # 自定义分位点
```

### cut 与 qcut 的对比

|       | `cut`             | `qcut`      |
| ----- | ----------------- | ----------- |
| 切分依据  | 数值边界              | 分位数（样本个数）   |
| 每箱样本数 | 不固定               | 大致相等        |
| 每箱宽度  | 固定或自定义            | 不固定         |
| 适用    | 有业务含义的分段（年龄段、等级线） | 排名、分层抽样、评分卡 |

数据分布严重偏斜时，`cut` 的等宽分箱可能让大多数样本挤进一两个箱；`qcut` 则能让每箱均衡。

### qcut 的重复边界

大量重复值会使分位点相同，报 `ValueError: Bin edges must be unique`：

``` python
pd.qcut(s, q=4, duplicates="drop")    # 合并重复的边界，箱数会减少
```

## 结果是 category 类型

``` python
bins = pd.cut(ages, [0, 18, 60, 120], labels=["少年", "成年", "老年"])
bins.dtype              # category
bins.value_counts()     # 每箱人数，见 value_counts
bins.cat.categories
```

分类类型的概念和转换见 [类型转换 astype](0923_Pandas_UseCase_astype.md)；统计每箱个数见
[value\_counts](0916_Pandas_UseCase_value_counts.md)，它还自带 `bins`
参数做快速分箱。

## 配合分组聚合

``` python
df["age_group"] = pd.cut(df["age"], [0, 18, 35, 60, 120],
                         labels=["<18", "18-35", "35-60", "60+"])
df.groupby("age_group", observed=True)["income"].mean()
```

`observed=True` 只显示实际出现的分组，避免分类类型产生空分组（pandas 未来版本会把默认值改为 `True`）。

## 与 apply / np.select 的比较

自定义分段也可以用 `np.select`：

``` python
import numpy as np
conditions = [ages < 18, ages < 60]
choices = ["少年", "成年"]
np.select(conditions, choices, default="老年")
```

| 方式              | 特点                                                           |
| --------------- | ------------------------------------------------------------ |
| `cut` / `qcut`  | 简洁，结果是有序分类，可直接用于分组                                           |
| `np.select`     | 条件可以不是单一变量的区间，更灵活                                            |
| `apply(lambda)` | 最慢，尽量避免，见 [apply map applymap](0921_Pandas_UseCase_apply.md) |

## 用 pandas 的 IntervalIndex

``` python
iv = pd.IntervalIndex.from_breaks([0, 18, 60, 120])
pd.cut(ages, iv)
```

区间对象支持 `left` / `right` / `mid` / `length` / `overlaps` 等属性与方法。

## 常见问题

| 现象            | 处理                                                   |
| ------------- | ---------------------------------------------------- |
| 边界值落到了意料之外的箱  | 默认左开右闭，用 `right=False` 调整，最小值用 `include_lowest=True` |
| 结果出现 NaN      | 值落在所有边界之外；扩大边界，如 `[-np.inf, 0, 100, np.inf]`         |
| `labels` 数量报错 | 标签数必须等于区间数（边界数 − 1）                                  |
| 排序不符合预期       | 设置 `ordered=True`，按分类顺序排序而不是字符串顺序                    |

## Reference

  - [pandas.cut](https://pandas.pydata.org/docs/reference/api/pandas.cut.html)
  - [pandas.qcut](https://pandas.pydata.org/docs/reference/api/pandas.qcut.html)

-----

| Title     | Pandas UseCase transform\_filter                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:12:24Z`                               |
| Updated @ | `2026-12-17T10:12:24Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/940) |

-----

# transform 与 filter

[agg](0939_Pandas_UseCase_agg.md) 把每组压缩成一行；`transform` 和 `filter`
则**保留原表的行结构**：`transform`
返回与原数据**同样形状**的结果（把组级统计量广播回每一行），`filter`
按组的整体条件**保留或丢弃整组**。基础见 [groupby](0938_Pandas_UseCase_groupby.md)。

## 示例数据

``` python
import pandas as pd

df = pd.DataFrame({
    "city":  ["BJ", "BJ", "SH", "SH", "SH"],
    "sales": [10, 20, 30, 40, 50],
})
```

## transform

### 把组统计值加回每一行

``` python
df["city_mean"] = df.groupby("city")["sales"].transform("mean")
df["share"] = df["sales"] / df.groupby("city")["sales"].transform("sum")
#   city  sales  city_mean  share
# 0   BJ     10       15.0  0.333
# 1   BJ     20       15.0  0.667
# 2   SH     30       40.0  0.250
# 3   SH     40       40.0  0.333
# 4   SH     50       40.0  0.417
```

用 `agg` 得到的是每组一行，要和原表对齐还得 `merge`；`transform`
一步到位，并且**索引与原表一致**，可以直接赋值给新列。

### 组内标准化

``` python
df["z"] = df.groupby("city")["sales"].transform(lambda s: (s - s.mean()) / s.std())
df["rank"] = df.groupby("city")["sales"].transform("rank")
df["cum"] = df.groupby("city")["sales"].transform("cumsum")
```

标准化的公式为：

$$ z = \\frac{x - \\bar{x}\_g}{s\_g} $$

其中：$x$ 为原始值；$\\bar{x}\_g$ 为所在组的均值；$s\_g$ 为所在组的标准差。

### 组内填充缺失值

``` python
df["sales"] = df.groupby("city")["sales"].transform(lambda s: s.fillna(s.median()))
```

用组内中位数而不是全局值填充，更贴合数据实际，见 [fillna 与
dropna](0927_Pandas_UseCase_fillna_dropna.md)。

### transform 要求

函数的输出必须是：

  - **标量**（广播到整组），或
  - **与输入等长**的序列。

否则报错 `ValueError: transform must return a scalar value for each group`
等。

## filter

按组的整体性质保留整组：

``` python
df.groupby("city").filter(lambda g: g["sales"].sum() > 50)       # 保留销售总额 > 50 的城市所有行
df.groupby("city").filter(lambda g: len(g) >= 3)                 # 保留至少 3 条记录的组
df.groupby("city").filter(lambda g: g["sales"].mean() > 20, dropna=False)  # 不满足的行设为 NaN 而不是删除
```

`filter` 的函数返回**单个布尔值**（整组留或走），保留的行**保持原顺序和索引**。

### 用 transform 替代 filter

`filter` 里的 lambda 较慢，可以用 `transform` 构造布尔掩码，速度更快：

``` python
mask = df.groupby("city")["sales"].transform("sum") > 50
df[mask]
```

``` python
df[df.groupby("city")["city"].transform("size") >= 3]       # 等价于 len(g) >= 3
```

## 三者对比

|      | agg    | transform   | filter          |
| ---- | ------ | ----------- | --------------- |
| 输出行数 | 每组 1 行 | 与原表相同       | ≤ 原表（整组保留 / 丢弃） |
| 索引   | 分组键    | 原索引         | 原索引             |
| 函数返回 | 标量     | 标量或等长序列     | 单个布尔            |
| 典型用途 | 汇总表    | 组内占比、标准化、填充 | 剔除样本太少的组        |

## 与 apply 的关系

`apply` 能做以上所有事，但最灵活也最慢，输出形状不固定，容易出现多余的索引层。**优先顺序**：内置聚合 → `agg` /
`transform` / `filter` → `apply`。

``` python
df.groupby("city", group_keys=False).apply(lambda g: g.nlargest(1, "sales"))    # 每组最大的一行
```

## 性能提示

  - 字符串函数名（`"mean"`、`"sum"`、`"rank"`、`"cumsum"`）走向量化 Cython 实现，比 lambda
    快一到两个数量级；
  - 把大表按 `category` 键分组再 `transform`，内存和速度都更好，见 [dtype
    与类型系统](0909_Pandas_dtype.md)；
  - 对需要多个统计量的情形，先 `agg` 一次，再 `merge` / `map` 回原表，比多次 `transform` 更省。

## 典型场景

| 需求         | 写法                                                                                 |
| ---------- | ---------------------------------------------------------------------------------- |
| 每行占本组总数的比例 | `x / x.groupby(g).transform("sum")`                                                |
| 与组均值的偏差    | `x - x.groupby(g).transform("mean")`                                               |
| 每组去掉最高最低值  | 先 `rank`，再筛选                                                                       |
| 保留样本量足够的类别 | `filter` 或 `transform("size")` 掩码                                                  |
| 组内累计 / 滚动  | `transform("cumsum")`，滚动见 [rolling 与 expanding](0945_Pandas_TimeSeries_rolling.md) |

## Reference

  - [Transformation](https://pandas.pydata.org/docs/user_guide/groupby.html#transformation)
  - [Filtration](https://pandas.pydata.org/docs/user_guide/groupby.html#filtration)

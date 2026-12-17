-----

| Title     | Pandas UseCase agg                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:12:22Z`                               |
| Updated @ | `2026-12-17T10:12:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/939) |

-----

# agg 多聚合

`agg`（`aggregate`）在 [groupby](0938_Pandas_UseCase_groupby.md)
之后一次计算多个统计量，或让不同列使用不同的聚合函数。结果每组**只有一行**。

## 示例数据

``` python
import pandas as pd

df = pd.DataFrame({
    "city":  ["BJ", "BJ", "SH", "SH", "SH"],
    "sales": [10, 20, 30, 40, 50],
    "qty":   [1, 2, 3, 4, 5],
})
g = df.groupby("city")
```

## 一种函数

``` python
g["sales"].agg("sum")
g.agg("mean")                 # 对所有数值列
g.agg(["sum", "mean"])        # 多个函数 -> 列变成 MultiIndex
```

## 不同列用不同函数

### 字典

``` python
g.agg({"sales": "sum", "qty": "mean"})
g.agg({"sales": ["sum", "max"], "qty": "mean"})
```

### 命名聚合（推荐）

直接指定**输出列名**，结果是平坦的列，不会产生 MultiIndex：

``` python
g.agg(
    total_sales=("sales", "sum"),
    avg_sales=("sales", "mean"),
    max_qty=("qty", "max"),
    n=("sales", "size"),
)
#       total_sales  avg_sales  max_qty  n
# city
# BJ             30       15.0        2  2
# SH            120       40.0        5  3
```

写法 `新列名=(原列名, 函数)`，可读性最好，也最不容易出错。函数可以是字符串（`"sum"`）、可调用对象（`np.sum`）或
lambda。

## 自定义函数

``` python
g["sales"].agg(lambda s: s.max() - s.min())          # 极差
g["sales"].agg(["min", "max", lambda s: s.quantile(0.9)])
```

多个 lambda 会被都命名为 `<lambda>`，造成重名冲突；改用具名函数或命名聚合：

``` python
def p90(s):
    return s.quantile(0.9)

g.agg(p90=("sales", p90), p50=("sales", "median"))
```

lambda 是 Python 级别的循环，**比内置字符串函数慢得多**，能用内置的就别用 lambda。

## 常用内置聚合名

| 名字                      | 含义                    |
| ----------------------- | --------------------- |
| `sum` `mean` `median`   | 求和 / 均值 / 中位数         |
| `min` `max`             | 最小 / 最大               |
| `std` `var`             | 标准差 / 方差（样本，`ddof=1`） |
| `count`                 | 非空个数                  |
| `size`                  | 行数（含 NaN）             |
| `nunique`               | 不同值个数                 |
| `first` `last`          | 组内第一 / 最后一个           |
| `idxmax` `idxmin`       | 最值所在的索引               |
| `prod`                  | 连乘                    |
| `sem` `skew` `quantile` | 标准误 / 偏度 / 分位数        |

## 整理结果

``` python
res = g.agg({"sales": ["sum", "mean"], "qty": "max"})
res.columns = ["_".join(c) for c in res.columns]       # 展平多级列名
res = res.reset_index()                                 # 分组键变回普通列
```

展平列名见 [MultiIndex](0920_Pandas_UseCase_MultiIndex.md)。

## 不分组的 agg

`agg` 也可以直接用在整张表上：

``` python
df.agg({"sales": ["sum", "mean"], "qty": ["min", "max"]})
df["sales"].agg(["count", "mean", "std", "min", "max"])
df.agg("sum", axis=1)                # 按行聚合，axis 的含义见聚合与 axis
```

`axis` 的概念与 NumPy 相同，见 [聚合与 axis](0901_Tools_Numpy_Aggregation.md)。

## agg 与 transform、apply 的区别

| 方法          | 返回形状     | 典型用途       |
| ----------- | -------- | ---------- |
| `agg`       | 每组一行（降维） | 汇总报表       |
| `transform` | 与原表同样的行数 | 组内标准化、组内填充 |
| `apply`     | 任意       | 灵活但慢，最后手段  |

`transform` 见 [transform 与
filter](0940_Pandas_UseCase_transform_filter.md)，逐元素函数见 [apply map
applymap](0921_Pandas_UseCase_apply.md)。

## 常见问题

| 现象                                                    | 处理                          |
| ----------------------------------------------------- | --------------------------- |
| `SpecificationError: nested renamer is not supported` | 旧版字典嵌套重命名已不支持，改用命名聚合        |
| `Function names must be unique`                       | 多个 lambda 同名，换具名函数          |
| 字符串列被求平均报错                                            | 只选数值列，或 `numeric_only=True` |
| 结果顺序与原数据不同                                            | `groupby(sort=False)`       |

## Reference

  - [DataFrameGroupBy.agg](https://pandas.pydata.org/docs/reference/api/pandas.core.groupby.DataFrameGroupBy.agg.html)
  - [Named
    aggregation](https://pandas.pydata.org/docs/user_guide/groupby.html#named-aggregation)

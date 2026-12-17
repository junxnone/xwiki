-----

| Title     | Tools Numpy Aggregation                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T09:57:31Z`                               |
| Updated @ | `2026-12-17T09:57:31Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/901) |

-----

# 聚合与 axis

聚合（reduction）把一组数压缩成更少的数，如求和、均值、最大值。多维数组的聚合由 **axis** 参数决定沿哪个方向压缩——它也是
pandas `sum(axis=...)`、`apply(axis=...)` 的共同概念。

## 常用聚合函数

| 函数                        | 作用        | 忽略 NaN 版本                 |
| ------------------------- | --------- | ------------------------- |
| `sum`                     | 求和        | `nansum`                  |
| `mean`                    | 均值        | `nanmean`                 |
| `std` / `var`             | 标准差 / 方差  | `nanstd` / `nanvar`       |
| `min` / `max`             | 最小 / 最大   | `nanmin` / `nanmax`       |
| `argmin` / `argmax`       | 最值的位置     | `nanargmin` / `nanargmax` |
| `median`                  | 中位数       | `nanmedian`               |
| `percentile` / `quantile` | 分位数       | `nanpercentile`           |
| `prod`                    | 连乘        | `nanprod`                 |
| `any` / `all`             | 任一 / 全部为真 | —                         |

``` python
import numpy as np

a = np.array([[1, 2, 3],
              [4, 5, 6]])
a.sum()        # 21     不指定 axis：对所有元素聚合
```

## axis 的含义

**axis 指被消除（压缩掉）的那一维。**

``` python
a.sum(axis=0)    # [5 7 9]   沿行方向压缩，得到每一列的和
a.sum(axis=1)    # [ 6 15]   沿列方向压缩，得到每一行的和
```

记忆方法：结果的 shape 就是原 shape 去掉 `axis` 那一项。`(2, 3)` 在 `axis=0` 聚合后为 `(3,)`，在
`axis=1` 聚合后为 `(2,)`。

三维同理：`(2, 3, 4)` 对 `axis=1` 聚合得 `(2, 4)`；也可以传元组 `axis=(0, 2)` 一次压缩多维。

## keepdims

`keepdims=True` 保留被压缩的维度（长度变为
1），便于后续[广播](0899_Tools_Numpy_Broadcasting.md)：

``` python
m = a.mean(axis=1, keepdims=True)    # (2, 1)
a - m                                # 每行减去自己的均值
```

## 累积

``` python
np.cumsum(a, axis=1)     # 沿行累加
np.cumprod(a)            # 展平后累乘
np.diff(a, axis=1)       # 相邻差分
```

## 排序与分位

``` python
np.sort(a, axis=1)             # 每行排序
np.percentile(a, [25, 50, 75]) # 四分位数
np.unique([3, 1, 3, 2], return_counts=True)   # 去重并计数
np.bincount([0, 1, 1, 3])      # 非负整数计数
```

## NaN 处理

含 NaN 时普通聚合返回 NaN，需用 `nan*` 版本：

``` python
x = np.array([1.0, np.nan, 3.0])
x.mean()          # nan
np.nanmean(x)     # 2.0
```

pandas 的聚合默认跳过 NaN（`skipna=True`），这是与 NumPy 的重要区别，见
[缺失值与特殊值](0187_Pandas_UseCase_SpecialValue.md)。

## 与 pandas 的对应

| NumPy            | pandas                  |
| ---------------- | ----------------------- |
| `a.sum(axis=0)`  | `df.sum(axis=0)`（按列聚合）  |
| `a.mean(axis=1)` | `df.mean(axis=1)`（按行聚合） |
| `np.std`（ddof=0） | `Series.std`（ddof=1）    |

> 注意：`np.std` 默认总体标准差（`ddof=0`），pandas 默认样本标准差（`ddof=1`），同样的数据会得到不同结果。

## Reference

  - [Statistics](https://numpy.org/doc/stable/reference/routines.statistics.html)
  - [numpy.sum](https://numpy.org/doc/stable/reference/generated/numpy.sum.html)

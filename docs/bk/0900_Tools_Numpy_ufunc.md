-----

| Title     | Tools Numpy ufunc                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T09:57:29Z`                               |
| Updated @ | `2026-12-17T09:57:29Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/900) |

-----

# 通用函数 ufunc

ufunc（universal function，通用函数）是对 ndarray **逐元素**执行的函数，用 C
实现，支持[广播](0899_Tools_Numpy_Broadcasting.md)和类型转换。`+`、`*`、`np.sin`
等都是 ufunc，它们是 NumPy 速度的来源。

## 常用 ufunc

| 类别 | 函数                                                                |
| -- | ----------------------------------------------------------------- |
| 算术 | `add` `subtract` `multiply` `divide` `floor_divide` `mod` `power` |
| 比较 | `greater` `less` `equal` `not_equal`（对应 `>` `<` `==` `!=`）        |
| 逻辑 | `logical_and` `logical_or` `logical_not`                          |
| 数学 | `sqrt` `exp` `log` `log10` `abs` `sign`                           |
| 三角 | `sin` `cos` `tan` `arcsin` `arctan2`                              |
| 取整 | `floor` `ceil` `round` `trunc`                                    |
| 判定 | `isnan` `isinf` `isfinite`                                        |
| 极值 | `maximum` `minimum`（逐元素，区别于聚合的 `max`）                             |

``` python
import numpy as np

x = np.array([1.0, 4.0, 9.0])
np.sqrt(x)               # [1. 2. 3.]
np.maximum(x, 5)         # [5. 5. 9.]   逐元素比较
np.add(x, 1)             # 等价于 x + 1
```

## 一元与二元

  - 一元：接收一个数组，如 `np.sqrt(x)`；
  - 二元：接收两个数组，如 `np.add(a, b)`，形状按广播规则对齐。

## 输出参数 out 与 where

`out` 把结果写入已有数组，避免分配新内存；`where` 只对满足条件的位置计算：

``` python
a = np.arange(5, dtype=float)
b = np.empty_like(a)
np.sqrt(a, out=b)                        # 结果写入 b
np.divide(1, a, out=np.zeros_like(a), where=a != 0)   # 避免除 0
```

## ufunc 的方法

二元 ufunc 自带几个有用的方法：

| 方法           | 作用      | 示例                                        |
| ------------ | ------- | ----------------------------------------- |
| `reduce`     | 沿轴归约    | `np.add.reduce(a)` 等价于 `a.sum()`          |
| `accumulate` | 累积      | `np.add.accumulate(a)` 等价于 `np.cumsum(a)` |
| `outer`      | 外积      | `np.multiply.outer([1,2,3],[10,20])`      |
| `at`         | 无缓冲就地运算 | `np.add.at(a, idx, 1)` 处理重复下标             |
| `reduceat`   | 按分段归约   | 分段求和                                      |

``` python
a = np.zeros(3)
idx = np.array([0, 0, 2])
a[idx] += 1            # 结果 [1,0,1]：重复下标只加一次
np.add.at(a, idx, 1)   # 结果 [2,0,1]：正确累加
```

## 自定义 ufunc

`np.vectorize` 只是把 Python 函数包装成「看起来像」ufunc，**内部仍是 Python 循环，没有加速**：

``` python
def f(x):
    return x if x > 0 else 0

vf = np.vectorize(f)
vf(np.array([-1, 2, -3]))    # 可用但慢
```

要真正加速，应改写成数组运算，如 `np.maximum(x, 0)`，或使用 numba 的 `@vectorize`。见
[向量化代替循环](0906_Tools_Numpy_Vectorize.md)。

## pandas 中的 ufunc

NumPy 的 ufunc 可以直接作用于 Series / DataFrame，结果保留索引：

``` python
import pandas as pd
s = pd.Series([1, 4, 9], index=list("abc"))
np.sqrt(s)
```

## Reference

  - [Universal functions
    (ufunc)](https://numpy.org/doc/stable/reference/ufuncs.html)

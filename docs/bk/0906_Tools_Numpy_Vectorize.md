-----

| Title     | Tools Numpy Vectorize                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T09:57:40Z`                               |
| Updated @ | `2026-12-17T09:57:40Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/906) |

-----

# 向量化代替循环

NumPy 的速度来自**向量化**：把「逐元素的 Python 循环」换成「对整个数组的一次运算」，循环在 C 层完成。pandas
同理——能用列运算就不要写 `iterrows` / `apply`。

## 一个对比

``` python
import numpy as np

x = np.random.rand(1_000_000)

# Python 循环
def loop(x):
    out = np.empty_like(x)
    for i in range(len(x)):
        out[i] = x[i] ** 2 + 1
    return out

# 向量化
def vec(x):
    return x ** 2 + 1
```

在 Jupyter 里用 `%timeit` 对比（见 [Notebook
基本操作](0887_Tools_Jupyter_Notebook_Basics.md)），向量化版本通常快 **50～100
倍**。

## 为什么快

| 原因           | 说明                                                                   |
| ------------ | -------------------------------------------------------------------- |
| 没有解释器开销      | 每次迭代省去 Python 字节码、类型检查、对象创建                                          |
| 连续内存 + 同质类型  | 可用 SIMD 指令、对 CPU 缓存友好，见 [内存布局与 strides](0905_Tools_Numpy_Strides.md) |
| 调用 BLAS 等优化库 | 矩阵运算底层用高度优化的实现                                                       |

## 常见改写

### 条件分支 → `np.where` / 布尔掩码

``` python
# 循环
for i in range(len(x)):
    y[i] = x[i] if x[i] > 0 else 0

# 向量化
y = np.where(x > 0, x, 0)       # 或 np.maximum(x, 0)
```

### 逐元素累加 → 聚合函数

``` python
total = x.sum()          # 而不是 for 循环 +=
cum = x.cumsum()
```

### 双重循环 → 广播

两两距离、外积等双重循环可以用 [广播](0899_Tools_Numpy_Broadcasting.md) 一次完成：

``` python
D = np.abs(a[:, None] - b[None, :])     # (len(a), len(b))
```

### 滑动窗口 → 卷积 / sliding\_window\_view

``` python
np.convolve(x, np.ones(5) / 5, mode="valid")    # 5 点移动平均
```

### 分类统计 → bincount / unique

``` python
np.bincount(labels, weights=values)             # 按类别求和
```

### 查表 → 花式索引

``` python
table = np.array([10, 20, 30])
table[idx]                                      # idx 是下标数组
```

## 不要用 `np.vectorize` 当加速手段

`np.vectorize` 只是语法糖，内部依旧是 Python 循环，见 [通用函数
ufunc](0900_Tools_Numpy_ufunc.md)。

## 向量化的代价与限制

  - **内存**：向量化会产生中间数组，如 `a * b + c` 至少产生一个临时数组。可用 `out=` 参数、`np.add(a,
    b, out=a)` 或 numexpr 减少。
  - **有依赖的循环**：后一步依赖前一步结果（如递推 `y[i] = a*y[i-1] + x[i]`）难以直接向量化，可用
    `scipy.signal.lfilter`、`np.cumsum` 的变形，或 numba 加速。
  - **可读性**：过度嵌套的广播难以阅读，必要时拆成几步并写注释。

## pandas 中的对应

| 慢                                 | 快                         |
| --------------------------------- | ------------------------- |
| `for _, row in df.iterrows()`     | 直接列运算 `df["a"] + df["b"]` |
| `df.apply(lambda r: ..., axis=1)` | `np.where`、`str` 向量化方法    |
| 逐行 `df.loc[i, "c"] = ...`         | 列级别的整体赋值                  |

pandas 的列本质上是 ndarray，所以列运算同样走 C 层循环；字符串处理见
[字符串处理](0204_Pandas_UseCase_string.md)。

## 何时可以不向量化

数据量小、逻辑复杂且只运行一次时，清晰的循环更重要。先测再优化：用 `%timeit` 或 `cProfile` 确认瓶颈，再动手。

## Reference

  - [NumPy: the absolute
    basics](https://numpy.org/doc/stable/user/absolute_beginners.html)
  - [numba](https://numba.pydata.org/)

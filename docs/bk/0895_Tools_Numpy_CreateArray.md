-----

| Title     | Tools Numpy CreateArray                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T09:57:19Z`                               |
| Updated @ | `2026-12-17T09:57:19Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/895) |

-----

# 创建数组

NumPy 提供多种创建数组的方式：从 Python 序列转换、按规则生成、随机生成、从已有数组派生。dtype 的含义见 [ndarray 与
dtype](0894_Tools_Numpy_ndarray.md)。

## 从序列创建

``` python
import numpy as np

np.array([1, 2, 3])                    # 一维
np.array([[1, 2], [3, 4]])             # 二维
np.array([1, 2, 3], dtype=float)       # 指定类型
np.asarray(lst)                        # 已是 ndarray 时不拷贝
```

`array` 默认**拷贝**数据，`asarray` 在输入已是数组时直接返回原对象。

## 常量数组

``` python
np.zeros((2, 3))            # 全 0
np.ones((2, 3), dtype=int)  # 全 1
np.full((2, 3), 7)          # 全部填 7
np.empty((2, 3))            # 不初始化，内容是随机残留值
np.eye(3)                   # 3x3 单位矩阵
np.diag([1, 2, 3])          # 对角矩阵
```

`empty` 速度最快，但必须在使用前完全赋值。

按已有数组的形状创建：

``` python
np.zeros_like(a)
np.ones_like(a)
np.full_like(a, 9)
```

## 等差与等比序列

``` python
np.arange(0, 10, 2)         # [0 2 4 6 8]       左闭右开，步长
np.linspace(0, 1, 5)        # [0. .25 .5 .75 1.]  闭区间，指定个数
np.logspace(0, 3, 4)        # [1. 10. 100. 1000.] 10 的幂
```

| 函数                           | 指定 | 终点   | 用途       |
| ---------------------------- | -- | ---- | -------- |
| `arange(start, stop, step)`  | 步长 | 不包含  | 整数下标、循环  |
| `linspace(start, stop, num)` | 个数 | 默认包含 | 绘图坐标、采样点 |

> 浮点步长的 `arange` 因舍入误差可能多或少一个元素，需要精确个数时用 `linspace`。

## 网格

``` python
x = np.linspace(0, 1, 3)
y = np.linspace(0, 1, 2)
X, Y = np.meshgrid(x, y)     # 各为 shape (2, 3)
```

用于计算二维函数值、绘制等高线。

## 随机数组

``` python
rng = np.random.default_rng(42)
rng.random((2, 3))                 # [0, 1) 均匀分布
rng.integers(0, 10, size=5)        # 随机整数
rng.normal(0, 1, size=(2, 2))      # 正态分布
```

随机数的完整用法见 [随机数 random](0903_Tools_Numpy_Random.md)。

## 从函数 / 文件创建

``` python
np.fromfunction(lambda i, j: i + j, (3, 3), dtype=int)
np.fromiter(range(5), dtype=int)
np.loadtxt("data.csv", delimiter=",")
np.load("data.npy")
```

文件读写见 [保存与加载 npy npz](0908_Tools_Numpy_IO.md)；表格数据通常用 pandas 读取，见
[读写文件](0188_Pandas_UseCase_IO.md)。

## 拼接创建

``` python
np.concatenate([a, b], axis=0)
np.vstack([a, b])        # 纵向
np.hstack([a, b])        # 横向
np.stack([a, b])         # 新增一个维度
np.tile(a, (2, 3))       # 重复
```

## Reference

  - [Array
    creation](https://numpy.org/doc/stable/user/basics.creation.html)
  - [Array creation
    routines](https://numpy.org/doc/stable/reference/routines.array-creation.html)

-----

| Title     | Tools Numpy Strides                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T09:57:38Z`                               |
| Updated @ | `2026-12-17T09:57:38Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/905) |

-----

# 内存布局与 strides

ndarray 把数据存放在**一维连续内存**里，用 `shape` 和 `strides`
描述如何把它看成多维数组。理解这一点，就能明白转置为什么是
O(1) 的、遍历顺序为什么影响速度，以及 [视图](0904_Tools_Numpy_ViewCopy.md) 是怎么实现的。

## strides

`strides` 是沿每一维前进一步需要跳过的**字节数**：

``` python
import numpy as np

a = np.arange(12, dtype=np.int32).reshape(3, 4)
a.strides        # (16, 4)
a.itemsize       # 4
```

  - 沿列方向前进一格（`j+1`）：跳过 4 字节（一个元素）；
  - 沿行方向前进一格（`i+1`）：跳过 `4 × 4 = 16` 字节（一整行）。

元素 `a[i, j]` 的地址为：

$$ \\text{addr} = \\text{base} + \\sum\_{k} i\_k \\cdot s\_k $$

其中：$\\text{base}$ 为数据起始地址；$i\_k$ 为第 $k$ 维的下标；$s\_k$ 为第 $k$ 维的
stride（字节）。

## C 顺序与 Fortran 顺序

| 顺序     | 含义       | 最后一维连续  | 标志             |
| ------ | -------- | ------- | -------------- |
| C（行优先） | 同一行的元素相邻 | 是       | `C_CONTIGUOUS` |
| F（列优先） | 同一列的元素相邻 | 否，第一维连续 | `F_CONTIGUOUS` |

``` python
a.flags["C_CONTIGUOUS"]    # True
a.T.flags["F_CONTIGUOUS"]  # True
f = np.asfortranarray(a)   # 转成列优先拷贝
np.ascontiguousarray(a.T)  # 转成 C 连续拷贝
```

`order` 参数出现在 `reshape`、`ravel`、`copy`、`zeros` 等函数里，决定读写顺序。

## 转置与切片只改 strides

``` python
a.T.shape, a.T.strides      # (4, 3), (4, 16)   数据没动，strides 互换
a[:, ::2].strides           # (16, 8)           隔列取：列 stride 翻倍
a[::-1].strides             # (-16, 4)          倒序：行 stride 变负
```

所以这些操作都是**视图**，不拷贝。非连续的视图（如 `a.T`、`a[:, ::2]`）再 `reshape` 时，若无法用 strides
表达，会自动拷贝。

## 对性能的影响

CPU 缓存按连续块加载，**沿内存连续方向遍历**更快：

``` python
x = np.random.rand(5000, 5000)       # C 顺序
x.sum(axis=1)     # 沿连续方向，通常更快
x.sum(axis=0)     # 跨行跳跃，缓存命中率低
```

  - C 顺序数组按行处理更快，F 顺序按列处理更快；
  - 对转置后的数组做大量运算前，用 `np.ascontiguousarray` 整理一次通常划算；
  - 传给 C / C++ 扩展、`ctypes`、OpenVINO 等外部库时，一般要求 C 连续。

## as\_strided

可以手动构造 strides 做滑动窗口，**零拷贝**但危险（越界会读到非法内存）：

``` python
from numpy.lib.stride_tricks import as_strided, sliding_window_view

x = np.arange(6)
sliding_window_view(x, 3)        # 推荐：安全的滑动窗口
# [[0 1 2] [1 2 3] [2 3 4] [3 4 5]]
```

优先使用 `sliding_window_view`，除非确实需要自定义 strides。

## 广播的实现

[广播](0899_Tools_Numpy_Broadcasting.md) 中被「拉伸」的维度，其 stride 被设为
0，同一个元素被重复读取，因此不占额外内存：

``` python
b = np.broadcast_to(np.array([1, 2, 3]), (4, 3))
b.strides        # (0, 8)
```

## 查看内存信息

``` python
a.flags          # 连续性、是否拥有数据、是否可写
a.__array_interface__   # 数据指针、shape、strides
```

## Reference

  - [The N-dimensional array: Internal memory
    layout](https://numpy.org/doc/stable/reference/arrays.ndarray.html#internal-memory-layout-of-an-ndarray)
  - [numpy.lib.stride\_tricks](https://numpy.org/doc/stable/reference/generated/numpy.lib.stride_tricks.sliding_window_view.html)

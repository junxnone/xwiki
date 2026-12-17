-----

| Title     | Tools Numpy Indexing                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T09:57:23Z`                               |
| Updated @ | `2026-12-17T09:57:23Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/897) |

-----

# 索引与切片

NumPy 的**基本索引**（整数、切片）返回原数组的**视图**，不拷贝数据。语法是 Python [slice
切片](0086_Programing_Python_Slice.md) 在多维上的扩展。需要按条件或位置列表取元素，见
[布尔索引与花式索引](0898_Tools_Numpy_AdvancedIndexing.md)。

## 一维

``` python
import numpy as np

a = np.arange(10)       # [0 1 2 ... 9]
a[3]                    # 3
a[-1]                   # 9
a[2:5]                  # [2 3 4]
a[::2]                  # [0 2 4 6 8]
a[::-1]                 # 倒序
```

切片语法 `start:stop:step`，区间左闭右开，任一项可省略。

## 多维

``` python
b = np.arange(12).reshape(3, 4)
# [[ 0  1  2  3]
#  [ 4  5  6  7]
#  [ 8  9 10 11]]

b[1, 2]        # 6            行 1，列 2
b[1]           # [4 5 6 7]    整行
b[:, 1]        # [1 5 9]      整列
b[0:2, 1:3]    # [[1 2] [5 6]]
b[::2, ::2]    # 隔行隔列
```

`b[1][2]` 与 `b[1, 2]` 结果相同，但前者先生成中间数组，效率更低，推荐用逗号形式。

## 整数索引与切片索引的维度差异

``` python
b[1, :]        # shape (4,)    整数索引会降维
b[1:2, :]      # shape (1, 4)  切片保留维度
b[:, [1]]      # shape (3, 1)
```

## 省略号 `...`

代表「所有剩余的维」，对高维数组尤其方便：

``` python
x = np.zeros((2, 3, 4, 5))
x[..., 0].shape       # (2, 3, 4)       最后一维取 0
x[0, ...].shape       # (3, 4, 5)
```

## 赋值

``` python
b[0, :] = 100            # 整行赋同一值
b[:, 1] = [1, 2, 3]      # 逐元素赋值（长度需匹配或可广播）
b[1:, 2:] = 0
```

由于切片是视图，**通过切片修改会改变原数组**：

``` python
s = b[0:2]
s[0, 0] = -1
b[0, 0]        # -1
```

需要独立副本时显式 `.copy()`，见 [视图与拷贝](0904_Tools_Numpy_ViewCopy.md)。

## 越界与异常

  - 整数索引越界会抛 `IndexError`；
  - 切片越界不会报错，只是被截断：`a[5:100]` 等价于 `a[5:10]`。

## 与 pandas 的区别

pandas 用 `loc`（标签）与 `iloc`（位置）区分两种索引语义，见
[列操作](0198_Pandas_UseCase_columns.md)、[行操作](0199_Pandas_UseCase_row.md)；NumPy
只有位置索引。

## Reference

  - [Indexing on
    ndarrays](https://numpy.org/doc/stable/user/basics.indexing.html)

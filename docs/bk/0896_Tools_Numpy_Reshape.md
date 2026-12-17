-----

| Title     | Tools Numpy Reshape                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T09:57:21Z`                               |
| Updated @ | `2026-12-17T09:57:21Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/896) |

-----

# shape 与 reshape

数组的 `shape` 描述每一维的长度；`reshape` 在**不改变数据**的前提下改变它的组织方式，是 NumPy
中最常用的操作之一，也是理解
[广播](0899_Tools_Numpy_Broadcasting.md) 的前提。

## shape

``` python
import numpy as np

a = np.arange(12)
a.shape            # (12,)
```

## reshape

``` python
b = a.reshape(3, 4)       # 3 行 4 列
c = a.reshape(2, 2, 3)    # 三维
d = a.reshape(3, -1)      # -1 表示自动推算 -> (3, 4)
```

规则：

  - 新旧形状的元素总数必须相等，否则报 `ValueError`。
  - `-1` 最多出现一次，由总数反推。
  - 默认按 **C 顺序**（行优先）读取元素；`order="F"` 为列优先：

<!-- end list -->

``` python
a.reshape(3, 4, order="F")
```

  - `reshape` 尽可能返回**视图**（不拷贝），无法做到时才拷贝，详见
    [视图与拷贝](0904_Tools_Numpy_ViewCopy.md)。

## 展平

``` python
b.ravel()      # 尽量返回视图
b.flatten()    # 总是返回拷贝
b.reshape(-1)  # 等价于 ravel
```

## 增减维度

``` python
x = np.array([1, 2, 3])          # (3,)
x[:, np.newaxis]                 # (3, 1) 列向量
x[np.newaxis, :]                 # (1, 3) 行向量
np.expand_dims(x, axis=0)        # (1, 3)

y = np.zeros((1, 3, 1))
y.squeeze()                      # (3,) 去掉所有长度为 1 的维
y.squeeze(axis=0)                # (3, 1)
```

`np.newaxis` 就是 `None`，在做广播对齐时非常常用。

## 转置与轴变换

``` python
b.T                              # 转置，(4, 3)
np.transpose(c, (1, 0, 2))       # 任意重排轴
np.swapaxes(c, 0, 2)             # 交换两个轴
np.moveaxis(c, 0, -1)            # 把轴 0 移到最后
```

图像常见的 HWC 与 CHW 互转：

``` python
img_chw = img_hwc.transpose(2, 0, 1)
```

转置同样返回视图，只是改变了 strides，见 [内存布局与 strides](0905_Tools_Numpy_Strides.md)。

## 拆分与重复

``` python
np.split(a, 3)               # 等分成 3 份
np.array_split(a, 5)         # 不能整除时也可以
np.repeat([1, 2], 3)         # [1 1 1 2 2 2]
np.tile([1, 2], 3)           # [1 2 1 2 1 2]
```

## 常见错误

| 报错                                                | 原因                                  |
| ------------------------------------------------- | ----------------------------------- |
| `cannot reshape array of size 12 into shape (5,)` | 元素总数对不上                             |
| 一维数组与二维列向量运算得到意外的二维结果                             | `(3,)` 与 `(3,1)` 广播成 `(3,3)`，需先统一形状 |

## Reference

  - [numpy.reshape](https://numpy.org/doc/stable/reference/generated/numpy.reshape.html)
  - [Array manipulation
    routines](https://numpy.org/doc/stable/reference/routines.array-manipulation.html)

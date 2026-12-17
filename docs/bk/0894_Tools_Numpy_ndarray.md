-----

| Title     | Tools Numpy ndarray                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T09:57:17Z`                               |
| Updated @ | `2026-12-17T09:57:17Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/894) |

-----

# ndarray 与 dtype

`ndarray` 是 NumPy 的核心：一块**连续存储、元素类型相同**的多维数组。Pandas 的
[Series](0184_Pandas_Series.md) 和 [DataFrame](0182_Pandas_DataFrame.md)
底层都建立在它之上，理解 ndarray 和 dtype 是读懂后续所有数组操作的基础。

## 与 list 的区别

| 对比   | list               | ndarray   |
| ---- | ------------------ | --------- |
| 元素类型 | 任意，可混合             | 同一 dtype  |
| 存储   | 指针数组，元素分散在堆上       | 连续内存块     |
| 运算   | 需要循环               | 向量化，C 层循环 |
| 内存占用 | 大（每个元素是 Python 对象） | 小         |

## 核心属性

``` python
import numpy as np

a = np.array([[1, 2, 3], [4, 5, 6]])
a.ndim      # 2          维数
a.shape     # (2, 3)     每一维的长度
a.size      # 6          元素总数
a.dtype     # int64      元素类型（Windows 旧版本 NumPy 默认 int32）
a.itemsize  # 8          每个元素占用字节
a.nbytes    # 48         总字节数 = size * itemsize
```

## dtype 数据类型

| 类别  | 常用 dtype                           | 说明                     |
| --- | ---------------------------------- | ---------------------- |
| 整数  | `int8` `int16` `int32` `int64`     | 有符号整数                  |
| 无符号 | `uint8` `uint16` `uint32` `uint64` | 图像数据常用 `uint8`         |
| 浮点  | `float16` `float32` `float64`      | 默认浮点为 `float64`        |
| 复数  | `complex64` `complex128`           |                        |
| 布尔  | `bool`                             | `True` / `False`       |
| 字符串 | `U10`（Unicode）、`S10`（字节串）          | 定长                     |
| 时间  | `datetime64[ns]` `timedelta64`     | 与 pandas 时间类型对应        |
| 对象  | `object`                           | 存放任意 Python 对象，失去向量化优势 |

指定 dtype：

``` python
np.array([1, 2, 3], dtype=np.float32)
np.zeros(3, dtype="int8")
```

## 类型转换

``` python
a = np.array([1.7, 2.3, -3.9])
a.astype(np.int32)        # array([ 1,  2, -3])  截断而非四舍五入
a.astype(str)             # array(['1.7', '2.3', '-3.9'], dtype='<U32')
```

`astype` 总是返回**新数组**（拷贝）。

## 类型提升与溢出

不同 dtype 运算时，结果取能容纳两者的类型：

``` python
np.array([1, 2]) + np.array([0.5, 0.5])   # float64
np.result_type(np.int8, np.float32)       # float32
```

整数运算**不会自动报错溢出**，而是回绕：

``` python
np.array([250], dtype=np.uint8) + 10      # array([4], dtype=uint8)
```

需要检查范围时用 `np.iinfo` / `np.finfo`：

``` python
np.iinfo(np.uint8).max     # 255
np.finfo(np.float32).eps   # 1.1920929e-07
```

## 选型建议

  - 数值计算默认用 `float64`；深度学习数据常用 `float32` 以节省内存。
  - 图像用 `uint8`，参与计算前先转成浮点，避免回绕。
  - 大数组省内存：根据取值范围选小 dtype。pandas 中的重复字符串列可以转成 category 类型来省内存。

## Reference

  - [NumPy Data
    types](https://numpy.org/doc/stable/user/basics.types.html)
  - [The N-dimensional array
    (ndarray)](https://numpy.org/doc/stable/reference/arrays.ndarray.html)

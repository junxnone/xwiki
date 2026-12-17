-----

| Title     | Tools Numpy StructuredArray                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T09:57:42Z`                               |
| Updated @ | `2026-12-17T09:57:42Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/907) |

-----

# 结构化数组

普通 ndarray 只有一种 dtype。**结构化数组（structured array）**
的每个元素是一条「记录」，由多个**命名字段**组成，各字段可以是不同类型，类似
C 的 `struct` 或数据库的一行。适合在不引入 pandas 的情况下处理小型表格数据，也常用于读取二进制文件格式。

## 创建

``` python
import numpy as np

dt = np.dtype([("name", "U10"), ("age", "i4"), ("score", "f8")])
a = np.array([("Alice", 25, 88.5),
              ("Bob",   30, 92.0),
              ("Cathy", 22, 79.5)], dtype=dt)

a.dtype.names        # ('name', 'age', 'score')
a.shape              # (3,)
```

dtype 的字符串写法：

| 代码        | 含义                     |
| --------- | ---------------------- |
| `i4` `i8` | 4 / 8 字节整数             |
| `u1`      | 无符号字节                  |
| `f4` `f8` | 单 / 双精度浮点              |
| `U10`     | 最多 10 个字符的 Unicode 字符串 |
| `S10`     | 10 字节字节串               |
| `?`       | 布尔                     |
| `M8[D]`   | datetime64（天）          |

也可以用字典或逗号字符串形式：

``` python
np.dtype({"names": ["x", "y"], "formats": ["f4", "f4"]})
np.dtype("i4, f8, U5")        # 自动命名为 f0, f1, f2
```

## 访问

``` python
a["name"]            # 按字段取整列 -> 一维数组
a[0]                 # 一条记录
a[0]["age"]          # 25
a["age"] > 24        # 布尔掩码
a[a["age"] > 24]     # 条件筛选，见布尔索引
a["score"] += 1      # 字段是视图，可以直接修改
```

`a["age"]` 返回的是**视图**，修改会写回原数组，见 [视图与拷贝](0904_Tools_Numpy_ViewCopy.md)。

## 排序与统计

``` python
np.sort(a, order="age")              # 按字段排序
np.sort(a, order=["score", "age"])   # 多字段
a["score"].mean()
```

## 记录数组 recarray

`np.recarray` 允许用属性方式访问字段：

``` python
r = a.view(np.recarray)
r.name
r.age.max()
```

属性访问方便但稍慢，一般推荐继续用 `a["字段"]`。

## 读取二进制数据

结构化 dtype 的最大价值是**直接映射二进制记录布局**：

``` python
dt = np.dtype([("id", "<u4"), ("x", "<f4"), ("y", "<f4")])   # < 表示小端
data = np.fromfile("points.bin", dtype=dt)
data["x"]
```

对齐方式用 `np.dtype(..., align=True)` 控制，与 C 编译器的 struct 对齐保持一致。

## 与 pandas 互转

``` python
import pandas as pd

df = pd.DataFrame(a)                # 结构化数组 -> DataFrame
rec = df.to_records(index=False)    # DataFrame -> 记录数组
```

pandas 的 [DataFrame](0182_Pandas_DataFrame.md)
在列操作、缺失值、分组聚合方面远比结构化数组方便，结构化数组仅在以下场景更合适：

| 场景                           | 原因              |
| ---------------------------- | --------------- |
| 读写固定布局的二进制文件                 | 与 C struct 一一对应 |
| 数据量小、不想引入 pandas 依赖          | 纯 NumPy         |
| 需要与 C / Cython / ctypes 交换数据 | 内存布局可控          |

## 局限

  - 所有记录的字段固定；增删字段要用 `numpy.lib.recfunctions`；
  - 没有缺失值（NaN）以外的缺失表示，整数字段无法表示缺失；
  - 字符串字段定长，超长会被截断。

## Reference

  - [Structured
    arrays](https://numpy.org/doc/stable/user/basics.rec.html)
  - [numpy.lib.recfunctions](https://numpy.org/doc/stable/user/basics.rec.html#module-numpy.lib.recfunctions)

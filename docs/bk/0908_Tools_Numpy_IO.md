-----

| Title     | Tools Numpy IO                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T09:57:44Z`                               |
| Updated @ | `2026-12-17T09:57:44Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/908) |

-----

# 保存与加载 npy npz

NumPy 提供了二进制和文本两类读写方式。二进制的 `.npy` / `.npz` 保存 dtype、shape 信息，读写快且无损，适合在
Python 程序之间保存中间数组；文本格式便于人读，但慢、精度依赖格式。

## .npy：单个数组

``` python
import numpy as np

a = np.arange(12).reshape(3, 4)
np.save("a.npy", a)           # 扩展名缺省时自动补 .npy
b = np.load("a.npy")
np.array_equal(a, b)          # True
```

`.npy` 会完整记录 dtype、shape、存储顺序，读回的数组与原数组一致。

## .npz：多个数组

``` python
np.savez("data.npz", x=a, y=a * 2)               # 未压缩
np.savez_compressed("data.npz", x=a, y=a * 2)    # 压缩

d = np.load("data.npz")
d.files            # ['x', 'y']
d["x"]             # 按名字读取（惰性加载）
d.close()          # 或 with np.load(...) as d:
```

| 函数                 | 压缩      | 速度 | 体积 |
| ------------------ | ------- | -- | -- |
| `save` / `savez`   | 否       | 最快 | 大  |
| `savez_compressed` | 是（zlib） | 较慢 | 小  |

`.npz` 本质是 zip 包，里面每个数组一个 `.npy`，所以也可以用解压工具查看。

## 内存映射

超过内存的大数组可以用 `mmap_mode` 只读取需要的部分：

``` python
big = np.load("big.npy", mmap_mode="r")    # 不会一次性读入
chunk = big[1000:2000]                     # 只读该区间

out = np.lib.format.open_memmap("out.npy", mode="w+", dtype="f4", shape=(100000, 128))
out[:1000] = 1                             # 写入也是按需落盘
```

## 文本格式

``` python
np.savetxt("a.csv", a, delimiter=",", fmt="%d", header="c0,c1,c2,c3", comments="")
c = np.loadtxt("a.csv", delimiter=",", skiprows=1)
d = np.genfromtxt("a.csv", delimiter=",", skip_header=1, filling_values=0)   # 可处理缺失值
```

| 函数           | 特点                        |
| ------------ | ------------------------- |
| `loadtxt`    | 简单快速，要求数据完整               |
| `genfromtxt` | 可处理缺失值、列名、混合类型            |
| `savetxt`    | 用 `fmt` 控制小数位数，如 `"%.4f"` |

带表头、混合类型、编码复杂的表格应改用 pandas，见 [读写文件](0188_Pandas_UseCase_IO.md)。

## 原始二进制

``` python
a.tofile("raw.bin")                            # 没有任何元信息
c = np.fromfile("raw.bin", dtype=a.dtype).reshape(3, 4)
```

必须自己记住 dtype 和 shape。用于与 C 程序、图像原始数据交换，配合
[结构化数组](0907_Tools_Numpy_StructuredArray.md) 可描述记录布局。

## 安全：allow\_pickle

`np.save` 对 `object` 数组会用 pickle 序列化；加载时 `np.load` 默认
`allow_pickle=False`，遇到此类文件会报错。**pickle 可执行任意代码，不要加载来源不可信的文件。**

``` python
np.load("untrusted.npy", allow_pickle=False)    # 保持默认
```

## 与 pandas 互转存储

``` python
import pandas as pd
df = pd.DataFrame(a, columns=list("abcd"))
df.to_numpy()                # DataFrame -> ndarray
```

pandas 本身支持更丰富的格式（Excel、JSON、Parquet、SQL），数值矩阵的快速落盘用 `.npy` 就够了。

## 选择建议

| 需求              | 推荐                   |
| --------------- | -------------------- |
| Python 内部保存中间数组 | `.npy` / `.npz`      |
| 多个相关数组放一起       | `savez_compressed`   |
| 数组大于内存          | `.npy` + `mmap_mode` |
| 给人看或其他语言读取      | CSV（`savetxt`）       |
| 跨语言、列式、大表       | Parquet              |

## Reference

  - [Input and
    output](https://numpy.org/doc/stable/reference/routines.io.html)
  - [Format of .npy
    files](https://numpy.org/doc/stable/reference/generated/numpy.lib.format.html)

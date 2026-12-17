-----

| Title     | Programing Python FileFormat HDF5                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:21:08Z`                               |
| Updated @ | `2026-12-17T10:21:08Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/969) |

-----

# HDF5

HDF5（Hierarchical Data Format
5）是面向**大型数值数据**的分层二进制格式：像文件系统一样，在一个文件里用「组（Group）」和「数据集（Dataset）」组织多个数组，并支持元数据、分块、压缩和局部读写。常见于科学计算、传感器数据、深度学习数据集。更现代的列式表格存储首选
Parquet，见 [Parquet 与
Arrow](0968_Programing_Python_FileFormat_ParquetArrow.md)。

## 结构

    / (root group)
     ├── images        (Dataset, shape=(10000, 224, 224, 3), dtype=uint8)
     ├── labels        (Dataset, shape=(10000,), dtype=int64)
     └── meta/         (Group)
          └── classes  (Dataset, strings)

| 概念        | 说明                             |
| --------- | ------------------------------ |
| Group     | 类似目录，可以嵌套                      |
| Dataset   | 类似 NumPy 数组，有 shape 和 dtype    |
| Attribute | 附属在 Group / Dataset 上的小元数据（键值） |
| Chunk     | 分块存储单位，决定读取局部数据时的效率            |

## h5py：直接读写数组

``` bash
pip install h5py
```

``` python
import h5py
import numpy as np

with h5py.File("data.h5", "w") as f:
    f.create_dataset("images", data=np.random.rand(1000, 64, 64), compression="gzip", chunks=(100, 64, 64))
    f.create_dataset("labels", data=np.arange(1000))
    f["images"].attrs["description"] = "random images"
    g = f.create_group("meta")
    g.attrs["version"] = 1

with h5py.File("data.h5", "r") as f:
    print(list(f.keys()))                    # ['images', 'labels', 'meta']
    imgs = f["images"]                       # 只是句柄，没有读入内存
    batch = imgs[100:132]                    # 仅读取这 32 个样本，切片见 NumPy 索引与切片
    arr = imgs[...]                          # 全部读入
```

**Dataset 支持 NumPy 风格的切片，读取时才真正访问磁盘**，所以能处理比内存大得多的数据。切片规则见
[索引与切片](0897_Tools_Numpy_Indexing.md)。

### 创建参数

| 参数                             | 说明                                                                |
| ------------------------------ | ----------------------------------------------------------------- |
| `compression="gzip"` / `"lzf"` | 压缩；`lzf` 更快，`gzip` 压缩率更高                                          |
| `chunks=(...)`                 | 分块形状，应与常用的访问模式一致                                                  |
| `maxshape=(None, 64, 64)`      | 允许沿某一维扩展（可追加）                                                     |
| `dtype`                        | 存储类型，可用较小的类型节省空间，见 [ndarray 与 dtype](0894_Tools_Numpy_ndarray.md) |

### 追加数据

``` python
with h5py.File("log.h5", "a") as f:
    if "x" not in f:
        f.create_dataset("x", shape=(0,), maxshape=(None,), chunks=(10000,), dtype="f8")
    d = f["x"]
    d.resize(d.shape[0] + len(new), axis=0)
    d[-len(new):] = new
```

## pandas：HDFStore

pandas 通过 PyTables 把 DataFrame 存入 HDF5：

``` bash
pip install tables
```

``` python
df.to_hdf("store.h5", key="sales", mode="w", format="table", data_columns=["city", "date"])
pd.read_hdf("store.h5", "sales", where="city == 'BJ' and date >= '2024-01-01'")      # 按条件读取

with pd.HDFStore("store.h5") as store:
    store.append("big", chunk_df)                  # 分块追加，format="table"
    store.keys()
```

| format      | 特点                                            |
| ----------- | --------------------------------------------- |
| `fixed`（默认） | 读写快，但整体读写，不能追加和查询                             |
| `table`     | 可追加、可用 `where` 条件查询、可指定 `data_columns` 建索引；稍慢 |

pandas 对 HDF5 的支持**属于较旧的方案**：只能用 PyTables
读，跨语言兼容性有限，并发写入不安全。新项目的表格数据优先考虑
[读写 Parquet](0913_Pandas_UseCase_IO_Parquet.md)。

## 适合与不适合

| 适合                         | 不适合                           |
| -------------------------- | ----------------------------- |
| 多维数值数组（图像批、体数据、光谱、时序采样）    | 带复杂类型的普通表格（用 Parquet）         |
| 需要按切片随机读取大数组               | 多进程并发写入                       |
| 数据集内部有层级和元数据               | 云存储上的只读分析（Parquet / Zarr 更合适） |
| 科学计算领域的数据交换（MATLAB、HDF 工具） | 要被不同语言 / 工具链广泛读取的通用交换格式       |

## 与其他格式对比

| 格式              | 特点                                                            |
| --------------- | ------------------------------------------------------------- |
| `.npy` / `.npz` | NumPy 原生，简单；无分块、无层级，见 [保存与加载 npy npz](0908_Tools_Numpy_IO.md) |
| HDF5            | 层级 + 分块 + 压缩 + 局部读写                                           |
| Parquet         | 表格、列式、跨生态                                                     |
| Zarr            | 云友好的分块数组格式，适合并行和对象存储                                          |
| netCDF4         | 基于 HDF5，带有坐标与单位约定，气象 / 海洋领域标准                                 |

小数组直接用 `.npy`；大数组需要局部读取、有层级元数据用 HDF5。

## 在深度学习中的用法

HDF5 常用来存训练数据，然后用 `Dataset` 按下标读取：

``` python
class H5Dataset:
    def __init__(self, path):
        self.path, self.f = path, None
    def __len__(self):
        with h5py.File(self.path, "r") as f:
            return len(f["labels"])
    def __getitem__(self, i):
        if self.f is None:                          # 每个 worker 进程各自打开文件
            self.f = h5py.File(self.path, "r")
        return self.f["images"][i], self.f["labels"][i]
```

注意：`h5py.File` 对象**不能跨进程共享**，多进程 DataLoader 里要在每个 worker 里单独打开。

## 注意事项

  - **用 `with` 或显式 `close()`**，未关闭的文件可能损坏或被锁；
  - 默认不支持多写者并发；多进程读没有问题（只读模式），或使用 SWMR（单写多读）模式；
  - chunk 形状要与访问模式匹配：按样本读取就让 chunk 覆盖整个样本，别用默认的巨大或过小的 chunk；
  - 字符串用变长 UTF-8 存储：`dtype=h5py.string_dtype()`；
  - 文件越大越要避免频繁打开 / 关闭；
  - 查看工具：`h5ls`、`h5dump`（命令行），HDFView、VS Code 的 HDF5 插件。

## 常见问题

| 现象                                                              | 处理                                    |
| --------------------------------------------------------------- | ------------------------------------- |
| `OSError: Unable to open file (file is already open for write)` | 同一文件被另一个进程 / 句柄以写模式打开；关闭后重试           |
| 读出的字符串是 `bytes`                                                 | `.asstr()[:]` 或 `.decode()`           |
| 读写很慢                                                            | chunk 设置不合理；或过小的 chunk 太多；开启压缩要权衡 CPU |
| `read_hdf` 报 `No module named 'tables'`                         | 安装 PyTables                           |
| 文件体积越来越大                                                        | HDF5 删除数据不会回收空间，用 `h5repack` 重写       |

## Reference

  - [h5py documentation](https://docs.h5py.org/)
  - [HDF Group](https://www.hdfgroup.org/solutions/hdf5/)
  - [pandas: HDF5
    (PyTables)](https://pandas.pydata.org/docs/user_guide/io.html#hdf5-pytables)

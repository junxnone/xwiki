-----

| Title     | Programing Python FileFormat ParquetArrow            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:21:06Z`                               |
| Updated @ | `2026-12-17T10:21:06Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/968) |

-----

# Parquet 与 Arrow

**Parquet** 是磁盘上的列式文件格式，**Arrow** 是内存中的列式数据格式。它们同属 Apache
生态，设计目标互补：Parquet 负责**高效存储**，Arrow
负责**高效交换与计算**。现代数据工具（pandas
2.x、Polars、DuckDB、Spark）都围绕这两者互通。pandas 的读写用法见 [读写
Parquet](0913_Pandas_UseCase_IO_Parquet.md)。

## 行式 vs 列式

    行式（csv）：  [id1,name1,age1] [id2,name2,age2] [id3,name3,age3]
    列式（Parquet / Arrow）：  [id1,id2,id3] [name1,name2,name3] [age1,age2,age3]

| 特点              | 列式带来的好处             |
| --------------- | ------------------- |
| 同一列的数据类型相同、取值相近 | 压缩率高（字典编码、游程编码、位压缩） |
| 分析只用到少数几列       | 只读需要的列，跳过其他列        |
| 向量化计算（SIMD）     | 连续内存，缓存友好           |
| 对整列求和 / 均值      | 极快                  |

代价：**按行逐条写入、更新**不方便，这类场景适合行式数据库，见
[SQLite](0965_Programing_database_SQLite.md)。

## Parquet

### 文件结构

    文件
     ├── Row Group 1（一批行，如 100 万行）
     │    ├── Column Chunk: id    （每个 Chunk 含数据页 + 统计信息 min/max/null 数）
     │    ├── Column Chunk: name
     │    └── Column Chunk: age
     ├── Row Group 2 ...
     └── Footer：schema、各 Row Group 与列的位置和统计信息

  - **Footer 里的 min/max 统计**使查询可以直接**跳过**不满足条件的 Row Group（谓词下推）；
  - 每个 Column Chunk 单独压缩；
  - 自带 schema，类型不丢失（整数、时间、小数、嵌套结构）。

### 在 pandas 中读写

``` python
import pandas as pd

df.to_parquet("data.parquet", engine="pyarrow", compression="zstd", index=False)
pd.read_parquet("data.parquet", columns=["id", "age"], filters=[("age", ">", 30)])
```

### 与 csv 比较

|      | csv     | Parquet           |
| ---- | ------- | ----------------- |
| 体积   | 大       | 小（常为 1/3 \~ 1/10） |
| 读取速度 | 慢（解析文本） | 快                 |
| 类型   | 丢失，靠推断  | 保留                |
| 部分读取 | 不行      | 列裁剪 + 谓词下推        |
| 可读性  | 文本编辑器可看 | 需要工具              |
| 兼容性  | 万能      | 数据工具普遍支持          |

csv 的坑见 [CSV 与编码问题](0967_Programing_Python_FileFormat_CSV.md)。

## Arrow

Arrow 定义了**与语言无关的内存列式布局**：同一块内存可以被 Python、R、Java、Rust、C++
等不经拷贝地共享，省去序列化的开销。

``` python
import pyarrow as pa
import pyarrow.parquet as pq
import pyarrow.compute as pc

table = pa.table({"id": [1, 2, 3], "city": ["BJ", "SH", "BJ"], "sales": [10.0, 20.0, 30.0]})

table.schema
table.column("sales")                        # ChunkedArray
pc.sum(table["sales"])                       # Arrow 自带的计算函数
table.filter(pc.equal(table["city"], "BJ"))
```

### 与 pandas 互转

``` python
df = table.to_pandas()
table = pa.Table.from_pandas(df, preserve_index=False)
```

### 读写 Parquet（原生接口）

``` python
pq.write_table(table, "data.parquet", compression="zstd")
t = pq.read_table("data.parquet", columns=["id", "sales"])
pf = pq.ParquetFile("data.parquet")
pf.metadata                                  # 行数、Row Group 数
for batch in pf.iter_batches(batch_size=100_000):      # 流式读取，处理大于内存的文件
    handle(batch.to_pandas())
```

### pandas 的 Arrow 后端

pandas 2.0 起可以用 Arrow 数组存储列，字符串、可空整数、缺失值处理更统一，内存更省：

``` python
pd.read_parquet("data.parquet", dtype_backend="pyarrow")
df = df.convert_dtypes(dtype_backend="pyarrow")
df["city"].dtype                             # string[pyarrow]
```

类型说明见 [dtype 与类型系统](0909_Pandas_dtype.md)，字符串列的内存节省尤其明显（对比 `object`）。

## Arrow IPC / Feather

``` python
df.to_feather("data.feather")                # Arrow 的文件格式（IPC）
df = pd.read_feather("data.feather")
```

|      | Parquet    | Feather (Arrow IPC) |
| ---- | ---------- | ------------------- |
| 目标   | 长期存储、压缩比   | 快速读写、进程间交换          |
| 压缩   | 强          | 弱（可选）               |
| 读写速度 | 快          | 更快（几乎零解析）           |
| 适合   | 数据湖、归档、跨系统 | 临时中间结果、Python ↔ R   |

## 工具生态

| 工具                                           | 与 Parquet / Arrow 的关系                            |
| -------------------------------------------- | ------------------------------------------------ |
| [DuckDB](0966_Programing_database_DuckDB.md) | 直接 SQL 查询 Parquet；与 Arrow 零拷贝交换                  |
| [Polars](0974_Tools_Polars.md)               | 内核基于 Arrow 内存布局，原生读写 Parquet                     |
| Spark / Dask                                 | 分区 Parquet 数据集的标准格式，见 [Dask](0975_Tools_Dask.md) |
| 数据湖（Iceberg、Delta Lake）                      | 在 Parquet 之上增加事务、版本管理                            |

## 分区数据集

按列值分目录，查询时只扫描相关的分区：

    sales/
      year=2023/part-0.parquet
      year=2024/part-0.parquet

``` python
df.to_parquet("sales", partition_cols=["year"])
pd.read_parquet("sales", filters=[("year", "==", 2024)])
```

分区列选择基数小、查询常用的列（日期、地区），避免产生大量小文件。

## 使用建议

  - 大于数十 MB 的表格数据、反复读取的数据：用 Parquet 代替 csv；
  - 压缩：`zstd` 在压缩率和速度间平衡最好；
  - Row Group 不要太小（每个 ≥ 数十 MB），文件不要太碎；
  - 保存时间类型注意精度与时区，见 [时区处理](0947_Pandas_TimeSeries_Timezone.md)；
  - Parquet 不适合频繁修改单行，更新数据通常是「读 → 改 → 整个文件重写」或用表格式（Delta / Iceberg）。

## 常见问题

| 现象                       | 处理                                                           |
| ------------------------ | ------------------------------------------------------------ |
| 读取报类型错误                  | 同一列混合类型；写入前统一，见 [类型转换 astype](0923_Pandas_UseCase_astype.md) |
| 列名不是字符串                  | 先 `df.columns = df.columns.astype(str)`                      |
| 读回多了 `__index_level_0__` | 写入时 `index=False`                                            |
| 想用文本编辑器看                 | 用 `duckdb.sql("SELECT * FROM 'x.parquet' LIMIT 10")` 查看      |
| 不同库写出的时间戳精度不同            | pandas 2.x 可能是 `ns` / `us`，用 `coerce_timestamps` 统一          |

## Reference

  - [Apache Parquet](https://parquet.apache.org/docs/)
  - [Apache Arrow](https://arrow.apache.org/docs/python/)
  - [pandas: PyArrow
    functionality](https://pandas.pydata.org/docs/user_guide/pyarrow.html)

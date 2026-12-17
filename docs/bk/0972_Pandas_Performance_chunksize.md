-----

| Title     | Pandas Performance chunksize                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:24:58Z`                               |
| Updated @ | `2026-12-17T10:24:58Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/972) |

-----

# 分块读取 chunksize

数据文件比内存大，或一次性读入会让机器卡死时，可以**分块（chunk）读取**：每次只加载一部分行，处理完再读下一块，内存占用始终保持在一块的大小。pandas
的 `read_csv`、`read_sql`、`read_json(lines=True)`、`read_hdf` 都支持
`chunksize` 参数。

## 基本用法

``` python
import pandas as pd

reader = pd.read_csv("big.csv", chunksize=100_000)        # 返回迭代器，不会立即读取
for chunk in reader:                                      # 每个 chunk 是一个 DataFrame（最多 100000 行）
    print(chunk.shape)
```

`chunksize` 是**每块的行数**。对比一次性读取，可以先估算：单块内存 ≈ 行数 × 每行字节数，选一个占可用内存 10%\~20%
的值，常见取 `10^5 ~ 10^6` 行。

## 典型模式

### 1\. 流式聚合

每块算出部分结果，最后合并：

``` python
total = 0
count = 0
for chunk in pd.read_csv("big.csv", chunksize=200_000, usecols=["amount"]):
    total += chunk["amount"].sum()
    count += chunk["amount"].count()
mean = total / count
```

分组汇总：

``` python
parts = []
for chunk in pd.read_csv("big.csv", chunksize=200_000, usecols=["city", "sales"]):
    parts.append(chunk.groupby("city")["sales"].sum())        # 每块先聚合

result = pd.concat(parts).groupby(level=0).sum()              # 再合并各块的部分结果
```

**可分解**的统计（求和、计数、最大最小）可以这样合并；均值需要分别累计「和」与「个数」；中位数、分位数、去重计数无法简单合并，需要近似算法或换工具（见下文）。分组语法见
[groupby](0938_Pandas_UseCase_groupby.md)。

### 2\. 过滤后保留

``` python
keep = []
for chunk in pd.read_csv("big.csv", chunksize=200_000):
    keep.append(chunk[chunk["status"] == "error"])            # 只保留关心的行，见条件筛选
df = pd.concat(keep, ignore_index=True)
```

筛选方法见 [条件筛选](0201_Pandas_UseCase_condition.md)，拼接见
[concat](0931_Pandas_UseCase_concat.md)。

### 3\. 转换格式（csv → Parquet / 数据库）

``` python
import pyarrow as pa, pyarrow.parquet as pq

writer = None
for chunk in pd.read_csv("big.csv", chunksize=500_000, dtype=dtypes, parse_dates=["date"]):
    table = pa.Table.from_pandas(chunk, preserve_index=False)
    if writer is None:
        writer = pq.ParquetWriter("big.parquet", table.schema, compression="zstd")
    writer.write_table(table)
writer.close()
```

``` python
for chunk in pd.read_csv("big.csv", chunksize=100_000):
    chunk.to_sql("big", conn, if_exists="append", index=False)     # 导入数据库，见 SQLite
```

之后的分析直接读 Parquet 或查数据库，速度快得多，见 [读写
Parquet](0913_Pandas_UseCase_IO_Parquet.md)、[SQLite](0965_Programing_database_SQLite.md)。

### 4\. 清洗并输出

``` python
first = True
for chunk in pd.read_csv("big.csv", chunksize=200_000):
    chunk = clean(chunk)
    chunk.to_csv("clean.csv", mode="w" if first else "a", header=first, index=False)
    first = False
```

写第一块时带表头，其后追加不带表头。

## 其他读取函数

``` python
pd.read_sql("SELECT * FROM big", conn, chunksize=50_000)         # 见 读写数据库 SQL
pd.read_json("big.jsonl", lines=True, chunksize=100_000)
pd.read_hdf("store.h5", "big", chunksize=100_000, where="x > 0")
pd.read_parquet                                                   # 不支持 chunksize，用 pyarrow 的 iter_batches
```

Parquet 流式读取：

``` python
import pyarrow.parquet as pq
for batch in pq.ParquetFile("big.parquet").iter_batches(batch_size=200_000):
    chunk = batch.to_pandas()
```

## 先降内存，再分块

分块之前先尽量缩小每块的体积：

| 做法       | 参数                                                                                                   |
| -------- | ---------------------------------------------------------------------------------------------------- |
| 只读需要的列   | `usecols=[...]`                                                                                      |
| 指定紧凑类型   | `dtype={"id": "int32", "city": "category"}`，见 [category 类型节省内存](0971_Pandas_Performance_category.md) |
| 限制行数试跑   | `nrows=1000` 先验证逻辑                                                                                   |
| 读取时就解析日期 | `parse_dates`                                                                                        |

**每块的类型推断可能不一致**（第一块全是整数，第二块出现了缺失 / 字符串），所以大文件务必显式 `dtype`，否则拼接时会产生
`DtypeWarning` 或类型不统一。参数见 [read\_csv
常用参数](0910_Pandas_UseCase_read_csv.md)。

## 局限

| 局限               | 说明                               |
| ---------------- | -------------------------------- |
| 需要跨块的操作很难        | 全局排序、全局去重、窗口计算、大表连接              |
| 每块是独立的 DataFrame | 块边界处的滚动窗口、`shift` 会断开，需要保留尾部重叠的行 |
| 速度没有提升           | 只解决「装不下」，单线程逐块处理                 |
| 状态要自己管           | 聚合要手动合并中间结果                      |

块边界处理示例：

``` python
carry = None
for chunk in reader:
    if carry is not None:
        chunk = pd.concat([carry, chunk])
    result = chunk["x"].rolling(7).mean()
    carry = chunk.tail(6)            # 保留最后 6 行，供下一块计算窗口
```

## 超出分块能力时

| 需求                  | 工具                                                                             |
| ------------------- | ------------------------------------------------------------------------------ |
| SQL 式查询、全局聚合、排序     | [DuckDB](0966_Programing_database_DuckDB.md)：直接对大 csv / Parquet 查询，自动流式 / 溢写磁盘 |
| 懒执行、多线程、更省内存        | [Polars](0974_Tools_Polars.md)（`scan_csv` + `collect(streaming=True)`）         |
| 单机多核 / 集群并行的 pandas | [Dask](0975_Tools_Dask.md)、[Modin](0976_Tools_Modin.md)                        |
| 数据本来就在数据库里          | 让数据库做过滤和聚合，见 [读写数据库 SQL](0914_Pandas_UseCase_IO_SQL.md)                        |

很多场景下 DuckDB 一句 SQL 就能替代几十行手写的分块逻辑。

## 进度与调试

``` python
from tqdm import tqdm
for chunk in tqdm(pd.read_csv("big.csv", chunksize=200_000)):
    ...

reader = pd.read_csv("big.csv", chunksize=1000)
first = next(iter(reader))                          # 取第一块检查类型和内容
```

## 常见问题

| 现象                                       | 处理                                        |
| ---------------------------------------- | ----------------------------------------- |
| `DtypeWarning: Columns have mixed types` | 显式指定 `dtype`，或 `low_memory=False`（会占更多内存） |
| 最后合并时内存仍不够                               | 每块只保留聚合后的小结果，不要保留原始行                      |
| 表头重复出现在数据里                               | 合并多个文件时每个文件都带表头；读取时 `skiprows` 或过滤        |
| 每块的索引都从 0 开始                             | 正常；合并时 `ignore_index=True`                |
| 没有 `len(reader)`                         | 它是迭代器，不知道总块数；`wc -l` 估算行数                 |

## Reference

  - [Iterating through files chunk by
    chunk](https://pandas.pydata.org/docs/user_guide/io.html#iterating-through-files-chunk-by-chunk)
  - [Scaling to large
    datasets](https://pandas.pydata.org/docs/user_guide/scale.html)

-----

| Title     | Tools Dask                                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:25:05Z`                               |
| Updated @ | `2026-12-17T10:25:05Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/975) |

-----

# Dask

Dask 是 Python 的**并行与分布式计算**库：提供与 pandas / NumPy 几乎相同的
API（`dask.dataframe`、`dask.array`），把数据切成多个分区，**懒执行**生成任务图，再用多线程 / 多进程
/ 集群并行执行。适合数据**超过单机内存**，或计算需要用满多核、多机的场景。

## 安装

``` bash
pip install "dask[complete]"      # 含 dataframe、distributed、diagnostics
```

## 核心概念

| 概念            | 说明                                                                 |
| ------------- | ------------------------------------------------------------------ |
| 分区（partition） | Dask DataFrame 由许多 pandas DataFrame 沿行切分而成，每个分区是一个普通 pandas 对象     |
| 懒执行           | 对 Dask 对象的操作只构建**任务图**，调用 `.compute()` 才真正运行                       |
| 调度器           | 执行任务图：`threads`（线程）、`processes`（进程）、`distributed`（集群 / 本机分布式，附仪表盘） |

    Dask DataFrame ─┬─ partition 0 (pandas DataFrame)
                    ├─ partition 1
                    └─ partition N     操作 → 对每个分区并行执行 → 合并结果

## Dask DataFrame

``` python
import dask.dataframe as dd

ddf = dd.read_csv("logs/*.csv")                 # 通配符读取多个文件；每个文件（或块）一个分区
ddf = dd.read_parquet("data/")                  # 推荐；读取 Parquet 数据集，见 Parquet 与 Arrow

ddf.npartitions
ddf.head()                                      # 只计算第一个分区，立即返回
ddf.dtypes

result = ddf[ddf["status"] == "error"].groupby("city")["amount"].sum()    # 仍是懒的
result.compute()                                # 触发计算，得到 pandas 对象
```

API 与 pandas 基本一致，见
[groupby](0938_Pandas_UseCase_groupby.md)、[条件筛选](0201_Pandas_UseCase_condition.md)。区别在：

  - 需要 `.compute()` 才拿到结果；
  - 不是所有 pandas 操作都支持（行位置 `iloc` 受限、`sort_values` 代价大、没有行内修改）；
  - **没有全局顺序**的假设：每个分区独立处理。

### 常用操作

``` python
ddf["total"] = ddf["price"] * ddf["qty"]                 # 列运算（懒）
ddf.map_partitions(lambda pdf: pdf.assign(x=pdf["a"] + 1))     # 对每个分区跑任意 pandas 代码
ddf.repartition(npartitions=20)                          # 重分区
ddf.persist()                                            # 结果保存在（分布式）内存中，重复使用
ddf.to_parquet("out/")                                   # 直接写出，不必先 compute 进内存
```

`map_partitions` 是把现有 pandas 逻辑并行化的**万能钥匙**：只要函数是「输入一个 DataFrame，输出一个
DataFrame」，就能并行。

## 一次性执行多个结果

``` python
import dask

a, b = dask.compute(ddf["x"].mean(), ddf["y"].max())     # 共享中间结果，只扫描一遍数据
```

## 调度器与仪表盘

``` python
from dask.distributed import Client

client = Client(n_workers=4, threads_per_worker=2, memory_limit="4GB")
client.dashboard_link                                    # 实时查看任务、内存、CPU
```

仪表盘（默认 `http://127.0.0.1:8787`）能看出任务是否均衡、哪里卡住、内存是否溢出，是调试 Dask 的核心工具。

| 调度器                        | 适用                             |
| -------------------------- | ------------------------------ |
| 线程（默认 for dataframe/array） | 计算释放 GIL（NumPy、pandas 内部）；共享内存 |
| 进程                         | 纯 Python 代码，绕开 GIL             |
| distributed                | 多机集群，或本机需要仪表盘、更好的内存管理          |

## Dask Array

``` python
import dask.array as da

x = da.random.random((100_000, 100_000), chunks=(10_000, 10_000))      # 80GB，但是懒的
y = (x + x.T).mean(axis=0)
y.compute()
```

与 NumPy 的 API 基本兼容，见 [聚合与
axis](0901_Tools_Numpy_Aggregation.md)；`chunks` 决定并行粒度，通常每个块 100 MB
左右。

## Dask Delayed：并行任意 Python 函数

``` python
from dask import delayed

@delayed
def process(path):
    return pd.read_csv(path)["x"].sum()

total = delayed(sum)([process(p) for p in paths])
total.compute()
```

## 与其他方案对比

| 方案                                                                            | 特点                       | 适合                         |
| ----------------------------------------------------------------------------- | ------------------------ | -------------------------- |
| pandas                                                                        | 单线程、全内存                  | 数据 \< 内存的 1/3              |
| [分块读取 chunksize](0972_Pandas_Performance_chunksize.md)                        | 手写，顺序处理                  | 简单的流式聚合                    |
| [Modin](0976_Tools_Modin.md)                                                  | 改一行 import，pandas API 并行 | 想零改动加速                     |
| Dask                                                                          | 任务图、可扩展到集群、生态完整          | 大于内存、多机、复杂流水线              |
| [Polars](0974_Tools_Polars.md) / [DuckDB](0966_Programing_database_DuckDB.md) | 单机极致性能，无需集群              | **单机数据 \< 数百 GB 时往往更快更省事** |
| Spark                                                                         | 成熟的 JVM 集群引擎             | 企业级大数据平台                   |

经验：**数据能放进单机磁盘时，先试 DuckDB / Polars**；确实需要多机或复杂 Python 并行逻辑时再上 Dask。

## 性能要点

1.  **分区大小**：每个分区约 100 MB \~ 1 GB。太小调度开销大，太大内存吃紧。
2.  **格式**：用 Parquet 而不是 csv，读取并行、能裁剪列，见 [读写
    Parquet](0913_Pandas_UseCase_IO_Parquet.md)。
3.  **只读需要的列**：`dd.read_parquet(path, columns=[...])`。
4.  **避免
    shuffle**：`groupby`（高基数键）、`merge`（两个大表）、`sort_values`、`set_index`
    都需要在分区间重新分发数据，代价昂贵。先过滤 / 聚合再做这些。
5.  **在 index 上做 join**：`set_index` 一次，之后基于该 index 的连接和 `loc` 很快。
6.  **`persist()`**：反复使用的中间结果放在内存里，避免重复读取和计算。
7.  **类型**：读取时显式 `dtype`，并用 `category` 等节省内存，见 [category
    类型节省内存](0971_Pandas_Performance_category.md)。

## 常见问题

| 现象                              | 处理                                     |
| ------------------------------- | -------------------------------------- |
| `ValueError: Mismatched dtypes` | 各分区的类型推断不一致；读取时指定 `dtype`              |
| 结果为 `dd.Scalar` / 没有输出          | 忘了 `.compute()`                        |
| 内存溢出 / worker 被杀                | 分区过大；降低并发 `threads_per_worker`；仪表盘查看   |
| 速度比 pandas 还慢                   | 数据太小；分区太碎；有 shuffle；改用 pandas 或 Polars |
| `.compute()` 的结果太大              | 只 compute 聚合后的小结果，或直接 `to_parquet`     |
| 迭代开发时反复读大数据                     | `persist()` 或把中间结果存盘                   |

## Reference

  - [Dask Documentation](https://docs.dask.org/)
  - [Dask DataFrame Best
    Practices](https://docs.dask.org/en/stable/dataframe-best-practices.html)
  - [Dask Dashboard](https://docs.dask.org/en/stable/dashboard.html)

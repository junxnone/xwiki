-----

| Title     | Pandas UseCase IO Parquet                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:00:44Z`                               |
| Updated @ | `2026-12-17T10:00:44Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/913) |

-----

# 读写 Parquet

Parquet 是 Apache 的**列式存储**格式，自带 schema（列名与类型）并默认压缩。相比
csv，它读写更快、文件更小、类型不会丢失，是 pandas
中保存中间结果和大表的首选。其他格式见
[读写文件](0188_Pandas_UseCase_IO.md)。

## 为什么用 Parquet

| 对比    | csv        | Parquet                           |
| ----- | ---------- | --------------------------------- |
| 存储方式  | 行式文本       | 列式二进制                             |
| 类型信息  | 无（每次读取要推断） | 保存在文件里（int、datetime、category 都保留） |
| 压缩    | 无（需外部压缩）   | 内置（snappy / gzip / zstd）          |
| 只读部分列 | 要解析整行      | 只读需要的列，速度快                        |
| 体积    | 大          | 通常是 csv 的 1/3～1/10                |
| 人类可读  | 是          | 否                                 |

## 安装引擎

``` bash
pip install pyarrow          # 推荐
# 或
pip install fastparquet
```

pandas 默认优先使用 pyarrow。

## 读写

``` python
import pandas as pd

df = pd.DataFrame({
    "id": [1, 2, 3],
    "name": ["a", "b", "c"],
    "date": pd.to_datetime(["2024-01-01", "2024-01-02", "2024-01-03"]),
    "level": pd.Categorical(["x", "y", "x"]),
})

df.to_parquet("data.parquet")                   # 默认 snappy 压缩
df.to_parquet("data.parquet", compression="zstd")
df.to_parquet("data.parquet", index=False)      # 不保存索引

df2 = pd.read_parquet("data.parquet")
df2.dtypes                                       # 类型与写入时一致
```

## 只读需要的列与行

``` python
pd.read_parquet("data.parquet", columns=["id", "date"])

# 谓词下推：只读满足条件的数据（pyarrow 引擎）
pd.read_parquet("data.parquet", filters=[("id", ">", 1)])
```

只读部分列和过滤会在读取阶段完成，不必把整表加载到内存。

## 分区数据集

按某列分目录存储，适合很大的表：

``` python
df.to_parquet("dataset/", partition_cols=["level"])
# dataset/level=x/xxx.parquet
# dataset/level=y/xxx.parquet

pd.read_parquet("dataset/", filters=[("level", "==", "x")])   # 只读一个分区
```

## 压缩算法

| 算法           | 特点          |
| ------------ | ----------- |
| `snappy`（默认） | 速度快、压缩率适中   |
| `gzip`       | 压缩率高，较慢     |
| `zstd`       | 压缩率与速度兼顾，推荐 |
| `None`       | 不压缩         |

## 类型与限制

  - 列名必须是**字符串**，整数列名要先 `df.columns = df.columns.astype(str)`；
  - 同一列不要混合类型（如既有数字又有字符串），`object` 列混合类型会写入失败；
  - 嵌套数据（list、dict）可以保存，但读回时取决于引擎的转换；
  - 可空整数 `Int64`、`string`、`category` 都能无损往返，见 [dtype
    与类型系统](0909_Pandas_dtype.md)。

使用 pandas 的 pyarrow 后端可以进一步减少内存：

``` python
pd.read_parquet("data.parquet", dtype_backend="pyarrow")
```

## 与 csv 互转

``` python
pd.read_csv("big.csv", dtype=..., parse_dates=[...]).to_parquet("big.parquet")
```

csv 的读取参数见 [read\_csv
常用参数](0910_Pandas_UseCase_read_csv.md)。一次性转换后，后续分析都读
Parquet，速度通常提升数倍。

## 常见问题

| 现象                                            | 处理                                                            |
| --------------------------------------------- | ------------------------------------------------------------- |
| `ImportError: Unable to find a usable engine` | 安装 pyarrow 或 fastparquet                                      |
| `ArrowInvalid` / `ArrowTypeError` 写入失败        | 某列类型混杂，先统一类型                                                  |
| 读回时多了 `__index_level_0__` 列                   | 写入时索引不是默认 RangeIndex，用 `index=False` 或 `reset_index`          |
| 不能用文本编辑器查看                                    | 用 `pd.read_parquet(...).head()` 或 `parquet-tools` / DuckDB 查看 |

## Reference

  - [pandas.read\_parquet](https://pandas.pydata.org/docs/reference/api/pandas.read_parquet.html)
  - [Apache Parquet](https://parquet.apache.org/)
  - [Apache Arrow](https://arrow.apache.org/)

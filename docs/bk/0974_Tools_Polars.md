-----

| Title     | Tools Polars                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:25:02Z`                               |
| Updated @ | `2026-12-17T10:25:02Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/974) |

-----

# Polars

Polars 是用 **Rust** 编写的 DataFrame 库，设计目标是**速度与内存效率**：多线程并行、基于 Arrow
的列式内存、**懒执行 + 查询优化**。在单机、数十 GB 以内的数据上，通常比 pandas
快数倍到数十倍。表达力上它采用**表达式 API**，而不是 pandas 的索引风格。

## 安装

``` bash
pip install polars
```

## 与 pandas 的核心差异

|        | pandas                   | Polars                     |
| ------ | ------------------------ | -------------------------- |
| 行索引    | 有 Index                  | **没有索引**，行只靠位置             |
| 执行方式   | 逐步立即执行                   | 支持**懒执行**（先构建计划，再优化执行）     |
| 并行     | 基本单线程                    | 自动多线程                      |
| 内存布局   | NumPy（`object` 字符串）      | Arrow 列式（字符串、缺失值高效）        |
| 缺失值    | `NaN` / `None` / `NA` 混用 | 统一的 `null`（`NaN` 单独表示浮点非数） |
| 修改     | 可原地赋值                    | 数据**不可变**，返回新对象            |
| API 风格 | 方法 + 布尔索引                | **表达式**（`pl.col("a") ...`） |

pandas 的索引、类型与对齐机制见 [set\_index 与
reset\_index](0919_Pandas_UseCase_set_index.md)、[dtype
与类型系统](0909_Pandas_dtype.md)，Polars 没有对应概念。

## 基础用法

``` python
import polars as pl

df = pl.DataFrame({
    "city": ["BJ", "BJ", "SH", "SH", "SH"],
    "sales": [10, 20, 30, 40, 50],
    "qty": [1, 2, 3, 4, 5],
})

df.head()
df.schema                              # 列名 -> 类型
df.describe()
```

### select / filter / with\_columns

``` python
df.select(["city", "sales"])
df.select(pl.col("sales") * 2)

df.filter(pl.col("sales") > 20)
df.filter((pl.col("city") == "SH") & (pl.col("qty") > 3))

df.with_columns(
    (pl.col("sales") / pl.col("qty")).alias("price"),          # 新增列
    pl.col("city").str.to_lowercase(),                          # 修改列（同名即覆盖）
)
```

与 pandas 对照：

| pandas                        | Polars                                                    |
| ----------------------------- | --------------------------------------------------------- |
| `df["c"] = df["a"] + df["b"]` | `df.with_columns((pl.col("a") + pl.col("b")).alias("c"))` |
| `df[df["a"] > 1]`             | `df.filter(pl.col("a") > 1)`                              |
| `df[["a", "b"]]`              | `df.select("a", "b")`                                     |
| `df.sort_values("a")`         | `df.sort("a")`                                            |
| `df.drop_duplicates()`        | `df.unique()`                                             |
| `df.rename(columns=...)`      | `df.rename({...})`                                        |

### 分组聚合

``` python
df.group_by("city").agg(
    pl.col("sales").sum().alias("total"),
    pl.col("sales").mean().alias("avg"),
    pl.len().alias("n"),
)
```

对应 pandas 的 [groupby](0938_Pandas_UseCase_groupby.md) 与 [agg
多聚合](0939_Pandas_UseCase_agg.md)。窗口运算用 `over`，相当于 `transform`：

``` python
df.with_columns(
    (pl.col("sales") / pl.col("sales").sum().over("city")).alias("share")      # 见 transform 与 filter
)
```

### 连接与重塑

``` python
df.join(other, on="city", how="left")           # how: inner / left / full / semi / anti / cross
df.pivot(on="city", index="year", values="sales", aggregate_function="sum")
df.unpivot(index="name", on=["math", "eng"])    # 即旧版的 melt
df.explode("tags")
pl.concat([df1, df2], how="vertical")
```

对应 [merge 与 join 类型](0932_Pandas_UseCase_MergeJoin.md)、[pivot 与
pivot\_table](0933_Pandas_UseCase_pivot.md)、[melt](0934_Pandas_UseCase_melt.md)、[explode](0936_Pandas_UseCase_explode.md)。

## 懒执行（LazyFrame）

``` python
lf = (
    pl.scan_csv("big.csv")                    # 不读取，只记录「要读这个文件」
      .filter(pl.col("year") >= 2020)
      .group_by("city")
      .agg(pl.col("sales").sum())
      .sort("sales", descending=True)
)

lf.explain()                                  # 查看优化后的执行计划
result = lf.collect()                         # 真正执行，得到 DataFrame
result = lf.collect(streaming=True)           # 流式引擎，处理大于内存的数据
```

优化器会自动做：

  - **谓词下推**：过滤尽量早做，读取阶段就丢弃不要的行；
  - **投影下推**：只读用到的列；
  - 公共子表达式复用、并行化。

这相当于自动完成了 [分块读取 chunksize](0972_Pandas_Performance_chunksize.md)
要手写的流程。读文件用 `scan_csv` / `scan_parquet`，见 [Parquet 与
Arrow](0968_Programing_Python_FileFormat_ParquetArrow.md)。

## 时间序列

``` python
df.with_columns(pl.col("date").str.to_datetime("%Y-%m-%d"))
df.group_by_dynamic("date", every="1mo").agg(pl.col("sales").sum())      # 相当于 resample
df.with_columns(pl.col("sales").rolling_mean(window_size=7))             # 相当于 rolling
df.with_columns(pl.col("sales").shift(1), pl.col("sales").diff())
```

对应 [resample](0944_Pandas_TimeSeries_resample.md)、[rolling 与
expanding](0945_Pandas_TimeSeries_rolling.md)、[shift
与差分](0946_Pandas_TimeSeries_shift_diff.md)。

## 与 pandas、NumPy 互转

``` python
pdf = df.to_pandas()                  # 需要 pyarrow
df = pl.from_pandas(pdf)
arr = df["sales"].to_numpy()
```

可以在同一个项目里按需选择：**Polars 做重型数据处理，结果转成 pandas 交给绘图、scikit-learn 等**。可视化见
[Pandas 可视化](0189_Pandas_Visualization.md)，建模见
[scikit-learn](0978_Tools_Sklearn.md)。

## 何时选择

| 场景                                    | 建议                                                        |
| ------------------------------------- | --------------------------------------------------------- |
| 数据 \> 1GB，速度 / 内存是瓶颈                  | Polars                                                    |
| 需要流式处理大于内存的文件                         | Polars 懒执行，或 [DuckDB](0966_Programing_database_DuckDB.md) |
| 喜欢 SQL                                | DuckDB（也能与 Polars 零拷贝互通）；Polars 也有 `pl.SQLContext`        |
| 与大量依赖 pandas 的库（statsmodels、部分绘图工具）配合 | pandas，或转换后使用                                             |
| 小数据、交互式探索                             | pandas 更熟悉，生态更丰富                                          |
| 现有大型 pandas 代码库想提速                    | 先考虑 [Modin](0976_Tools_Modin.md)（改动最小）                    |

## 注意事项

  - 没有 `inplace`，没有索引，**按列操作为主**，思维方式要从「改单元格」转为「写表达式」；
  - API 在 1.0 前后有较多更名（`groupby` → `group_by`，`melt` →
    `unpivot`），以所装版本文档为准；
  - 逐行 `apply` / `map_elements` 同样慢，应尽量使用内置表达式；
  - 字符串、时间的表达式在 `.str`、`.dt` 命名空间，与 pandas 类似，见 [str
    向量化字符串](0922_Pandas_UseCase_str.md)；
  - 生态上机器学习与可视化库对 pandas 支持更完整，但 Polars 的支持在迅速增加。

## Reference

  - [Polars User Guide](https://docs.pola.rs/)
  - [Migrating from
    pandas](https://docs.pola.rs/user-guide/migration/pandas/)

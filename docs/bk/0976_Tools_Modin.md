-----

| Title     | Tools Modin                                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:25:07Z`                               |
| Updated @ | `2026-12-17T10:25:07Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/976) |

-----

# Modin

Modin 是一个**即插即用**的 pandas 加速库：只需把 `import pandas as pd` 换成 `import
modin.pandas as pd`，其余代码不变，它会把 DataFrame 切成分区，在多个 CPU 核上并行执行 pandas
的操作。目标是「**用最小改动获得多核加速**」。

## 安装与使用

``` bash
pip install "modin[ray]"          # 或 "modin[dask]"，选一个并行引擎
```

``` python
# import pandas as pd
import modin.pandas as pd

df = pd.read_csv("big.csv")        # 并行读取
df.groupby("city")["sales"].sum()  # 并行执行
```

可以指定引擎：

``` python
import os
os.environ["MODIN_ENGINE"] = "ray"       # 或 "dask"、"unidist"；必须在 import modin 之前设置
```

## 原理

    modin.pandas.DataFrame
     └─ 按行 / 列切分成二维分区网格（每块是一个 pandas DataFrame）
         └─ 并行引擎（Ray / Dask）把各分区上的操作调度到多个核 / 进程执行

与 [Dask](0975_Tools_Dask.md) 的区别：Dask 暴露**懒执行的任务图**，用户需要
`.compute()`；Modin 保持 pandas 的**立即执行语义**，API 尽可能一模一样，用户几乎无感。

## 适合与不适合

| 适合                               | 不适合                                                                                          |
| -------------------------------- | -------------------------------------------------------------------------------------------- |
| 单机多核、数据中等偏大（几百 MB \~ 十几 GB）      | 数据很小（并行开销大于收益，可能更慢）                                                                          |
| 读 csv / Parquet 的大文件（读取并行化收益最明显） | 逐行 `iterrows` 等本来就慢的写法（仍然慢，需要改成向量化，见 [向量化与避免 iterrows](0970_Pandas_Performance_iterrows.md)） |
| 大量逐列 / 逐元素运算、`apply`、`groupby`   | 依赖很多小操作的交互探索（每次操作的调度开销）                                                                      |
| 想让存量 pandas 代码零改动提速              | 需要集群级扩展、复杂任务图控制（用 Dask / Spark）                                                              |

## 性能预期

  - **读 csv** 往往 2\~5 倍加速（取决于核数与磁盘）；
  - `apply` / `map` 类的 Python 函数可以并行，加速接近核数；
  - 内置的向量化运算本来就快，加速有限，有时反而更慢（分区合并开销）；
  - 小数据（\< 100 MB）通常 pandas 更快。

**一定要用你自己的数据和代码测速**：

``` python
%timeit pandas.read_csv("big.csv")
%timeit modin.pandas.read_csv("big.csv")
```

测速的方法见 [Notebook 基本操作](0887_Tools_Jupyter_Notebook_Basics.md)。

## 兼容性

Modin 实现了 pandas API 的大部分，对未实现的操作**自动回退到 pandas**（会给出 `UserWarning: ...
defaulting to pandas`），结果正确但失去并行性：

    UserWarning: `DataFrame.xxx` is not currently supported by PandasOnRay, defaulting to pandas implementation.

处理方式：

  - 查看支持情况：Modin 文档的 supported APIs 表；
  - 把不支持的步骤放在最后，或在 pandas 对象上做：

<!-- end list -->

``` python
import modin.pandas as mpd
import pandas

pdf = mdf._to_pandas()            # Modin -> pandas
mdf = mpd.DataFrame(pdf)          # pandas -> Modin
```

## 与 pandas 混用的注意点

  - 每个 Modin 操作的返回类型仍是 Modin 对象，传给只认 pandas
    的库（部分绘图、scikit-learn、statsmodels）前先转换为 pandas，见
    [Pandas 可视化](0189_Pandas_Visualization.md)；
  - 行为差异：行的顺序、索引类型、dtype 推断在极端情况下可能与 pandas 稍有不同；
  - 内存：并行引擎自身有开销（Ray 对象存储），进程间的数据传输会占额外内存；
  - 调试：错误堆栈比 pandas 更长，涉及引擎内部；
  - 引擎启动：首次使用会初始化 Ray / Dask，有数秒的启动时间。

## 内存与资源

``` python
import ray
ray.init(num_cpus=8, object_store_memory=8 * 1024**3)      # 手动限制资源
```

数据大于内存时，Ray 对象存储会溢写到磁盘，性能显著下降；这类场景更适合
[DuckDB](0966_Programing_database_DuckDB.md)、[Polars](0974_Tools_Polars.md)
的流式处理，或 Dask 的分区处理，见 [分块读取
chunksize](0972_Pandas_Performance_chunksize.md)。

## 选择决策

    数据能放进内存、速度可以接受？ ────────────→ pandas（先优化代码，见向量化）
            │ 不够快
            ▼
    想一行不改就加速？ ─────────────────────────→ Modin
            │ 效果不明显 / 想要更大提速
            ▼
    单机，愿意改写代码？ ───────────────────────→ Polars / DuckDB
            │
    大于内存 / 多机集群？ ──────────────────────→ Dask / Spark

## 常见问题

| 现象                          | 处理                                                   |
| --------------------------- | ---------------------------------------------------- |
| 比 pandas 还慢                 | 数据太小；或操作回退到 pandas；用较小分区数                            |
| `defaulting to pandas` 警告很多 | 这些操作没有并行实现，考虑改写，或转 pandas 处理该步                       |
| `ray` 启动失败 / 端口占用           | 重启 Python 进程；设置 `ray.init(ignore_reinit_error=True)` |
| Notebook 卡住                 | 引擎初始化中或资源不足；先 `import modin.pandas` 单独执行等待完成         |
| 与其他库不兼容                     | 转换为 pandas 后再用                                       |

## Reference

  - [Modin Documentation](https://modin.readthedocs.io/)
  - [Modin: supported pandas
    API](https://modin.readthedocs.io/en/stable/supported_apis/index.html)
  - [Ray](https://docs.ray.io/)

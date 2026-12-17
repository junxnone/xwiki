-----

| Title     | Pandas Performance category                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:24:56Z`                               |
| Updated @ | `2026-12-17T10:24:56Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/971) |

-----

# category 类型节省内存

pandas 默认把字符串存成 `object`：每个元素都是独立的 Python
字符串对象，**重复的值会重复占用内存**。`category`
类型把列里的不同取值存一份「字典」，每行只存一个小整数编码，对\*\*重复值多（低基数）\*\*的列能省下大部分内存，并加快分组、排序。dtype
概览见 [dtype 与类型系统](0909_Pandas_dtype.md)。

## 原理

    object 列：  ["BJ", "SH", "BJ", "BJ", "GZ", "SH", ...]   每行一个字符串对象
    category：   categories = ["BJ", "GZ", "SH"]            字典，只存一次
                 codes      = [0, 2, 0, 0, 1, 2, ...]       每行只存一个 int8/int16

## 效果

``` python
import pandas as pd
import numpy as np

n = 1_000_000
s = pd.Series(np.random.choice(["BJ", "SH", "GZ", "SZ"], size=n))

s.memory_usage(deep=True) / 1e6                         # 约 60 MB（object）
s.astype("category").memory_usage(deep=True) / 1e6      # 约 1 MB
```

查看整张表：

``` python
df.info(memory_usage="deep")
df.memory_usage(deep=True).sort_values(ascending=False)
```

`deep=True` 才会计入 `object` 列中字符串本身的内存，默认值会严重低估。

## 何时使用

| 适合                          | 不适合                   |
| --------------------------- | --------------------- |
| 不同取值很少、重复很多（性别、省份、等级、状态、国家） | 几乎每行都不同（ID、姓名、自由文本）   |
| 要对列做分组、排序、`value_counts`    | 需要对列做大量字符串操作（要反复转换回来） |
| 数据量大（百万行以上）                 | 很小的表（收益不明显）           |
| 想表示**有序类别**（低 \< 中 \< 高）    |                       |

经验法则：**唯一值个数 / 行数 \< 50%**，尤其 \< 5% 时，转 `category` 收益显著。检查：

``` python
(df.select_dtypes("object").nunique() / len(df)).sort_values()
```

## 转换

``` python
df["city"] = df["city"].astype("category")

# 批量
for col in df.select_dtypes("object"):
    if df[col].nunique() / len(df) < 0.5:
        df[col] = df[col].astype("category")

# 读取时直接指定
pd.read_csv("big.csv", dtype={"city": "category", "level": "category"})
```

读取参数见 [read\_csv 常用参数](0910_Pandas_UseCase_read_csv.md)。

## 有序类别

``` python
level = pd.Categorical(["low", "high", "mid", "low"], categories=["low", "mid", "high"], ordered=True)
s = pd.Series(level)
s.sort_values()                          # 按 low < mid < high 排序，而不是字母序
s > "low"                                # 可比较大小
s.max()
```

用于有顺序的评级、学历、尺码。也是 [分箱 cut qcut](0924_Pandas_UseCase_cut_qcut.md) 的结果类型。

## .cat 访问器

``` python
s.cat.categories                         # 取值字典
s.cat.codes                              # 整数编码
s.cat.add_categories(["extra"])
s.cat.remove_unused_categories()         # 删掉没用到的类别（过滤后的残留）
s.cat.rename_categories({"low": "L"})    # 对类别重命名，比对每个元素 map 快得多
s.cat.set_categories(["low", "mid", "high"])
```

对大量重复值做清洗时，**只对类别字典处理一次**，比逐行处理快：

``` python
s_cat = s.astype("category")
s_cat = s_cat.cat.rename_categories(lambda x: x.strip().lower())
```

## 注意事项

### 过滤后残留未使用的类别

``` python
df2 = df[df["city"] == "BJ"]
df2["city"].cat.categories          # 仍然是全部 4 个类别
df2["city"].value_counts()          # 多出 count=0 的行
df2["city"] = df2["city"].cat.remove_unused_categories()
```

### groupby 会产生空分组

``` python
df.groupby("city")["sales"].sum()                     # 对未出现的类别也输出一行（0 或 NaN）
df.groupby("city", observed=True)["sales"].sum()      # 只统计实际出现的
```

分组见 [groupby](0938_Pandas_UseCase_groupby.md)，建议一律加
`observed=True`（未来版本默认值将改变）。

### 赋值不在类别里的值会报错

``` python
s[0] = "NEW"            # TypeError / ValueError: Cannot setitem on a Categorical with a new category
s = s.cat.add_categories("NEW"); s[0] = "NEW"       # 先加类别
```

### 拼接类别不同的列退化为 object

``` python
pd.concat([df1, df2])          # 两边 category 的字典不同 -> 变回 object
# 先统一类别
from pandas.api.types import union_categoricals
```

见 [concat](0931_Pandas_UseCase_concat.md)。

### 与数值运算

`category` 列不能直接 `sum()` / `mean()`。数值型的低基数列（如 0/1 标志）用小整数类型更合适：

``` python
df["flag"] = df["flag"].astype("int8")
```

## 与其他节省内存手段配合

| 手段                | 说明                                                                                      |
| ----------------- | --------------------------------------------------------------------------------------- |
| 数值降精度             | `float64 → float32`；`int64 → int32 / int16 / int8`（`pd.to_numeric(downcast="integer")`） |
| 只读需要的列            | `read_csv(usecols=[...])`                                                               |
| `string[pyarrow]` | 高基数字符串更省内存，见 [Parquet 与 Arrow](0968_Programing_Python_FileFormat_ParquetArrow.md)       |
| 稀疏数据              | `pd.arrays.SparseArray`                                                                 |
| 分块处理              | 见 [分块读取 chunksize](0972_Pandas_Performance_chunksize.md)                                |

``` python
for col in df.select_dtypes("integer"):
    df[col] = pd.to_numeric(df[col], downcast="integer")
for col in df.select_dtypes("float"):
    df[col] = pd.to_numeric(df[col], downcast="float")
```

## 存储时的表现

Parquet 能无损保存 `category`（字典编码），读回仍是 `category`，见 [读写
Parquet](0913_Pandas_UseCase_IO_Parquet.md)；csv 不保留类型，读回来是 `object`。

## 常见问题

| 现象                                                                     | 处理                                    |
| ---------------------------------------------------------------------- | ------------------------------------- |
| 转 category 后内存反而更大                                                     | 唯一值太多，字典本身很大                          |
| 比较两列报 `Categoricals can only be compared if 'categories' are the same` | 统一类别后再比较，或转回 `object`                 |
| `fillna` 报错                                                            | 填充值必须是已有类别，先 `add_categories`         |
| 导出的结果显示编码数字                                                            | 用 `.astype(str)` 或检查是否误用了 `cat.codes` |

## Reference

  - [Categorical
    data](https://pandas.pydata.org/docs/user_guide/categorical.html)
  - [Scaling to large
    datasets](https://pandas.pydata.org/docs/user_guide/scale.html)

-----

| Title     | Pandas dtype                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:00:36Z`                               |
| Updated @ | `2026-12-17T10:00:36Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/909) |

-----

# dtype 与类型系统

pandas 的每一列（Series）都有一个 **dtype**，它决定了该列占用多少内存、支持哪些运算、缺失值如何表示。dtype
选对了，既省内存又少出错；选错了，常见的现象是「数字被当成字符串」「整数列因为有缺失值变成浮点」。

## 查看 dtype

``` python
import pandas as pd

df = pd.DataFrame({
    "id": [1, 2, 3],
    "name": ["a", "b", "c"],
    "score": [90.5, 80.0, None],
    "date": pd.to_datetime(["2024-01-01", "2024-01-02", "2024-01-03"]),
})
df.dtypes
# id               int64
# name            object
# score          float64
# date    datetime64[ns]
```

`df.info()` 在列出 dtype 的同时给出非空计数和内存占用，见 [head tail info
describe](0915_Pandas_UseCase_HeadInfoDescribe.md)。

## 常见 dtype

| dtype                        | 说明                   | 缺失值                     |
| ---------------------------- | -------------------- | ----------------------- |
| `int64` / `int32` / `int8` … | NumPy 整数             | 不支持，出现 NaN 会变 `float64` |
| `float64` / `float32`        | NumPy 浮点             | `NaN`                   |
| `bool`                       | 布尔                   | 不支持，出现缺失会变 `object`     |
| `object`                     | 通用，常用于字符串            | `None` / `NaN`          |
| `datetime64[ns]`             | 时间戳                  | `NaT`                   |
| `timedelta64[ns]`            | 时间差                  | `NaT`                   |
| `category`                   | 分类，内部用整数编码           | `NaN`                   |
| `string`                     | pandas 的字符串类型        | `<NA>`                  |
| `Int64` `Float64` `boolean`  | 可空类型（nullable，首字母大写） | `<NA>`                  |

NumPy 层面的 dtype 含义见 [ndarray 与 dtype](0894_Tools_Numpy_ndarray.md)。

## 缺失值导致的类型变化

``` python
pd.Series([1, 2, None]).dtype       # float64：整数列被迫变浮点
pd.Series([1, 2, None], dtype="Int64")   # Int64：保持整数，缺失为 <NA>
```

可空类型（`Int64`、`Float64`、`boolean`、`string`）用统一的 `pd.NA`
表示缺失，可以避免上述转换。缺失值的更多细节见
[缺失值与特殊值](0187_Pandas_UseCase_SpecialValue.md)。

## 类型转换

``` python
df["id"] = df["id"].astype("int32")
df["score"] = df["score"].astype("Float64")
df["name"] = df["name"].astype("category")
```

`astype` 遇到无法转换的值会抛错。从字符串转数值/时间，更安全的是：

``` python
pd.to_numeric(s, errors="coerce")     # 失败变 NaN
pd.to_datetime(s, errors="coerce")    # 失败变 NaT
```

批量自动推断更合适的类型：

``` python
df = df.convert_dtypes()      # 转成可空类型，如 Int64 / string / boolean
```

## 读取时指定 dtype

``` python
pd.read_csv("data.csv",
            dtype={"id": "int32", "zip": "string"},
            parse_dates=["date"])
```

编号、邮编、手机号这类「看起来像数字的标识」应当读成字符串，避免丢失前导 0，参数见 [read\_csv
常用参数](0910_Pandas_UseCase_read_csv.md)。

## category 类型

当某列只有少量不同取值（性别、省份、等级）时，转 `category` 能显著省内存：

``` python
s = pd.Series(["A", "B", "A", "C"] * 100000)
s.memory_usage(deep=True)                     # 约几十 MB
s.astype("category").memory_usage(deep=True)  # 约 0.4 MB
```

还可以指定顺序，使排序和比较有意义：

``` python
pd.Categorical(["low", "high"], categories=["low", "mid", "high"], ordered=True)
```

## 按类型选择列

``` python
df.select_dtypes(include="number")
df.select_dtypes(include=["object", "category"])
df.select_dtypes(exclude="datetime")
```

## 检查类型的函数

``` python
from pandas.api.types import is_numeric_dtype, is_string_dtype, is_datetime64_any_dtype
is_numeric_dtype(df["score"])
```

## 常见问题

| 现象            | 原因 / 处理                                                              |
| ------------- | -------------------------------------------------------------------- |
| 数字列是 `object` | 含有无法解析的字符串（如 `"N/A"`、`"1,000"`），用 `to_numeric(errors="coerce")` 或先清洗 |
| 整数变 `float64` | 含缺失值，使用 `Int64`                                                      |
| 日期是 `object`  | 未解析，用 `to_datetime` 或读取时 `parse_dates`                               |
| 内存占用过大        | `object` 列用 `category`；数值用更小的 `int32` / `float32`                    |

## Reference

  - [pandas Data
    types](https://pandas.pydata.org/docs/user_guide/basics.html#dtypes)
  - [Nullable integer data
    type](https://pandas.pydata.org/docs/user_guide/integer_na.html)
  - [Categorical
    data](https://pandas.pydata.org/docs/user_guide/categorical.html)

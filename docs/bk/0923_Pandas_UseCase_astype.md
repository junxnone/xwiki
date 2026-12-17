-----

| Title     | Pandas UseCase astype                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:04:11Z`                               |
| Updated @ | `2026-12-17T10:04:11Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/923) |

-----

# 类型转换 astype

数据读进来后，类型经常不对：数字被读成字符串、日期是 `object`、整数因为缺失变成浮点。`astype` 以及
`to_numeric`、`to_datetime` 等函数用于把列转成合适的类型。dtype 的概念见 [dtype
与类型系统](0909_Pandas_dtype.md)。

## astype 基本用法

``` python
import pandas as pd

df = pd.DataFrame({"a": ["1", "2", "3"], "b": [1.0, 2.0, 3.0], "c": [0, 1, 1]})

df["a"] = df["a"].astype(int)
df["b"] = df["b"].astype("float32")
df["c"] = df["c"].astype(bool)

# 一次转多列
df = df.astype({"a": "int32", "b": "float32"})
```

`astype` 总是返回**新对象**，需要赋值回去。

## 常见目标类型

| 写法                                | 结果                                                    |
| --------------------------------- | ----------------------------------------------------- |
| `int` / `"int32"`                 | NumPy 整数                                              |
| `float` / `"float32"`             | NumPy 浮点                                              |
| `str` / `"string"`                | 字符串（`str` 得到 `object`，`"string"` 得到 pandas string 类型） |
| `bool`                            | 布尔                                                    |
| `"category"`                      | 分类                                                    |
| `"datetime64[ns]"`                | 时间                                                    |
| `"Int64"` `"Float64"` `"boolean"` | 可空类型，支持缺失值                                            |

## 容易出错的情形

### 含有缺失值

``` python
pd.Series([1, 2, None]).astype(int)           # IntCastingNaNError
pd.Series([1, 2, None]).astype("Int64")       # 正确，缺失为 <NA>
pd.Series([1, 2, None]).astype(float)         # 保持 NaN
```

### 含有无法转换的值

``` python
pd.Series(["1", "2", "N/A"]).astype(int)      # ValueError: invalid literal
```

不确定数据是否干净时，不要直接 `astype`，用转换函数配合 `errors="coerce"`：

``` python
pd.to_numeric(s, errors="coerce")      # 无法转换的变 NaN
pd.to_datetime(s, errors="coerce")     # 无法转换的变 NaT
```

转换后看看有多少值被当成了缺失，以免掩盖问题：

``` python
converted = pd.to_numeric(s, errors="coerce")
bad = s[converted.isna() & s.notna()]
bad.unique()                 # 查看哪些值没转成功
```

### 浮点转整数会截断

``` python
pd.Series([1.9, -1.9]).astype(int)     # [1, -1]，向零截断，不是四舍五入
pd.Series([1.9, -1.9]).round().astype(int)   # [2, -2]
```

### 数字字符串带符号

千分位、货币符号、百分号需要先清洗：

``` python
s = pd.Series(["1,234", "$5,678.9", "12%"])
cleaned = s.str.replace(r"[,$%]", "", regex=True)
pd.to_numeric(cleaned)
```

清洗用的 `.str` 方法见 [str 向量化字符串](0922_Pandas_UseCase_str.md)。

## 日期转换

``` python
pd.to_datetime("2024-01-05")
pd.to_datetime(s, format="%Y/%m/%d")           # 指定格式，更快更准确
pd.to_datetime(s, unit="s")                    # 从时间戳（秒）转换
pd.to_datetime(df[["year", "month", "day"]])   # 由多列组合
```

指定 `format` 能避免日月歧义（`01/02/2024` 是 1 月 2 日还是 2 月 1 日）和逐个猜测格式的性能损耗。

## 布尔转换

``` python
s = pd.Series(["yes", "no", "yes"])
s.map({"yes": True, "no": False})              # 推荐：显式映射
s.astype(bool)                                 # 非空字符串全是 True！
```

`astype(bool)` 对字符串只判断「是否非空」，`"False"`、`"0"` 都会变成 `True`，务必用映射。

## 转 category 节省内存

``` python
df["city"] = df["city"].astype("category")
df.memory_usage(deep=True)
```

适合重复值很多的列。分类的更多用法见 [分箱 cut qcut](0924_Pandas_UseCase_cut_qcut.md)。

## 自动推断

``` python
df = df.convert_dtypes()            # 转成可空类型（Int64 / string / boolean）
df = df.infer_objects()             # 把 object 列尝试转成更具体的类型
```

## 读取时就指定

比读取后再转换更省内存、更不易出错：

``` python
pd.read_csv("data.csv", dtype={"id": "string", "n": "int32"}, parse_dates=["date"])
```

见 [read\_csv 常用参数](0910_Pandas_UseCase_read_csv.md)。

## 转换前后的检查

``` python
df.dtypes
df.info()
df.select_dtypes(include="object").nunique()     # 看哪些 object 列适合转 category
```

## Reference

  - [DataFrame.astype](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.astype.html)
  - [pandas.to\_numeric](https://pandas.pydata.org/docs/reference/api/pandas.to_numeric.html)
  - [pandas.to\_datetime](https://pandas.pydata.org/docs/reference/api/pandas.to_datetime.html)

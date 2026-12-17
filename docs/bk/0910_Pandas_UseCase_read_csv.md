-----

| Title     | Pandas UseCase read\_csv                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:00:38Z`                               |
| Updated @ | `2026-12-17T10:00:38Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/910) |

-----

# read\_csv 常用参数

`pd.read_csv` 是 pandas 最常用的入口，参数多达五十余个，但日常只需掌握下面这些。读写其他格式见
[读写文件](0188_Pandas_UseCase_IO.md)，写出 csv 的小例子见 [list 保存为
csv](0183_Pandas_UseCase_list2csv.md)。

## 基本形式

``` python
import pandas as pd

df = pd.read_csv("data.csv")
df = pd.read_csv("https://example.com/data.csv")    # 也可以是 URL
df = pd.read_csv(io.StringIO(text))                 # 或文件对象 / 字符串
```

## 分隔符与表头

| 参数           | 说明                          | 示例                                |
| ------------ | --------------------------- | --------------------------------- |
| `sep`        | 分隔符，默认 `,`                  | `sep="\t"`、`sep=";"`、`sep=r"\s+"` |
| `header`     | 表头所在行，`None` 表示没有表头         | `header=None`                     |
| `names`      | 自定义列名                       | `names=["a", "b", "c"]`           |
| `skiprows`   | 跳过开头的行（数字或列表）               | `skiprows=3`                      |
| `skipfooter` | 跳过末尾的行（需 `engine="python"`） | `skipfooter=1`                    |
| `comment`    | 以该字符开头的行视为注释                | `comment="#"`                     |
| `nrows`      | 只读前 N 行，用于预览大文件             | `nrows=1000`                      |

``` python
pd.read_csv("raw.txt", sep=r"\s+", header=None, names=["x", "y"], comment="#")
```

## 选择列与索引

| 参数          | 说明                            |
| ----------- | ----------------------------- |
| `usecols`   | 只读指定列（名称列表、位置列表或函数），省内存最直接的办法 |
| `index_col` | 把某列作为行索引                      |

``` python
pd.read_csv("data.csv", usecols=["id", "date", "value"], index_col="id")
```

## 类型控制

| 参数                             | 说明                                   |
| ------------------------------ | ------------------------------------ |
| `dtype`                        | 指定列类型，如 `{"zip": str, "n": "int32"}` |
| `parse_dates`                  | 解析为时间，如 `["date"]`                   |
| `date_format`                  | 指定时间格式（pandas 2.0+），如 `"%Y-%m-%d"`   |
| `converters`                   | 对某列逐值调用函数转换                          |
| `true_values` / `false_values` | 哪些字符串视为布尔值                           |

``` python
pd.read_csv("data.csv",
            dtype={"zip": "string"},
            parse_dates=["date"], date_format="%Y/%m/%d")
```

标识类字段（邮编、手机号、身份证）一律读成字符串，否则 `00123` 会变成 `123`。dtype 的详细说明见 [dtype
与类型系统](0909_Pandas_dtype.md)。

## 缺失值

``` python
pd.read_csv("data.csv",
            na_values=["", "NA", "N/A", "-", "null"],   # 额外视为缺失的字符串
            keep_default_na=True)                        # 同时保留默认的缺失标记
```

默认已把 `""`、`NA`、`NaN`、`null` 等当作缺失；某些文件用 `-`、`?`、`未知` 表示缺失时要手动补充，之后处理见
[缺失值与特殊值](0187_Pandas_UseCase_SpecialValue.md)。

## 编码

中文文件最常见的读取失败是编码问题：

``` python
pd.read_csv("data.csv", encoding="utf-8")        # 默认
pd.read_csv("data.csv", encoding="utf-8-sig")    # 带 BOM（Excel 另存的 UTF-8）
pd.read_csv("data.csv", encoding="gbk")          # Windows 中文常见
```

报 `UnicodeDecodeError` 时依次尝试 `utf-8-sig`、`gbk`，或用 `chardet` 探测。

## 大文件

``` python
# 分块读取
for chunk in pd.read_csv("big.csv", chunksize=100_000):
    process(chunk)

# 压缩文件直接读
pd.read_csv("data.csv.gz")           # 根据后缀自动识别 gzip / zip / bz2 / xz
```

更多内存优化技巧：只读需要的列（`usecols`）、给列指定小的 dtype、对低基数字符串列用 `category`。

## 常见错误

| 报错                                   | 处理                                                             |
| ------------------------------------ | -------------------------------------------------------------- |
| `ParserError: Error tokenizing data` | 某行字段数不一致；检查 `sep`、引号，或 `on_bad_lines="skip"`                   |
| `UnicodeDecodeError`                 | 调整 `encoding`                                                  |
| 列名带空格或 BOM（`﻿id`）                    | 用 `encoding="utf-8-sig"`；`df.columns = df.columns.str.strip()` |
| 所有列合并成一列                             | `sep` 不对                                                       |
| `DtypeWarning: mixed types`          | 同一列类型混杂；显式指定 `dtype` 或 `low_memory=False`                      |

## 写出 csv

``` python
df.to_csv("out.csv", index=False, encoding="utf-8-sig")
```

  - `index=False` 避免多出一列索引；
  - 给 Excel 打开的中文 csv 用 `utf-8-sig`；
  - 如果列里存的是 list，读回来会变成字符串，见 [csv 中 list 变
    str](0213_Pandas_Issues_csvliststr.md)。

## Reference

  - [pandas.read\_csv](https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html)
  - [IO tools: CSV & text
    files](https://pandas.pydata.org/docs/user_guide/io.html#csv-text-files)

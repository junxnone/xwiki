-----

| Title     | Pandas UseCase str                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:04:09Z`                               |
| Updated @ | `2026-12-17T10:04:09Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/922) |

-----

# str 向量化字符串

pandas 在 Series 上提供 `.str` 访问器，把常用的字符串操作**批量应用到整列**，并且自动跳过缺失值。它比
`apply(lambda x: ...)` 简洁，也更不容易因 NaN 出错。更多清洗用例见
[字符串处理](0204_Pandas_UseCase_string.md)，正则语法见
[正则表达式](0206_Programing_regex.md)。

## 基本用法

``` python
import pandas as pd

s = pd.Series([" Alice ", "bob", None, "CHARLIE"])

s.str.strip()          # 去首尾空白
s.str.lower()          # 小写
s.str.upper()
s.str.title()
s.str.len()            # 长度，缺失值保持 NaN
```

对缺失值：结果是 NaN，不会抛 `AttributeError`。这也是它优于直接 `s.apply(str.strip)` 的原因之一。

## 常用方法

| 类别  | 方法                                                                 | 说明                 |
| --- | ------------------------------------------------------------------ | ------------------ |
| 大小写 | `lower` `upper` `title` `capitalize`                               |                    |
| 去空白 | `strip` `lstrip` `rstrip`                                          | 可指定字符              |
| 判断  | `contains` `startswith` `endswith` `isnumeric` `isalpha` `isdigit` | 返回布尔               |
| 查找  | `find` `index` `count`                                             |                    |
| 替换  | `replace`                                                          | 默认按正则，见下           |
| 切分  | `split` `rsplit` `partition`                                       | 返回列表或多列            |
| 拼接  | `cat` `join`                                                       |                    |
| 提取  | `extract` `extractall` `findall` `get`                             | 正则 / 下标取值          |
| 补齐  | `pad` `zfill` `center`                                             | 如 `s.str.zfill(5)` |
| 切片  | `slice` / `s.str[0:3]`                                             |                    |
| 编码  | `encode` `decode`                                                  |                    |
| 哑变量 | `get_dummies`                                                      | 把「a|b|c」拆成 0/1 列   |

## 筛选

``` python
df[df["name"].str.contains("ali", case=False, na=False)]
df[df["email"].str.endswith("@example.com", na=False)]
df[df["code"].str.match(r"^[A-Z]{2}\d{4}$")]
```

`na=False` 把缺失值当作「不匹配」，否则布尔结果里含 NaN，作为掩码会报错。

## replace

``` python
s.str.replace("-", "")                           # 普通替换
s.str.replace(r"\s+", " ", regex=True)           # 正则：多个空白变一个
s.str.replace(r"(\d+)-(\d+)", r"\2-\1", regex=True)   # 分组引用
```

pandas 2.0 起 `regex` 默认为 `False`（字面量替换），需要正则时显式指定
`regex=True`；旧版本默认按正则处理，升级时注意行为变化。

## split 与展开

``` python
s = pd.Series(["a,b,c", "d,e"])
s.str.split(",")                      # 每个元素变成列表
s.str.split(",", expand=True)         # 展开成多列（不足补 None）
s.str.split(",", n=1, expand=True)    # 只切一次
s.str.split(",").str[0]               # 取列表的第一个
s.str.split(",").explode()            # 一行展开成多行
```

## extract：用正则提取

``` python
s = pd.Series(["order-123", "order-4567", "bad"])
s.str.extract(r"(\d+)")                          # 第一个捕获组 -> DataFrame
s.str.extract(r"order-(?P<num>\d+)")             # 命名组作为列名
s.str.extract(r"(\d+)", expand=False)            # 返回 Series
s.str.extractall(r"(\d)")                        # 所有匹配，MultiIndex 结果
```

提取出的数字列通常还需要转类型，见 [类型转换 astype](0923_Pandas_UseCase_astype.md)。

## 访问元素与拼接

``` python
s.str[0]               # 第一个字符
s.str[:3]              # 前 3 个字符
s.str.cat(sep="; ")    # 整列拼成一个字符串
df["full"] = df["first"].str.cat(df["last"], sep=" ")
# 或者直接用 + 号
df["first"] + " " + df["last"]
```

## 类型建议

``` python
s = s.astype("string")      # pandas 的 string dtype，缺失值是 <NA>，行为更一致
s.str.len()                 # 返回可空整数 Int64
```

`object` 列里混入非字符串（数字、列表）时，`.str` 会得到 NaN 或报错 `Can only use .str accessor
with string values`，先检查 `s.map(type).value_counts()`，见
[value\_counts](0916_Pandas_UseCase_value_counts.md)。

## 性能

`.str` 方法内部仍是 Python 级别的循环（对每个元素调用字符串函数），速度大致与列表推导相当，不像数值运算那样有数量级的提升。

  - 数据量大时，使用 `string[pyarrow]` 类型可以明显加快：`s.astype("string[pyarrow]")`；
  - 重复值很多时，先转 `category` 再处理，只对唯一值计算一次：

<!-- end list -->

``` python
cat = s.astype("category")
cat.cat.rename_categories(lambda x: x.strip().lower())
```

## 常见清洗配方

``` python
# 统一格式：去空白 + 转小写 + 合并连续空格
s = s.str.strip().str.lower().str.replace(r"\s+", " ", regex=True)

# 去掉非数字字符后转数值
pd.to_numeric(s.str.replace(r"[^\d.]", "", regex=True), errors="coerce")

# 手机号脱敏
s.str.replace(r"(\d{3})\d{4}(\d{4})", r"\1****\2", regex=True)

# 中文与字母分离、统计长度等：str.len 对中文按字符计，不是字节
```

## Reference

  - [Working with text
    data](https://pandas.pydata.org/docs/user_guide/text.html)
  - [Series.str](https://pandas.pydata.org/docs/reference/api/pandas.Series.str.html)

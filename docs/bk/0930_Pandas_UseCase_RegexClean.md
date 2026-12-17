-----

| Title     | Pandas UseCase RegexClean                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:07:55Z`                               |
| Updated @ | `2026-12-17T10:07:55Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/930) |

-----

# 正则清洗文本

文本列的脏数据五花八门：多余空白、全半角混用、单位混杂、手机号格式不一、夹杂 HTML 标签。用 pandas 的 `.str`
方法配合正则表达式，可以批量清洗。正则语法见
[正则表达式](0206_Programing_regex.md)，`.str` 方法清单见 [str
向量化字符串](0922_Pandas_UseCase_str.md)。

## 常用清洗模式

``` python
import pandas as pd

s = pd.Series(["  Hello   World ", "TEL: 138-1234-5678", "<b>price</b>: ￥1,299.50", None])
```

### 空白与大小写

``` python
s.str.strip()                                    # 首尾空白
s.str.replace(r"\s+", " ", regex=True)           # 多个空白合并成一个
s.str.replace(r"[　\xa0]", " ", regex=True)  # 全角空格、不间断空格
s.str.lower()
```

### 去掉不需要的字符

``` python
s.str.replace(r"<[^>]+>", "", regex=True)         # 去 HTML 标签
s.str.replace(r"[^\w\s]", "", regex=True)         # 去标点（保留字母数字下划线和空白）
s.str.replace(r"[^\d.]", "", regex=True)          # 只保留数字和小数点
```

### 提取数值

``` python
s = pd.Series(["￥1,299.50", "$12", "约 3.5 万"])
nums = s.str.extract(r"(\d[\d,]*\.?\d*)", expand=False)    # 提取数字部分
nums = pd.to_numeric(nums.str.replace(",", ""), errors="coerce")
```

转换类型见 [类型转换 astype](0923_Pandas_UseCase_astype.md)。

### 提取结构化字段

``` python
logs = pd.Series(["2024-01-05 ERROR disk full", "2024-01-06 INFO ok"])
logs.str.extract(r"(?P<date>\d{4}-\d{2}-\d{2})\s+(?P<level>[A-Z]+)\s+(?P<msg>.*)")
#          date  level        msg
# 0  2024-01-05  ERROR  disk full
# 1  2024-01-06   INFO         ok
```

命名分组 `(?P<name>...)` 的名字直接成为列名。

## 校验格式

``` python
phone = pd.Series(["13812345678", "1381234", "abc", None])
valid = phone.str.fullmatch(r"1[3-9]\d{9}", na=False)
phone[~valid]                                     # 查看不合格的数据

email_ok = df["email"].str.match(r"^[\w.+-]+@[\w-]+\.[\w.-]+$", na=False)
```

| 方法          | 匹配范围          |
| ----------- | ------------- |
| `match`     | 从字符串**开头**匹配  |
| `fullmatch` | 要求**整个字符串**匹配 |
| `contains`  | 字符串中任意位置包含    |

## 脱敏与格式统一

``` python
# 手机号：138-1234-5678 / 138 1234 5678 / 13812345678 统一成 11 位
digits = s.str.replace(r"\D", "", regex=True)
# 脱敏
digits.str.replace(r"(\d{3})\d{4}(\d{4})", r"\1****\2", regex=True)
```

## 中文相关

``` python
s.str.contains(r"[一-龥]")                # 含中文
s.str.replace(r"[^一-龥]", "", regex=True)  # 只保留汉字
s.str.normalize("NFKC")                           # 全角转半角（ＡＢＣ１２３ → ABC123）
```

`normalize("NFKC")` 是处理全半角混用最省事的办法，一并规范化部分兼容字符。

## 单位统一

``` python
s = pd.Series(["10kg", "500 g", "2.5KG"])
val = s.str.extract(r"([\d.]+)\s*([a-zA-Z]+)")
val.columns = ["num", "unit"]
val["num"] = val["num"].astype(float)
factor = val["unit"].str.lower().map({"kg": 1000, "g": 1})
grams = val["num"] * factor
```

## 编译一次，多次使用

大量重复使用同一个复杂正则，可以预编译：

``` python
import re
pat = re.compile(r"\d{4}-\d{2}-\d{2}")
s.str.extract(pat)
```

## 性能与可维护性

  - `.str` 方法本质是逐行调用 Python 的 `re`，百万行以上会比较慢；先去重再处理能显著加速：

<!-- end list -->

``` python
uniq = df["raw"].drop_duplicates()
cleaned = uniq.str.replace(...)
df["clean"] = df["raw"].map(dict(zip(uniq, cleaned)))
```

  - 复杂正则加注释（`re.VERBOSE`）并写单元测试用例；
  - 清洗规则放到一个函数里，保留**原始列**，清洗结果写新列，便于回溯；
  - 清洗后用 `value_counts` 检查长尾，见
    [value\_counts](0916_Pandas_UseCase_value_counts.md)。

## 常见坑

| 现象                                                              | 原因                                                           |
| --------------------------------------------------------------- | ------------------------------------------------------------ |
| `str.replace(".", "")` 把所有字符都删了                                 | pandas 2.0 前默认 `regex=True`，`.` 匹配任意字符；字面量要转义或 `regex=False` |
| 布尔掩码含 NaN                                                       | 缺失值没有指定 `na=False`                                           |
| `AttributeError: Can only use .str accessor with string values` | 列里混有非字符串，先 `astype(str)` 或 `astype("string")`                |
| 贪婪匹配吃多了                                                         | `.*` 换成 `.*?`（非贪婪），或限定字符类                                    |

## Reference

  - [Working with text
    data](https://pandas.pydata.org/docs/user_guide/text.html)
  - [Python re — Regular expression
    operations](https://docs.python.org/3/library/re.html)

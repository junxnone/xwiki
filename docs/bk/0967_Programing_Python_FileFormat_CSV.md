-----

| Title     | Programing Python FileFormat CSV                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:21:04Z`                               |
| Updated @ | `2026-12-17T10:21:04Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/967) |

-----

# CSV 与编码问题

CSV（逗号分隔值）是数据交换最通用、也最「不规范」的格式：没有类型、没有统一的编码、各种软件的细节不一致。读 CSV
时遇到的乱码、列错位、前导零丢失，绝大多数都源于**编码**和**格式约定**。参数用法见
[read\_csv 常用参数](0910_Pandas_UseCase_read_csv.md)。

## 文本编码基础

| 编码                           | 说明                                                                    |
| ---------------------------- | --------------------------------------------------------------------- |
| `utf-8`                      | 现代通用编码，推荐用于存储和交换                                                      |
| `utf-8-sig`                  | 带 BOM（文件开头 3 字节 `EF BB BF`）的 UTF-8，**Excel 打开 UTF-8 csv 需要它才能正确显示中文** |
| `gbk` / `gb2312` / `gb18030` | 中文 Windows 的传统编码；`gb18030` 兼容最广                                       |
| `big5`                       | 繁体中文（台湾）                                                              |
| `utf-16`                     | Excel「Unicode 文本」导出的格式，制表符分隔                                          |
| `latin-1` / `cp1252`         | 西欧字符；`latin-1` 可以读取任意字节而不报错（但中文会是乱码）                                  |

乱码的本质：**用错误的编码去解读字节**。

``` python
"中文".encode("utf-8").decode("gbk", errors="replace")      # 得到类似「涓枃」的乱码
```

## 读取时的典型错误

``` python
pd.read_csv("data.csv")     # UnicodeDecodeError: 'utf-8' codec can't decode byte 0xd6 in position 0
```

出现 `0xd6`、`0xc4` 等高位字节，多半是 GBK 编码；解决：

``` python
pd.read_csv("data.csv", encoding="gbk")
pd.read_csv("data.csv", encoding="gb18030")        # GBK 解不了某些字时用它
pd.read_csv("data.csv", encoding="utf-8-sig")      # 开头有 BOM 时，避免第一个列名变成 "﻿id"
```

| 现象                                 | 编码线索                         |
| ---------------------------------- | ---------------------------- |
| `UnicodeDecodeError` 出现 0x80 以上的字节 | 不是 UTF-8，试 `gbk` / `gb18030` |
| 第一列名带不可见字符 `﻿id` / `ï»¿id`         | BOM，用 `utf-8-sig`            |
| 全部是 `锟斤拷`、`ä¸­æ–‡` 这类              | 已经被错误编码「二次转换」，需要回到原始文件       |
| 部分字符变成 `?` 或 `�`                   | 写入时用了无法表示这些字符的编码             |

## 探测编码

不知道文件编码时：

``` python
import chardet                      # 或 charset-normalizer

with open("data.csv", "rb") as f:
    raw = f.read(200_000)           # 读一部分字节即可
chardet.detect(raw)                 # {'encoding': 'GB2312', 'confidence': 0.99, ...}
```

``` bash
file -i data.csv                    # Linux / macOS
```

探测结果是**概率**，用小文件验证后再用，不要盲信 `confidence` 较低的结果。

### 逐个尝试

``` python
def read_csv_auto(path, **kw):
    for enc in ("utf-8-sig", "gb18030", "utf-16", "latin-1"):
        try:
            return pd.read_csv(path, encoding=enc, **kw)
        except UnicodeDecodeError:
            continue
    raise ValueError("无法识别编码")
```

`latin-1` 放最后，因为它不会报错，一定「成功」，但中文会是乱码。

### 容错读取

``` python
pd.read_csv("data.csv", encoding="utf-8", encoding_errors="replace")    # 无法解码的字节变成 �
```

只应用于「大部分正确、个别坏字节」的情况，并检查被替换的比例。

## 写出时的选择

``` python
df.to_csv("out.csv", index=False, encoding="utf-8")        # 通用，给程序用
df.to_csv("out.csv", index=False, encoding="utf-8-sig")    # 给 Excel 双击打开用
df.to_csv("out.csv", index=False, encoding="gbk")          # 老系统要求 GBK；遇到生僻字会报错
```

| 使用对象        | 建议                        |
| ----------- | ------------------------- |
| 其他程序 / 数据管道 | `utf-8`（无 BOM）            |
| 用 Excel 打开  | `utf-8-sig`               |
| 要求 GBK 的老系统 | `gb18030`（比 `gbk` 覆盖字符更全） |

## 格式细节

### 分隔符与引号

``` python
pd.read_csv("a.csv", sep=";")                  # 欧洲区域设置常用分号（逗号是小数点）
pd.read_csv("a.tsv", sep="\t")
pd.read_csv("a.csv", quotechar='"', escapechar="\\")
pd.read_csv("a.csv", decimal=",", thousands=".")    # 1.234,56 这样的数字
```

字段内本身含逗号、换行时，标准做法是用双引号包起来，引号本身用 `""` 转义。**手写 `split(",")` 解析 CSV 会出错**，用
`csv` 模块或 pandas。

### 换行符

Windows 是 `\r\n`，Unix 是 `\n`。用 Python `open` 写 CSV 时要加 `newline=""`，否则
Windows 会出现多余空行：

``` python
import csv
with open("out.csv", "w", newline="", encoding="utf-8-sig") as f:
    w = csv.writer(f)
    w.writerow(["id", "name"])
```

### 前导零与长数字

``` python
pd.read_csv("a.csv", dtype={"zip": str, "phone": str})      # 否则 00123 -> 123
```

用 Excel 打开再保存会让长数字变成科学计数法、前导零丢失，这是**Excel 的问题而非 CSV 的问题**：避免用 Excel
编辑标识类数据，或在导入向导里把列设为「文本」。dtype 的更多说明见 [dtype
与类型系统](0909_Pandas_dtype.md)。

### 缺失值标记

``` python
pd.read_csv("a.csv", na_values=["", "NA", "N/A", "-", "null", "未知"])
```

### list / 字典等嵌套内容

CSV 只能存纯文本，list 会被写成字符串，读回来要还原，见 [csv 中 list 变
str](0213_Pandas_Issues_csvliststr.md)、[list 保存为
csv](0183_Pandas_UseCase_list2csv.md)。

## 大文件与压缩

``` python
pd.read_csv("big.csv.gz")                              # 自动按扩展名解压
pd.read_csv("big.csv", chunksize=200_000)              # 分块，见 chunksize
df.to_csv("out.csv.gz", index=False, compression="gzip")
```

CSV 是文本格式：体积大、读写慢、类型会丢失。内部使用和反复读取的数据，建议转成 Parquet，见 [读写
Parquet](0913_Pandas_UseCase_IO_Parquet.md)。

## 排查清单

1.  `file -i` / `chardet` 确认编码；
2.  用文本编辑器（VS Code 右下角可看 / 切换编码）打开，确认分隔符、引号、表头；
3.  先 `nrows=5` 试读，检查列数是否对；
4.  `df.info()` 检查类型，见 [head tail info
    describe](0915_Pandas_UseCase_HeadInfoDescribe.md)；
5.  出现列错位：`on_bad_lines="warn"` 找到出问题的行；
6.  把「读取参数」写进代码里并注释原因，避免下次再踩。

## 常见问题

| 现象                              | 处理                                                                                                |
| ------------------------------- | ------------------------------------------------------------------------------------------------- |
| Excel 打开 UTF-8 csv 中文乱码         | 写出用 `utf-8-sig`                                                                                   |
| 读取后列名第一项怪异                      | BOM → `utf-8-sig`                                                                                 |
| 数据列数不一致 `Error tokenizing data` | 字段里含未转义的分隔符 / 引号；指定 `quoting` 或 `on_bad_lines`                                                    |
| 整个文件变成一列                        | `sep` 不对                                                                                          |
| 日期被当成字符串                        | `parse_dates` + `date_format`，见 [datetime 解析 to\_datetime](0942_Pandas_TimeSeries_to_datetime.md) |

## Reference

  - [pandas.read\_csv](https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html)
  - [Python csv module](https://docs.python.org/3/library/csv.html)
  - [Python codecs: Standard
    Encodings](https://docs.python.org/3/library/codecs.html#standard-encodings)

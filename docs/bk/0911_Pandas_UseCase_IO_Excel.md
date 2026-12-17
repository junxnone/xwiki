-----

| Title     | Pandas UseCase IO Excel                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:00:40Z`                               |
| Updated @ | `2026-12-17T10:00:40Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/911) |

-----

# 读写 Excel

pandas 通过 `read_excel` / `to_excel` 读写 `.xlsx`、`.xls`、`.ods`
文件，底层依赖第三方引擎。Excel
是业务数据最常见的来源，也最容易遇到合并单元格、多级表头、混合类型等问题。其他格式的总览见
[读写文件](0188_Pandas_UseCase_IO.md)。

## 安装引擎

``` bash
pip install openpyxl      # 读写 .xlsx（推荐）
pip install xlrd          # 读 .xls（旧格式）
pip install xlsxwriter    # 写 .xlsx，样式功能更丰富
```

| 格式      | 读            | 写                     |
| ------- | ------------ | --------------------- |
| `.xlsx` | openpyxl（默认） | openpyxl / xlsxwriter |
| `.xls`  | xlrd         | 不再支持，改写成 `.xlsx`      |
| `.ods`  | odfpy        | odfpy                 |

## 读取

``` python
import pandas as pd

df = pd.read_excel("data.xlsx")                       # 读取第一个工作表
df = pd.read_excel("data.xlsx", sheet_name="Sheet2")  # 按名称
df = pd.read_excel("data.xlsx", sheet_name=1)         # 按位置（从 0 开始）
```

| 参数            | 说明                           |
| ------------- | ---------------------------- |
| `sheet_name`  | 工作表名 / 序号 / 列表；`None` 表示读全部  |
| `header`      | 表头所在行，多级表头可传列表 `[0, 1]`      |
| `skiprows`    | 跳过开头的行（常用于标题、说明文字）           |
| `usecols`     | 读取哪些列，支持 `"A:D"` 这种 Excel 写法 |
| `nrows`       | 只读前 N 行                      |
| `dtype`       | 指定列类型                        |
| `na_values`   | 额外的缺失值标记                     |
| `parse_dates` | 解析日期列                        |

多数参数与 [read\_csv 常用参数](0910_Pandas_UseCase_read_csv.md) 一致。

### 一次读全部工作表

``` python
sheets = pd.read_excel("data.xlsx", sheet_name=None)   # dict: {表名: DataFrame}
for name, sdf in sheets.items():
    print(name, sdf.shape)

all_df = pd.concat(sheets.values(), keys=sheets.keys())   # 合并
```

只想知道有哪些工作表：

``` python
xls = pd.ExcelFile("data.xlsx")
xls.sheet_names
df = xls.parse("Sheet1")          # 复用同一个文件句柄，避免重复打开
```

## 写入

``` python
df.to_excel("out.xlsx", sheet_name="data", index=False)
```

多个工作表写入同一文件：

``` python
with pd.ExcelWriter("out.xlsx") as writer:
    df1.to_excel(writer, sheet_name="A", index=False)
    df2.to_excel(writer, sheet_name="B", index=False)
```

追加工作表到已有文件：

``` python
with pd.ExcelWriter("out.xlsx", mode="a", engine="openpyxl", if_sheet_exists="replace") as writer:
    df.to_excel(writer, sheet_name="new", index=False)
```

### 调整格式（xlsxwriter）

``` python
with pd.ExcelWriter("out.xlsx", engine="xlsxwriter") as writer:
    df.to_excel(writer, sheet_name="data", index=False)
    ws = writer.sheets["data"]
    ws.set_column("A:A", 20)                 # 列宽
    ws.freeze_panes(1, 0)                    # 冻结首行
    ws.autofilter(0, 0, len(df), len(df.columns) - 1)
```

## 常见问题

| 现象                                                    | 处理                                                               |
| ----------------------------------------------------- | ---------------------------------------------------------------- |
| `ImportError: Missing optional dependency 'openpyxl'` | 安装对应引擎                                                           |
| 表头不在第一行                                               | `header=n` 或 `skiprows=n`                                        |
| 合并单元格只有第一格有值，其余为 NaN                                  | 读入后 `df[col] = df[col].ffill()` 向下填充                             |
| 日期显示为数字（如 45123）                                      | Excel 日期序列号；用 `pd.to_datetime(s, unit="D", origin="1899-12-30")` |
| 长数字被科学计数 / 前导 0 丢失                                    | 读取时 `dtype=str`；写出时先转字符串                                         |
| 读取很慢                                                  | Excel 是压缩 XML，大文件优先转成 csv / Parquet 再分析                          |
| 公式单元格读到 NaN                                           | `openpyxl` 读的是缓存值；文件需在 Excel 中保存过                                |

## 选择建议

  - 交付给业务人员查看：写 Excel，并用 xlsxwriter 设置列宽、冻结、筛选；
  - 程序之间交换、数据量大：用 csv 或 Parquet，见 [读写
    Parquet](0913_Pandas_UseCase_IO_Parquet.md)；
  - 表格识别类的需求（图片 / PDF 转表格）见 [表格识别工具](0240_X_SheetOCRTools.md)。

## Reference

  - [pandas.read\_excel](https://pandas.pydata.org/docs/reference/api/pandas.read_excel.html)
  - [pandas.ExcelWriter](https://pandas.pydata.org/docs/reference/api/pandas.ExcelWriter.html)
  - [XlsxWriter](https://xlsxwriter.readthedocs.io/)

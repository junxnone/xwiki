-----

| Title     | Pandas TimeSeries to\_datetime                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:12:28Z`                               |
| Updated @ | `2026-12-17T10:12:28Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/942) |

-----

# datetime 解析 to\_datetime

时间序列分析的第一步，是把文本、数字形式的时间转换成 pandas 的 `datetime64[ns]` 类型。`pd.to_datetime`
负责这个转换。转换成功后才能做按日期切片、`resample`、时间差计算等操作。

## 基本用法

``` python
import pandas as pd

pd.to_datetime("2024-01-05")                       # 单个值 -> Timestamp
pd.to_datetime(["2024-01-05", "2024-02-10"])       # 列表 -> DatetimeIndex
pd.to_datetime(pd.Series(["2024-01-05", "2024/02/10"]))   # Series -> datetime64 Series
```

## 指定格式 format

不指定 `format` 时 pandas 需要**猜测**格式，慢且可能出错。数据格式统一时**务必指定**：

``` python
pd.to_datetime(s, format="%Y-%m-%d")
pd.to_datetime(s, format="%d/%m/%Y %H:%M:%S")
pd.to_datetime(s, format="%Y%m%d")                 # 20240105
pd.to_datetime(s, format="ISO8601")                # pandas 2.0+：各种 ISO 格式混用
pd.to_datetime(s, format="mixed")                  # 每个值单独推断
```

常用格式代码：

| 代码          | 含义          | 代码   | 含义             |
| ----------- | ----------- | ---- | -------------- |
| `%Y`        | 4 位年        | `%H` | 24 小时制小时       |
| `%y`        | 2 位年        | `%M` | 分钟             |
| `%m`        | 月（01-12）    | `%S` | 秒              |
| `%d`        | 日           | `%f` | 微秒             |
| `%b` / `%B` | 月份英文缩写 / 全称 | `%p` | AM / PM        |
| `%j`        | 一年中的第几天     | `%z` | UTC 偏移 `+0800` |

## 日月歧义

`01/02/2024` 是 1 月 2 日还是 2 月 1 日？默认按**月/日**解释，非美国格式的数据用：

``` python
pd.to_datetime(s, dayfirst=True)       # 日在前
pd.to_datetime(s, yearfirst=True)
```

最稳妥仍然是写明 `format`。

## 错误处理 errors

``` python
pd.to_datetime(s, errors="raise")      # 默认，遇到错误抛异常
pd.to_datetime(s, errors="coerce")     # 解析失败变为 NaT（缺失时间）
pd.to_datetime(s, errors="ignore")     # 已弃用，不建议
```

``` python
dt = pd.to_datetime(s, errors="coerce")
s[dt.isna() & s.notna()]               # 找出解析失败的原始值
```

先用 `coerce` 转换，再检查哪些值失败，是清洗时间列的标准流程。

## 数字 → 时间

``` python
pd.to_datetime(1704412800, unit="s")                   # Unix 秒
pd.to_datetime(df["ts_ms"], unit="ms")                 # 毫秒
pd.to_datetime(45000, unit="D", origin="1899-12-30")   # Excel 日期序列号
```

Excel 的日期序列号问题见 [读写 Excel](0911_Pandas_UseCase_IO_Excel.md)。

## 多列组合

``` python
df = pd.DataFrame({"year": [2024, 2024], "month": [1, 2], "day": [5, 10]})
pd.to_datetime(df)                                      # 列名必须是 year / month / day
```

## 读取时直接解析

``` python
pd.read_csv("data.csv", parse_dates=["date"], date_format="%Y-%m-%d")
pd.read_csv("data.csv", parse_dates={"dt": ["date", "time"]})    # 合并两列
```

参数见 [read\_csv 常用参数](0910_Pandas_UseCase_read_csv.md)。

## .dt 访问器

转成 datetime 类型后，可以用 `.dt` 取出各部分：

``` python
s = pd.to_datetime(pd.Series(["2024-01-05 13:45:00", "2024-03-10 08:00:00"]))

s.dt.year
s.dt.month
s.dt.day
s.dt.hour
s.dt.dayofweek          # 周一=0 … 周日=6
s.dt.day_name()         # 'Friday'
s.dt.quarter
s.dt.is_month_end
s.dt.date               # 只保留日期（得到 object 类型）
s.dt.normalize()        # 时间归零，仍是 datetime
s.dt.floor("h")         # 向下取整到小时
s.dt.strftime("%Y-%m")  # 格式化为字符串
```

## 时间差

``` python
d = pd.to_datetime("2024-03-10") - pd.to_datetime("2024-01-05")     # Timedelta('65 days')
d.days
(s2 - s1).dt.total_seconds()
s + pd.Timedelta(days=7)
s + pd.DateOffset(months=1)         # 日历月偏移（考虑月末）
```

## 时间跨度越界

`datetime64[ns]` 只能表示约 1677 年到 2262 年。更早或更晚的日期会报 `OutOfBoundsDatetime`：

``` python
pd.to_datetime("1000-01-01", errors="coerce")       # NaT
pd.to_datetime(s).astype("datetime64[s]")           # pandas 2.0+ 支持更低精度，范围更大
```

## 常见问题

| 现象             | 处理                                                                            |
| -------------- | ----------------------------------------------------------------------------- |
| 解析很慢           | 指定 `format`；重复值多时 `cache=True`（默认开启）                                          |
| 日期变成了 `object` | 没转换，或有无法解析的值；用 `coerce` 检查，见 [dtype 与类型系统](0909_Pandas_dtype.md)              |
| 混合了多种格式        | `format="mixed"`，或分批处理                                                        |
| 解析出的时间差 8 小时   | 时区问题，见 [时区处理](0947_Pandas_TimeSeries_Timezone.md)                             |
| 想把日期作为行索引      | 转成 `DatetimeIndex`，见 [DatetimeIndex](0943_Pandas_TimeSeries_DatetimeIndex.md) |

## Reference

  - [pandas.to\_datetime](https://pandas.pydata.org/docs/reference/api/pandas.to_datetime.html)
  - [Time series / date
    functionality](https://pandas.pydata.org/docs/user_guide/timeseries.html)
  - [strftime and strptime
    behavior](https://docs.python.org/3/library/datetime.html#strftime-and-strptime-format-codes)

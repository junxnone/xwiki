-----

| Title     | Pandas TimeSeries DatetimeIndex                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:12:30Z`                               |
| Updated @ | `2026-12-17T10:12:30Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/943) |

-----

# DatetimeIndex

把时间列设置成**行索引**（`DatetimeIndex`）后，pandas
提供了一整套面向时间的便利功能：按日期字符串切片、按年月筛选、重采样、滚动窗口。解析时间列见
[datetime 解析 to\_datetime](0942_Pandas_TimeSeries_to_datetime.md)，设置索引见
[set\_index 与 reset\_index](0919_Pandas_UseCase_set_index.md)。

## 创建

``` python
import pandas as pd
import numpy as np

# 从列设置
df = pd.DataFrame({"date": ["2024-01-01", "2024-01-02", "2024-01-03"], "v": [1, 2, 3]})
df["date"] = pd.to_datetime(df["date"])
df = df.set_index("date").sort_index()          # 排序后切片更可靠

# 直接生成
idx = pd.date_range("2024-01-01", periods=5, freq="D")
idx = pd.date_range("2024-01-01", "2024-01-31", freq="W-MON")     # 每周一
ts = pd.Series(np.arange(5), index=idx)
```

## date\_range 与频率

| freq          | 含义           | freq        | 含义      |
| ------------- | ------------ | ----------- | ------- |
| `D`           | 日历日          | `h` / `H`   | 小时      |
| `B`           | 工作日          | `min` / `T` | 分钟      |
| `W` / `W-MON` | 周（周日结束 / 周一） | `s` / `S`   | 秒       |
| `MS`          | 月初           | `ME` / `M`  | 月末      |
| `QS` / `QE`   | 季初 / 季末      | `YS` / `YE` | 年初 / 年末 |

pandas 2.2 起部分别名改名（月末 `M` → `ME`，年末 `Y` → `YE`，小时 `H` → `h`），旧写法会给出
FutureWarning。

可以加倍数：`"15min"`、`"2W"`、`"3D"`。

## 按时间切片

DatetimeIndex 支持用**字符串**切片，且**包含两端**：

``` python
ts = pd.Series(range(365), index=pd.date_range("2024-01-01", periods=365))

ts["2024-03-15"]                  # 某一天
ts["2024-03"]                     # 整个 3 月
ts["2024"]                        # 整年
ts["2024-03-01":"2024-03-10"]     # 区间，含 03-10
ts.loc["2024-03":"2024-05"]       # 3 月到 5 月
```

对 DataFrame 用 `df.loc["2024-03"]`。

## 提取时间部分

``` python
idx = ts.index
idx.year
idx.month
idx.dayofweek           # 周一 = 0
idx.day_name()
idx.is_month_end
idx.quarter

ts[ts.index.dayofweek < 5]            # 只要工作日
ts[ts.index.month.isin([6, 7, 8])]    # 夏季
ts.between_time("09:30", "15:00")     # 按一天中的时段（需要有时间部分）
```

## 常用时间操作

``` python
ts.index.min(), ts.index.max()
ts.index.to_period("M")               # 转为 Period（月）
ts.index + pd.Timedelta(days=1)
ts.asfreq("D")                        # 规整到固定频率，缺失的日期补 NaN
ts.reindex(pd.date_range(ts.index.min(), ts.index.max(), freq="D"))   # 同上，更灵活
```

### 检查频率与缺失

``` python
ts.index.freq                          # 频率（不规则时是 None）
pd.infer_freq(ts.index)                # 推断频率
ts.index.is_monotonic_increasing       # 是否递增
ts.index.duplicated().sum()            # 重复时间戳个数
```

时间序列分析一般要求**索引递增、无重复、频率规整**，缺失时间点用 `asfreq` 或 `reindex` 补齐，再用 [fillna 与
dropna](0927_Pandas_UseCase_fillna_dropna.md) 中的 `ffill` / `interpolate`
填值。

## Period 与 Timestamp

| 类型          | 含义       | 例子                 |
| ----------- | -------- | ------------------ |
| `Timestamp` | 时间点      | `2024-03-15 10:00` |
| `Period`    | 时间段（有起止） | `2024-03`（整个 3 月）  |
| `Timedelta` | 时间长度     | `3 days`           |

``` python
p = pd.Period("2024-03", freq="M")
p.start_time, p.end_time
df.index.to_period("M")
```

适合处理「月度、季度」这类汇总数据，避免月末日期的歧义。

## 与 groupby 配合

``` python
ts.groupby(ts.index.month).mean()                # 各月均值（季节性）
ts.groupby(ts.index.dayofweek).sum()
ts.groupby(pd.Grouper(freq="W")).sum()           # 按周分组，相当于 resample
```

按固定频率汇总更推荐 [resample](0944_Pandas_TimeSeries_resample.md)，见
[groupby](0938_Pandas_UseCase_groupby.md)。

## 常见问题

| 现象                            | 处理                                                                     |
| ----------------------------- | ---------------------------------------------------------------------- |
| 切片 `ts["2024-03"]` 抛 KeyError | 索引不是 DatetimeIndex（是字符串）；先 `to_datetime`                               |
| 切片结果不对 / 报 `non-monotonic`    | 先 `sort_index()`                                                       |
| 时间戳有重复，`reindex` 失败           | 先去重或聚合，见 [去重 drop\_duplicates](0928_Pandas_UseCase_drop_duplicates.md) |
| 时间带时区，切片比较报错                  | 比较双方时区要一致，见 [时区处理](0947_Pandas_TimeSeries_Timezone.md)                 |

## Reference

  - [DatetimeIndex](https://pandas.pydata.org/docs/reference/api/pandas.DatetimeIndex.html)
  - [Time series / date
    functionality](https://pandas.pydata.org/docs/user_guide/timeseries.html)
  - [Offset
    aliases](https://pandas.pydata.org/docs/user_guide/timeseries.html#offset-aliases)

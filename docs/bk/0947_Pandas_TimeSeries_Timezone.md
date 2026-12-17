-----

| Title     | Pandas TimeSeries Timezone                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:12:38Z`                               |
| Updated @ | `2026-12-17T10:12:38Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/947) |

-----

# 时区处理

时间戳分「**无时区（naive）**」和「**有时区（aware）**」两种。跨地区的数据、日志、API 返回的 UTC
时间，如果不处理时区，会出现「差 8 小时」「按天汇总归错日期」「两列无法比较」等问题。时间解析见
[datetime 解析 to\_datetime](0942_Pandas_TimeSeries_to_datetime.md)。

## 概念

| 概念    | 说明                                     |
| ----- | -------------------------------------- |
| naive | 没有时区信息，`2024-01-05 08:00` 不知道是哪里的 8 点  |
| aware | 带时区，`2024-01-05 08:00+08:00` 对应唯一的绝对时刻 |
| UTC   | 协调世界时，**存储和计算的推荐基准**                   |
| 本地时间  | 面向用户展示 / 业务统计（如北京时间的「一天」）              |

**原则：内部统一用 UTC 存储和计算，只在展示和按业务日统计时转换成本地时区。**

## 本地化 tz\_localize

给 naive 时间**贴上**时区标签（不改变时钟读数）：

``` python
import pandas as pd

s = pd.to_datetime(pd.Series(["2024-01-05 08:00", "2024-07-05 08:00"]))
s_sh = s.dt.tz_localize("Asia/Shanghai")      # 声明：这些是上海时间
s_utc = s.dt.tz_localize("UTC")               # 声明：这些是 UTC 时间
```

对 DatetimeIndex：`idx.tz_localize("UTC")`。对已有时区的对象再 `tz_localize` 会报错，应使用
`tz_convert`。

## 转换 tz\_convert

把 aware 时间**换算**到另一个时区（对应的绝对时刻不变，时钟读数变）：

``` python
s_sh.dt.tz_convert("UTC")                     # 2024-01-05 00:00+00:00
s_utc.dt.tz_convert("America/New_York")
```

| 方法                  | 作用              | 前提          |
| ------------------- | --------------- | ----------- |
| `tz_localize(tz)`   | 给 naive 加上时区    | 时间必须是 naive |
| `tz_convert(tz)`    | 换算到另一个时区        | 时间必须是 aware |
| `tz_localize(None)` | 去掉时区信息，保留当前时钟读数 | aware       |

典型流程：naive（实际是 UTC） → `tz_localize("UTC")` →
`tz_convert("Asia/Shanghai")` → 北京时间。

## 解析时直接带时区

``` python
pd.to_datetime(s, utc=True)                   # 全部转为 UTC（带偏移的字符串会正确换算）
pd.to_datetime("2024-01-05T08:00:00+08:00")   # 解析 ISO 8601，保留偏移
```

字符串带 `+08:00` 之类的偏移时，加 `utc=True` 能避免混合偏移导致的 `object` 类型结果。

## 夏令时

使用 IANA
时区名（`"Asia/Shanghai"`、`"America/New_York"`）才能正确处理夏令时；固定偏移（`+08:00`）则不能。夏令时切换时会出现：

  - **不存在的时间**（春季跳过的一小时）；
  - **重复的时间**（秋季回拨产生两次）。

<!-- end list -->

``` python
idx.tz_localize("America/New_York", nonexistent="shift_forward", ambiguous="NaT")
```

中国大陆目前没有夏令时，上海时区不会出现这个问题。

## 比较与运算

``` python
a = pd.Timestamp("2024-01-05 08:00", tz="Asia/Shanghai")
b = pd.Timestamp("2024-01-05 00:00", tz="UTC")
a == b          # True：同一绝对时刻

a - pd.Timestamp("2024-01-05 08:00")   # TypeError：aware 与 naive 不能运算
```

不同时区的 aware 对象可以比较、相减，结果按绝对时刻；aware 与 naive 混用则报错，要先统一。

## 按本地时区的「天」汇总

用 UTC 存的时间，按北京时间做日汇总，要**先转换，再 resample**：

``` python
df["ts"] = pd.to_datetime(df["ts"], utc=True)
daily = (df.set_index(df["ts"].dt.tz_convert("Asia/Shanghai"))
           .resample("D")["value"].sum())
```

直接对 UTC 时间 `resample("D")`，一天的边界是 UTC 0 点（北京时间 8 点），与业务口径不一致，见
[resample](0944_Pandas_TimeSeries_resample.md)。

## 存储与交换

| 场景      | 建议                                                       |
| ------- | -------------------------------------------------------- |
| csv     | 写成带偏移的 ISO 字符串，或统一为 UTC 并在文档里注明                          |
| 数据库     | 使用 `timestamptz`；pandas 读出来后是 UTC aware                  |
| Parquet | 保留时区信息，见 [读写 Parquet](0913_Pandas_UseCase_IO_Parquet.md) |
| Excel   | 不支持带时区的时间，写入前 `tz_localize(None)`                        |

``` python
df["ts"].dt.tz_localize(None).to_excel(...)        # 去掉时区后再写 Excel
```

## 常见问题

| 现象                                                | 处理                                               |
| ------------------------------------------------- | ------------------------------------------------ |
| `TypeError: Cannot compare tz-naive and tz-aware` | 统一：两边都 `tz_localize` 或都去掉时区                      |
| `TypeError: Already tz-aware, use tz_convert`     | 已有时区，换成 `tz_convert`                             |
| 差了 8 小时                                           | 把 UTC 当作了本地时间，或反之；先确认原始数据的时区                     |
| 混合偏移的字符串得到 `object` 列                             | `to_datetime(..., utc=True)`                     |
| `UnknownTimeZoneError`                            | 时区名拼错，应是 `Asia/Shanghai` 而不是 `China` / `Beijing` |

可用时区列表：`import zoneinfo; zoneinfo.available_timezones()`。

## Reference

  - [Time zone
    handling](https://pandas.pydata.org/docs/user_guide/timeseries.html#time-zone-handling)
  - [IANA time zone database](https://www.iana.org/time-zones)
  - [Python zoneinfo](https://docs.python.org/3/library/zoneinfo.html)

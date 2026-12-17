-----

| Title     | Pandas TimeSeries resample                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:12:32Z`                               |
| Updated @ | `2026-12-17T10:12:32Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/944) |

-----

# resample

`resample`
按**新的时间频率**重新汇总时间序列：把分钟数据汇总成小时、把日数据汇总成月，或把低频数据插值成高频。它相当于「按时间窗口的
`groupby`」，前提是索引是
[DatetimeIndex](0943_Pandas_TimeSeries_DatetimeIndex.md)。

## 降采样（高频 → 低频）

``` python
import pandas as pd
import numpy as np

idx = pd.date_range("2024-01-01", periods=48, freq="h")
ts = pd.Series(np.arange(48), index=idx)

ts.resample("D").sum()          # 小时 -> 天，求和
ts.resample("D").mean()
ts.resample("D").agg(["min", "max", "mean"])
ts.resample("6h").last()
```

| 常用 freq                 | 含义            |
| ----------------------- | ------------- |
| `"h"` / `"min"` / `"s"` | 小时 / 分钟 / 秒   |
| `"D"`                   | 日             |
| `"W"` / `"W-MON"`       | 周（以周日 / 周一结束） |
| `"MS"` / `"ME"`         | 月初 / 月末       |
| `"QS"` / `"QE"`         | 季初 / 季末       |
| `"YS"` / `"YE"`         | 年初 / 年末       |

频率别名在 pandas 2.2 起有调整（`M` → `ME`、`H` → `h`），旧写法会有 FutureWarning。

### 聚合函数

跟 [groupby](0938_Pandas_UseCase_groupby.md)
一样：`sum`、`mean`、`first`、`last`、`max`、`min`、`count`、`size`、`median`，也可以用
[agg 多聚合](0939_Pandas_UseCase_agg.md)：

``` python
ts.resample("D").agg(open="first", high="max", low="min", close="last")    # 股票 OHLC
ts.resample("D").ohlc()                                                     # 内置的 OHLC
```

## 区间的闭合与标签

``` python
ts.resample("W", closed="left", label="left").sum()
```

| 参数                  | 含义                                        |
| ------------------- | ----------------------------------------- |
| `closed`            | 区间哪一端是闭合的（`left` / `right`）               |
| `label`             | 用区间的哪一端作标签                                |
| `origin` / `offset` | 分箱起点；如日数据按「每天 8 点到次日 8 点」汇总：`offset="8h"` |

默认 `W`、`ME`、`QE`、`YE` 是 right-closed、right-labeled，其他是
left。核对一下结果的标签是否符合业务含义：「2024-01-31」代表的是整个 1
月。

## 对 DataFrame 与非索引列

``` python
df.resample("W").sum()                       # 所有数值列
df.resample("ME", on="date")["sales"].sum()  # 时间在列里：用 on 指定
df.groupby("city").resample("ME", on="date")["sales"].sum()    # 先按城市分组再重采样
```

## 升采样（低频 → 高频）

升采样产生新的时间点，需要决定如何填值：

``` python
daily = pd.Series([1, 2, 3], index=pd.date_range("2024-01-01", periods=3, freq="D"))

daily.resample("12h").asfreq()          # 新增的时间点为 NaN
daily.resample("12h").ffill()           # 向前填充
daily.resample("12h").interpolate()     # 线性插值
```

缺失填充见 [fillna 与 dropna](0927_Pandas_UseCase_fillna_dropna.md)。

## 缺失的时间窗口

降采样时，没有数据的窗口：`sum` 得到 0，`mean` 得到 NaN；想区分「真的是 0」和「没有数据」用 `min_count`：

``` python
ts.resample("D").sum(min_count=1)       # 窗口无数据 -> NaN
```

## 与 asfreq / groupby 的区别

| 方法                           | 行为                          |
| ---------------------------- | --------------------------- |
| `asfreq("D")`                | 只**取值**：按新频率选取时间点（不聚合）      |
| `resample("D").mean()`       | **聚合**窗口内所有数据               |
| `groupby(Grouper(freq="D"))` | 与 `resample` 等价，更适合与其他分组键组合 |

## 时间窗口滚动

固定长度的滑动窗口（如过去 7 天均值）用 `rolling`，与 `resample` 的「不重叠窗口」不同，见 [rolling 与
expanding](0945_Pandas_TimeSeries_rolling.md)。

## 常用场景

``` python
# 月度汇总 + 同比
monthly = df.resample("ME", on="date")["sales"].sum()
yoy = monthly.pct_change(12)

# 周平均、周同比，见 shift 与差分
weekly = ts.resample("W").mean()
```

`pct_change` / `diff` 见 [shift
与差分](0946_Pandas_TimeSeries_shift_diff.md)。

## 常见问题

| 现象                                                                        | 处理                                                    |
| ------------------------------------------------------------------------- | ----------------------------------------------------- |
| `TypeError: Only valid with DatetimeIndex, TimedeltaIndex or PeriodIndex` | 索引不是时间类型；`set_index` 或用 `on=`                         |
| 汇总结果的标签「偏了一格」                                                             | 调整 `closed` / `label`                                 |
| 结果里有很多全 0 / NaN 的行                                                        | 原数据有断档；这是时间连续轴的正常结果，需要时 `dropna()`                    |
| 带时区数据汇总按天不对                                                               | 先转换到业务时区，见 [时区处理](0947_Pandas_TimeSeries_Timezone.md) |

## Reference

  - [DataFrame.resample](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.resample.html)
  - [Resampling](https://pandas.pydata.org/docs/user_guide/timeseries.html#resampling)

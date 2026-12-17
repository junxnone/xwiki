-----

| Title     | Pandas TimeSeries shift\_diff                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:12:36Z`                               |
| Updated @ | `2026-12-17T10:12:36Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/946) |

-----

# shift 与差分

`shift` 把数据**整体平移**若干行，`diff` 计算**与前一项的差**，`pct_change`
计算**变化率**。它们是时间序列里构造滞后特征、环比 / 同比、增长率的基本工具。

## shift

``` python
import pandas as pd

s = pd.Series([10, 12, 15, 11, 18], index=pd.date_range("2024-01-01", periods=5))

s.shift(1)        # 下移一行：每个位置变成「前一天的值」
# 01-01     NaN
# 01-02    10.0
# 01-03    12.0
# ...
s.shift(-1)       # 上移：每个位置变成「后一天的值」
```

| 用法                       | 含义                            |
| ------------------------ | ----------------------------- |
| `shift(n)`               | 数据后移 n 行，开头 n 个为 NaN（滞后 lag）  |
| `shift(-n)`              | 数据前移 n 行，结尾 n 个为 NaN（超前 lead） |
| `shift(1, fill_value=0)` | 用指定值填充移出的位置                   |
| `shift(freq="D")`        | 移动**索引**而不是数据，要求时间索引          |

``` python
s.shift(1, freq="D")      # 日期整体加一天，数据不变；常用于对齐
s.shift(7)                # 7 行之前的值（若每天一行，就是一周前）
```

对于有缺口的时间序列，`shift(7)` 按**行数**而非日期，先用 `asfreq("D")` 规整，见
[DatetimeIndex](0943_Pandas_TimeSeries_DatetimeIndex.md)。

## diff：差分

``` python
s.diff()          # s[t] - s[t-1]
s.diff(7)         # 与 7 行前的差（周差分）
s.diff().diff()   # 二阶差分
```

等价于 `s - s.shift(1)`。差分可以把有趋势的序列变平稳：

$$ \\Delta x\_t = x\_t - x\_{t-1} $$

其中：$x\_t$ 为 $t$ 时刻观测；$\\Delta x\_t$ 为一阶差分，即相邻两期的变化量。

## pct\_change：变化率

``` python
s.pct_change()            # (s[t] - s[t-1]) / s[t-1]
s.pct_change(periods=7)   # 与 7 行前相比
s.pct_change(12)          # 月度数据的同比
```

公式为：

$$ r\_t = \\frac{x\_t - x\_{t-k}}{x\_{t-k}} $$

其中：$x\_t$ 为当期值；$x\_{t-k}$ 为 $k$ 期之前的值（`periods=k`）；$r\_t$ 为变化率。基期为 0
时结果是 `inf`，需要处理：

``` python
s.pct_change().replace([float("inf"), float("-inf")], pd.NA)
```

## 环比与同比

| 指标  | 含义      | 月度数据写法                |
| --- | ------- | --------------------- |
| 环比  | 与上一期比   | `m.pct_change()`      |
| 同比  | 与去年同期比  | `m.pct_change(12)`    |
| 周同比 | 与上周同一天比 | 日数据 `d.pct_change(7)` |

先 [resample](0944_Pandas_TimeSeries_resample.md) 汇总成月度，再做同比：

``` python
monthly = df.resample("ME", on="date")["sales"].sum()
yoy = monthly.pct_change(12)
mom = monthly.pct_change()
```

## 构造滞后特征

预测问题里，用历史值作为特征：

``` python
df["lag1"] = df["y"].shift(1)
df["lag7"] = df["y"].shift(7)
df["roll7_mean"] = df["y"].shift(1).rolling(7).mean()     # 注意先 shift 再 rolling
df["target"] = df["y"].shift(-1)                          # 预测下一期
```

**先 `shift(1)` 再 `rolling`**：`rolling` 的窗口包含当前点，直接对 `y`
滚动会用到「当前这一期」的信息，造成数据泄漏。窗口见 [rolling 与
expanding](0945_Pandas_TimeSeries_rolling.md)。

## 分组内平移

不同对象（城市、用户）的序列不能互相串位：

``` python
df = df.sort_values(["city", "date"])
df["prev"] = df.groupby("city")["sales"].shift(1)
df["delta"] = df.groupby("city")["sales"].diff()
df["growth"] = df.groupby("city")["sales"].pct_change()
```

每个分组的第一行是 NaN（不会拿到上一个城市的数据）。分组见
[groupby](0938_Pandas_UseCase_groupby.md)。

## 事件间隔

``` python
df["gap"] = df["date"].diff()                  # Timedelta
df["gap_days"] = df["gap"].dt.days
df["new_session"] = df["gap"] > pd.Timedelta("30min")
df["session_id"] = df["new_session"].cumsum()  # 用累计和给「会话」编号
```

## 常见问题

| 现象                  | 处理                                                                         |
| ------------------- | -------------------------------------------------------------------------- |
| 平移后整数列变浮点           | 引入了 NaN；用 `fill_value`，或可空整数 `Int64`，见 [dtype 与类型系统](0909_Pandas_dtype.md) |
| 结果与预期错位一行           | 没排序；先 `sort_values` / `sort_index`                                         |
| `shift` 到了别的分组的数据   | 忘了 `groupby`                                                               |
| `pct_change` 出现 inf | 基期为 0，替换或过滤                                                                |
| `pct_change` 默认填充缺失 | 旧版本会前向填充 NaN；新版本需显式 `fill_method=None`                                     |

## Reference

  - [Series.shift](https://pandas.pydata.org/docs/reference/api/pandas.Series.shift.html)
  - [Series.diff](https://pandas.pydata.org/docs/reference/api/pandas.Series.diff.html)
  - [Series.pct\_change](https://pandas.pydata.org/docs/reference/api/pandas.Series.pct_change.html)

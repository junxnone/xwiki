-----

| Title     | Pandas TimeSeries rolling                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:12:34Z`                               |
| Updated @ | `2026-12-17T10:12:34Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/945) |

-----

# rolling 与 expanding

滚动窗口把「**在序列上滑动的一个窗口**」里的值汇总，用于平滑噪声、观察局部趋势：7 日移动平均、近 30
天最大值、截至当前的累计均值。`rolling`
是固定大小的窗口，`expanding` 是从起点不断扩大的窗口，`ewm`
是指数加权。与「不重叠的分箱」不同，窗口会逐点滑动，对比见
[resample](0944_Pandas_TimeSeries_resample.md)。

## rolling

``` python
import pandas as pd
import numpy as np

s = pd.Series([1, 2, 3, 4, 5, 6, 7], index=pd.date_range("2024-01-01", periods=7))

s.rolling(window=3).mean()
# 01-01    NaN
# 01-02    NaN
# 01-03    2.0     (1+2+3)/3
# 01-04    3.0
# ...
```

每个位置的结果由**以它结尾**的 `window` 个值计算，前 `window-1` 个位置不足一个完整窗口，默认为
NaN。移动平均的公式为：

$$ \\text{MA}*t = \\frac{1}{w}\\sum*{i=0}^{w-1} x\_{t-i} $$

其中：$x\_t$ 为 $t$ 时刻的值；$w$ 为窗口长度（`window`）；$\\text{MA}\_t$ 为 $t$ 时刻的移动平均值。

### 常用参数

| 参数            | 说明                               |
| ------------- | -------------------------------- |
| `window`      | 窗口大小：整数（行数）或时间偏移字符串 `"7D"`（时间索引） |
| `min_periods` | 窗口内至少有多少个非空值才计算（默认等于 `window`）   |
| `center=True` | 窗口以当前点居中，而不是以它结尾                 |
| `closed`      | 窗口端点是否包含                         |
| `on`          | 用某一列（而不是索引）作为时间轴                 |

``` python
s.rolling(3, min_periods=1).mean()      # 开头不足 3 个也计算，不留 NaN
s.rolling(3, center=True).mean()        # 居中
s.rolling("3D").mean()                  # 按时间窗口：最近 3 天内的数据（点数可变）
```

### 常用聚合

``` python
r = s.rolling(3)
r.sum(); r.mean(); r.std(); r.var()
r.min(); r.max(); r.median()
r.quantile(0.9)
r.corr(other)                    # 与另一序列的滚动相关
r.apply(lambda x: x[-1] - x[0], raw=True)   # 自定义，raw=True 更快
```

## 按固定行数 vs 按时间

|        | `rolling(7)` | `rolling("7D")` |
| ------ | ------------ | --------------- |
| 窗口定义   | 最近 7 行       | 最近 7 个自然日内的行    |
| 要求     | 任意索引         | 必须是递增的时间索引      |
| 时间有缺口时 | 仍取 7 行（跨越缺口） | 窗口内可能不足 7 行     |

数据有缺口、不规则采样时，按时间窗口更符合业务含义，规整时间索引见
[DatetimeIndex](0943_Pandas_TimeSeries_DatetimeIndex.md)。

## expanding

窗口从起点开始，**逐步扩大**，用于累计统计：

``` python
s.expanding().mean()           # 截至当前的平均值
s.expanding().max()            # 历史最高值
s.expanding(min_periods=3).std()
```

等价于 `rolling(window=len(s), min_periods=1)`。

``` python
# 当前值与历史最高值的回撤
drawdown = s / s.expanding().max() - 1
```

## ewm：指数加权

近期数据权重更大：

``` python
s.ewm(span=3, adjust=False).mean()
s.ewm(alpha=0.5).mean()
```

递推形式为：

$$ y\_t = \\alpha x\_t + (1-\\alpha), y\_{t-1} $$

其中：$x\_t$ 为当前观测；$y\_t$ 为平滑结果；$\\alpha \\in (0,1\]$
为平滑系数，越大对新数据越敏感。`span` 与 $\\alpha$ 的关系是
$\\alpha = 2/(\\text{span}+1)$。

## 组内滚动

``` python
df.groupby("city")["sales"].rolling(7).mean()                   # 结果带 MultiIndex
df.groupby("city")["sales"].transform(lambda s: s.rolling(7).mean())   # 与原表对齐，见 transform
```

保持原索引更方便赋值，见 [transform 与
filter](0940_Pandas_UseCase_transform_filter.md)。

## 常见场景

``` python
df["ma7"] = df["close"].rolling(7).mean()                  # 均线
df["vol30"] = df["ret"].rolling(30).std()                  # 30 日波动率
df["is_outlier"] = (df["x"] - df["x"].rolling(30, center=True).mean()).abs() > 3 * df["x"].rolling(30, center=True).std()
```

最后一个例子用滚动均值和标准差检测异常，对比全局阈值，它能适应趋势变化，见
[异常值处理](0929_Pandas_UseCase_Outliers.md)。

## 性能与注意

  - `rolling().apply(f, raw=True)` 比默认传 Series 快很多；
  - 内置聚合（`mean`、`sum`、`std`）是优化过的，优先使用；
  - `rolling` 的窗口里**包含当前点**，做预测特征时要用 `shift(1)` 避免泄漏未来信息，见 [shift
    与差分](0946_Pandas_TimeSeries_shift_diff.md)；
  - NaN 默认会让含 NaN 的窗口结果为 NaN，用 `min_periods` 放宽。

## Reference

  - [Window
    functions](https://pandas.pydata.org/docs/user_guide/window.html)
  - [DataFrame.rolling](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.rolling.html)

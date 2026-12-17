-----

| Title     | Pandas UseCase Outliers                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:07:53Z`                               |
| Updated @ | `2026-12-17T10:07:53Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/929) |

-----

# 异常值处理

异常值（outlier）是明显偏离大多数观测的数据点，可能来自录入错误、传感器故障，也可能是真实但罕见的事件。处理流程是：**检测 → 判断原因
→ 决定处理方式**。不要一看到极端值就删，先弄清它是错误还是信号。

## 先看分布

``` python
import pandas as pd
import numpy as np

s = pd.Series([10, 12, 11, 13, 12, 14, 11, 10, 300, -5])

s.describe()                                  # 看 min / max / 分位数，见 head tail info describe
s.plot(kind="box")                            # 箱线图
s.plot(kind="hist", bins=30)                  # 直方图
```

可视化用法见 [Pandas 可视化](0189_Pandas_Visualization.md)。

## 检测方法

### 1\. 业务规则

最可靠的方法：根据常识设定合理范围。

``` python
df[(df["age"] < 0) | (df["age"] > 120)]
df[df["price"] <= 0]
```

### 2\. IQR（四分位距）法

适合不依赖正态假设的场景：

$$ \\text{下界} = Q\_1 - k \\cdot \\text{IQR}, \\quad \\text{上界} = Q\_3 +
k \\cdot \\text{IQR}, \\quad \\text{IQR} = Q\_3 - Q\_1 $$

其中：$Q\_1$、$Q\_3$ 分别为第 25 / 75 百分位数；$\\text{IQR}$ 为四分位距；$k$ 为倍数，常取
1.5（普通异常）或 3（极端异常）。

``` python
q1, q3 = s.quantile([0.25, 0.75])
iqr = q3 - q1
low, high = q1 - 1.5 * iqr, q3 + 1.5 * iqr
outliers = s[(s < low) | (s > high)]
```

### 3\. Z-score 法

适合近似正态分布的数据：

$$ z = \\frac{x - \\mu}{\\sigma} $$

其中：$x$ 为观测值；$\\mu$ 为均值；$\\sigma$ 为标准差。通常 $|z| \> 3$ 视为异常。

``` python
z = (s - s.mean()) / s.std()
outliers = s[z.abs() > 3]
```

均值和标准差本身被异常值拉偏，数据量小时 Z-score 可能漏检。可用更稳健的**中位数 + MAD**：

``` python
mad = (s - s.median()).abs().median()
robust_z = 0.6745 * (s - s.median()) / mad
s[robust_z.abs() > 3.5]
```

### 4\. 分组内检测

不同类别的正常范围不同（北京与县城的房价），应**按组**检测：

``` python
def iqr_mask(g):
    q1, q3 = g.quantile([0.25, 0.75])
    i = q3 - q1
    return (g < q1 - 1.5 * i) | (g > q3 + 1.5 * i)

mask = df.groupby("city")["price"].transform(iqr_mask)
df[mask]
```

## 处理方式

| 方式            | 做法                                                                           | 适用                   |
| ------------- | ---------------------------------------------------------------------------- | -------------------- |
| 删除            | `df[~mask]`                                                                  | 确认是录入错误，且占比很小        |
| 截断（Winsorize） | `s.clip(low, high)`                                                          | 保留记录但限制影响，常用于建模前     |
| 置为缺失          | `s.mask(mask)` 再填充，见 [fillna 与 dropna](0927_Pandas_UseCase_fillna_dropna.md) | 认定数值不可信，但记录有其他有用字段   |
| 变换            | `np.log1p(s)`                                                                | 长尾分布，压缩极端值           |
| 单独标记          | `df["is_outlier"] = mask`                                                    | 保留信息，由下游决定           |
| 保留            | 不处理                                                                          | 异常值就是要分析的对象（欺诈、故障检测） |

``` python
s_clipped = s.clip(lower=low, upper=high)
s_clipped = s.clip(*s.quantile([0.01, 0.99]))       # 按 1% / 99% 分位数截断
```

## 常见陷阱

  - 异常值检测的**阈值要在训练集上确定**，再应用到测试集；
  - 多个特征联合才异常（身高正常、体重正常，但组合不合理）时，单列检测发现不了，需要多变量方法（如 Isolation
    Forest、马氏距离）；
  - 时间序列中的「异常」要考虑趋势与季节性，不能用全局阈值；
  - 0、-1、9999 等**哨兵值**不是统计意义上的异常，而是人为约定的缺失，先 `replace` 成 NaN，见
    [缺失值与特殊值](0187_Pandas_UseCase_SpecialValue.md)。

## 记录处理过程

``` python
n_before = len(df)
df = df[~mask]
print(f"removed {n_before - len(df)} rows ({(n_before - len(df)) / n_before:.2%})")
```

删除比例异常高时，说明规则或数据有问题，应暂停并检查，而不是继续。

## Reference

  - [Winsorization](https://en.wikipedia.org/wiki/Winsorizing)
  - [scikit-learn: Novelty and Outlier
    Detection](https://scikit-learn.org/stable/modules/outlier_detection.html)
  - [Series.clip](https://pandas.pydata.org/docs/reference/api/pandas.Series.clip.html)

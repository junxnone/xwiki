-----

| Title     | Pandas UseCase fillna\_dropna                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:07:49Z`                               |
| Updated @ | `2026-12-17T10:07:49Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/927) |

-----

# fillna 与 dropna

缺失值（NaN / NaT /
`<NA>`）有两种基本处理思路：**删除**含缺失的行或列（`dropna`），或者**填充**成合理的值（`fillna`、`ffill`、`interpolate`）。缺失值的来源和判断方法见
[缺失值与特殊值](0187_Pandas_UseCase_SpecialValue.md)。

## 先看缺失情况

``` python
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "a": [1, np.nan, 3, np.nan],
    "b": ["x", "y", None, "w"],
    "c": [10.0, 20.0, 30.0, 40.0],
})

df.isna().sum()          # 每列缺失个数
df.isna().mean()         # 每列缺失比例
df.isna().any(axis=1)    # 哪些行含缺失
```

先量化再决定处理方式：缺失比例很高的列（如 \> 60%）通常直接丢弃，比例低的再考虑填充。

## dropna

``` python
df.dropna()                       # 删除含任何缺失的行
df.dropna(how="all")              # 仅当整行全缺失才删
df.dropna(subset=["a", "b"])      # 只看指定列
df.dropna(thresh=2)               # 至少有 2 个非空值才保留
df.dropna(axis=1)                 # 删除含缺失的列
```

| 参数                  | 说明                           |
| ------------------- | ---------------------------- |
| `axis`              | 0 删行（默认），1 删列                |
| `how`               | `any`（有一个缺失就删）/ `all`（全缺失才删） |
| `thresh`            | 要求的非空值最少个数                   |
| `subset`            | 只在这些列上判断                     |
| `ignore_index=True` | 删除后重新编号                      |

## fillna

``` python
df["a"].fillna(0)                          # 常数
df["a"].fillna(df["a"].mean())             # 均值
df["a"].fillna(df["a"].median())           # 中位数
df["b"].fillna(df["b"].mode()[0])          # 众数，适合类别列
df.fillna({"a": 0, "b": "unknown"})        # 不同列不同填充值
```

### 向前 / 向后填充

时间序列、有序数据常用「沿用上一个值」：

``` python
df["a"].ffill()                 # 用前一个有效值填充
df["a"].bfill()                 # 用后一个有效值填充
df["a"].ffill(limit=1)          # 最多连续填 1 个
```

Excel 中的合并单元格读入后只有首格有值，`ffill` 正好用来还原，见 [读写
Excel](0911_Pandas_UseCase_IO_Excel.md)。

### 按组填充

用组内统计量填充比全局均值更合理：

``` python
df["a"] = df.groupby("city")["a"].transform(lambda s: s.fillna(s.mean()))
```

### 插值

数值呈趋势变化的数据，用插值比常数填充更自然：

``` python
s = pd.Series([1, np.nan, np.nan, 4])
s.interpolate()                       # 线性：1, 2, 3, 4
s.interpolate(method="time")          # 时间索引上按时间间隔插值
```

## 填充方式选择

| 数据类型            | 常用做法                                         |
| --------------- | -------------------------------------------- |
| 数值，分布大致对称       | 均值                                           |
| 数值，有偏或有极端值      | 中位数                                          |
| 类别              | 众数，或单独的 `"未知"` 类别                            |
| 时间序列            | `ffill` / `bfill` / `interpolate`            |
| 缺失本身有含义（如「未填写」） | 新增指示列 `df["a_missing"] = df["a"].isna()` 再填充 |

没有万能规则：先问**为什么缺失**。随机缺失、系统性缺失（某渠道不采集）、以及「缺失即 0」，处理方式不同。

## 注意事项

  - 填充会改变分布（均值填充会降低方差），建模时要谨慎；
  - 训练集与测试集必须使用**训练集**的统计量来填充，避免数据泄漏；
  - `df.fillna(...)` 默认返回新对象，不要用 `inplace=True` 在切片上操作，否则触发
    [SettingWithCopyWarning](0185_Pandas_Issues_SettingWithCopyWarning.md)；
  - 整数列含缺失会变浮点，用 `Int64` 保留整数，见 [dtype 与类型系统](0909_Pandas_dtype.md)；
  - 「缺失」不一定是 NaN，也可能是 `""`、`"-"`、`-999`，要先统一成 NaN（`replace`、读取时的
    `na_values`）。

## 其他相关

``` python
df.replace({"-": np.nan, -999: np.nan})
df.notna()                       # isna 的反面
df.where(df["a"].notna(), 0)
df["a"] = df["a"].mask(df["a"] < 0)     # 满足条件的置为 NaN
```

## Reference

  - [Working with missing
    data](https://pandas.pydata.org/docs/user_guide/missing_data.html)
  - [DataFrame.fillna](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.fillna.html)
  - [DataFrame.dropna](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.dropna.html)

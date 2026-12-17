-----

| Title     | Tools Seaborn                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:17:15Z`                               |
| Updated @ | `2026-12-17T10:17:15Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/957) |

-----

# Seaborn

Seaborn 是基于 Matplotlib 的**统计可视化**库：直接接收 pandas
的**长表**DataFrame，用列名指定横纵轴、颜色、分面，一行代码出带统计含义的图（分布、关系、分类比较、回归）。底层对象仍是
Matplotlib 的 Axes，见 [Figure 与
Axes](0952_Tools_Matplotlib_FigureAxes.md)。

## 安装与基本约定

``` bash
pip install seaborn
```

``` python
import seaborn as sns
import matplotlib.pyplot as plt
import pandas as pd

sns.set_theme(style="whitegrid", context="notebook", palette="deep")
tips = sns.load_dataset("tips")          # 内置示例数据（需联网下载）
```

绘图函数的统一参数：`data=df`，`x="列名"`，`y="列名"`，`hue="列名"`（按该列着色）。数据最好是**长表**（每行一个观测），宽表先
`melt`，见 [melt](0934_Pandas_UseCase_melt.md)。

## 函数分类

| 类别           | 图级函数        | 轴级函数示例                                                   | 回答的问题      |
| ------------ | ----------- | -------------------------------------------------------- | ---------- |
| 关系 `relplot` | 散点、折线       | `scatterplot` `lineplot`                                 | 两个数值变量的关系  |
| 分布 `displot` | 直方、KDE、ECDF | `histplot` `kdeplot` `ecdfplot`                          | 单变量 / 二元分布 |
| 分类 `catplot` | 各种分类图       | `boxplot` `violinplot` `barplot` `countplot` `stripplot` | 类别间数值的比较   |
| 回归           |             | `regplot` `lmplot`                                       | 趋势线与置信带    |
| 矩阵           |             | `heatmap` `clustermap`                                   | 相关矩阵、透视表   |
| 多变量          |             | `pairplot` `jointplot`                                   | 探索性分析      |

**轴级函数**画在单个 `ax` 上（可用 `ax=` 指定，便于放进 [子图
subplots](0954_Tools_Matplotlib_Subplots.md)）；**图级函数**自己创建 Figure，支持用
`col=` `row=` 分面。

## 常用示例

### 分布

``` python
sns.histplot(data=tips, x="total_bill", hue="sex", kde=True, bins=20)
sns.kdeplot(data=tips, x="total_bill", hue="time", fill=True)
sns.displot(data=tips, x="total_bill", col="time", kind="hist")     # 分面
```

### 分类比较

``` python
sns.boxplot(data=tips, x="day", y="total_bill", hue="sex")
sns.violinplot(data=tips, x="day", y="total_bill", split=True, hue="sex")
sns.barplot(data=tips, x="day", y="total_bill", errorbar="ci")     # 柱高 = 均值，误差线 = 95% 置信区间
sns.countplot(data=tips, x="day")                                  # 频数
```

`barplot` 默认\*\*对每个类别聚合（均值）\*\*并给出置信区间，这是它与 Matplotlib `bar`
的主要区别；统计量可以用 `estimator="median"` 改。

### 关系

``` python
sns.scatterplot(data=tips, x="total_bill", y="tip", hue="day", size="size", style="sex")
sns.lineplot(data=df, x="date", y="value", hue="group")            # 同一 x 有多个 y 时自动聚合并显示置信带
sns.regplot(data=tips, x="total_bill", y="tip")                    # 散点 + 回归线
sns.lmplot(data=tips, x="total_bill", y="tip", col="time", hue="smoker")
```

### 热力图

``` python
corr = tips.select_dtypes("number").corr()                         # 相关性见 corr
sns.heatmap(corr, annot=True, fmt=".2f", cmap="coolwarm", vmin=-1, vmax=1, square=True)

pt = tips.pivot_table(index="day", columns="time", values="tip", aggfunc="mean")   # 透视表见 pivot
sns.heatmap(pt, annot=True, cmap="YlGnBu")
```

相关矩阵见 [相关性 corr](0949_Pandas_Stats_corr.md)，透视表见 [pivot 与
pivot\_table](0933_Pandas_UseCase_pivot.md)。

### 多变量探索

``` python
sns.pairplot(tips, hue="sex", corner=True)      # 每对数值变量的散点 + 对角线分布
sns.jointplot(data=tips, x="total_bill", y="tip", kind="reg")
```

## 分面（Facet）

用 `col` / `row` 把数据按类别拆成多个小图，同一坐标比较：

``` python
g = sns.relplot(data=tips, x="total_bill", y="tip", col="time", row="sex", hue="smoker")
g.set_titles("{row_name} / {col_name}")
g.set_axis_labels("账单", "小费")
g.figure.savefig("facet.png", dpi=200)       # 保存见保存图片
```

## 外观

``` python
sns.set_theme(style="ticks", palette="Set2", font="Microsoft YaHei")    # 中文字体
plt.rcParams["axes.unicode_minus"] = False
sns.despine()                                # 去掉上、右边框
sns.color_palette("viridis", 6)              # 取色板
```

**`sns.set_theme` 会覆盖 Matplotlib 的字体设置**，中文要用 `font=` 参数指定，或在其之后再设置
`rcParams`，见 [样式与中文字体](0955_Tools_Matplotlib_StyleFont.md)。

## 选 Seaborn 还是 Matplotlib

| 情形                     | 选择                                                                  |
| ---------------------- | ------------------------------------------------------------------- |
| 探索数据，快速看分布 / 关系 / 分组差异 | Seaborn                                                             |
| 需要统计汇总（均值 + 置信区间）直接画出  | Seaborn                                                             |
| 完全自定义的图形、非常规布局         | Matplotlib                                                          |
| 简单折线 / 柱状，数据已整理好       | pandas `.plot`，见 [plot 折线 柱状 散点](0951_Pandas_Visualization_plot.md) |
| 需要交互（悬停、缩放）            | [Plotly](0958_Tools_Plotly.md)                                      |

两者可以混用：用 Seaborn 画，再用 Matplotlib 的 `ax` 方法微调。

## 常见问题

| 现象                                                 | 处理                                                          |
| -------------------------------------------------- | ----------------------------------------------------------- |
| 报错 `Could not interpret value ... for parameter x` | 列名拼错，或 `data` 没传                                            |
| 宽表画不出分组                                            | 先 `melt` 成长表                                                |
| 柱状图显示的不是总和                                         | `barplot` 默认均值；总和用 `estimator="sum"` 或先聚合再用 matplotlib      |
| 图太大 / 标签被截断                                        | 图级函数用 `height` / `aspect`；轴级函数用 `plt.subplots(figsize=...)` |
| `load_dataset` 超时                                  | 需要联网访问 GitHub；离线时用自己的数据                                     |

## Reference

  - [Seaborn documentation](https://seaborn.pydata.org/)
  - [Overview of seaborn plotting
    functions](https://seaborn.pydata.org/tutorial/function_overview.html)

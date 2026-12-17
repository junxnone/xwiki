-----

| Title     | Pandas Visualization plot                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:17:03Z`                               |
| Updated @ | `2026-12-17T10:17:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/951) |

-----

# plot 折线 柱状 散点

pandas 的 `.plot` 是对 Matplotlib 的封装：一行代码就能从 Series / DataFrame
画出常见图表，并自动使用索引作横轴、列名作图例。整体介绍见 [Pandas
可视化](0189_Pandas_Visualization.md)，需要精细控制时转到 [Figure 与
Axes](0952_Tools_Matplotlib_FigureAxes.md)。

## 基本形式

``` python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

df = pd.DataFrame(
    np.random.default_rng(0).normal(size=(30, 3)).cumsum(axis=0),
    columns=list("ABC"),
    index=pd.date_range("2024-01-01", periods=30),
)

df.plot()                       # 默认折线图，每列一条线
df.plot(kind="line")            # 等价
df["A"].plot.line()             # 另一种写法：.plot.<kind>()
plt.show()                      # 脚本中需要；Jupyter 里自动显示
```

`kind` 参数与 `.plot.xxx()` 方法一一对应。

| kind              | 图表        | 适用         |
| ----------------- | --------- | ---------- |
| `line`            | 折线        | 时间序列、趋势    |
| `bar` / `barh`    | 柱状 / 横向柱状 | 类别比较       |
| `hist`            | 直方图       | 单变量分布      |
| `box`             | 箱线图       | 分布与异常值     |
| `kde` / `density` | 核密度       | 平滑分布       |
| `area`            | 面积图       | 累计 / 占比随时间 |
| `scatter`         | 散点        | 两变量关系      |
| `pie`             | 饼图        | 占比（类别少时）   |
| `hexbin`          | 六边形分箱     | 大量散点       |

## 折线图

``` python
df.plot(figsize=(8, 4), title="Trend", grid=True)
df.plot(y=["A", "B"])                          # 只画部分列
df.plot(subplots=True, layout=(3, 1), sharex=True)   # 每列一个子图
df["A"].rolling(7).mean().plot(label="MA7", legend=True)   # 叠加滚动均值
```

索引是 `DatetimeIndex` 时，横轴自动按时间格式化，见
[DatetimeIndex](0943_Pandas_TimeSeries_DatetimeIndex.md)；滚动均值见 [rolling
与 expanding](0945_Pandas_TimeSeries_rolling.md)。

常用参数：

| 参数                        | 说明               |
| ------------------------- | ---------------- |
| `x` / `y`                 | 指定横 / 纵轴使用的列     |
| `figsize=(w, h)`          | 画布大小（英寸）         |
| `title` `xlabel` `ylabel` | 标题与轴标签           |
| `style="o-"`              | Matplotlib 线型字符串 |
| `color` / `colormap`      | 颜色               |
| `logy=True`               | 纵轴对数刻度           |
| `xlim` / `ylim`           | 坐标范围             |
| `secondary_y="B"`         | 某列画在右侧副轴         |
| `ax=ax`                   | 画到指定的 Axes 上     |

## 柱状图

``` python
sales = pd.DataFrame({"2023": [10, 20, 15], "2024": [12, 25, 18]}, index=["BJ", "SH", "GZ"])

sales.plot.bar()                    # 分组柱状
sales.plot.bar(stacked=True)        # 堆叠
sales.plot.barh()                   # 横向，类别名长时更易读
sales["2024"].sort_values().plot.barh()
```

类别频数可以直接画：

``` python
df_users["city"].value_counts().plot.bar()           # 见 value_counts
```

分类统计见 [value\_counts](0916_Pandas_UseCase_value_counts.md)，分组汇总后再画图见
[groupby](0938_Pandas_UseCase_groupby.md)。

## 散点图

``` python
df.plot.scatter(x="A", y="B")
df.plot.scatter(x="A", y="B", c="C", cmap="viridis", s=50, alpha=0.7)   # 颜色表示第三个变量
```

`c` 取某列用于着色、`s` 控制点大小，可以在二维图上展示更多维度。变量关系的数值度量见 [相关性
corr](0949_Pandas_Stats_corr.md)。

## 直方图与箱线图

``` python
df["A"].plot.hist(bins=20, alpha=0.7)
df.plot.hist(bins=20, alpha=0.5)                 # 多列叠加，alpha 控制透明
df.plot.box()
df.boxplot(column="A", by="group")               # 按分组画箱线图
df["A"].plot.kde()
```

## 其他

``` python
s = pd.Series([30, 20, 50], index=["a", "b", "c"])
s.plot.pie(autopct="%.1f%%")

df.plot.area(stacked=True, alpha=0.5)
pd.plotting.scatter_matrix(df, figsize=(6, 6))   # 散点图矩阵
pd.plotting.parallel_coordinates(df_iris, "species")
```

## 返回值与进一步定制

`.plot` 返回 Matplotlib 的 `Axes`，可以继续用 Matplotlib 方法定制：

``` python
ax = df.plot(figsize=(8, 4))
ax.set_xlabel("日期")
ax.set_ylabel("值")
ax.axhline(0, color="gray", linestyle="--")
ax.legend(loc="upper left")
plt.tight_layout()
```

中文显示与样式见 [样式与中文字体](0955_Tools_Matplotlib_StyleFont.md)；保存图片见
[保存图片](0956_Tools_Matplotlib_SaveFig.md)。

## 切换绘图后端

``` python
pd.options.plotting.backend = "plotly"      # 需要安装 plotly
df.plot()                                   # 现在得到交互式图表
```

可选 plotly、bokeh 等，见
[Plotly](0958_Tools_Plotly.md)、[Bokeh](0959_Tools_Bokeh.md)。

## 常见问题

| 现象         | 处理                                                |
| ---------- | ------------------------------------------------- |
| 中文乱码、方块    | 配置中文字体                                            |
| 横轴时间标签挤在一起 | `plt.xticks(rotation=45)` 或 `fig.autofmt_xdate()` |
| 脚本里图不显示    | 最后 `plt.show()`                                   |
| 图例遮挡数据     | `ax.legend(loc="best")` 或 `bbox_to_anchor` 移到图外   |
| 数据列中有字符串   | `.plot` 只画数值列，先 `select_dtypes("number")`         |

## Reference

  - [Chart
    visualization](https://pandas.pydata.org/docs/user_guide/visualization.html)
  - [DataFrame.plot](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.plot.html)

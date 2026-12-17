-----

| Title     | Tools Plotly                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:17:17Z`                               |
| Updated @ | `2026-12-17T10:17:17Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/958) |

-----

# Plotly

Plotly 生成**交互式图表**：悬停显示数值、缩放、平移、图例开关，导出为独立 HTML
即可分享，无需服务器。`plotly.express`（px）提供一行出图的高层接口，直接接收
pandas DataFrame。静态图见 [常用图表](0953_Tools_Matplotlib_Charts.md)。

## 安装

``` bash
pip install plotly
pip install kaleido        # 导出静态图片 (png / svg / pdf) 需要
```

在 JupyterLab 中通常开箱即用，见 [JupyterLab](0065_Tools_Jupyter_JupyterLab.md)。

## plotly.express

``` python
import plotly.express as px

df = px.data.gapminder().query("year == 2007")      # 内置示例数据

fig = px.scatter(df, x="gdpPercap", y="lifeExp", size="pop", color="continent",
                 hover_name="country", log_x=True, size_max=60,
                 title="2007 年各国人均 GDP 与预期寿命")
fig.show()
```

用法与 Seaborn 类似：`data_frame` + 列名映射到视觉属性，数据最好是长表，见
[Seaborn](0957_Tools_Seaborn.md)、[melt](0934_Pandas_UseCase_melt.md)。

| 函数                                      | 图                                   |
| --------------------------------------- | ----------------------------------- |
| `px.line`                               | 折线                                  |
| `px.bar`                                | 柱状（`barmode="group"` / `"stack"`）   |
| `px.scatter`                            | 散点，`size` / `color` / `symbol` 映射多维 |
| `px.histogram`                          | 直方图                                 |
| `px.box` / `px.violin`                  | 箱线 / 小提琴                            |
| `px.pie` / `px.sunburst` / `px.treemap` | 占比 / 层级                             |
| `px.imshow`                             | 热力图 / 图像                            |
| `px.density_heatmap`                    | 二维密度                                |
| `px.scatter_matrix`                     | 散点矩阵                                |
| `px.choropleth` / `px.scatter_geo`      | 地图                                  |
| `px.line_3d` / `px.scatter_3d`          | 三维                                  |

### 分面与动画

``` python
px.scatter(df, x="gdpPercap", y="lifeExp", facet_col="continent", facet_col_wrap=3)

gm = px.data.gapminder()
px.scatter(gm, x="gdpPercap", y="lifeExp", animation_frame="year", animation_group="country",
           size="pop", color="continent", log_x=True, range_y=[25, 90])      # 随时间播放
```

## 修改图表

返回的 `fig` 是 `Figure` 对象，可以继续调整：

``` python
fig.update_layout(template="plotly_white", width=800, height=500,
                  legend_title="洲", font=dict(family="Microsoft YaHei", size=14))
fig.update_xaxes(title="人均 GDP", tickformat=",.0f")
fig.update_traces(marker=dict(line=dict(width=0.5, color="white")))
fig.add_hline(y=70, line_dash="dash", annotation_text="70 岁")
```

Plotly 默认字体支持中文（浏览器渲染），没有 Matplotlib 那样的乱码问题，对比见
[样式与中文字体](0955_Tools_Matplotlib_StyleFont.md)。

## graph\_objects：精细控制

``` python
import plotly.graph_objects as go

fig = go.Figure()
fig.add_trace(go.Scatter(x=x, y=y, mode="lines+markers", name="实际"))
fig.add_trace(go.Bar(x=x, y=z, name="计划", yaxis="y2"))
fig.update_layout(yaxis2=dict(overlaying="y", side="right"))
```

多图叠加、双轴、自定义图形用 `graph_objects`；`px` 内部也是生成它。多图组合用 `make_subplots`：

``` python
from plotly.subplots import make_subplots
fig = make_subplots(rows=1, cols=2, subplot_titles=("A", "B"))
fig.add_trace(go.Scatter(y=[1, 3, 2]), row=1, col=1)
fig.add_trace(go.Histogram(x=data), row=1, col=2)
```

## 导出与分享

``` python
fig.write_html("chart.html", include_plotlyjs="cdn")       # 独立交互 HTML；"cdn" 文件小，需联网
fig.write_image("chart.png", scale=2)                      # 静态图，需要 kaleido
fig.to_json()
```

HTML 文件可以直接发给同事，或放到静态网站里，见 [Geojson
地图](0177_Tools_Github_Pages_GeojsonMap.md)。

## 作为 pandas 的绘图后端

``` python
pd.options.plotting.backend = "plotly"
df.plot(x="date", y="sales")           # 返回 Plotly Figure
```

见 [plot 折线 柱状 散点](0951_Pandas_Visualization_plot.md)。

## 构建数据应用

Plotly 图可以放进 [Dash](0961_Tools_Dash.md) 应用，或
[Streamlit](0294_Programing_Python_Tools_Streamlit.md)：

``` python
import streamlit as st
st.plotly_chart(fig, use_container_width=True)
```

## 性能

| 数据量          | 建议                                                                |
| ------------ | ----------------------------------------------------------------- |
| \< 1 万点      | 直接画                                                               |
| 1 万 \~ 10 万点 | 散点用 `px.scatter(..., render_mode="webgl")`（`scattergl`）           |
| \> 10 万点     | 先聚合 / 抽样（见 [抽样](0203_Pandas_UseCase_sampling.md)），或用 `datashader` |

数据点多时 HTML 文件会很大、浏览器变卡，是交互图的主要限制。

## 常见问题

| 现象               | 处理                                                                                    |
| ---------------- | ------------------------------------------------------------------------------------- |
| Notebook 里不显示    | 更新 `plotly` / `jupyterlab`，或 `pio.renderers.default = "notebook"`（`"browser"` 用浏览器打开） |
| `write_image` 报错 | 安装 `kaleido`                                                                          |
| 日期轴显示不对          | 列要是 datetime 类型，见 [datetime 解析 to\_datetime](0942_Pandas_TimeSeries_to_datetime.md)   |
| 图例过长             | `fig.update_layout(legend=dict(orientation="h"))`                                     |
| 想要论文用的静态图        | 优先 Matplotlib，见 [保存图片](0956_Tools_Matplotlib_SaveFig.md)                              |

## Reference

  - [Plotly Python](https://plotly.com/python/)
  - [Plotly Express](https://plotly.com/python/plotly-express/)

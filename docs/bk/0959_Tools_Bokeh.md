-----

| Title     | Tools Bokeh                                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:17:19Z`                               |
| Updated @ | `2026-12-17T10:17:19Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/959) |

-----

# Bokeh

Bokeh 是面向**浏览器**的交互式可视化库，用 Python 描述图形，输出 HTML +
JavaScript。它的特色是：高性能地展示大数据（配合 WebGL /
Datashader）、丰富的交互工具（框选、联动）、以及能内置的小型服务器做**回调驱动**的应用。同类的
[Plotly](0958_Tools_Plotly.md) 更偏「一行出图」，Bokeh 更偏「搭积木式控制」。

## 安装

``` bash
pip install bokeh
```

## 基本图表

``` python
from bokeh.plotting import figure, show, output_file

p = figure(title="Sin", x_axis_label="x", y_axis_label="y", width=600, height=350)
p.line(x, y, legend_label="sin", line_width=2)
p.scatter(x, y, size=6, color="firebrick", alpha=0.6)

output_file("plot.html")        # 输出到 HTML 文件
show(p)                         # 打开浏览器 / 在 Notebook 中内嵌
```

Notebook 里需要先 `from bokeh.io import output_notebook;
output_notebook()`，运行环境见 [Jupyter 概览](0163_Tools_Jupyter.md)。

| 方法                    | 图形（glyph）  |
| --------------------- | ---------- |
| `line` / `step`       | 折线 / 阶梯线   |
| `scatter` / `circle`  | 散点         |
| `vbar` / `hbar`       | 柱状         |
| `quad`                | 矩形（常用于直方图） |
| `patch` / `varea`     | 面积         |
| `image`               | 热力图        |
| `hex_tile` / `hexbin` | 六边形分箱      |

## ColumnDataSource

Bokeh 的数据核心是 `ColumnDataSource`：一个「列名 → 数组」的映射，**可以由 DataFrame
直接创建**，图形用列名引用数据：

``` python
from bokeh.models import ColumnDataSource

source = ColumnDataSource(df)                     # df 的每一列成为一个字段，索引成为 "index"
p.scatter(x="gdp", y="life", size="pop_size", color="color", source=source)
```

多个图共享同一个 `source` 时，**选择状态自动联动**（在一个图框选，其它图高亮对应点）。

## 悬停与工具

``` python
from bokeh.models import HoverTool

p.add_tools(HoverTool(tooltips=[("国家", "@country"), ("人均 GDP", "@gdp{0,0}"), ("预期寿命", "@life{0.0}")]))
p = figure(tools="pan,wheel_zoom,box_zoom,box_select,reset,save")
```

`@列名` 引用 `ColumnDataSource` 里的字段，`{...}` 是数字格式。

## 颜色映射与类别轴

``` python
from bokeh.transform import factor_cmap, linear_cmap
from bokeh.palettes import Category10

p.scatter("x", "y", source=source,
          color=factor_cmap("continent", palette=Category10[5], factors=continents))
p.scatter("x", "y", source=source, color=linear_cmap("z", "Viridis256", low=0, high=100))

p = figure(x_range=cats)          # 类别轴：x_range 给出类别列表
p.vbar(x=cats, top=values, width=0.7)
```

## 布局

``` python
from bokeh.layouts import row, column, gridplot

show(row(p1, p2))
show(column(p1, p2))
show(gridplot([[p1, p2], [p3, None]]))
```

类似 Matplotlib 的多图布局，见 [子图 subplots](0954_Tools_Matplotlib_Subplots.md)。

## 大数据

| 办法                       | 说明                                                     |
| ------------------------ | ------------------------------------------------------ |
| `output_backend="webgl"` | 用 GPU 渲染，数十万个点仍流畅                                      |
| Datashader               | 先在服务端栅格化亿级数据，再交给 Bokeh 显示                              |
| 下采样 / 聚合                 | 先聚合再画，见 [resample](0944_Pandas_TimeSeries_resample.md) |

``` python
p = figure(output_backend="webgl")
```

## 交互应用

### 小组件 + 回调

``` python
from bokeh.models import Slider
from bokeh.layouts import column
from bokeh.plotting import curdoc

slider = Slider(start=1, end=10, value=3, step=1, title="Freq")

def update(attr, old, new):
    source.data = dict(x=x, y=np.sin(new * x))

slider.on_change("value", update)
curdoc().add_root(column(slider, p))
```

运行：

``` bash
bokeh serve --show app.py
```

回调在 Python 端执行，需要 Bokeh 服务。纯前端的交互用 `CustomJS`（JavaScript 回调），无需服务器，可嵌入静态
HTML。

### 与其他框架

| 需求       | 选择                                                                  |
| -------- | ------------------------------------------------------------------- |
| 轻量的仪表盘   | Bokeh Server、[Streamlit](0294_Programing_Python_Tools_Streamlit.md) |
| 企业级交互应用  | [Dash](0961_Tools_Dash.md)（基于 Plotly）                               |
| 高层次的探索工具 | Panel / HoloViews（构建在 Bokeh 之上）                                     |

## 输出

``` python
from bokeh.io import save, export_png
save(p, "plot.html")
export_png(p, filename="plot.png")        # 需要 selenium + 浏览器驱动
```

静态图建议用 Matplotlib，见 [保存图片](0956_Tools_Matplotlib_SaveFig.md)。

## 常见问题

| 现象                     | 处理                                                              |
| ---------------------- | --------------------------------------------------------------- |
| Notebook 里没有图          | 先 `output_notebook()`                                           |
| 时间轴不正确                 | `figure(x_axis_type="datetime")`，数据用 datetime 类型                |
| `legend_label` 出现多个    | 同一个 `legend_label` 的图形会合并，不同名字则分开                               |
| 对 DataFrame 列名中有空格 / 点 | `ColumnDataSource` 字段名要避免特殊字符，先规范列名                             |
| 版本升级后 API 报错           | 3.x 对 `circle`、`plot_width` 等有变化：用 `scatter`、`width` / `height` |

## Reference

  - [Bokeh documentation](https://docs.bokeh.org/)
  - [Bokeh Gallery](https://docs.bokeh.org/en/latest/docs/gallery.html)

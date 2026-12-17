-----

| Title     | Tools Matplotlib SaveFig                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:17:13Z`                               |
| Updated @ | `2026-12-17T10:17:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/956) |

-----

# 保存图片

绘图的最后一步是把图输出成文件，用于报告、论文、网页。核心是
`fig.savefig`。格式、分辨率和边距的选择会直接影响图的清晰度。对象概念见
[Figure 与 Axes](0952_Tools_Matplotlib_FigureAxes.md)。

## 基本用法

``` python
import matplotlib.pyplot as plt

fig, ax = plt.subplots(figsize=(6, 4))
ax.plot([1, 2, 3], [3, 1, 2])

fig.savefig("plot.png", dpi=200, bbox_inches="tight")
```

格式由扩展名决定：`.png`、`.jpg`、`.svg`、`.pdf`、`.eps`、`.webp`；也可用 `format="svg"`
指定。

## 常用参数

| 参数                    | 说明                                     |
| --------------------- | -------------------------------------- |
| `dpi`                 | 分辨率（每英寸像素），位图格式有效。像素 = `figsize × dpi` |
| `bbox_inches="tight"` | 裁掉多余空白，**避免标签被截断**                     |
| `pad_inches`          | 配合 `tight` 的边距，默认 0.1                  |
| `transparent=True`    | 透明背景（PNG / SVG）                        |
| `facecolor`           | 背景色（深色主题时要显式设置，否则保存为白色）                |
| `format`              | 显式指定格式                                 |
| `metadata`            | 写入元数据（如作者）                             |
| `pil_kwargs`          | 传给 Pillow（如 JPEG 质量 `{"quality": 90}`） |

## 格式选择

| 格式   | 类型    | 适用                   |
| ---- | ----- | -------------------- |
| PNG  | 位图，无损 | 网页、文档、Notebook（默认首选） |
| JPG  | 位图，有损 | 照片类，**不适合有线条和文字的图表** |
| SVG  | 矢量    | 网页，可无限缩放、可编辑         |
| PDF  | 矢量    | 论文、LaTeX、打印          |
| EPS  | 矢量    | 老式期刊投稿               |
| WebP | 位图    | 网页，体积小               |

要点：

  - **图表优先用矢量格式**（SVG / PDF），放大不失真；
  - 点特别多（几十万）的散点图矢量文件会巨大，用 PNG，或 `ax.scatter(..., rasterized=True)`；
  - 论文通常要求 **300 dpi 以上**；屏幕展示 100\~150 dpi 足够。

## 先保存再 show

``` python
fig.savefig("plot.png")
plt.show()
```

`plt.show()` 之后画布会被关闭 / 清空，再 `savefig` 会得到**空白图**。顺序是：画 → `savefig` →
`show`。

## 保存 pandas 图

``` python
ax = df.plot()
ax.figure.savefig("trend.png", dpi=200, bbox_inches="tight")       # 从 ax 取 figure
```

pandas 绘图见 [plot 折线 柱状 散点](0951_Pandas_Visualization_plot.md)。

## 大小控制

``` python
fig.set_size_inches(8, 4.5)                  # 保存前设置
fig.savefig("slide.png", dpi=200)            # 1600 x 900 像素
```

按目标场景选尺寸：

| 场景      | 建议尺寸                   |
| ------- | ---------------------- |
| 单栏论文    | 宽 3.3\~3.5 英寸          |
| 双栏 / 整页 | 宽 6.5\~7 英寸            |
| PPT 全屏  | 约 13.3 × 7.5 英寸，或 16:9 |
| 网页文章    | 宽 700\~900 像素          |

先确定输出尺寸再调字号，比事后缩放更不容易字太小或太大。字号与样式见
[样式与中文字体](0955_Tools_Matplotlib_StyleFont.md)。

## 多页 PDF

``` python
from matplotlib.backends.backend_pdf import PdfPages

with PdfPages("report.pdf") as pdf:
    for name, g in df.groupby("city"):
        fig, ax = plt.subplots()
        g["sales"].plot(ax=ax, title=name)
        pdf.savefig(fig)
        plt.close(fig)
```

## 批量输出

``` python
from pathlib import Path
out = Path("figs"); out.mkdir(exist_ok=True)
for name, g in df.groupby("city"):
    fig, ax = plt.subplots()
    g.plot(ax=ax)
    fig.savefig(out / f"{name}.png", dpi=150, bbox_inches="tight")
    plt.close(fig)                               # 释放内存，循环中必须
```

循环里不 `close` 会累积大量 Figure，出现 `RuntimeWarning: More than 20 figures have
been opened` 和内存增长。分组见 [groupby](0938_Pandas_UseCase_groupby.md)。

## 不弹窗的后端

服务器、定时任务、CI 里没有显示设备，使用非交互后端：

``` python
import matplotlib
matplotlib.use("Agg")           # 必须在 import pyplot 之前
import matplotlib.pyplot as plt
```

或设环境变量 `MPLBACKEND=Agg`。

## 保存到内存 / 嵌入网页

``` python
import io, base64
buf = io.BytesIO()
fig.savefig(buf, format="png", bbox_inches="tight")
b64 = base64.b64encode(buf.getvalue()).decode()
html = f'<img src="data:image/png;base64,{b64}">'
```

## 保存其他库的图

| 库       | 保存方式                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------- |
| Seaborn | 返回 Axes / FacetGrid：`g.figure.savefig` 或 `g.savefig`，见 [Seaborn](0957_Tools_Seaborn.md)           |
| Plotly  | `fig.write_html("a.html")`、`fig.write_image("a.png")`（需 kaleido），见 [Plotly](0958_Tools_Plotly.md) |
| Bokeh   | `bokeh.io.save` / `export_png`，见 [Bokeh](0959_Tools_Bokeh.md)                                     |

## 常见问题

| 现象             | 处理                                                                    |
| -------------- | --------------------------------------------------------------------- |
| 保存的图标签被截断      | `bbox_inches="tight"` 或 `layout="constrained"`                        |
| 保存的图与屏幕上看到的不一样 | `savefig` 使用 `savefig.dpi`、`savefig.facecolor`，与屏幕的 `figure.dpi` 分开设置 |
| 图片很模糊          | 提高 `dpi`，或改用矢量格式                                                      |
| 背景变成了白色 / 黑色   | 设置 `facecolor` 或 `transparent=True`                                   |
| JPG 有杂点        | 有损压缩，图表用 PNG                                                          |
| 文件太大           | PNG 用 `pil_kwargs={"optimize": True}`；或降低 dpi；矢量图中栅格化散点               |

## Reference

  - [Figure.savefig](https://matplotlib.org/stable/api/_as_gen/matplotlib.figure.Figure.html#matplotlib.figure.Figure.savefig)
  - [Backends](https://matplotlib.org/stable/users/explain/figure/backends.html)

-----

| Title     | Tools Matplotlib StyleFont                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:17:11Z`                               |
| Updated @ | `2026-12-17T10:17:11Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/955) |

-----

# 样式与中文字体

Matplotlib 默认字体（DejaVu
Sans）**不含中文字形**，中文标题和标签会显示成方块（□□）。本文整理中文字体配置、负号显示问题，以及用样式表统一图表外观的方法。

## 中文显示为方块

``` python
import matplotlib.pyplot as plt
plt.title("销售趋势")          # 显示成 □□□□，并有 "Glyph missing from font" 警告
```

原因：当前字体里没有这些汉字。解决：指定一个含中文的字体。

## 方法一：全局设置字体

``` python
import matplotlib as mpl

mpl.rcParams["font.sans-serif"] = ["Microsoft YaHei", "SimHei", "PingFang SC", "Noto Sans CJK SC", "WenQuanYi Micro Hei"]
mpl.rcParams["font.family"] = "sans-serif"
mpl.rcParams["axes.unicode_minus"] = False       # 解决负号 "-" 显示成方块
```

`font.sans-serif` 是**候选列表**，Matplotlib 按顺序找到第一个已安装的字体。这样同一份代码可以在
Windows、macOS、Linux 上运行：

| 系统      | 常见中文字体                                               |
| ------- | ---------------------------------------------------- |
| Windows | Microsoft YaHei（微软雅黑）、SimHei（黑体）、SimSun（宋体）          |
| macOS   | PingFang SC、Heiti SC、Songti SC                       |
| Linux   | Noto Sans CJK SC、WenQuanYi Micro Hei、Source Han Sans |

## 方法二：指定字体文件

字体在系统里找不到时，直接加载文件：

``` python
from matplotlib import font_manager as fm

fm.fontManager.addfont("/path/to/SourceHanSansSC-Regular.otf")
name = fm.FontProperties(fname="/path/to/SourceHanSansSC-Regular.otf").get_name()
plt.rcParams["font.sans-serif"] = [name]
```

或者只对单个元素生效：

``` python
fp = fm.FontProperties(fname="/path/to/font.ttf", size=12)
ax.set_title("标题", fontproperties=fp)
```

## 查找系统里有哪些中文字体

``` python
from matplotlib import font_manager as fm

names = sorted({f.name for f in fm.fontManager.ttflist})
[n for n in names if any(k in n for k in ["YaHei", "Hei", "Song", "CJK", "PingFang", "WenQuanYi"])]
```

如果刚安装的字体没出现，**清除字体缓存并重启 Python**：

``` python
print(mpl.get_cachedir())        # 删除该目录下的 fontlist-*.json
```

Linux 服务器 / Docker 没有中文字体时：

``` bash
apt-get install -y fonts-noto-cjk
```

## 负号问题

``` python
plt.rcParams["axes.unicode_minus"] = False
```

部分中文字体不含 Unicode 的减号字符（U+2212），坐标轴上的负数会显示成方块；设为 `False` 改用普通连字符 `-`。

## 字体大小与全局参数

``` python
plt.rcParams.update({
    "font.size": 11,
    "axes.titlesize": 14,
    "axes.labelsize": 12,
    "xtick.labelsize": 10,
    "ytick.labelsize": 10,
    "legend.fontsize": 10,
    "figure.dpi": 120,
    "savefig.dpi": 200,
    "figure.figsize": (7, 4),
    "axes.grid": True,
    "grid.alpha": 0.3,
    "axes.spines.top": False,
    "axes.spines.right": False,
})
```

所有 `rcParams` 项：`plt.rcParams.keys()`；恢复默认：`mpl.rcdefaults()`。

## 样式表（style）

``` python
plt.style.available             # 可用样式：'ggplot', 'seaborn-v0_8', 'bmh', 'fivethirtyeight', ...
plt.style.use("ggplot")
```

只对一段代码生效：

``` python
with plt.style.context("seaborn-v0_8-whitegrid"):
    df.plot()
```

样式表**会重置**字体设置，要同时用样式和中文字体时，**先 `style.use`，再设置字体**。

### 自定义样式文件

保存为 `mystyle.mplstyle`：

    font.sans-serif: Microsoft YaHei, SimHei, DejaVu Sans
    axes.unicode_minus: False
    axes.spines.top: False
    axes.spines.right: False
    figure.dpi: 120
    axes.prop_cycle: cycler('color', ['#4C72B0', '#DD8452', '#55A868', '#C44E52'])

``` python
plt.style.use("./mystyle.mplstyle")
```

团队统一一份样式文件，所有图风格一致。

## 配色循环

``` python
from cycler import cycler
plt.rcParams["axes.prop_cycle"] = cycler(color=["#1f77b4", "#ff7f0e", "#2ca02c"]) + cycler(linestyle=["-", "--", ":"])
```

颜色加线型，黑白打印时也能区分，色板的选择见 [常用图表](0953_Tools_Matplotlib_Charts.md)。

## 常见问题

| 现象                                         | 处理                                                                                   |
| ------------------------------------------ | ------------------------------------------------------------------------------------ |
| 设置后仍然是方块                                   | 字体名拼错 / 未安装；用上面的代码核对 `ttflist`；清缓存                                                   |
| `findfont: Font family 'SimHei' not found` | 字体不存在，换候选字体或安装                                                                       |
| 负号是方块                                      | `axes.unicode_minus = False`                                                         |
| 英文数字也变成了中文字体的样式                            | 把英文字体放在候选列表最前，如 `["Arial", "Microsoft YaHei"]`                                       |
| pandas 图中文乱码                               | pandas 用 Matplotlib 绘图，同样需要全局设置，见 [plot 折线 柱状 散点](0951_Pandas_Visualization_plot.md) |
| Seaborn 覆盖了字体                              | `sns.set_theme(font="Microsoft YaHei")`，见 [Seaborn](0957_Tools_Seaborn.md)           |
| 保存的 PDF 中文丢失                               | `plt.rcParams["pdf.fonttype"] = 42`，嵌入 TrueType 字体                                   |

## Reference

  - [Customizing Matplotlib with style sheets and
    rcParams](https://matplotlib.org/stable/users/explain/customizing.html)
  - [Text properties and
    layout](https://matplotlib.org/stable/users/explain/text/text_props.html)
  - [Style sheets
    reference](https://matplotlib.org/stable/gallery/style_sheets/style_sheets_reference.html)

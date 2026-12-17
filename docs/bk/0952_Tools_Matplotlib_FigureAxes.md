-----

| Title     | Tools Matplotlib FigureAxes                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:17:05Z`                               |
| Updated @ | `2026-12-17T10:17:05Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/952) |

-----

# Figure 与 Axes

Matplotlib 是 Python
绘图的基础库。理解它的**对象层次**——Figure（画布）、Axes（坐标系）、Axis（坐标轴）、Artist（所有可见元素）——是写出可维护绘图代码的关键。pandas
的 [plot](0951_Pandas_Visualization_plot.md) 与
[Seaborn](0957_Tools_Seaborn.md) 都建立在它之上。

## 对象层次

    Figure                       整张画布（一个窗口 / 一张图片）
     └── Axes                    一个坐标系（一幅具体的图），一个 Figure 可含多个
          ├── Axis (xaxis, yaxis) 坐标轴：刻度、刻度标签
          ├── Line2D / Text / Patch / ...  所有可见的 Artist（线、文字、矩形）
          ├── title / xlabel / ylabel
          └── legend

| 对象       | 含义                | 获取                                   |
| -------- | ----------------- | ------------------------------------ |
| `Figure` | 画布，控制整体大小、分辨率     | `plt.figure()`                       |
| `Axes`   | 真正画图的区域，含数据、标题、标签 | `fig.add_subplot()`、`plt.subplots()` |
| `Axis`   | 一个轴（x 或 y）的刻度与标签  | `ax.xaxis`                           |
| `Artist` | 图上所有可见的东西         |                                      |

注意 **Axes 不是「轴」**，而是「一幅图（含 x 轴 y 轴）」。

## 两种写法

### pyplot 隐式风格（快速）

``` python
import matplotlib.pyplot as plt
import numpy as np

x = np.linspace(0, 2 * np.pi, 100)
plt.plot(x, np.sin(x), label="sin")
plt.title("Sine")
plt.xlabel("x")
plt.legend()
plt.show()
```

`plt.xxx` 总是作用于「当前」的 Figure / Axes，一幅图时很简洁，多图时容易混乱。

### 面向对象风格（推荐）

``` python
fig, ax = plt.subplots(figsize=(6, 4))      # 同时创建 Figure 和 Axes
ax.plot(x, np.sin(x), label="sin")
ax.set_title("Sine")
ax.set_xlabel("x")
ax.set_ylabel("y")
ax.legend()
fig.tight_layout()
plt.show()
```

显式持有 `fig` 和 `ax`，每个对象的操作都有明确的目标，多图、函数封装时不会串。**正式代码一律用这种风格。**

## 命名对照

| pyplot                  | Axes 方法                                |
| ----------------------- | -------------------------------------- |
| `plt.plot`              | `ax.plot`                              |
| `plt.title`             | `ax.set_title`                         |
| `plt.xlabel` / `ylabel` | `ax.set_xlabel` / `set_ylabel`         |
| `plt.xlim` / `ylim`     | `ax.set_xlim` / `set_ylim`             |
| `plt.xticks`            | `ax.set_xticks` + `ax.set_xticklabels` |
| `plt.legend`            | `ax.legend`                            |
| `plt.grid`              | `ax.grid`                              |

## 创建 Figure

``` python
fig = plt.figure(figsize=(8, 5), dpi=100, facecolor="white")
ax = fig.add_subplot(1, 1, 1)         # 1 行 1 列的第 1 个
ax2 = fig.add_axes([0.6, 0.6, 0.25, 0.25])    # [左, 下, 宽, 高]，相对画布的比例，做插图
```

  - `figsize=(宽, 高)` 单位是**英寸**；
  - `dpi` 是每英寸像素数，像素尺寸 = `figsize × dpi`；
  - 多个 Axes 的排布见 [子图 subplots](0954_Tools_Matplotlib_Subplots.md)。

## Axes 常用设置

``` python
ax.set(title="Demo", xlabel="x", ylabel="y", xlim=(0, 6), ylim=(-1.2, 1.2))   # 一次设置多项
ax.grid(True, linestyle="--", alpha=0.5)
ax.tick_params(axis="x", rotation=45, labelsize=9)
ax.axhline(0, color="gray", lw=0.8)              # 水平参考线
ax.axvspan(1, 2, alpha=0.2)                      # 竖向色带
ax.annotate("peak", xy=(np.pi / 2, 1), xytext=(2.5, 1.1), arrowprops=dict(arrowstyle="->"))
ax.text(0.02, 0.95, "note", transform=ax.transAxes)    # 用轴坐标（0~1）定位
ax.invert_yaxis()
ax.set_xscale("log")
```

### 双轴

``` python
ax2 = ax.twinx()                  # 共享 x 轴，右侧新的 y 轴
ax2.plot(x, np.exp(x / 3), color="tab:red")
ax2.set_ylabel("exp", color="tab:red")
```

## 常用绘图方法（Axes）

| 方法                | 图       |
| ----------------- | ------- |
| `ax.plot`         | 折线      |
| `ax.scatter`      | 散点      |
| `ax.bar` / `barh` | 柱状      |
| `ax.hist`         | 直方      |
| `ax.boxplot`      | 箱线      |
| `ax.imshow`       | 图像 / 矩阵 |
| `ax.fill_between` | 区间填充    |
| `ax.errorbar`     | 误差棒     |

图表的挑选见 [常用图表](0953_Tools_Matplotlib_Charts.md)。

## 在函数里使用

把 `ax` 作为参数，是写可复用绘图函数的标准做法：

``` python
def plot_trend(df, ax=None):
    if ax is None:
        ax = plt.gca()
    df.plot(ax=ax)
    ax.set_title("Trend")
    return ax
```

pandas 的 `df.plot(ax=ax)` 也是同样的约定，可以把 pandas 图画到指定的坐标系上。

## 在 Jupyter 中

``` python
%matplotlib inline          # 静态图嵌入 Notebook（默认）
%matplotlib widget          # 交互式（需 ipympl）
```

注意：在循环里创建大量 Figure 不关闭会占用大量内存，用完 `plt.close(fig)`。见 [Notebook
基本操作](0887_Tools_Jupyter_Notebook_Basics.md)。

## 常见问题

| 现象        | 原因                                                                           |
| --------- | ---------------------------------------------------------------------------- |
| 多个图画到了同一幅 | pyplot 隐式风格里「当前 Axes」没切换；改用对象风格                                              |
| 改了标题没生效   | 作用在了另一个 Axes 上，确认 `ax`                                                       |
| 保存的图是空白的  | `plt.show()` 之后再 `savefig` 会拿到新画布；见 [保存图片](0956_Tools_Matplotlib_SaveFig.md) |
| 标签被裁切     | `fig.tight_layout()` 或 `savefig(bbox_inches="tight")`                        |

## Reference

  - [Matplotlib Usage
    Guide](https://matplotlib.org/stable/users/explain/quick_start.html)
  - [Anatomy of a
    figure](https://matplotlib.org/stable/gallery/showcase/anatomy.html)

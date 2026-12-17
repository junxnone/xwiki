-----

| Title     | Tools Matplotlib Subplots                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:17:09Z`                               |
| Updated @ | `2026-12-17T10:17:09Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/954) |

-----

# 子图 subplots

一张画布上排布多个坐标系（Axes）用于**并排比较**。`plt.subplots` 是最常用的入口，更复杂的布局用
`subplot_mosaic` 与 `GridSpec`。对象概念见 [Figure 与
Axes](0952_Tools_Matplotlib_FigureAxes.md)。

## plt.subplots

``` python
import matplotlib.pyplot as plt
import numpy as np

fig, axes = plt.subplots(nrows=2, ncols=3, figsize=(10, 6))
axes.shape            # (2, 3)，二维数组
axes[0, 1].plot([1, 2, 3])
axes[1, 2].hist(np.random.randn(100))
```

返回值规律：

| 参数                              | `axes` 的类型      |
| ------------------------------- | --------------- |
| `plt.subplots()`                | 单个 `Axes`       |
| `plt.subplots(1, 3)` / `(3, 1)` | 一维 `ndarray`    |
| `plt.subplots(2, 3)`            | 二维 `ndarray`    |
| `squeeze=False`                 | 始终返回二维数组，便于统一处理 |

对所有子图批量操作：

``` python
for ax in axes.flat:           # flat 把二维数组展平遍历
    ax.grid(True, alpha=0.3)
```

数组的遍历、展平见 [shape 与 reshape](0896_Tools_Numpy_Reshape.md)。

## 共享坐标轴

``` python
fig, axes = plt.subplots(2, 2, sharex=True, sharey=True)         # 全部共享
fig, axes = plt.subplots(2, 2, sharex="col", sharey="row")       # 按列 / 按行共享
```

共享后坐标范围一致，便于比较，内部子图的刻度标签自动隐藏。

## 与 pandas 配合

``` python
df.plot(subplots=True, layout=(2, 2), figsize=(8, 6), sharex=True)   # pandas 内置

fig, axes = plt.subplots(1, 2)
df["A"].plot(ax=axes[0], title="A")
df["B"].plot.hist(ax=axes[1], title="B")
```

每个分组一幅图：

``` python
groups = df.groupby("city")
fig, axes = plt.subplots(1, len(groups), figsize=(4 * len(groups), 3), sharey=True)
for ax, (name, g) in zip(axes, groups):
    g["sales"].plot(ax=ax, title=name)
```

分组见 [groupby](0938_Pandas_UseCase_groupby.md)，pandas 绘图见 [plot 折线 柱状
散点](0951_Pandas_Visualization_plot.md)。

## 布局调整

``` python
fig.tight_layout()                                  # 自动调整间距，避免重叠
fig.subplots_adjust(hspace=0.4, wspace=0.3)         # 手动调整
fig, axes = plt.subplots(2, 2, layout="constrained")   # 新版推荐：约束布局，对 colorbar、suptitle 更友好
fig.suptitle("Overall title", fontsize=14)
```

## 不规则布局

### subplot\_mosaic

用「字符画」描述布局，直观：

``` python
fig, axd = plt.subplot_mosaic(
    [["main", "main", "right"],
     ["left", "bottom", "right"]],
    figsize=(8, 5), layout="constrained",
)
axd["main"].plot([1, 2, 3])
axd["right"].hist(np.random.randn(100))
```

相同名字的区域会合并成一个大的 Axes，用名字访问。

### GridSpec

``` python
fig = plt.figure(figsize=(8, 5))
gs = fig.add_gridspec(2, 3, width_ratios=[2, 1, 1], height_ratios=[1, 2])
ax_big = fig.add_subplot(gs[:, 0])        # 占满第 0 列
ax_a = fig.add_subplot(gs[0, 1:])         # 第 0 行的后两列
ax_b = fig.add_subplot(gs[1, 1])
```

### 插图

``` python
inset = ax.inset_axes([0.55, 0.55, 0.4, 0.4])     # 相对 ax 的比例坐标
inset.plot(x, y)
```

## 多余的子图

网格 2×3 但只有 5 个图时，隐藏空白的：

``` python
for ax in axes.flat[5:]:
    ax.set_visible(False)
```

## 常见问题

| 现象                               | 处理                                                                  |
| -------------------------------- | ------------------------------------------------------------------- |
| `axes[0]` 报错 "not subscriptable" | 只有一个子图时 `axes` 不是数组，用 `squeeze=False` 或 `np.atleast_1d`             |
| `tight_layout` 后标题还是被切           | 改用 `layout="constrained"`                                           |
| 子图标题重叠                           | 增大 `hspace`、缩短标题或减小字号                                               |
| 共享 y 轴后看不清小幅度的图                  | 去掉 `sharey`，或对不同量级用对数坐标                                             |
| 子图太多画面拥挤                         | 分页画，或改成小倍数图（facet），见 [Seaborn](0957_Tools_Seaborn.md) 的 `FacetGrid` |

## 保存

多图保存为一个文件，见 [保存图片](0956_Tools_Matplotlib_SaveFig.md)：

``` python
fig.savefig("panel.png", dpi=200, bbox_inches="tight")
```

## Reference

  - [Arranging multiple Axes in a
    Figure](https://matplotlib.org/stable/users/explain/axes/arranging_axes.html)
  - [subplot\_mosaic](https://matplotlib.org/stable/users/explain/axes/mosaic.html)

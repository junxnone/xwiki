-----

| Title     | Tools Matplotlib Charts                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:17:07Z`                               |
| Updated @ | `2026-12-17T10:17:07Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/953) |

-----

# 常用图表

选对图表比把图画漂亮更重要：先问「想回答什么问题」，再选图。本文按**分析目的**整理 Matplotlib 常用图表及代码。对象模型见
[Figure 与 Axes](0952_Tools_Matplotlib_FigureAxes.md)。

## 选图指南

| 目的   | 图表           | 方法                                         |
| ---- | ------------ | ------------------------------------------ |
| 变化趋势 | 折线图          | `ax.plot`                                  |
| 类别比较 | 柱状图          | `ax.bar` / `ax.barh`                       |
| 数值分布 | 直方图、箱线图、小提琴图 | `ax.hist` / `ax.boxplot` / `ax.violinplot` |
| 变量关系 | 散点图          | `ax.scatter`                               |
| 构成占比 | 堆叠柱状、饼图（少类别） | `ax.bar(bottom=)` / `ax.pie`               |
| 二维密度 | 热力图、hexbin   | `ax.imshow` / `ax.hexbin`                  |
| 不确定性 | 误差棒、置信带      | `ax.errorbar` / `ax.fill_between`          |

## 折线图

``` python
import matplotlib.pyplot as plt
import numpy as np

x = np.linspace(0, 10, 100)
fig, ax = plt.subplots()
ax.plot(x, np.sin(x), "r--", label="sin", linewidth=2)
ax.plot(x, np.cos(x), color="steelblue", marker="o", markevery=10, label="cos")
ax.legend()
```

线型：`"-"` 实线、`"--"` 虚线、`":"` 点线、`"-."` 点划线；标记：`o` `s` `^` `x` `+`。

## 柱状图

``` python
cats = ["A", "B", "C"]
v1, v2 = [3, 5, 2], [4, 3, 6]
idx = np.arange(len(cats))
w = 0.35

fig, ax = plt.subplots()
ax.bar(idx - w / 2, v1, w, label="2023")
ax.bar(idx + w / 2, v2, w, label="2024")
ax.set_xticks(idx, cats)

# 堆叠
ax.bar(cats, v1, label="a")
ax.bar(cats, v2, bottom=v1, label="b")
```

**柱状图纵轴必须从 0 开始**，否则会夸大差异。类别名较长时用 `barh`。

## 直方图与箱线图

``` python
data = np.random.default_rng(0).normal(size=1000)
fig, axes = plt.subplots(1, 2, figsize=(9, 3.5))
axes[0].hist(data, bins=30, density=True, alpha=0.7)       # density=True 画成概率密度
axes[1].boxplot([data, data * 2], tick_labels=["A", "B"])   # 旧版本用 labels=
```

分布与异常值的度量见
[描述统计](0948_Pandas_Stats_Describe.md)、[异常值处理](0929_Pandas_UseCase_Outliers.md)。

## 散点图

``` python
rng = np.random.default_rng(0)
x, y = rng.normal(size=(2, 200))
fig, ax = plt.subplots()
sc = ax.scatter(x, y, c=x + y, s=30, cmap="viridis", alpha=0.7)
fig.colorbar(sc, ax=ax, label="x+y")
```

点很多会重叠时：降低 `alpha`、改用 `ax.hexbin(x, y, gridsize=30)`。

## 饼图

``` python
ax.pie([30, 20, 50], labels=["a", "b", "c"], autopct="%.1f%%", startangle=90)
ax.axis("equal")
```

类别超过 5 个、或要比较相近的占比时，不适合饼图，用排序的横向柱状图。

## 热力图

``` python
m = np.random.default_rng(0).random((5, 5))
fig, ax = plt.subplots()
im = ax.imshow(m, cmap="coolwarm")
fig.colorbar(im)
ax.set_xticks(range(5), list("ABCDE"))
for i in range(5):
    for j in range(5):
        ax.text(j, i, f"{m[i, j]:.2f}", ha="center", va="center")
```

相关矩阵的热力图用 Seaborn 更方便，见 [Seaborn](0957_Tools_Seaborn.md) 与 [相关性
corr](0949_Pandas_Stats_corr.md)。

## 误差棒与置信带

``` python
ax.errorbar(x, y, yerr=err, fmt="o-", capsize=3)
ax.fill_between(x, y - err, y + err, alpha=0.2)
```

## 图像显示

``` python
ax.imshow(img)                    # RGB 数组，形状 (H, W, 3)
ax.imshow(gray, cmap="gray")
ax.axis("off")
```

图像数组的形状与转置见 [shape 与 reshape](0896_Tools_Numpy_Reshape.md)。

## 颜色选择

| 数据类型     | 色板           | 示例                |
| -------- | ------------ | ----------------- |
| 连续、有顺序   | 顺序色板（单色渐变）   | `viridis`、`Blues` |
| 有中心值（正负） | 发散色板         | `coolwarm`、`RdBu` |
| 类别       | 定性色板（颜色互相区分） | `tab10`、`Set2`    |

避免使用 `jet`（彩虹色）：亮度不均匀，容易造成视觉误导；色盲友好的选择是 `viridis`。

## 设计原则

1.  **一张图一个结论**，标题直接写结论；
2.  坐标轴标注**变量名和单位**；
3.  去掉不必要的网格、边框、3D 效果；
4.  重要信息用颜色或标注突出，其余用灰色；
5.  保证黑白打印和色盲读者也能区分（线型 + 颜色双重编码）。

## 常见问题

| 现象      | 处理                          |
| ------- | --------------------------- |
| 类别顺序不对  | 先排序再画                       |
| 标签重叠    | 旋转 / 横向柱状 / 抽样显示刻度          |
| 数据范围差异大 | 对数坐标 `ax.set_yscale("log")` |
| 图例太多    | 只给关键线条加 `label`，其余灰色        |

## Reference

  - [Matplotlib Plot
    types](https://matplotlib.org/stable/plot_types/index.html)
  - [Choosing
    colormaps](https://matplotlib.org/stable/users/explain/colors/colormaps.html)

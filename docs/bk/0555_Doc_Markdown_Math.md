-----

| Title     | Doc Markdown Math                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:28:43Z`                               |
| Updated @ | `2026-12-01T01:28:43Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/555) |

-----

# 数学公式 LaTeX

技术文档常需要写公式。Markdown 本身没有公式语法，现代平台（**GitHub、GitLab、VS
Code、Typora、Jupyter、MkDocs/Docusaurus/VitePress**）通过 **LaTeX** 语法加
**MathJax/KaTeX** 渲染。掌握常用写法就够日常使用。Markdown 基础见 [Markdown
概览](0135_Doc_Markdown.md)，代码块见
[代码块与语法高亮](0554_Doc_Markdown_Code.md)。

## 行内与独立公式（GitHub 写法）

``` markdown
行内公式：质能方程 $E = mc^2$ 与二次方程的解。

独立公式块：

$$
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$
```

渲染：行内公式 $E = mc^2$；独立公式：

$$ x = \\frac{-b \\pm \\sqrt{b^2 - 4ac}}{2a} $$

其中：

  - $a, b, c$：一元二次方程 $ax^2 + bx + c = 0$ 的系数，$a \\neq 0$；
  - $x$：方程的根；
  - $\\pm$：两个根分别取加号与减号；
  - $b^2 - 4ac$：判别式，决定根的个数。

| 形式      | 写法                    | 说明                                            |
| ------- | --------------------- | --------------------------------------------- |
| 行内      | `$...$`               | 嵌入文字                                          |
| 块级      | `$$` 单独成段 `$$`        | 居中独立显示，前后各留空行                                 |
| 数学代码块   | ` ```math ` … ` ``` ` | GitHub 支持，避免 `$` 被误解析                         |
| 行内含特殊字符 | ``$`a_b^2`$``         | GitHub 专用：美元号内侧加反引号，避免 `_`、`\` 被 Markdown 先解析 |
| 字面美元符号  | `\$`                  | 价格等，防止被当成公式起止                                 |

注意：**每个公式后应用"其中："解释变量**，这是技术写作的好习惯（上例即是）。

## 常用语法速查

| 效果                                                          | LaTeX                                           | 效果                                    | LaTeX                        |
| ----------------------------------------------------------- | ----------------------------------------------- | ------------------------------------- | ---------------------------- |
| 上标 $x^2$                                                    | `x^2`、`x^{10}`                                  | 下标 $x\_i$                             | `x_i`、`x_{ij}`               |
| 分数 $\\frac{a}{b}$                                           | `\frac{a}{b}`                                   | 根号 $\\sqrt{x}$                        | `\sqrt{x}`、`\sqrt[3]{x}`     |
| 求和 $\\sum\_{i=1}^{n} x\_i$                                  | `\sum_{i=1}^{n} x_i`                            | 积分 $\\int\_0^1 f(x),dx$               | `\int_0^1 f(x)\,dx`          |
| 乘积 $\\prod\_{i} x\_i$                                       | `\prod_{i} x_i`                                 | 极限 $\\lim\_{n \\to \\infty}$          | `\lim_{n \to \infty}`        |
| 希腊字母 $\\alpha \\beta \\gamma \\theta \\lambda \\mu \\sigma$ | `\alpha \beta \gamma \theta \lambda \mu \sigma` | 大写 $\\Delta \\Sigma \\Omega$          | `\Delta \Sigma \Omega`       |
| 不等/约等 $\\leq \\geq \\neq \\approx$                          | `\leq \geq \neq \approx`                        | 箭头 $\\to \\Rightarrow$                | `\to \Rightarrow`            |
| 向量 $\\vec{v}$、$\\mathbf{v}$                                 | `\vec{v}`、`\mathbf{v}`                          | 帽/均值 $\\hat{y}$、$\\bar{x}$            | `\hat{y}`、`\bar{x}`          |
| 点乘/叉乘 $\\cdot \\times$                                      | `\cdot \times`                                  | 省略号 $\\ldots \\cdots$                 | `\ldots \cdots`              |
| 集合 $\\in \\subset \\cup \\cap$                              | `\in \subset \cup \cap`                         | 逻辑 $\\forall \\exists \\land \\lor$   | `\forall \exists \land \lor` |
| 文字 $\\text{rebuild}$                                        | `\text{rebuild}`                                | 括号自适应 $\\left( \\frac{a}{b} \\right)$ | `\left( ... \right)`         |

表中左列是渲染效果，右列是源码；表格里的公式含 `|` 时要用 `\vert` 或 `\mid`，否则会拆列，见
[表格](0138_Doc_Markdown_Table.md)。

## 矩阵、方程组与对齐

``` markdown
$$
A = \begin{pmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{pmatrix}, \quad
\det A = a_{11}a_{22} - a_{12}a_{21}
$$

$$
\begin{aligned}
y &= f(x) \\
  &= ax^2 + bx + c
\end{aligned}
$$

$$
f(x) = \begin{cases} x^2 & x \ge 0 \\ -x & x < 0 \end{cases}
$$
```

$$ A = \\begin{pmatrix} a\_{11} & a\_{12} \\ a\_{21} & a\_{22}
\\end{pmatrix}, \\quad \\det A = a\_{11}a\_{22} - a\_{12}a\_{21} $$

其中：

  - $A$：2×2 矩阵，$a\_{ij}$ 是第 $i$ 行第 $j$ 列的元素；
  - $\\det A$：矩阵 $A$ 的行列式；
  - `&` 分隔列，`\\` 换行；`pmatrix` 圆括号、`bmatrix` 方括号、`vmatrix` 竖线。

| 环境                            | 用途                   |
| ----------------------------- | -------------------- |
| `aligned`                     | 多行公式按 `&` 对齐（块公式中使用） |
| `cases`                       | 分段函数                 |
| `pmatrix`/`bmatrix`/`vmatrix` | 矩阵                   |
| `array`                       | 自定义列对齐的表格            |

## 平台差异与限制

| 平台                          | 引擎                           | 说明                                                                                          |
| --------------------------- | ---------------------------- | ------------------------------------------------------------------------------------------- |
| **GitHub / GitLab**         | MathJax                      | 支持 `$ $`、`$$ $$`、` ```math `；只支持其子集命令（不支持自定义宏、部分包）                                          |
| VS Code 预览                  | KaTeX                        | 内置支持                                                                                        |
| Typora / Obsidian / Jupyter | MathJax/KaTeX                | 支持；Jupyter 的 Markdown 单元可用                                                                  |
| **docsify**                 | 需插件                          | `docsify-latex` 或 `docsify-katex`，见 [docsify](0130_Tools_Github_Pages_docsify.md)           |
| **Jekyll**                  | MathJax/KaTeX 脚本             | 在布局里引入脚本，见 [jekyll](0129_Tools_Github_Pages_jekyll.md)                                      |
| **MkDocs Material**         | `pymdownx.arithmatex`        | 配置后支持，见 [MkDocs](0565_Doc_Tools_MkDocs.md)                                                  |
| VitePress                   | `markdown-it-mathjax3`/KaTeX | `markdown.math: true`，见 [VitePress](0568_Tools_Github_Pages_VitePress.md)                   |
| **Pandoc → PDF/HTML**       | LaTeX 原生                     | 直接使用，见 [Markdown 转 PDF](0269_Doc_Tools_pandoc_md2pdf.md)、[Pandoc](0268_Doc_Tools_pandoc.md) |

写作建议：**只用基础命令**（分数、上下标、求和、希腊字母、矩阵），保证跨平台显示一致；避免
`\newcommand`、`\usepackage` 等平台不支持的扩展。

## 写作注意

1.  公式中的**下划线与星号**在 Markdown 里可能被先解析成斜体，GitHub 行内用 ``$`a_b`$``，或改用块公式；
2.  多行公式用 `aligned`，不要在行内使用 `\\`；
3.  **英文文字**放进 `\text{}`，否则会按斜体变量渲染并吞空格；
4.  公式块前后**空行**；不要在列表缩进里写块公式的 `$$`（缩进不一致容易失败）；
5.  数学符号命名一致（向量用粗体、标量斜体）；
6.  每个公式后**解释符号**，与图表一样要有说明，见 [Mermaid](0242_Doc_Mermaid.md) 中的图后说明。

## 常见问题

1.  **公式显示为原始文本**：平台未启用公式渲染（docsify 需插件）。
2.  **`$` 价格被当公式**：写 `\$5`。
3.  **GitHub 上公式不渲染**：多半是 `$` 与内容之间有空格（`$ x $` 在某些渲染器不识别）；使用 `$x$`。
4.  **导出 PDF 公式缺失**：Pandoc 需要 LaTeX 引擎（xelatex）或 `--mathjax`。
5.  **中文公式字体**：用 `\text{中文}`；PDF 用 xelatex + 中文字体。
6.  **想画图而不是公式**：流程图用 [Mermaid](0242_Doc_Mermaid.md)，复杂图见
    [PlantUML](0560_Doc_PlantUML.md)、[Graphviz](0561_Doc_Graphviz.md)。

## 相关文章

  - [Markdown 概览](0135_Doc_Markdown.md)
  - [代码块与语法高亮](0554_Doc_Markdown_Code.md)
  - [GFM 扩展语法](0556_Doc_Markdown_GFM.md)
  - [Markdown 转 PDF](0269_Doc_Tools_pandoc_md2pdf.md)

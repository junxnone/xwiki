-----

| Title     | Doc Graphviz                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:29:16Z`                               |
| Updated @ | `2026-12-01T01:29:16Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/561) |

-----

# Graphviz

**Graphviz** 是一套**图（graph）可视化工具**：用 **DOT 语言**描述节点与边，由布局引擎**自动计算位置**并输出
PNG/SVG/PDF。适合**依赖关系图、调用图、状态机、组织结构、网络拓扑、文件系统/数据结构**等"关系为主"的图，布局完全自动，你只关心"谁连谁"。很多工具内部用它：[PlantUML](0560_Doc_PlantUML.md)、Doxygen（见
[Doxygen](0563_Doc_Tools_Doxygen.md)）、CMake（`--graphviz`）、Ninja（`ninja
-t graph`）、perf/callgrind 的调用图。

## 安装与基本使用

``` bash
sudo apt install graphviz ; brew install graphviz ; winget install Graphviz.Graphviz      # 见 winget
dot -V
dot -Tpng graph.dot -o graph.png                  # 输出 PNG
dot -Tsvg graph.dot -o graph.svg                  # 矢量图（推荐，可搜索、缩放无损）
dot -Tpdf graph.dot -o graph.pdf
echo 'digraph { a -> b -> c }' | dot -Tpng > g.png   # 管道
```

## DOT 语言

``` dot
digraph G {                          // digraph 有向图；graph 无向图
    rankdir=LR;                      // 布局方向：TB（上到下，默认）、LR（左到右）
    node [shape=box, style="rounded,filled", fillcolor="#e8f0fe", fontname="Noto Sans CJK SC"];
    edge [color="#555555"];

    main  [label="main()", fillcolor="#fde7e7"];
    parse [label="parse_args"];
    run;
    log   [shape=ellipse];

    main -> parse -> run;
    main -> log [label="init", style=dashed];
    run  -> log;

    subgraph cluster_core {          // 以 cluster 开头的子图画成框
        label="核心模块"; style=dashed;
        run; parse;
    }
}
```

渲染结果：`main` 连到 `parse` 与 `log`，`parse → run → log`，`parse` 与 `run`
被框在"核心模块"中；`main` 是浅红色圆角框，`log` 是椭圆，虚线边表示初始化关系。

| 元素          | 语法                                                          | 说明                                                          |
| ----------- | ----------------------------------------------------------- | ----------------------------------------------------------- |
| 有向图 / 无向图   | `digraph { a -> b }` / `graph { a -- b }`                   | 边符号不同（`->` / `--`）                                          |
| 节点属性        | `a [label="文字", shape=box, color=red]`                      | 形状：`box`、`ellipse`、`circle`、`diamond`、`record`、`plaintext`… |
| 边属性         | `a -> b [label="x", style=dashed, arrowhead=vee, dir=both]` |                                                             |
| 全局默认        | `node [...]`、`edge [...]`、`graph [...]`                     |                                                             |
| 子图/簇        | `subgraph cluster_x { ... }`                                | 名称必须以 `cluster` 开头才画框                                       |
| 排列          | `rankdir=LR`、`{rank=same; a; b}`                            | 控制方向与同层                                                     |
| **HTML 标签** | `label=<<TABLE>...</TABLE>>`                                | 复杂节点内容（表格）                                                  |
| 记录形状        | `shape=record, label="{名称\|{字段1\|字段2}}"`                    | 数据结构/类图                                                     |

## 布局引擎

| 引擎                    | 适合                          |
| --------------------- | --------------------------- |
| **`dot`**             | **层次/有向图**（流程图、依赖图、调用树），最常用 |
| `neato`               | 无向图，**弹簧模型**（力导向），中小图       |
| `fdp`                 | 力导向，支持簇                     |
| `sfdp`                | 大规模图的力导向                    |
| `circo`               | 环形布局                        |
| `twopi`               | 放射状                         |
| `osage` / `patchwork` | 簇打包 / 树图                    |

``` bash
neato -Tsvg network.dot -o net.svg                 # 选择引擎
dot -Kfdp -Tpng ...                                 # -K 指定引擎
```

## 实用场景

### 1\. 生成依赖/调用图

``` bash
# CMake 目标依赖图
cmake --graphviz=deps.dot -S . -B build && dot -Tpng deps.dot -o deps.png       # 见 CMake 概览
# Ninja 构建图
ninja -C build -t graph app | dot -Tpng -o ninja.png                            # 见 Ninja
# Doxygen 调用/继承图（HAVE_DOT=YES）
# Python 导入依赖：pydeps mypkg --max-bacon=2 -o deps.svg
# systemd 启动依赖
systemd-analyze dot | dot -Tsvg > systemd.svg                                    # 见 systemctl 与 启动流程
# Git 分支图（简化）可用脚本输出 dot
```

### 2\. 状态机

``` dot
digraph FSM {
    rankdir=LR; node [shape=circle];
    start [shape=point];
    start -> Idle;
    Idle -> Running [label="start"];
    Running -> Paused [label="pause"];
    Paused -> Running [label="resume"];
    Running -> Idle [label="stop"];
    Running [shape=doublecircle];
}
```

### 3\. 数据结构（record）

``` dot
digraph List {
    node [shape=record];
    n1 [label="{ 1 | <next> }"];
    n2 [label="{ 2 | <next> }"];
    n3 [label="{ 3 | <next> }"];
    n1:next -> n2; n2:next -> n3;
}
```

适合画链表、树、哈希表，用于讲解数据结构，见
[FlameGraph](0285_Doc_FlameGraph.md)（性能调用栈的另一种可视化）。

## 在文档里使用

| 环境                   | 做法                                                                                                           |
| -------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Markdown（GitHub）** | 不原生支持 DOT：预渲染为 SVG 提交；或用 Mermaid 代替，见 [Mermaid](0242_Doc_Mermaid.md)。GitHub 的 ` ```dot ` 不渲染                 |
| **MkDocs/VitePress** | 插件（`mkdocs-graphviz`），见 [MkDocs](0565_Doc_Tools_MkDocs.md)、[VitePress](0568_Tools_Github_Pages_VitePress.md) |
| **Sphinx**           | `sphinx.ext.graphviz` 内置扩展，`.. graphviz::` 指令，见 [Sphinx](0564_Doc_Tools_Sphinx.md)                           |
| **AsciiDoc**         | Asciidoctor Diagram，见 [AsciiDoc](0559_Doc_AsciiDoc.md)                                                       |
| **Pandoc**           | 过滤器，见 [Pandoc](0268_Doc_Tools_pandoc.md)                                                                     |
| **Jupyter/Python**   | `graphviz` 包：`from graphviz import Digraph`，`dot.render()`；`pydot`、`networkx.nx_pydot`                       |
| **浏览器**              | `viz.js`、`d3-graphviz`、在线编辑器（edotor.net）                                                                     |
| **Makefile 自动生成**    | 见 [Makefile 规则](0505_Build_Make_Rules.md)：`%.svg: %.dot` 模式规则，见 [模式规则](0507_Build_Make_Pattern.md)           |

``` python
from graphviz import Digraph
g = Digraph("deps", format="svg", graph_attr={"rankdir": "LR"})
g.node("app"); g.node("core"); g.edge("app", "core", label="links")
g.render("deps", cleanup=True)          # 生成 deps.svg
```

## 样式与可读性技巧

1.  **图太乱**：`rankdir=LR` 长图转横向；`concentrate=true` 合并边；`splines=ortho`
    直角连线；拆成多张图；
2.  **节点太多**：用 `cluster` 分组；`unflatten` 工具改善宽图；对大图用 `sfdp`；
3.  **控制顺序**：`{rank=same; a; b}`、`constraint=false`、不可见边 `a -> b
    [style=invis]`；
4.  **中文**：设置 `fontname="Noto Sans CJK SC"`，否则方块；
5.  **颜色与语义一致**：同类节点同色；图例用独立簇；
6.  **输出格式**：文档用 SVG；PDF 内嵌矢量；PNG 设 `dpi=150`（`graph [dpi=150]`）。

## 常见问题

1.  **`Error: ... syntax error in line N`**：DOT 的标识符含空格/特殊字符要加引号 `"my
    node"`；属性之间用逗号；语句末分号可省。
2.  **边穿过节点/重叠严重**：换布局引擎或调整 `nodesep`、`ranksep`；`overlap=false`（neato）。
3.  **输出文字被截断**：增加 `margin`，或使用 `fixedsize=false`。
4.  **在服务器上无字体**：安装字体包，`fc-list` 检查。
5.  **大图渲染极慢**：用 `sfdp`、减少边、聚合节点。
6.  **与 PlantUML 的关系**：PlantUML 用 Graphviz 做类图等布局，见
    [PlantUML](0560_Doc_PlantUML.md)。

## 相关文章

  - [PlantUML](0560_Doc_PlantUML.md)
  - [Mermaid](0242_Doc_Mermaid.md)
  - [draw.io](0562_Doc_drawio.md)
  - [Doxygen](0563_Doc_Tools_Doxygen.md)

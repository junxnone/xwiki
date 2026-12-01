-----

| Title     | Doc AsciiDoc                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:29:05Z`                               |
| Updated @ | `2026-12-01T01:29:05Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/559) |

-----

# AsciiDoc

**AsciiDoc** 是一种比 [Markdown](0135_Doc_Markdown.md)
**更强大的纯文本标记语言**，为**撰写书籍、手册、技术规范**而设计：原生支持**目录、交叉引用、包含文件、表格高级功能、警示块、脚注、索引、条件内容、变量**，并可输出
**HTML5、PDF、EPUB、DocBook、man 页**。配套工具 **Asciidoctor**（Ruby/JS）。O'Reilly
部分图书、Git 官方文档（Pro Git）、Spring、Kafka、Fedora 文档都使用它。对比
[reStructuredText](0246_Doc_reStructuredText.md)（Sphinx）是同类重量级格式。

## 基本语法

``` asciidoc
= 文档标题
作者姓名 <author@example.com>
v1.0, 2025-03-01
:toc: left
:toclevels: 3
:icons: font
:source-highlighter: rouge
:sectnums:

== 第一章 简介

这是一个段落，包含 *粗体*、_斜体_、`等宽` 与 ^上标^、~下标~。

=== 小节

* 无序列表项
* 另一个
** 嵌套项

. 有序列表
. 第二项

[source,python]
----
def hello():
    print("Hello")
----

NOTE: 这是一个提示。

[WARNING]
====
多行警示块，可包含 *格式* 与代码。
====

链接：https://asciidoctor.org[Asciidoctor 官网]；交叉引用：<<第一章 简介>> 或 xref:other.adoc[其他文档]。

image::diagram.png[架构图,width=400]
```

| 元素        | AsciiDoc                                          | Markdown 对照                                            |
| --------- | ------------------------------------------------- | ------------------------------------------------------ |
| 标题        | `= 标题`、`== 章`、`=== 节`（`=` 个数表示层级）                 | `#`、`##`、`###`                                         |
| 粗体 / 斜体   | `*粗体*`、`_斜体_`                                     | `**粗体**`、`*斜体*`                                        |
| 行内代码      | `` `code` ``                                      | `` `code` ``                                           |
| 代码块       | `[source,语言]` + `----`                            | ` ```语言 `                                              |
| 无序 / 有序列表 | `*` / `.`（重复表示嵌套）                                 | `-` / `1.`                                             |
| 链接        | `url[文字]`                                         | `[文字](url)`                                            |
| 图片        | `image::path[alt,width=300]`                      | `![alt](path)`                                         |
| 警示块       | `NOTE:`、`TIP:`、`IMPORTANT:`、`WARNING:`、`CAUTION:` | GFM `> [!NOTE]`，见 [GFM 扩展语法](0556_Doc_Markdown_GFM.md) |
| 目录        | `:toc:` 属性自动生成                                    | 需工具，见 [生成目录 TOC](0273_Doc_Tools_pandoc_mdtoc.md)       |
| 引入文件      | `include::file.adoc[]`                            | 无原生支持                                                  |

## 比 Markdown 强在哪

### 包含文件与代码

``` asciidoc
include::chapters/install.adoc[]                       // 引入其他文档（合并多文件成书）
include::src/main.c[tag=core,indent=0]                 // 只引入源码文件中带 tag 的片段
[source,c]
----
include::src/main.c[lines=10..25]
----
```

示例代码**直接来自源文件并保持同步**，避免文档与代码不一致；Markdown 需要靠生成脚本，见
[Mermaid](0242_Doc_Mermaid.md)、[代码块与语法高亮](0554_Doc_Markdown_Code.md)。

### 属性与条件

``` asciidoc
:product: MyApp
:version: 2.1
欢迎使用 {product} {version}。                            // 变量替换

ifdef::env-github[]
仅在 GitHub 渲染时出现的内容
endif::[]
ifeval::["{backend}" == "pdf"]
PDF 专用说明
endif::[]
```

### 表格

``` asciidoc
[cols="1,2,3a", options="header", width="80%"]
|===
| 名称 | 类型 | 说明

| id
| int
| 主键

| tags
| list
|
* 可含列表
* 单元格内使用 AsciiDoc 内容（`a` 样式）
|===
```

支持合并单元格（`2+|`、`.2+|`）、列宽、单元格样式、CSV/外部数据导入——远比 Markdown 表格灵活，见
[表格](0138_Doc_Markdown_Table.md)。

### 其他

  - **交叉引用**与**自动编号**（`:sectnums:`）、索引（`indexterm`）、参考文献、脚注
    `footnote:[...]`；
  - **图表**：Asciidoctor Diagram 扩展直接写
    [PlantUML](0560_Doc_PlantUML.md)、[Graphviz](0561_Doc_Graphviz.md)、Mermaid
    块并渲染；
  - 数学：`stem:[x^2]`（MathJax），见 [数学公式 LaTeX](0555_Doc_Markdown_Math.md)。

## 工具链

``` bash
sudo apt install asciidoctor ; gem install asciidoctor asciidoctor-pdf asciidoctor-diagram
npm install -g @asciidoctor/cli

asciidoctor doc.adoc                                  # → doc.html
asciidoctor -b html5 -a toc=left doc.adoc
asciidoctor-pdf doc.adoc                              # → PDF（无需 LaTeX）
asciidoctor -b docbook doc.adoc && pandoc -f docbook -t epub doc.xml -o doc.epub     # 经 DocBook 转换，见 Pandoc
asciidoctor -b manpage cmd.adoc                       # 生成 man 页
asciidoctor -r asciidoctor-diagram doc.adoc           # 渲染内嵌图
pandoc -f asciidoc -t markdown doc.adoc -o doc.md     # 与 Markdown 互转，见 Pandoc
```

| 工具                                  | 用途                                           |
| ----------------------------------- | -------------------------------------------- |
| **Asciidoctor**                     | 主处理器（HTML5、DocBook、man）                      |
| asciidoctor-pdf / asciidoctor-epub3 | PDF / 电子书                                    |
| Asciidoctor.js                      | 浏览器/Node 中渲染；VS Code AsciiDoc 扩展实时预览         |
| **Antora**                          | 多仓库、多版本文档站点生成器（Red Hat、Fedora 文档）            |
| Pandoc                              | 转换，见 [Pandoc](0268_Doc_Tools_pandoc.md)      |
| GitHub/GitLab                       | **原生渲染** `.adoc`（功能有限，不支持 include 外部文件等安全限制） |

## 与 Markdown、reST 对比

| 维度         | AsciiDoc              | Markdown       | reStructuredText                                      |
| ---------- | --------------------- | -------------- | ----------------------------------------------------- |
| 复杂度/能力     | **强**（书籍级）            | 简单（够写 README）  | 强                                                     |
| 学习曲线       | 中                     | **低**          | 中高                                                    |
| 标准化        | 有 Eclipse AsciiDoc 规范 | CommonMark/GFM | 有                                                     |
| 包含文件、条件、变量 | ✔ 原生                  | ✘              | ✔                                                     |
| 生态/普及      | 技术出版、红帽生态             | **最广**，所有平台    | Python/Sphinx 文档，见 [Sphinx](0564_Doc_Tools_Sphinx.md) |
| 平台原生渲染     | GitHub/GitLab         | 全部             | GitHub（部分）                                            |
| 工具         | Asciidoctor、Antora    | 众多             | Sphinx、Docutils                                       |

选择：**README、笔记、博客用 Markdown**；**长篇手册、多文件文档、需要变量/条件/高级表格**时 AsciiDoc 或
Sphinx；与 Python 项目文档紧密结合用 [Sphinx](0564_Doc_Tools_Sphinx.md)。

## 常见问题

1.  **标题层级跳级警告**：`=` 数量必须逐级（`==` 后 `====` 会警告）。
2.  **GitHub 上 include 不生效**：安全模式限制，使用 Asciidoctor 本地构建发布，或把内容合并。
3.  **列表后接代码块错位**：用 `+` 续接符把块连到列表项。
4.  **行内等宽中的特殊字符**：用 `` `+text+` `` 避免被解析。
5.  **从 Markdown 迁移**：`pandoc -f markdown -t asciidoc`，再人工润色；或
    `kramdoc`。
6.  **PDF 中文字体**：`asciidoctor-pdf` 需配置主题字体（`-a pdf-theme=...`）。

## 相关文章

  - [reStructuredText](0246_Doc_reStructuredText.md)
  - [Sphinx](0564_Doc_Tools_Sphinx.md)
  - [Pandoc](0268_Doc_Tools_pandoc.md)
  - [GFM 扩展语法](0556_Doc_Markdown_GFM.md)

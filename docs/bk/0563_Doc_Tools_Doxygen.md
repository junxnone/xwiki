-----

| Title     | Doc Tools Doxygen                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:29:27Z`                               |
| Updated @ | `2026-12-01T01:29:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/563) |

-----

# Doxygen

**Doxygen** 是 C/C++（也支持 C\#、Java、Python、PHP、Fortran
等）的**源码文档生成工具**：读取代码里的**特殊格式注释**，生成
**HTML/PDF/LaTeX/man/XML** 文档，并自动绘制**类继承图、调用图、依赖图**（依赖
[Graphviz](0561_Doc_Graphviz.md)）。它让"**API 文档与代码写在一起**"，减少文档过时。内核有对应的
kernel-doc，见 [代码风格
checkpatch](https://junxnone.github.io/linux/#/0466_Driver_Dev_CodeStyle)；Python
用 [Sphinx](0564_Doc_Tools_Sphinx.md)。

## 安装与基本流程

``` bash
sudo apt install doxygen graphviz ; brew install doxygen graphviz ; winget install DimitriVanHeesch.Doxygen
doxygen --version
doxygen -g                          # 生成默认配置 Doxyfile（约 2000 行，大量注释）
doxygen -g -s Doxyfile              # 生成精简版（无注释）
doxygen Doxyfile                    # 运行：生成 html/、latex/、man/
xdg-open html/index.html
```

``` mermaid
flowchart LR
    S["源码 与 Doxygen 注释 以及 Markdown 页面"] --> D["Doxygen 解析 按 Doxyfile 配置"]
    G["Graphviz dot 绘制图"] --> D
    D --> H["HTML 文档 搜索 类图 调用图"]
    D --> P["LaTeX 到 PDF"]
    D --> M["man 页 与 XML 供 Sphinx Breathe"]
```

图中：Doxygen 解析源码与特殊注释，按 `Doxyfile` 配置输出多种格式；需要图时调用 `dot`；XML 输出可被
Sphinx（Breathe 扩展）二次使用，见 [Sphinx](0564_Doc_Tools_Sphinx.md)。

## 文档注释语法

``` c
/**
 * @file   calc.h
 * @brief  简单计算库接口。
 * @author Alice
 */

/**
 * @brief  整数除法。
 *
 * 详细说明可以写多行，支持 Markdown 与 @c 行内代码、@ref 交叉引用。
 *
 * @param[in]  a      被除数
 * @param[in]  b      除数，不能为 0
 * @param[out] result 商，成功时写入
 * @return  0 成功；-1 表示除数为 0
 * @retval  0   成功
 * @retval  -1  除零
 * @note    线程安全。
 * @warning 不检查溢出。
 * @see     calc_mul()
 * @code
 * int r;
 * if (calc_div(6, 3, &r) == 0) printf("%d\n", r);
 * @endcode
 */
int calc_div(int a, int b, int *result);

int counter;   ///< 行尾注释：全局计数器
```

| 命令                                                        | 作用                                    |
| --------------------------------------------------------- | ------------------------------------- |
| `@brief`                                                  | 简述（出现在列表里）                            |
| `@param[in/out/in,out]`                                   | 参数及方向                                 |
| `@return` / `@retval`                                     | 返回值说明                                 |
| `@note` / `@warning` / `@todo` / `@deprecated` / `@bug`   | 注意、警告、待办、弃用、缺陷（自动汇总页）                 |
| `@see` / `@ref` / `@link`                                 | 交叉引用                                  |
| `@code`…`@endcode`                                        | 代码示例                                  |
| `@file` / `@class` / `@struct` / `@defgroup` / `@ingroup` | 文件、类、分组（模块化文档）                        |
| `@startuml`…`@enduml`                                     | 内嵌 [PlantUML](0560_Doc_PlantUML.md) 图 |
| `@dot`…`@enddot`                                          | 内嵌 [Graphviz](0561_Doc_Graphviz.md)   |
| `///<`、`//!<`                                             | 成员后置注释                                |
| `\` 或 `@`                                                 | 两种命令前缀（任选其一，保持一致）                     |

注释风格：`/** ... */`（Javadoc 风格）、`/*! ... */`、`///`、`//!`。**Markdown
支持**：文档注释里可用 Markdown 标题、列表、表格、代码块（见 [Markdown
概览](0135_Doc_Markdown.md)）；`README.md`
可设为主页（`USE_MDFILE_AS_MAINPAGE`）。

## Doxyfile 常用配置

``` text
PROJECT_NAME           = "MyLib"
PROJECT_NUMBER         = 1.2.0
OUTPUT_DIRECTORY       = docs
INPUT                  = include src README.md
FILE_PATTERNS          = *.h *.hpp *.c *.cpp *.md
RECURSIVE              = YES
EXCLUDE                = third_party build
EXTRACT_ALL            = NO          # YES：未写注释的也列出；NO：只列有注释的（鼓励写文档）
EXTRACT_PRIVATE        = NO
EXTRACT_STATIC         = YES
WARN_IF_UNDOCUMENTED   = YES         # 对缺失注释给警告
WARN_AS_ERROR          = YES         # CI：文档不完整则失败（可选）
MARKDOWN_SUPPORT       = YES
USE_MDFILE_AS_MAINPAGE = README.md
GENERATE_HTML          = YES
GENERATE_LATEX         = NO
GENERATE_XML           = YES         # 供 Sphinx/Breathe
HAVE_DOT               = YES         # 使用 Graphviz 绘图
CALL_GRAPH             = YES         # 调用图
CALLER_GRAPH           = YES         # 被调用图
CLASS_DIAGRAMS         = YES
UML_LOOK               = YES
DOT_IMAGE_FORMAT       = svg
INTERACTIVE_SVG        = YES
SOURCE_BROWSER         = YES         # 附带源码浏览
GENERATE_TREEVIEW      = YES
SEARCHENGINE           = YES
PREDEFINED             = DOXYGEN_RUNNING
```

| 选项                                     | 说明                                                              |
| -------------------------------------- | --------------------------------------------------------------- |
| `EXTRACT_ALL`                          | 是否提取没有注释的符号                                                     |
| `WARN_IF_UNDOCUMENTED`/`WARN_AS_ERROR` | **文档覆盖率门禁**，类似测试覆盖率，见 [测试覆盖率](0545_Programing_test_Coverage.md) |
| `HAVE_DOT` + `CALL_GRAPH`              | 调用图，对理解代码结构极有帮助                                                 |
| `GENERATE_XML`                         | 与 Sphinx(Breathe)/Exhale 集成                                     |
| `PREDEFINED`                           | 预处理宏，避免宏干扰解析                                                    |
| `STRIP_FROM_PATH`/`FULL_PATH_NAMES`    | 文件显示路径                                                          |

主题美化：`doxygen-awesome-css`（现代外观、暗黑模式、复制按钮），在 Doxyfile 设置
`HTML_EXTRA_STYLESHEET`。

## 与 CMake、CI 集成

``` cmake
find_package(Doxygen REQUIRED dot)
set(DOXYGEN_GENERATE_HTML YES)
set(DOXYGEN_USE_MDFILE_AS_MAINPAGE ${PROJECT_SOURCE_DIR}/README.md)
doxygen_add_docs(docs ${PROJECT_SOURCE_DIR}/include ${PROJECT_SOURCE_DIR}/README.md COMMENT "Generate API docs")
# 构建： cmake --build build --target docs
```

``` yaml
# GitHub Actions：构建并发布到 GitHub Pages，见 GitHub Pages
- run: sudo apt-get install -y doxygen graphviz
- run: doxygen Doxyfile
- uses: actions/upload-pages-artifact@v3
  with: { path: docs/html }
- uses: actions/deploy-pages@v4
```

见 [CMake 概览](0053_Build_Cmake.md)、[GitHub
Actions](0122_Tools_Github_actions.md)、[GitHub
Pages](0126_Tools_Github_Pages.md)、[构建产物与发布](0486_Tools_Github_actions_Artifacts.md)、[workflow
语法](0483_Tools_Github_actions_Syntax.md)。

## 与其他文档工具对比

| 工具                                 | 适用                   | 说明                                                  |
| ---------------------------------- | -------------------- | --------------------------------------------------- |
| **Doxygen**                        | **C/C++** 为主的 API 参考 | 零配置即可用，图丰富，外观传统                                     |
| [Sphinx](0564_Doc_Tools_Sphinx.md) | Python 与技术手册         | reST/Markdown，Breathe 可嵌入 Doxygen XML，更美观与灵活        |
| [MkDocs](0565_Doc_Tools_MkDocs.md) | Markdown 文档站         | 手写文档为主，`mkdocstrings` 可生成 API                       |
| kernel-doc                         | Linux 内核             | 内核专用                                                |
| Javadoc/rustdoc/godoc              | 各语言官方                | 同样"注释即文档"                                           |
| Docusaurus/VitePress               | 前端项目文档               | 见 [VitePress](0568_Tools_Github_Pages_VitePress.md) |

## 常见问题

1.  **图没有生成**：未安装 Graphviz，或 `HAVE_DOT=NO`；设置 `DOT_PATH`。
2.  **类/函数没出现**：未被 `INPUT` 包含，`EXTRACT_ALL=NO` 且无注释，或被
    `EXCLUDE`；宏导致解析失败，使用
    `PREDEFINED`、`MACRO_EXPANSION`。
3.  **警告很多 `not documented`**：逐步补注释；`WARN_NO_PARAMDOC` 控制参数文档警告。
4.  **C++ 模板/现代特性解析不全**：Doxygen 自带解析器；可启用 `CLANG_ASSISTED_PARSING`
    提升（较慢）。
5.  **中文注释乱码**：`INPUT_ENCODING = UTF-8`；PDF 需中文 LaTeX 包。
6.  **构建慢**：关闭 `CALL_GRAPH`、`SOURCE_BROWSER`，限制 `DOT_GRAPH_MAX_NODES`。

## 相关文章

  - [Sphinx](0564_Doc_Tools_Sphinx.md)
  - [Graphviz](0561_Doc_Graphviz.md)
  - [MkDocs](0565_Doc_Tools_MkDocs.md)
  - [CMake 概览](0053_Build_Cmake.md)

-----

| Title     | Doc Tools MkDocs                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:33:14Z`                               |
| Updated @ | `2026-12-01T01:33:14Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/565) |

-----

# MkDocs

**MkDocs** 是一个**Markdown 驱动的静态文档站点生成器**：写 Markdown，配置一个
`mkdocs.yml`，几秒钟得到带导航、搜索、响应式布局的文档站。配合 **Material for MkDocs**
主题（美观、功能丰富），已成为开源项目文档（FastAPI、Pydantic、Kubernetes 部分文档等）的流行选择。相比
[Sphinx](0564_Doc_Tools_Sphinx.md) 更简单，相比
[docsify](0130_Tools_Github_Pages_docsify.md) 是**构建期**生成静态页面（SEO 与性能更好）。

## 快速开始

``` bash
pip install mkdocs mkdocs-material                  # 见 pip / uv
mkdocs new my-docs && cd my-docs
mkdocs serve                                        # 本地预览 http://127.0.0.1:8000，保存自动刷新
mkdocs build                                        # 生成静态站点到 site/
mkdocs build --strict                               # 警告视为错误（坏链接等），CI 使用
mkdocs gh-deploy                                    # 构建并推送到 gh-pages 分支（GitHub Pages）
```

``` text
my-docs/
├── mkdocs.yml               # 配置：站点信息、导航、主题、插件
└── docs/
    ├── index.md             # 首页
    ├── guide/install.md
    └── api/reference.md
```

## mkdocs.yml

``` yaml
site_name: MyLib 文档
site_url: https://example.github.io/mylib/
repo_url: https://github.com/example/mylib
edit_uri: edit/main/docs/               # 页面"编辑此页"链接

theme:
  name: material
  language: zh
  features:
    - navigation.tabs                   # 顶部分栏
    - navigation.sections
    - navigation.top
    - search.suggest
    - content.code.copy                 # 代码块复制按钮
    - content.tabs.link
  palette:
    - scheme: default
      toggle: { icon: material/weather-night, name: 切换暗色 }
    - scheme: slate
      toggle: { icon: material/weather-sunny, name: 切换亮色 }

nav:                                    # 导航（可省略，自动按文件树生成）
  - 首页: index.md
  - 指南:
      - 安装: guide/install.md
  - API: api/reference.md

markdown_extensions:                    # Markdown 扩展
  - admonition                          # !!! note 警示块
  - pymdownx.details                    # ??? 折叠块
  - pymdownx.superfences:               # 围栏代码块 + 嵌套 + Mermaid
      custom_fences:
        - { name: mermaid, class: mermaid, format: !!python/name:pymdownx.superfences.fence_code_format }
  - pymdownx.tabbed: { alternate_style: true }    # 内容标签页
  - pymdownx.highlight: { anchor_linenums: true, line_spans: __span }
  - pymdownx.arithmatex: { generic: true }        # 数学公式，见 数学公式 LaTeX
  - toc: { permalink: true }
  - tables
  - attr_list
  - md_in_html

plugins:
  - search
  - mkdocstrings:                        # 从 Python docstring 生成 API 文档
      handlers: { python: { options: { show_source: false } } }
extra_javascript:
  - javascripts/mathjax.js
  - https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js
```

配置语法为 [YAML](0140_Doc_YAML.md)。

## Material 主题特色写法

```` markdown
!!! warning "标题"
    警示块：note、tip、warning、danger、example、quote 等。

??? info "点击展开"
    折叠块内容。

=== "Python"
    ```python
    print("hi")
    ```
=== "Bash"
    ```bash
    echo hi
    ```

```python title="app.py" hl_lines="2"
def f():
    return 1          # 高亮此行
```

```mermaid
graph LR
  A[Markdown] --> B[MkDocs] --> C[静态站点]
```

:material-github: 图标 `:fontawesome-brands-python:`；`[链接](other.md){ .md-button }` 按钮。
````

| 功能            | 配置/语法                                            | 说明                                        |
| ------------- | ------------------------------------------------ | ----------------------------------------- |
| 警示块           | `!!! note`、`??? tip`（折叠）                         | `admonition` 扩展                           |
| 内容标签页         | `=== "名称"`                                       | 多语言示例切换                                   |
| 代码标题/高亮行/行号   | ` ```py title="x.py" hl_lines="2" linenums="1" ` | 见 [代码块与语法高亮](0554_Doc_Markdown_Code.md)   |
| **Mermaid 图** | superfences 的 `mermaid` fence                    | 见 [Mermaid](0242_Doc_Mermaid.md)          |
| 数学公式          | arithmatex + MathJax/KaTeX                       | 见 [数学公式 LaTeX](0555_Doc_Markdown_Math.md) |
| 图标/Emoji      | `:material-xxx:`                                 | 内置图标库                                     |
| 搜索            | 内置，支持中文分词（`jieba` 配置）                            | 离线可用                                      |
| 暗色模式          | `palette`                                        | 自动切换                                      |
| 多语言/版本        | `mike` 管理版本；`mkdocs-static-i18n`                 | 文档版本切换                                    |

## 常用插件

| 插件                                     | 用途                                                                                                   |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **mkdocstrings**                       | Python（及其他语言）API 自动文档，类似 Sphinx autodoc，见 [Sphinx](0564_Doc_Tools_Sphinx.md)                         |
| **mkdocs-gen-files** / literate-nav    | 程序化生成页面与导航                                                                                           |
| **mike**                               | 多版本文档（`mike deploy 1.2 latest`）                                                                      |
| **mkdocs-git-revision-date-localized** | 显示最后更新时间（需 `fetch-depth: 0`，见 [Git 概览](0111_Tools_Git.md)）                                           |
| **mkdocs-macros-plugin**               | 在 Markdown 中使用变量/模板                                                                                  |
| mkdocs-redirects                       | 页面重定向                                                                                                |
| mkdocs-minify / mkdocs-glightbox       | 压缩 HTML / 图片灯箱                                                                                       |
| **mkdocs-plantuml / kroki**            | 图表，见 [PlantUML](0560_Doc_PlantUML.md)、[Graphviz](0561_Doc_Graphviz.md)、[draw.io](0562_Doc_drawio.md) |
| mkdocs-awesome-pages                   | 目录排序                                                                                                 |
| **mkdocs-material\[imaging\]**         | 社交卡片                                                                                                 |

## 部署

``` yaml
# .github/workflows/docs.yml
name: docs
on: { push: { branches: [main] } }
permissions: { contents: write }
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - uses: actions/setup-python@v5
        with: { python-version: "3.12", cache: pip }
      - run: pip install mkdocs-material mkdocstrings[python]
      - run: mkdocs gh-deploy --force --strict        # 推送到 gh-pages 分支
```

| 目的地                                 | 说明                                                                                                                            |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **GitHub Pages**                    | `mkdocs gh-deploy` 或 Actions 部署，见 [GitHub Pages](0126_Tools_Github_Pages.md)、[自定义域名](0566_Tools_Github_Pages_CustomDomain.md) |
| Read the Docs                       | 支持 MkDocs（`.readthedocs.yaml`）                                                                                                |
| Netlify / Vercel / Cloudflare Pages | 构建命令 `mkdocs build`，输出目录 `site`                                                                                               |
| 自建服务器                               | `site/` 目录放入 Nginx                                                                                                            |

## 与其他文档工具对比

| 工具                                                | 输入             | 渲染时机       | 特点                     |
| ------------------------------------------------- | -------------- | ---------- | ---------------------- |
| **MkDocs (Material)**                             | Markdown       | 构建时        | 简单、美观、插件丰富；Python 生态   |
| [VitePress](0568_Tools_Github_Pages_VitePress.md) | Markdown + Vue | 构建时        | 极快、Vue 组件、前端项目首选       |
| [Hugo](0567_Tools_Github_Pages_Hugo.md)           | Markdown/多种    | 构建时        | 极快的通用静态站点，博客/文档        |
| [Sphinx](0564_Doc_Tools_Sphinx.md)                | reST/MyST      | 构建时        | API 文档、PDF、多语言         |
| [docsify](0130_Tools_Github_Pages_docsify.md)     | Markdown       | **浏览器运行时** | 无需构建，SEO 弱             |
| [jekyll](0129_Tools_Github_Pages_jekyll.md)       | Markdown       | 构建时        | GitHub Pages 原生支持，Ruby |

## 常见问题

1.  **中文搜索效果差**：配置 `plugins: - search: { lang: [zh, en] }`，安装 `jieba`。
2.  **导航顺序不对**：用 `nav` 显式指定，或文件名加序号前缀；awesome-pages。
3.  **`WARNING - Doc file contains a link ... not
    found`**：链接目标不存在；`--strict` 在 CI 里拦截，也可用
    [markdownlint](0557_Doc_Markdown_markdownlint.md) 检查。
4.  **GitHub Pages 样式丢失**：`site_url`/仓库子路径设置不对；使用 `use_directory_urls`。
5.  **mkdocstrings 找不到模块**：`paths: [src]` 或 `pip install -e .`。
6.  **从 docsify/Jekyll 迁移**：Markdown 基本通用；front matter 与目录结构需调整。

## 相关文章

  - [Sphinx](0564_Doc_Tools_Sphinx.md)
  - [VitePress](0568_Tools_Github_Pages_VitePress.md)
  - [GitHub Pages](0126_Tools_Github_Pages.md)
  - [GFM 扩展语法](0556_Doc_Markdown_GFM.md)

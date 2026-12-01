-----

| Title     | Doc Tools Sphinx                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:33:09Z`                               |
| Updated @ | `2026-12-01T01:33:09Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/564) |

-----

# Sphinx

**Sphinx** 是 **Python 生态的文档生成器**：用
[reStructuredText](0246_Doc_reStructuredText.md)（或 Markdown，经 MyST）编写，输出
**HTML、PDF、ePub、man**，并具备**交叉引用、索引、搜索、多版本、国际化**，以及从 Python 源码 docstring
**自动生成 API 文档**（autodoc）。Python 官方文档、Linux 内核文档、Django、NumPy、Read the
Docs 上的大量项目都使用它。C/C++ 项目可通过 **Breathe** 嵌入
[Doxygen](0563_Doc_Tools_Doxygen.md) 的结果。

## 快速开始

``` bash
pip install sphinx sphinx-rtd-theme myst-parser furo          # 见 pip / uv
sphinx-quickstart docs                                         # 交互式生成 docs/conf.py、index.rst、Makefile
cd docs
make html                                                       # 或 sphinx-build -b html . _build/html
xdg-open _build/html/index.html
sphinx-autobuild . _build/html                                  # 保存即刷新的本地预览服务
make clean ; make latexpdf                                      # PDF（需要 LaTeX）
```

``` text
docs/
├── conf.py              # 配置
├── index.rst            # 首页，含 toctree
├── usage.rst
├── api.rst
├── _static/  _templates/
└── Makefile
```

## conf.py

``` python
project = "MyLib"
author = "Alice"
release = "1.2.0"

extensions = [
    "sphinx.ext.autodoc",          # 从 docstring 生成 API
    "sphinx.ext.napoleon",         # 支持 Google/NumPy 风格 docstring
    "sphinx.ext.viewcode",         # 链接到源码
    "sphinx.ext.intersphinx",      # 引用其他项目的文档（如 Python 标准库）
    "sphinx.ext.autosectionlabel",
    "sphinx.ext.graphviz",         # 内嵌 Graphviz 图，见 Graphviz
    "myst_parser",                 # 支持 Markdown
    "sphinx_copybutton",           # 代码块复制按钮
]
source_suffix = {".rst": "restructuredtext", ".md": "markdown"}
html_theme = "furo"                # 或 sphinx_rtd_theme、pydata_sphinx_theme
autodoc_member_order = "bysource"
intersphinx_mapping = {"python": ("https://docs.python.org/3", None)}
language = "zh_CN"
```

## reStructuredText 写法

``` rst
欢迎使用 MyLib
===============

.. toctree::
   :maxdepth: 2
   :caption: 目录

   usage
   api

快速开始
--------

安装::

    pip install mylib

.. code-block:: python
   :linenos:
   :emphasize-lines: 2

   import mylib
   mylib.run()

.. note::
   这是一个提示。

.. warning::
   这是一个警告。

交叉引用：:ref:`usage-label`、:doc:`usage`、:func:`mylib.run`、:class:`mylib.Client`。

.. image:: _static/arch.png
   :width: 400px
   :alt: 架构图

.. list-table:: 参数
   :header-rows: 1

   * - 名称
     - 说明
   * - ``timeout``
     - 超时秒数
```

| 语法               | 说明                                                                  |
| ---------------- | ------------------------------------------------------------------- |
| 标题               | 下划线字符 `===`/`---`/`~~~` 表示层级（首次出现的顺序决定）                             |
| `.. directive::` | **指令**：`toctree`、`code-block`、`note`、`image`、`include`、`automodule` |
| `:role:`文本\`\`   | **角色**：`:ref:`、`:doc:`、`:func:`、`:class:`、`:math:`                  |
| 交叉引用标签           | `.. _usage-label:` 然后 `:ref:`usage-label\`\`                        |
| 行内代码             | ` ``code`` `（双反引号）                                                  |
| 数学               | `.. math::` 或 `:math:`，见 [数学公式 LaTeX](0555_Doc_Markdown_Math.md)    |

## autodoc：从代码生成 API 文档

``` python
# mylib/client.py
class Client:
    """HTTP 客户端。

    :param base_url: 服务地址
    :param timeout: 超时秒数，默认 3

    Example:
        >>> c = Client("https://api.example.com")
        >>> c.get("/users/1")
    """
    def get(self, path: str, *, retries: int = 3) -> dict:
        """发送 GET 请求。

        Args:
            path: 请求路径。
            retries: 重试次数。

        Returns:
            解析后的 JSON 对象。

        Raises:
            TimeoutError: 超时。
        """
```

``` rst
.. automodule:: mylib.client
   :members:
   :undoc-members:
   :show-inheritance:
```

构建时 Sphinx 读取 docstring（和类型注解）生成 API 页面；**文档与代码同步**，配合 [Python
Debug](0321_Programing_Python_Debug.md) 一类实践写好 docstring。

## Markdown 与多格式

用 **MyST**（Markedly Structured Text）在 Markdown 中使用 Sphinx 全部功能：

```` markdown
# 标题

:::{note}
提示内容
:::

```{toctree}
:maxdepth: 2
usage
```

{ref}`usage-label`、{func}`mylib.run`

```{code-block} python
:linenos:
print("hi")
```
````

这样既保留 Markdown 的易写，又获得交叉引用、指令、数学等能力，见 [GFM
扩展语法](0556_Doc_Markdown_GFM.md)、[Markdown
概览](0135_Doc_Markdown.md)。

## 嵌入 C/C++：Breathe + Doxygen

``` bash
pip install breathe exhale
# 1) Doxygen 生成 XML（GENERATE_XML = YES），见 Doxygen
# 2) conf.py 配置
extensions += ["breathe"]
breathe_projects = {"MyLib": "../doxygen/xml"}
breathe_default_project = "MyLib"
```

``` rst
.. doxygenfunction:: calc_div
.. doxygenclass:: Client
   :members:
```

`exhale` 可自动生成整个 API 树。结合 [CMake 概览](0053_Build_Cmake.md) 的
`doxygen_add_docs` 与 `sphinx-build` 目标，一条命令构建完整文档。

## 发布

| 方式                | 说明                                                                                                   |
| ----------------- | ---------------------------------------------------------------------------------------------------- |
| **Read the Docs** | 连接 GitHub 仓库，自动构建/托管/多版本/PDF，免费开源项目首选；`.readthedocs.yaml` 配置                                         |
| **GitHub Pages**  | CI 构建后部署，见 [GitHub Pages](0126_Tools_Github_Pages.md)、[GitHub Actions](0122_Tools_Github_actions.md) |
| 自建服务器             | 静态 HTML 放 Nginx                                                                                      |

``` yaml
# .readthedocs.yaml
version: 2
build: { os: ubuntu-24.04, tools: { python: "3.12" } }
sphinx: { configuration: docs/conf.py }
python: { install: [ { requirements: docs/requirements.txt } ] }
```

``` yaml
# GitHub Actions
- run: pip install -r docs/requirements.txt && sphinx-build -W --keep-going -b html docs docs/_build/html
- uses: actions/upload-pages-artifact@v3
  with: { path: docs/_build/html }
```

`-W` 把警告当错误（坏的交叉引用/缺失文档在 CI 中失败），类似
[markdownlint](0557_Doc_Markdown_markdownlint.md) 的作用，见 [workflow
语法](0483_Tools_Github_actions_Syntax.md)。

## 与其他文档工具对比

| 工具                                                           | 特点                                                    |
| ------------------------------------------------------------ | ----------------------------------------------------- |
| **Sphinx**                                                   | 强大、可扩展，API 文档、多格式输出、多语言；学习曲线中等                        |
| [MkDocs](0565_Doc_Tools_MkDocs.md)                           | **Markdown 为主，配置简单**，Material 主题美观；API 靠 mkdocstrings |
| [Doxygen](0563_Doc_Tools_Doxygen.md)                         | C/C++ API 参考                                          |
| [Docusaurus/VitePress](0568_Tools_Github_Pages_VitePress.md) | 前端项目文档站，Vue/React 生态                                  |
| [docsify](0130_Tools_Github_Pages_docsify.md)                | 免构建，运行时渲染 Markdown                                    |
| [AsciiDoc](0559_Doc_AsciiDoc.md)                             | 书籍级，Antora 多仓库                                        |

选择：**Python 库/需要 API 自动文档/PDF 手册 → Sphinx**；**纯 Markdown 文档站 →
MkDocs/VitePress**。

## 常见问题

1.  **`WARNING: Unknown directive type`**：对应扩展未加入 `extensions`。
2.  **autodoc 找不到模块**：`sys.path.insert(0, os.path.abspath(".."))` 或 `pip
    install -e .`。
3.  **构建慢**：关闭不必要扩展、用增量构建（不要 `-E`）。
4.  **中文 PDF 报错**：`latex_engine = "xelatex"` 并设置中文字体。
5.  **链接到 Python 标准库没生成链接**：`intersphinx_mapping`。
6.  **想从 reST 迁移到 Markdown**：`pandoc -f rst -t markdown`，见
    [Pandoc](0268_Doc_Tools_pandoc.md)；或使用 MyST。

## 相关文章

  - [reStructuredText](0246_Doc_reStructuredText.md)
  - [Doxygen](0563_Doc_Tools_Doxygen.md)
  - [MkDocs](0565_Doc_Tools_MkDocs.md)
  - [GitHub Pages](0126_Tools_Github_Pages.md)

-----

| Title     | Tools Jupyter nbconvert                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T09:52:27Z`                               |
| Updated @ | `2026-12-17T09:52:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/891) |

-----

# nbconvert

nbconvert 是 Jupyter 官方的格式转换工具，可以把 `.ipynb` 转成 HTML、PDF、Markdown、Python
脚本、幻灯片等，也能在命令行里批量执行 Notebook，常用于报告生成和 CI。

## 安装

``` bash
pip install nbconvert
```

转 PDF 需要额外的 LaTeX（或使用 `webpdf`，依赖 Chromium）：

``` bash
pip install "nbconvert[webpdf]"
playwright install chromium
```

## 基本用法

``` bash
jupyter nbconvert --to <格式> notebook.ipynb
```

| `--to`     | 输出             | 说明                       |
| ---------- | -------------- | ------------------------ |
| `html`     | `.html`        | 最常用，含代码与输出，便于分享          |
| `markdown` | `.md` + 图片目录   | 用于博客、文档站                 |
| `script`   | `.py`          | 只保留代码，Markdown 变成注释      |
| `pdf`      | `.pdf`         | 需要 LaTeX                 |
| `webpdf`   | `.pdf`         | 通过 Chromium 渲染，不需要 LaTeX |
| `slides`   | `.slides.html` | reveal.js 幻灯片            |
| `notebook` | `.ipynb`       | 配合预处理器做执行 / 清理           |

## 常用选项

``` bash
# 只导出结果，不含代码
jupyter nbconvert --to html --no-input notebook.ipynb

# 先执行再导出
jupyter nbconvert --to html --execute notebook.ipynb

# 指定输出文件名 / 目录
jupyter nbconvert --to html notebook.ipynb --output report --output-dir out/

# 清除所有输出（提交 Git 之前）
jupyter nbconvert --clear-output --inplace notebook.ipynb
```

| 选项                                  | 作用                       |
| ----------------------------------- | ------------------------ |
| `--execute`                         | 导出前执行全部 Cell             |
| `--no-input`                        | 隐藏代码 Cell 的输入            |
| `--no-prompt`                       | 隐藏 `In[ ]` / `Out[ ]` 标记 |
| `--allow-errors`                    | 执行时遇到错误也继续               |
| `--ExecutePreprocessor.timeout=600` | 单个 Cell 的超时（秒）           |
| `--inplace`                         | 原地修改，不生成新文件              |

## 按 Cell 控制显示

给 Cell 加 tag，再用配置隐藏：

``` bash
jupyter nbconvert --to html notebook.ipynb \
  --TagRemovePreprocessor.remove_input_tags='{"hide-input"}' \
  --TagRemovePreprocessor.remove_cell_tags='{"remove"}'
```

Cell 的 tag 在 JupyterLab 的 Property Inspector 里设置，见 [Notebook
基本操作](0887_Tools_Jupyter_Notebook_Basics.md)。

## 在 Python 中调用

``` python
import nbformat
from nbconvert import HTMLExporter

nb = nbformat.read("notebook.ipynb", as_version=4)
body, resources = HTMLExporter().from_notebook_node(nb)
open("notebook.html", "w", encoding="utf-8").write(body)
```

## 批量执行与参数化

  - 批量执行可以直接 `jupyter nbconvert --execute` 配合 shell 循环；需要传参数时可用
    papermill。
  - 在 CI 中用 `--execute` 跑一遍 Notebook，可以作为文档是否仍可运行的冒烟测试。
  - 结果要进入版本管理时，更推荐把源文件存成 `.py` 或 `.md`，见
    [jupytext](0892_Tools_Jupyter_jupytext.md)。

## Reference

  - [nbconvert Documentation](https://nbconvert.readthedocs.io/)
  - [papermill](https://papermill.readthedocs.io/)

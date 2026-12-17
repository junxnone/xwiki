-----

| Title     | Tools Jupyter jupytext                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T09:52:29Z`                               |
| Updated @ | `2026-12-17T09:52:29Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/892) |

-----

# jupytext

`.ipynb` 是带输出和元数据的 JSON，放进 Git 后 diff 难读、合并易冲突。jupytext 让 Notebook
能与纯文本格式（`.py`、`.md` 等）互相转换并配对同步，这样 Git 里只保存可读的文本，Notebook
随时再生成。

## 安装

``` bash
pip install jupytext
```

## 命令行转换

``` bash
jupytext --to py:percent notebook.ipynb      # ipynb → py（percent 格式）
jupytext --to ipynb script.py                # py → ipynb
jupytext --to md notebook.ipynb              # ipynb → Markdown
jupytext --set-formats ipynb,py:percent notebook.ipynb   # 配对
jupytext --sync notebook.ipynb               # 同步配对文件
```

## 常用文本格式

| 格式           | 扩展名    | 说明                                   |
| ------------ | ------ | ------------------------------------ |
| `py:percent` | `.py`  | 用 `# %%` 分隔 Cell，VS Code / Spyder 通用 |
| `py:light`   | `.py`  | 更接近普通脚本，Cell 以空行区分                   |
| `md`         | `.md`  | Markdown，代码块作为 Code Cell             |
| `Rmd`        | `.Rmd` | R Markdown                           |

`py:percent` 示例：

``` python
# %% [markdown]
# # 标题
# 说明文字

# %%
import pandas as pd
df = pd.read_csv("data.csv")
```

这种文件可以直接在 [VS Code](0889_Tools_Jupyter_VSCode.md) 中作为交互式脚本运行。

## 配对（Paired Notebook）

配对后，保存其中一个文件时另一个自动更新。在 JupyterLab 中通过命令面板选择 **Pair Notebook with percent
Script**；也可以在项目根目录用配置文件统一设置，`jupytext.toml`：

``` toml
formats = "ipynb,py:percent"
```

  - 在 Jupyter 中编辑并运行，输出保存在 `.ipynb`；
  - Git 只提交 `.py`，把 `*.ipynb` 加入 `.gitignore`；
  - 重新打开 `.py` 时，jupytext 会从配对的 `.ipynb` 恢复输出。

## 在 Git 中使用

``` bash
# 只提交文本版本
echo "*.ipynb" >> .gitignore
git add notebook.py jupytext.toml
```

提交前清除输出可以配合 pre-commit：

``` yaml
repos:
  - repo: https://github.com/mwouts/jupytext
    rev: v1.16.0
    hooks:
      - id: jupytext
        args: [--sync]
```

## 与其他工具的关系

  - [nbconvert](0891_Tools_Jupyter_nbconvert.md) 负责导出成 HTML / PDF
    等展示格式；jupytext 负责「可版本管理的源文件」。
  - 脚本形式的 Notebook 更易做代码审查、格式化（ruff / black）和测试。

## Reference

  - [jupytext Documentation](https://jupytext.readthedocs.io/)
  - [jupytext GitHub](https://github.com/mwouts/jupytext)

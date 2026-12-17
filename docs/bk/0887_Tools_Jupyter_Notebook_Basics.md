-----

| Title     | Tools Jupyter Notebook Basics                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T09:52:20Z`                               |
| Updated @ | `2026-12-17T09:52:20Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/887) |

-----

# Notebook 基本操作

Jupyter Notebook / JupyterLab 以 **Cell** 为单位组织代码与文档。本文整理 Notebook
的基本概念、模式和常用快捷键，环境安装见 [Jupyter
概览](0163_Tools_Jupyter.md)、[JupyterLab](0065_Tools_Jupyter_JupyterLab.md)。

## 基本概念

| 概念         | 说明                                                                  |
| ---------- | ------------------------------------------------------------------- |
| Cell       | Notebook 的基本单元，分 Code、Markdown、Raw 三种                               |
| Kernel     | 执行代码的后台进程，变量保存在 Kernel 内存里，见 [Kernel](0888_Tools_Jupyter_Kernel.md) |
| `.ipynb`   | Notebook 文件，本质是 JSON，保存代码、输出和元数据                                    |
| Checkpoint | 自动保存的快照，用于恢复                                                        |

  - **Code Cell**：运行后在下方显示输出，最后一个表达式的值会自动显示。
  - **Markdown Cell**：用 Markdown 写说明，支持 LaTeX 公式（`$x^2$`）。
  - 变量在 Kernel 中是**全局共享**的，Cell 的执行顺序比位置顺序更重要。

## 两种模式

  - **命令模式**（Command，边框蓝色）：按 <kbd>Esc</kbd> 进入，用来操作 Cell 本身。
  - **编辑模式**（Edit，边框绿色）：按 <kbd>Enter</kbd> 进入，用来编辑 Cell 内容。

## 常用快捷键

### 通用

| 快捷键                               | 作用                     |
| --------------------------------- | ---------------------- |
| <kbd>Shift</kbd>+<kbd>Enter</kbd> | 运行当前 Cell，并选中下一个       |
| <kbd>Ctrl</kbd>+<kbd>Enter</kbd>  | 运行当前 Cell，停留在当前        |
| <kbd>Alt</kbd>+<kbd>Enter</kbd>   | 运行当前 Cell，并在下方插入新 Cell |
| <kbd>Ctrl</kbd>+<kbd>S</kbd>      | 保存                     |
| <kbd>Tab</kbd>                    | 代码补全                   |
| <kbd>Shift</kbd>+<kbd>Tab</kbd>   | 显示函数签名和文档              |

### 命令模式

| 快捷键                                           | 作用                 |
| --------------------------------------------- | ------------------ |
| <kbd>A</kbd> / <kbd>B</kbd>                   | 在上方 / 下方插入 Cell    |
| <kbd>D</kbd> <kbd>D</kbd>                     | 删除 Cell            |
| <kbd>Z</kbd>                                  | 撤销删除               |
| <kbd>M</kbd> / <kbd>Y</kbd>                   | 转为 Markdown / Code |
| <kbd>C</kbd> / <kbd>X</kbd> / <kbd>V</kbd>    | 复制 / 剪切 / 粘贴 Cell  |
| <kbd>Shift</kbd>+<kbd>M</kbd>                 | 合并选中的 Cell         |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>-</kbd> | 编辑模式下在光标处拆分 Cell   |
| <kbd>L</kbd>                                  | 显示 / 隐藏行号          |
| <kbd>O</kbd>                                  | 折叠 / 展开输出          |
| <kbd>0</kbd> <kbd>0</kbd>                     | 重启 Kernel          |
| <kbd>I</kbd> <kbd>I</kbd>                     | 中断 Kernel          |
| <kbd>H</kbd>                                  | 查看全部快捷键            |

## 常用 Magic 命令

``` python
%timeit sum(range(1000))       # 测量单行代码耗时
%%time                         # 放在 Cell 首行，测量整个 Cell
%matplotlib inline             # 图形嵌入 Notebook
%who                           # 列出当前变量
%run script.py                 # 运行脚本
!pip list                      # 执行 shell 命令
```

更多 Magic 见 [Jupyter 架构与 Magics](0069_Tools_Jupyter_Arch.md)。

## 使用建议

  - 发布前执行 **Restart Kernel and Run All Cells**，确认 Notebook
    能从头顺序跑通，避免隐藏的乱序依赖。
  - 把导入、配置放在最上面的 Cell，长逻辑尽量抽成函数。
  - 提交到 Git 前清除输出可以减少 diff 噪声，见
    [jupytext](0892_Tools_Jupyter_jupytext.md)。

## Reference

  - [Jupyter Notebook
    Documentation](https://jupyter-notebook.readthedocs.io/)
  - [JupyterLab Documentation](https://jupyterlab.readthedocs.io/)

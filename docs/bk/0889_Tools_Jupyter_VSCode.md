-----

| Title     | Tools Jupyter VSCode                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T09:52:23Z`                               |
| Updated @ | `2026-12-17T09:52:23Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/889) |

-----

# VS Code Notebook

VS Code 通过 **Jupyter** 扩展原生支持 `.ipynb`，不需要启动 Jupyter 服务就能编辑、运行
Notebook，并能同时享受 VS Code 的补全、调试和 Git 功能。与浏览器里的
[JupyterLab](0065_Tools_Jupyter_JupyterLab.md) 相比，更适合以项目为单位的开发。

## 准备

1.  安装 VS Code 扩展：**Python** 与 **Jupyter**（Microsoft 出品，Python
    扩展通常会连带安装）。
2.  在目标环境里安装 ipykernel（见 [Kernel](0888_Tools_Jupyter_Kernel.md)）：

<!-- end list -->

``` bash
pip install ipykernel
```

## 基本使用

  - 新建：命令面板（<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd>）→ `Create: New
    Jupyter Notebook`，或直接新建 `.ipynb` 文件。
  - 选择内核：右上角 **Select Kernel** → Python Environments，选择装有 ipykernel 的环境。
  - 运行：Cell 左侧的运行按钮，或 <kbd>Shift</kbd>+<kbd>Enter</kbd>；快捷键与 Notebook
    基本一致，见 [Notebook 基本操作](0887_Tools_Jupyter_Notebook_Basics.md)。
  - 变量查看：工具栏 **Variables** 按钮打开变量面板，DataFrame 可以点开用 Data Viewer 查看和排序。
  - 目录大纲：**Outline** 面板按 Markdown 标题显示 Notebook 结构。

## `.py` 文件中的交互窗口

在普通 Python 文件中用 `# %%` 分隔 Cell，可以不用 Notebook 格式也获得交互式运行体验：

``` python
# %%
import pandas as pd
df = pd.read_csv("data.csv")

# %%
df.describe()
```

点击 `Run Cell` 或 <kbd>Shift</kbd>+<kbd>Enter</kbd>，结果显示在右侧的 Interactive
Window。这种方式对 Git 更友好，也可以搭配 [jupytext](0892_Tools_Jupyter_jupytext.md) 与
`.ipynb` 互转。

## 调试

  - Cell 左侧菜单选择 **Debug Cell**，可以在 Notebook 中设置断点、单步执行。
  - 默认只调试「我的代码」，需要进入第三方库时在设置里关闭 `justMyCode`。

## 连接远程内核

在 Select Kernel 中选择 **Existing Jupyter Server**，输入远程服务的 URL（含
token）即可使用远程机器的算力，服务端的搭建见 [远程访问
Jupyter](0893_Tools_Jupyter_RemoteAccess.md)。

## 常见问题

| 现象              | 处理                                                       |
| --------------- | -------------------------------------------------------- |
| 找不到环境           | 确认已装 ipykernel；命令面板运行 `Python: Select Interpreter` 后刷新   |
| 运行卡在 Connecting | 重启 Kernel 或重新加载窗口（`Developer: Reload Window`）            |
| 导入本地模块失败        | 工作目录问题，见 [导入本地模块](0068_Tools_Jupyter_UseLocalPackage.md) |

## Reference

  - [Jupyter Notebooks in VS
    Code](https://code.visualstudio.com/docs/datascience/jupyter-notebooks)
  - [Python Interactive
    window](https://code.visualstudio.com/docs/python/jupyter-support-py)

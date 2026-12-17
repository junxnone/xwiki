-----

| Title     | Tools Jupyter Kernel                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T09:52:22Z`                               |
| Updated @ | `2026-12-17T09:52:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/888) |

-----

# Kernel

Kernel 是 Jupyter 中真正执行代码的进程，Notebook 前端只负责发送代码和展示结果。Python 的内核由
**ipykernel** 提供；一个 Jupyter 可以同时管理多个内核（不同 Python 环境、甚至不同语言，如 [C++
内核](0067_Tools_Jupyter_CPP.md)）。架构见 [Jupyter 架构与
Magics](0069_Tools_Jupyter_Arch.md)。

## 常见问题

Notebook 里 `import pandas` 报错，但终端里明明装了——原因通常是 Notebook 用的内核不是你装包的那个环境。

``` python
import sys
print(sys.executable)   # 确认当前内核对应的 Python
```

## 注册虚拟环境为内核

在目标环境里安装 ipykernel 并注册：

``` bash
conda activate myenv           # 或 source .venv/bin/activate
pip install ipykernel
python -m ipykernel install --user --name myenv --display-name "Python (myenv)"
```

| 参数               | 说明                      |
| ---------------- | ----------------------- |
| `--user`         | 安装到当前用户目录，不需要管理员权限      |
| `--name`         | 内核的内部名称（目录名）            |
| `--display-name` | 在 Notebook 内核选择列表里显示的名字 |

## 查看与删除内核

``` bash
jupyter kernelspec list              # 列出所有内核及路径
jupyter kernelspec remove myenv      # 删除内核
```

每个内核是一个目录，里面有 `kernel.json`，定义启动命令：

``` json
{
  "argv": ["/path/to/python", "-m", "ipykernel_launcher", "-f", "{connection_file}"],
  "display_name": "Python (myenv)",
  "language": "python"
}
```

## 自动发现 Conda 环境

不想给每个环境单独注册，可以在 **Jupyter 所在环境**里装 `nb_conda_kernels`，它会自动列出所有装有
ipykernel 的 Conda 环境：

``` bash
conda install -n base nb_conda_kernels
```

## Notebook 中的内核操作

  - 菜单 Kernel → Change Kernel 切换内核。
  - Restart：清空所有变量重新启动；Interrupt：中断正在执行的 Cell。
  - 在 Notebook 里直接给当前内核装包，用 Magic 而不是 `!pip`，确保装进当前内核的环境：

<!-- end list -->

``` python
%pip install pandas
%conda install numpy
```

## Reference

  - [ipykernel
    Documentation](https://ipython.readthedocs.io/en/stable/install/kernel_install.html)
  - [nb\_conda\_kernels](https://github.com/Anaconda-Platform/nb_conda_kernels)

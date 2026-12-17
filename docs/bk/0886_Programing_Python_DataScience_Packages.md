-----

| Title     | Programing Python DataScience Packages               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T09:52:18Z`                               |
| Updated @ | `2026-12-17T09:52:18Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/886) |

-----

# 数据科学常用包清单

Python 数据科学以「数组计算 → 表格处理 → 可视化 → 建模」为主线，每一层都有事实标准的包。本文按用途整理常用包，并给出可直接用于
[Conda](0073_Tools_Conda.md) 或 [uv](0315_Programing_Python_Tools_uv.md)
的安装命令。

## 核心包一览

| 类别   | 包                                | 用途                                                  |
| ---- | -------------------------------- | --------------------------------------------------- |
| 数组计算 | numpy                            | ndarray、广播、线性代数、随机数                                 |
| 科学计算 | scipy                            | 统计、优化、插值、稀疏矩阵、信号处理                                  |
| 表格处理 | pandas                           | Series / DataFrame、读写、清洗、分组聚合                       |
| 可视化  | matplotlib                       | 底层绘图库，其他库大多基于它                                      |
| 可视化  | seaborn                          | 统计图表，基于 matplotlib                                  |
| 可视化  | plotly                           | 交互式图表                                               |
| 机器学习 | scikit-learn                     | 经典机器学习算法与预处理                                        |
| 交互环境 | jupyterlab / ipykernel           | Notebook 运行环境，见 [Jupyter 概览](0163_Tools_Jupyter.md) |
| 文件格式 | openpyxl                         | 读写 xlsx（`pandas.read_excel` 依赖）                     |
| 文件格式 | pyarrow                          | Parquet / Arrow（`pandas.read_parquet` 依赖）           |
| 数据库  | sqlalchemy                       | `pandas.read_sql` 的连接层                              |
| 网络   | requests / beautifulsoup4 / lxml | 抓取与解析网页                                             |

## 安装方式

### Conda

``` bash
conda create -n ds python=3.12
conda activate ds
conda install numpy scipy pandas matplotlib seaborn scikit-learn jupyterlab
```

### pip / uv

``` bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install numpy scipy pandas matplotlib seaborn scikit-learn jupyterlab

# 使用 uv
uv venv && uv pip install numpy scipy pandas matplotlib seaborn scikit-learn jupyterlab
```

### 可选依赖

pandas 把很多格式支持做成可选依赖，缺包时会在调用处报 `ImportError`，按需补装即可：

``` bash
pip install openpyxl pyarrow sqlalchemy
# 或者一次装一组
pip install "pandas[excel,parquet,performance]"
```

## 管理建议

  - **一个项目一个环境**：不同项目对 numpy / pandas 版本要求不同，环境隔离能避免相互污染。
  - **Conda 与 pip 混用**：先用 conda 装底层包（numpy、scipy），再用 pip 补 conda
    里没有的包；不要反复交替。
  - **固定版本**：用 `pip freeze > requirements.txt` 或 `conda env export`
    保存环境，便于复现。
  - **检查版本**：

<!-- end list -->

``` python
import numpy as np, pandas as pd
print(np.__version__, pd.__version__)
```

## Reference

  - [NumPy](https://numpy.org/)
  - [pandas
    Installation](https://pandas.pydata.org/docs/getting_started/install.html)
  - [SciPy](https://scipy.org/)

-----

| Title     | Pandas RoadMap                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-28T14:28:31Z`                               |
| Updated @ | `2026-12-17T10:25:25Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/338) |

-----

# [数据处理 RoadMap](https://junxnone.github.io/jstools/mdfishbone/?md=https://junxnone.github.io/xwiki/0338_Pandas_RoadMap.md&base=https://junxnone.github.io/xwiki/%23)

## 1 环境

  - Python 环境
      - [x] [Conda](/0073_Tools_Conda)
      - [x] [Anaconda 迁移
        Miniforge](/0309_Tools_Conda_anaconda2miniforge)
      - [x] [uv](/0315_Programing_Python_Tools_uv)
      - [x] [数据科学常用包清单](/0886_Programing_Python_DataScience_Packages)
  - Jupyter 入门
      - [x] [Jupyter 概览](/0163_Tools_Jupyter)
      - [x] [JupyterLab](/0065_Tools_Jupyter_JupyterLab)
      - [x] [Notebook 基本操作与快捷键](/0887_Tools_Jupyter_Notebook_Basics)
      - [x] [内核管理 ipykernel](/0888_Tools_Jupyter_Kernel)
      - [x] [VS Code 中使用 Notebook](/0889_Tools_Jupyter_VSCode)
  - Jupyter 进阶
      - [x] [Jupyter 架构与 Magics](/0069_Tools_Jupyter_Arch)
      - [x] [Jupyter 扩展](/0071_Tools_Jupyter_Extensions)
      - [x] [导入本地模块](/0068_Tools_Jupyter_UseLocalPackage)
      - [x] [动态显示图片](/0072_Tools_Jupyter_ShowImageDynamic)
      - [x] [Jupyter C++ 内核](/0067_Tools_Jupyter_CPP)
      - [x] [Jupyter 问题](/0162_Tools_Jupyter_Issues)
      - [x] [ipywidgets](/0890_Tools_Jupyter_ipywidgets)
      - [x] [nbconvert 导出](/0891_Tools_Jupyter_nbconvert)
      - [x] [Notebook 版本管理 jupytext](/0892_Tools_Jupyter_jupytext)
  - Jupyter 部署
      - [x] [JupyterHub](/0066_Tools_Jupyter_JupyterHub)
      - [x] [Jupyter Docker 镜像](/0070_Tools_Jupyter_DockerImage)
      - [x] [远程访问 Jupyter](/0893_Tools_Jupyter_RemoteAccess)

## 2 NumPy

  - 基础
      - [x]
        [NumPy](https://junxnone.github.io/aiwiki/#/0328_Tools_Numpy)
      - [x] [ndarray 与 dtype](/0894_Tools_Numpy_ndarray)
      - [x] [创建数组 arange linspace zeros](/0895_Tools_Numpy_CreateArray)
      - [x] [shape 与 reshape](/0896_Tools_Numpy_Reshape)
      - [x] [索引与切片](/0897_Tools_Numpy_Indexing)
      - [x] [布尔索引与花式索引](/0898_Tools_Numpy_AdvancedIndexing)
  - 运算
      - [x] [广播](/0899_Tools_Numpy_Broadcasting)
      - [x] [通用函数 ufunc](/0900_Tools_Numpy_ufunc)
      - [x] [聚合与 axis](/0901_Tools_Numpy_Aggregation)
      - [x] [线性代数 linalg](/0902_Tools_Numpy_Linalg)
      - [x] [随机数 random](/0903_Tools_Numpy_Random)
  - 进阶
      - [x] [视图与拷贝](/0904_Tools_Numpy_ViewCopy)
      - [x] [内存布局与 strides](/0905_Tools_Numpy_Strides)
      - [x] [向量化代替循环](/0906_Tools_Numpy_Vectorize)
      - [x] [结构化数组](/0907_Tools_Numpy_StructuredArray)
      - [x] [保存与加载 npy npz](/0908_Tools_Numpy_IO)

## 3 Pandas 基础

  - 数据结构
      - [x] [Pandas 概览](/0181_Pandas)
      - [x] [Series](/0184_Pandas_Series)
      - [x] [DataFrame](/0182_Pandas_DataFrame)
      - [x] [dtype 与类型系统](/0909_Pandas_dtype)
  - 读写
      - [x] [读写文件](/0188_Pandas_UseCase_IO)
      - [x] [list 保存为 csv](/0183_Pandas_UseCase_list2csv)
      - [x] [read\_csv 常用参数](/0910_Pandas_UseCase_read_csv)
      - [x] [读写 Excel](/0911_Pandas_UseCase_IO_Excel)
      - [x] [读写 JSON](/0912_Pandas_UseCase_IO_JSON)
      - [x] [读写 Parquet](/0913_Pandas_UseCase_IO_Parquet)
      - [x] [读写数据库 SQL](/0914_Pandas_UseCase_IO_SQL)
  - 查看
      - [x] [查看数据概要](/0197_Pandas_UseCase_ShowSummaryInfo)
      - [x] [head tail info
        describe](/0915_Pandas_UseCase_HeadInfoDescribe)
      - [x] [value\_counts](/0916_Pandas_UseCase_value_counts)

## 4 Pandas 数据操作

  - 选择
      - [x] [Pandas UseCase](/0260_Pandas_UseCase)
      - [x] [列操作](/0198_Pandas_UseCase_columns)
      - [x] [行操作](/0199_Pandas_UseCase_row)
      - [x] [单元格操作](/0200_Pandas_UseCase_xy)
      - [x] [条件筛选](/0201_Pandas_UseCase_condition)
      - [x] [loc 与 iloc](/0917_Pandas_UseCase_loc_iloc)
      - [x] [query](/0918_Pandas_UseCase_query)
  - 索引
      - [x] [Index 操作](/0202_Pandas_UseCase_Index)
      - [x] [set\_index 与 reset\_index](/0919_Pandas_UseCase_set_index)
      - [x] [MultiIndex](/0920_Pandas_UseCase_MultiIndex)
  - 变换
      - [x] [apply map applymap](/0921_Pandas_UseCase_apply)
      - [x] [向量化字符串 str](/0922_Pandas_UseCase_str)
      - [x] [字符串处理](/0204_Pandas_UseCase_string)
      - [x] [类型转换 astype](/0923_Pandas_UseCase_astype)
      - [x] [分箱 cut qcut](/0924_Pandas_UseCase_cut_qcut)
  - 排序与抽样
      - [x] [排序](/0186_Pandas_UseCase_sort)
      - [x] [抽样](/0203_Pandas_UseCase_sampling)
      - [x] [nlargest 与 nsmallest](/0925_Pandas_UseCase_nlargest)
      - [x] [rank](/0926_Pandas_UseCase_rank)

## 5 数据清洗与整理

  - 清洗
      - [x] [缺失值与特殊值](/0187_Pandas_UseCase_SpecialValue)
      - [x] [fillna 与 dropna](/0927_Pandas_UseCase_fillna_dropna)
      - [x] [去重 drop\_duplicates](/0928_Pandas_UseCase_drop_duplicates)
      - [x] [异常值处理](/0929_Pandas_UseCase_Outliers)
      - [x] [正则清洗文本](/0930_Pandas_UseCase_RegexClean)
      - [x] [正则表达式](/0206_Programing_regex)
  - 合并
      - [x] [合并](/0205_Pandas_UseCase_Merge)
      - [x] [concat](/0931_Pandas_UseCase_concat)
      - [x] [merge 与 join 类型](/0932_Pandas_UseCase_MergeJoin)
  - 重塑
      - [x] [pivot 与 pivot\_table](/0933_Pandas_UseCase_pivot)
      - [x] [melt](/0934_Pandas_UseCase_melt)
      - [x] [stack 与 unstack](/0935_Pandas_UseCase_stack_unstack)
      - [x] [explode](/0936_Pandas_UseCase_explode)
  - 常见问题
      - [x] [Pandas 问题](/0262_Pandas_Issues)
      - [x]
        [SettingWithCopyWarning](/0185_Pandas_Issues_SettingWithCopyWarning)
      - [x] [csv 中 list 变 str](/0213_Pandas_Issues_csvliststr)
      - [x] [链式赋值与 Copy-on-Write](/0937_Pandas_Issues_CopyOnWrite)

## 6 数据分析

  - 分组聚合
      - [x] [groupby](/0938_Pandas_UseCase_groupby)
      - [x] [agg 多聚合](/0939_Pandas_UseCase_agg)
      - [x] [transform 与 filter](/0940_Pandas_UseCase_transform_filter)
      - [x] [crosstab](/0941_Pandas_UseCase_crosstab)
  - 时间序列
      - [x] [datetime 解析
        to\_datetime](/0942_Pandas_TimeSeries_to_datetime)
      - [x] [DatetimeIndex](/0943_Pandas_TimeSeries_DatetimeIndex)
      - [x] [resample](/0944_Pandas_TimeSeries_resample)
      - [x] [rolling 与 expanding](/0945_Pandas_TimeSeries_rolling)
      - [x] [shift 与差分](/0946_Pandas_TimeSeries_shift_diff)
      - [x] [时区处理](/0947_Pandas_TimeSeries_Timezone)
  - 统计
      - [x] [描述统计](/0948_Pandas_Stats_Describe)
      - [x] [相关性 corr](/0949_Pandas_Stats_corr)
      - [x] [SciPy stats](/0950_Tools_SciPy_stats)

## 7 可视化

  - Pandas 绘图
      - [x] [Pandas 可视化](/0189_Pandas_Visualization)
      - [x] [plot 折线 柱状 散点](/0951_Pandas_Visualization_plot)
  - Matplotlib
      - [x] [Figure 与 Axes](/0952_Tools_Matplotlib_FigureAxes)
      - [x] [常用图表](/0953_Tools_Matplotlib_Charts)
      - [x] [子图 subplots](/0954_Tools_Matplotlib_Subplots)
      - [x] [样式与中文字体](/0955_Tools_Matplotlib_StyleFont)
      - [x] [保存图片](/0956_Tools_Matplotlib_SaveFig)
  - 统计与交互图表
      - [x] [Seaborn](/0957_Tools_Seaborn)
      - [x] [Plotly](/0958_Tools_Plotly)
      - [x] [Bokeh](/0959_Tools_Bokeh)
  - 其他可视化
      - [x] [词云](/0233_X_WordCloud)
      - [x] [manim 动画](/0141_Tools_manim)
      - [x] [Geojson 地图](/0177_Tools_Github_Pages_GeojsonMap)
  - 数据应用
      - [x] [Streamlit](/0294_Programing_Python_Tools_Streamlit)
      - [x] [Gradio](/0960_Tools_Gradio)
      - [x] [Dash](/0961_Tools_Dash)

## 8 数据获取与存储

  - 数据来源
      - [x] [json](/0292_Programing_Python_json)
      - [x] [表格识别工具](/0240_X_SheetOCRTools)
      - [x] [网页抓取 requests 与
        BeautifulSoup](/0962_Programing_Python_WebScraping)
      - [x] [API 数据获取](/0963_Programing_Python_APIData)
  - 数据库
      - [x] [数据库概览](/0254_Programing_database)
      - [x] [InfluxDB 时序数据库](/0255_Programing_database_InfluxDB)
      - [x] [SQL 基础](/0964_Programing_database_SQL)
      - [x] [SQLite](/0965_Programing_database_SQLite)
      - [x] [DuckDB](/0966_Programing_database_DuckDB)
  - 文件格式
      - [x] [CSV 与编码问题](/0967_Programing_Python_FileFormat_CSV)
      - [x] [Parquet 与
        Arrow](/0968_Programing_Python_FileFormat_ParquetArrow)
      - [x] [HDF5](/0969_Programing_Python_FileFormat_HDF5)

## 9 性能与扩展

  - Pandas 性能
      - [x] [向量化与避免 iterrows](/0970_Pandas_Performance_iterrows)
      - [x] [category 类型节省内存](/0971_Pandas_Performance_category)
      - [x] [分块读取 chunksize](/0972_Pandas_Performance_chunksize)
      - [x] [eval 与 query](/0973_Pandas_Performance_eval)
  - 替代方案
      - [x] [Polars](/0974_Tools_Polars)
      - [x] [DuckDB](/0966_Programing_database_DuckDB)
      - [x] [Dask](/0975_Tools_Dask)
      - [x] [Modin](/0976_Tools_Modin)
  - 下一步
      - [x] [SciPy](/0977_Tools_SciPy)
      - [x] [scikit-learn](/0978_Tools_Sklearn)
      - [x]
        [PyTorch](https://junxnone.github.io/aiwiki/#/0168_Tools_Pytorch)

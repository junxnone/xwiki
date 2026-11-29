-----

| Title     | Programing Python RoadMap                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-28T14:28:20Z`                               |
| Updated @ | `2026-11-29T16:05:56Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/333) |

-----

# [Python RoadMap](https://junxnone.github.io/jstools/mdfishbone/?md=https://junxnone.github.io/xwiki/0333_Programing_Python_RoadMap.md&base=https://junxnone.github.io/xwiki/%23)

## 1 入门与环境

  - 认识 Python
      - [x] [Python 概览](/0078_Programing_Python)
      - [ ] Python 2 与 Python 3
      - [ ] Python 版本与发布周期
      - [ ] Python 之禅 PEP 20
      - [ ] PEP 与 PEP 8
  - 安装
      - [ ] Windows 安装与 py launcher
      - [ ] Linux 安装与系统 Python
      - [ ] 多版本管理 pyenv
      - [x] [uv 管理 Python 版本](/0315_Programing_Python_Tools_uv)
      - [x] [Windows 下 Python 执行缓慢](/0314_Windows_Issues_python执行缓慢)
  - 解释器与 REPL
      - [ ] python 命令行参数
      - [ ] 交互式 REPL
      - [ ] IPython
      - [ ] 运行脚本与 -m 模块
      - [ ] shebang 与可执行脚本
  - IDE 与编辑器
      - [x] [VS Code](/0299_Windows_VSCode)
      - [ ] VS Code Python 扩展
      - [ ] PyCharm
      - [ ] 选择解释器与虚拟环境
  - 虚拟环境
      - [ ] venv
      - [x] [virtualenv](/0176_Programing_Python_Tools_virtualenv)
      - [x]
        [virtualenvwrapper](/0175_Programing_Python_Tools_virtualenvwrapper)
      - [x] [Conda](/0073_Tools_Conda)
      - [x] [Anaconda 迁移
        Miniforge](/0309_Tools_Conda_anaconda2miniforge)
      - [x] [user site](/0324_Programing_Python_usersite)
      - [ ] 虚拟环境原理 sys.prefix

## 2 语法基础

  - 基本元素
      - [ ] 缩进与代码块
      - [ ] 注释与文档字符串
      - [ ] 变量与命名
      - [ ] 动态类型
      - [ ] 关键字与标识符
  - 基本类型
      - [x] [int 与大整数](/0347_Hardware_Data_Integer)
      - [x] [float 与精度问题](/0350_Hardware_Precision_IEEE754)
      - [ ] bool 与真值测试
      - [ ] None
      - [ ] complex
      - [ ] decimal 与 fractions
  - 运算符
      - [ ] 算术运算符
      - [ ] 比较与链式比较
      - [ ] 逻辑运算与短路
      - [ ] 位运算
      - [ ] is 与 ==
      - [ ] 海象运算符 :=
  - 控制流
      - [ ] if elif else
      - [ ] for 与 range
      - [ ] while
      - [ ] break continue else
      - [ ] match case
      - [ ] pass
  - 输入输出
      - [ ] print
      - [ ] input
      - [x] [格式化字符串](/0087_Programing_Python_FormatString)
  - 断言
      - [x] [assert](/0094_Programing_Python_assert)

## 3 内置数据结构

  - 序列
      - [x] [列表](/0085_Programing_Python_List)
      - [x] [切片](/0086_Programing_Python_Slice)
      - [ ] 列表常用方法
      - [ ] 元组
      - [ ] 解包与星号表达式
      - [ ] range
  - 字符串
      - [ ] str 常用方法
      - [ ] 字符串不可变性
      - [x] [格式化字符串](/0087_Programing_Python_FormatString)
      - [ ] bytes 与 bytearray
      - [ ] 编码与解码 UTF-8
  - 映射与集合
      - [ ] dict
      - [ ] dict 有序性
      - [ ] set 与 frozenset
      - [ ] 哈希与可哈希对象
  - 对象模型
      - [ ] 可变与不可变
      - [ ] 引用与赋值
      - [ ] 浅拷贝与深拷贝 copy
      - [ ] id 与 type
  - collections
      - [ ] namedtuple
      - [ ] defaultdict
      - [ ] Counter
      - [ ] deque
      - [ ] OrderedDict
      - [ ] ChainMap
  - 其他结构
      - [ ] heapq
      - [ ] bisect
      - [ ] array
      - [ ] enum

## 4 函数

  - 定义与调用
      - [ ] def 与 return
      - [ ] 多返回值
      - [ ] 文档字符串
  - 参数
      - [ ] 位置参数与关键字参数
      - [ ] 默认参数与可变默认值陷阱
      - [ ] \*args 与 \*\*kwargs
      - [ ] 仅位置参数 / 与仅关键字参数 \*
      - [ ] 参数解包
  - 作用域
      - [ ] LEGB 规则
      - [ ] global 与 nonlocal
      - [ ] 闭包
  - 函数式编程
      - [ ] 函数是一等对象
      - [ ] lambda
      - [ ] map filter
      - [ ] functools.reduce
      - [ ] functools.partial
      - [ ] functools.lru\_cache
  - 装饰器
      - [x] [装饰器](/0088_Programing_Python_Decorator)
      - [ ] 带参数的装饰器
      - [ ] functools.wraps
      - [ ] 类装饰器
      - [ ] 多个装饰器的执行顺序
      - [ ] 常用装饰器 staticmethod classmethod

## 5 面向对象

  - 类基础
      - [ ] class 与实例
      - [ ] **init** 与 self
      - [ ] 类属性与实例属性
      - [ ] 实例方法 类方法 静态方法
      - [ ] 私有约定 \_ 与 \_\_
  - 继承
      - [ ] 单继承与 super
      - [ ] 多重继承
      - [ ] MRO 方法解析顺序
      - [ ] Mixin
      - [ ] 组合优于继承
  - 魔术方法
      - [ ] **repr** 与 **str**
      - [ ] **eq** 与 **hash**
      - [ ] 比较运算 **lt**
      - [ ] 算术运算符重载
      - [ ] 容器协议 **len** **getitem**
      - [ ] 可调用对象 **call**
      - [ ] **new**
  - 属性控制
      - [x] [@property](/0306_Programing_Python_Decorator_property)
      - [ ] **getattr** 与 **getattribute**
      - [ ] **slots**
      - [ ] 描述符
  - 现代写法
      - [ ] dataclass
      - [ ] attrs
      - [ ] NamedTuple
      - [ ] Enum
  - 抽象与协议
      - [ ] abc 抽象基类
      - [ ] 鸭子类型
      - [ ] typing.Protocol
  - 元编程
      - [ ] type 与动态创建类
      - [ ] 元类
      - [ ] **init\_subclass**
      - [ ] 类装饰器

## 6 模块与包

  - 模块
      - [ ] import 与 from import
      - [ ] **name** == "**main**"
      - [ ] 模块搜索路径 sys.path
      - [x] [user site](/0324_Programing_Python_usersite)
      - [ ] 模块缓存 sys.modules
      - [ ] importlib 与动态导入
      - [ ] 重新加载 reload
  - 包
      - [ ] **init**.py
      - [ ] 相对导入与绝对导入
      - [ ] 命名空间包
      - [ ] **all**
      - [ ] 循环导入问题
  - 项目结构
      - [ ] src 布局
      - [ ] 入口脚本与 **main**.py
      - [x] [Jupyter 导入本地模块](/0068_Tools_Jupyter_UseLocalPackage)

## 7 异常与上下文管理

  - 异常
      - [ ] try except else finally
      - [ ] 异常层级 BaseException
      - [ ] raise 与 raise from
      - [ ] 自定义异常
      - [ ] traceback 模块
      - [ ] ExceptionGroup 与 except\*
      - [ ] EAFP 与 LBYL
  - 断言与警告
      - [x] [assert](/0094_Programing_Python_assert)
      - [ ] warnings 模块
  - 上下文管理器
      - [ ] with 语句
      - [ ] **enter** 与 **exit**
      - [ ] contextlib.contextmanager
      - [ ] ExitStack
      - [ ] suppress

## 8 迭代器 生成器 推导式

  - 迭代协议
      - [ ] 可迭代对象与迭代器
      - [ ] **iter** 与 **next**
      - [ ] iter 与 next
      - [ ] StopIteration
  - 推导式
      - [ ] 列表推导式
      - [ ] 字典与集合推导式
      - [ ] 生成器表达式
      - [ ] 嵌套推导式
  - 生成器
      - [ ] yield
      - [ ] yield from
      - [ ] send 与 close
      - [ ] 惰性求值与内存
      - [ ] 生成器管道
  - itertools
      - [ ] count cycle repeat
      - [ ] chain
      - [ ] islice
      - [ ] groupby
      - [ ] product permutations combinations
      - [ ] zip 与 enumerate

## 9 文件与 I/O

  - 文件
      - [x] [文件操作](/0297_Programing_Python_File)
      - [ ] open 模式与编码
      - [ ] 文本与二进制
      - [ ] pathlib
      - [ ] shutil
      - [ ] glob
      - [ ] tempfile
  - 系统交互
      - [x] [os](/0311_Programing_Python_os)
      - [x] [系统信息获取](/0310_Programing_Python_OSInfo)
      - [x] [psutil](/0098_Programing_Python_Tools_psutil)
      - [ ] sys
      - [ ] subprocess
      - [ ] 环境变量 os.environ
      - [ ] signal
  - 数据格式
      - [x] [json](/0292_Programing_Python_json)
      - [ ] csv
      - [ ] pickle
      - [ ] configparser 与 INI
      - [ ] tomllib
      - [ ] YAML PyYAML
      - [ ] base64
  - 压缩归档
      - [ ] zipfile
      - [ ] tarfile
      - [ ] gzip
  - 网络
      - [ ] urllib
      - [ ] requests
      - [ ] httpx
      - [ ] socket
      - [ ] http.server

## 10 标准库常用模块

  - 时间日期
      - [x] [time](/0096_Programing_Python_time)
      - [x] [datetime](/0212_Programing_Python_Tools_datetime)
      - [x] [calendar](/0211_Programing_Python_Tools_calendar)
      - [ ] zoneinfo 时区
  - 文本处理
      - [x] [re 模块](/0207_Programing_Python_re)
      - [x] [正则表达式](/0206_Programing_regex)
      - [ ] string
      - [ ] textwrap
      - [ ] difflib
  - 命令行程序
      - [x] [argparse](/0258_Programing_Python_Argparse)
      - [ ] click
      - [ ] typer
      - [x] [tqdm 进度条](/0099_Programing_Python_Tools_tqdm)
      - [ ] rich
  - 日志
      - [x] [logging](/0097_Programing_Python_logging)
      - [ ] logging 配置 dictConfig
      - [ ] loguru
  - 配置管理
      - [x] [hydra](/0298_Programing_Python_Tools_hydra)
      - [x] [omegaconf](/0296_Programing_Python_Tools_omegaconf)
      - [ ] pydantic-settings
      - [ ] python-dotenv
  - 数学与随机
      - [ ] math
      - [ ] random
      - [ ] statistics
  - 其他
      - [ ] functools
      - [ ] operator
      - [ ] uuid
      - [ ] hashlib
      - [ ] sqlite3

## 11 类型提示

  - 基础
      - [ ] 变量与函数注解
      - [ ] 内置泛型 list\[int\]
      - [ ] Optional 与 Union |
      - [ ] Any
      - [ ] Callable
  - 进阶
      - [ ] TypeVar 与泛型
      - [ ] Protocol
      - [ ] TypedDict
      - [ ] Literal
      - [ ] Final
      - [ ] ParamSpec
      - [ ] overload
  - 工具
      - [ ] mypy
      - [ ] pyright
      - [ ] 运行时校验 pydantic

## 12 并发

  - 基础概念
      - [ ] 并发与并行
      - [ ] GIL
      - [ ] IO 密集与 CPU 密集
      - [ ] free-threading 无 GIL 构建
  - threading
      - [ ] Thread
      - [ ] Lock 与 RLock
      - [ ] Event 与 Condition
      - [ ] queue
      - [ ] threading.local
  - multiprocessing
      - [ ] Process
      - [ ] Pool
      - [ ] 进程间通信 Queue Pipe
      - [ ] 共享内存
      - [ ] spawn 与 fork
  - concurrent.futures
      - [ ] ThreadPoolExecutor
      - [ ] ProcessPoolExecutor
      - [ ] as\_completed
  - asyncio
      - [ ] async 与 await
      - [ ] 事件循环
      - [ ] Task 与 gather
      - [ ] TaskGroup
      - [ ] 异步上下文与异步迭代
      - [ ] aiohttp
      - [ ] uvloop

## 13 测试

  - unittest
      - [ ] TestCase
      - [ ] setUp 与 tearDown
      - [ ] doctest
  - pytest
      - [ ] 测试发现与断言
      - [ ] fixture
      - [ ] parametrize
      - [ ] 标记与跳过
      - [ ] conftest.py
      - [ ] 插件
  - mock
      - [ ] unittest.mock
      - [ ] patch
      - [ ] monkeypatch
  - 覆盖率与其他
      - [ ] coverage
      - [ ] tox 与 nox
      - [ ] hypothesis 属性测试

## 14 调试与性能分析

  - 调试
      - [x] [Python Debug](/0321_Programing_Python_Debug)
      - [x] [pdb 与 ipdb](/0303_Programing_Python_Tools_pdb)
      - [x] [PySnooper](/0304_Programing_Python_Tools_PySnooper)
      - [ ] breakpoint()
      - [ ] VS Code 调试 launch.json
      - [ ] debugpy 远程调试
      - [ ] faulthandler
  - CPU 分析
      - [x] [cProfile](/0318_Programing_Python_Tools_cProfile)
      - [x] [py-spy](/0322_Programing_Python_Tools_pyspy)
      - [x] [FlameGraph](/0285_Doc_FlameGraph)
      - [ ] timeit
      - [ ] line\_profiler
      - [ ] snakeviz
      - [ ] scalene
      - [x] [VTune 分析
        PyTorch](https://junxnone.github.io/opt/#/0064_Tools_Vtune_pytorch)
  - 内存分析
      - [ ] tracemalloc
      - [ ] memory\_profiler
      - [ ] objgraph
      - [ ] memray

## 15 代码质量

  - 规范
      - [ ] PEP 8
      - [ ] PEP 257 docstring
      - [ ] Google 与 NumPy docstring 风格
  - 工具概览
      - [x] [Python 代码工具总览](/0090_Programing_Python_Tools)
  - 静态检查
      - [x] [pylint](/0092_Programing_Python_Tools_pylint)
      - [x] [bandit 安全检查](/0091_Programing_Python_Tools_bandit)
      - [ ] flake8
      - [ ] ruff
      - [ ] mypy
  - 格式化
      - [x] [yapf](/0093_Programing_Python_Tools_yapf)
      - [ ] black
      - [ ] isort
      - [ ] ruff format
  - 自动化
      - [x] [pre-commit](/0117_Tools_Git_precommit)
      - [ ] CI 中运行检查

## 16 包管理与发布

  - pip
      - [x] [pip](/0095_Programing_Python_pip)
      - [ ] requirements.txt
      - [ ] 镜像源配置
      - [ ] pip install -e 可编辑安装
      - [ ] pip 依赖解析
  - 工具链
      - [x] [uv](/0315_Programing_Python_Tools_uv)
      - [x] [uv Internals](/0320_Programing_Python_Tools_uv_Internals)
      - [x] [pipx](/0330_Programing_Python_Tools_pipx)
      - [x] [Conda](/0073_Tools_Conda)
      - [ ] mamba
      - [ ] poetry
      - [ ] pdm
      - [ ] hatch
  - 项目配置
      - [ ] pyproject.toml
      - [ ] setuptools 与 setup.py
      - [ ] 构建后端 PEP 517
      - [ ] 依赖锁定 lock 文件
      - [ ] 版本号与语义化版本
  - 打包与发布
      - [ ] wheel 与 sdist
      - [ ] manylinux 与平台 wheel
      - [ ] twine 发布 PyPI
      - [ ] TestPyPI
      - [ ] entry points 命令行入口
  - 打包为可执行文件
      - [x] [打包可执行文件](/0089_Programing_Python_BuildExe)
      - [ ] PyInstaller
      - [ ] Nuitka
  - 部署
      - [ ] Docker 中的 Python
      - [ ] 离线安装

## 17 Web 与服务

  - Web 框架
      - [ ] Flask
      - [ ] FastAPI
      - [ ] Django
  - 服务与接口
      - [ ] WSGI 与 ASGI
      - [ ] uvicorn 与 gunicorn
      - [ ] REST API 设计
      - [ ] pydantic 数据校验
  - 数据库
      - [ ] sqlite3
      - [ ] SQLAlchemy
      - [ ] Redis 客户端

## 18 性能与扩展

  - 纯 Python 优化
      - [ ] 选择合适的数据结构
      - [ ] 内置函数与局部变量
      - [x] [向量化代替循环](/0007_Hardware_SIMD)
      - [ ] 缓存 lru\_cache
  - 编译加速
      - [x] [JIT 与 AOT](/0308_X_JITvsAOT)
      - [ ] Cython
      - [ ] Numba
      - [ ] PyPy
      - [ ] mypyc
  - 扩展与绑定
      - [ ] ctypes
      - [ ] cffi
      - [ ] pybind11
      - [ ] nanobind
      - [ ] PyO3 与 Rust 扩展
      - [ ] C API 扩展模块
  - 并行加速
      - [ ] joblib
      - [ ] Dask
      - [ ] Ray

## 19 解释器原理

  - CPython
      - [ ] CPython 源码结构
      - [ ] 从源码编译 CPython
      - [ ] 其他实现 PyPy Jython GraalPy
  - 执行模型
      - [ ] 编译为字节码
      - [ ] dis 反汇编
      - [ ] .pyc 与 **pycache**
      - [ ] 栈帧与求值循环
      - [ ] 自适应解释器 PEP 659
      - [ ] JIT 编译器 PEP 744
  - 对象与内存
      - [ ] PyObject 与引用计数
      - [ ] 垃圾回收 gc 与循环引用
      - [ ] 小整数缓存与字符串驻留
      - [ ] pymalloc 内存分配器
      - [ ] sys.getsizeof
  - GIL
      - [ ] GIL 实现原理
      - [ ] GIL 释放时机
      - [ ] 子解释器 PEP 684
      - [ ] free-threading PEP 703
  - 导入系统
      - [ ] finder 与 loader
      - [ ] import hook

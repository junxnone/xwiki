-----

| Title     | Programing CPP RoadMap                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-28T14:28:24Z`                               |
| Updated @ | `2026-11-29T16:06:02Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/335) |

-----

# [C/C++ RoadMap](https://junxnone.github.io/jstools/mdfishbone/?md=https://junxnone.github.io/xwiki/0335_Programing_CPP_RoadMap.md&base=https://junxnone.github.io/xwiki/%23)

## 1 入门

  - 认识 C/C++
      - [x] [编程概览](/0193_Programing)
      - [x] [C++ 概览](/0077_Programing_CPP)
      - [ ] C 与 C++ 的关系
      - [ ] C++ 标准演进 C++98 到 C++23
      - [ ] 编译型语言的执行过程
  - 环境
      - [x] [GCC](/0159_Programing_Compiler_GCC)
      - [x] [Visual Studio](/0144_Tools_VisualStudio)
      - [x] [VS Code](/0299_Windows_VSCode)
      - [ ] Hello World 与编译运行
      - [ ] 多文件编译
  - 在线工具
      - [x] [C++ 在线工具](/0287_Programing_CPP_Tools)
      - [x] [Compiler Explorer](/0253_Tools_CompilerExplorer)
      - [x] [Jupyter C++ 内核](/0067_Tools_Jupyter_CPP)
      - [ ] C++ Insights

## 2 C 语言基础

  - 类型与表达式
      - [ ] 基本类型与 sizeof
      - [x] [整数提升与类型转换](/0347_Hardware_Data_Integer)
      - [ ] 运算符优先级
      - [ ] 未定义行为
  - 控制流
      - [ ] if 与 switch
      - [ ] 循环
      - [ ] goto
  - 指针
      - [ ] 指针与地址
      - [ ] 指针运算
      - [ ] 指针与数组
      - [ ] 函数指针
      - [ ] void 指针
      - [ ] 多级指针
  - 数据组织
      - [ ] 数组
      - [ ] C 字符串
      - [ ] 结构体
      - [ ] 联合体
      - [ ] 位域
      - [ ] 枚举
  - 内存
      - [ ] 栈与堆
      - [ ] malloc calloc realloc free
      - [ ] 内存泄漏与野指针
      - [x] [内存对齐](/0429_Hardware_Data_Alignment)
  - 预处理
      - [ ] \#include 与头文件保护
      - [ ] 宏定义
      - [ ] 条件编译
      - [ ] 预定义宏
  - 标准库
      - [ ] stdio
      - [ ] stdlib
      - [ ] string.h
      - [ ] errno 与错误处理

## 3 C++ 基础

  - 语法
      - [x] [switch](/0081_Programing_CPP_switch)
      - [ ] 引用
      - [ ] const
      - [ ] constexpr
      - [ ] 命名空间
      - [ ] 函数重载
      - [ ] 默认参数
      - [ ] inline
      - [ ] new 与 delete
  - 类
      - [ ] 类与对象
      - [ ] 访问控制
      - [ ] 构造函数与初始化列表
      - [ ] 析构函数
      - [ ] 拷贝构造与拷贝赋值
      - [ ] 三法则与五法则
      - [ ] static 成员
      - [ ] 友元
  - 继承与多态
      - [ ] 继承方式
      - [ ] 虚函数
      - [ ] 纯虚函数与抽象类
      - [ ] 虚表与虚指针
      - [ ] 多重继承与虚继承
      - [ ] override 与 final
  - 运算符
      - [x] [运算符重载](/0222_Programing_CPP_opoverloading)
      - [ ] 类型转换运算符
      - [ ] static\_cast dynamic\_cast reinterpret\_cast const\_cast
  - 异常
      - [ ] try catch throw
      - [ ] 异常安全
      - [ ] noexcept

## 4 现代 C++

  - 类型
      - [ ] auto
      - [ ] decltype
      - [ ] 统一初始化
      - [ ] using 别名
      - [ ] enum class
      - [ ] 结构化绑定
  - 资源管理
      - [ ] RAII
      - [ ] unique\_ptr
      - [ ] shared\_ptr 与 weak\_ptr
      - [ ] make\_unique 与 make\_shared
      - [ ] 自定义删除器
  - 移动语义
      - [ ] 左值与右值
      - [ ] 右值引用
      - [ ] std::move
      - [ ] 移动构造与移动赋值
      - [ ] 完美转发 std::forward
      - [ ] 拷贝省略 RVO
  - 函数式
      - [x] [lambda](/0214_Programing_CPP_lambda)
      - [ ] std::function
      - [ ] std::bind
      - [ ] 捕获方式与生命周期
  - 新标准特性
      - [ ] C++17 optional variant any
      - [ ] C++17 string\_view
      - [ ] C++20 concepts
      - [ ] C++20 ranges
      - [ ] C++20 modules
      - [ ] C++20 coroutines
      - [ ] C++23 std::expected
      - [ ] C++23 std::print

## 5 标准库

  - 总览
      - [x] [标准库](/0082_Programing_CPP_STD)
      - [x] [GNU libstdc++](/0251_Programing_CPP_STD_GNU)
      - [x] [MSVC STL](/0250_Programing_CPP_STD_MSVC)
      - [ ] libc++
  - STL
      - [x] [STL](/0083_Programing_CPP_STD_STL)
      - [x] [STL 容器](/0241_Programing_CPP_STD_STL_Container)
      - [x] [vector](/0080_Programing_CPP_Vector)
      - [ ] array 与 deque
      - [ ] list 与 forward\_list
      - [ ] map 与 set
      - [ ] unordered\_map 与哈希
      - [ ] 容器适配器 stack queue priority\_queue
      - [ ] 迭代器与迭代器失效
      - [ ] algorithm
      - [ ] numeric
  - 常用组件
      - [ ] string
      - [ ] fstream 与 sstream
      - [x] [计时 chrono](/0084_Programing_CPP_CountTime)
      - [ ] random
      - [ ] filesystem
      - [ ] regex
      - [ ] format

## 6 泛型编程与设计

  - 模板
      - [x] [模板](/0248_Programing_CPP_Template)
      - [ ] 函数模板
      - [ ] 类模板
      - [ ] 模板特化与偏特化
      - [ ] 可变参数模板
      - [ ] 折叠表达式
      - [ ] SFINAE 与 enable\_if
      - [ ] type\_traits
      - [ ] 模板元编程
      - [ ] CRTP
  - 设计模式
      - [x] [Policy 策略模式](/0249_Programing_CPP_Policy)
      - [ ] 单例
      - [ ] 工厂
      - [ ] 观察者
      - [ ] PIMPL
      - [ ] 类型擦除
  - 编码规范
      - [x] [变量命名](/0278_X_Var)
      - [ ] C++ Core Guidelines
      - [ ] Google C++ Style Guide

## 7 并发编程

  - 线程
      - [ ] std::thread
      - [ ] jthread
      - [ ] 线程局部存储 thread\_local
  - 同步
      - [ ] mutex 与 lock\_guard
      - [ ] unique\_lock 与 scoped\_lock
      - [ ] condition\_variable
      - [ ] 读写锁 shared\_mutex
      - [ ] 死锁与避免
  - 原子与内存模型
      - [x] [std::atomic](/0409_Hardware_CPU_Atomics)
      - [x] [内存序 memory\_order](/0408_Hardware_CPU_MemoryModel)
      - [x] [无锁数据结构](/0409_Hardware_CPU_Atomics)
      - [x] [false sharing](/0369_Hardware_CPU_Cache_Line)
  - 异步
      - [ ] future 与 promise
      - [ ] std::async
      - [ ] 线程池
  - 并行库
      - [ ] 并行 STL 执行策略
      - [ ] oneTBB
      - [x] [OpenMP](https://junxnone.github.io/opt/#/0032_PARA_OpenMP)
      - [x] [SYCL](https://junxnone.github.io/opt/#/0031_PARA_SYCL)

## 8 库 链接与 ABI

  - 库
      - [x] [动态库与静态库](/0010_Programing_Library)
      - [x] [库查看工具 nm objdump dumpbin](/0011_Programing_Library_Tools)
      - [x] [Windows 查看依赖库](/0279_Windows_CallLib)
      - [ ] 符号可见性与 dllexport
      - [ ] rpath 与库搜索路径
      - [ ] 延迟加载与 dlopen
  - 二进制
      - [x] [API 与 ABI](/0252_X_APIvsABI)
      - [x] [PE/COFF](/0152_X_PECOFF)
      - [ ] ELF
      - [ ] 名字修饰 name mangling
      - [ ] extern "C"
      - [ ] ODR 单一定义规则
  - 第三方库
      - [x] [Boost](/0238_Programing_CPP_Boost)
      - [x] [Boost 架构](/0239_Programing_CPP_Boost_Arch)
      - [ ] fmt
      - [ ] spdlog
      - [ ] Eigen
      - [ ] Abseil
      - [x] [BLAS](/0179_X_BLAS)
      - [x] [LAPACK](/0180_X_LAPACK)
  - 构建
      - [x] [CMake](/0053_Build_Cmake)
      - [x] [编译器概览](/0012_Programing_Compiler)
      - [x] [Make](/0063_Build_Make)

## 9 C++ 性能

  - 编译优化
      - [x] [GCC 常用选项](/0155_Programing_Compiler_GCC_UseCase)
      - [x] [ICX](/0013_Programing_Compiler_ICX)
      - [ ] 优化级别与 -march
      - [ ] LTO
      - [ ] PGO
      - [ ] 内联与 constexpr 计算
  - 内存与缓存
      - [x] [数据布局与缓存友好](/0369_Hardware_CPU_Cache_Line)
      - [ ] 小对象分配与内存池
      - [ ] 避免不必要的拷贝
      - [x] [Mem
        Allocator](https://junxnone.github.io/opt/#/0074_Mem_Allocator)
  - 向量化
      - [x] [AVX 编译](/0150_Hardware_SIMD_AVX_CodeCompile)
      - [x] [自动向量化](/0387_Hardware_SIMD_AutoVec)
      - [x] [intrinsics](/0386_Hardware_SIMD_Intrinsics)
      - [x] [std::simd](/0007_Hardware_SIMD)
  - 测量
      - [x] [计时 chrono](/0084_Programing_CPP_CountTime)
      - [ ] Google Benchmark
      - [ ] Quick C++ Benchmark
      - [x] [VTune](https://junxnone.github.io/opt/#/0006_Tools_Vtune)
      - [x] [FlameGraph](/0285_Doc_FlameGraph)
      - [x] [iso3dfd 示例](/0209_X_iso3dfd)

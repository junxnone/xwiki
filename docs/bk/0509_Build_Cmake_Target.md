-----

| Title     | Build Cmake Target                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:58:03Z`                               |
| Updated @ | `2026-11-30T19:58:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/509) |

-----

# target 与现代 CMake

\*\*现代 CMake（Modern CMake，3.0+ 倡导，3.12+ 成熟）\*\*的核心思想一句话：**以
target（目标）为中心，用属性描述每个目标的需求，通过链接关系自动传递**。不再使用全局的
`include_directories()`、`add_definitions()`、`link_libraries()`
这类"污染所有目标"的命令。理解 target 的
`PRIVATE/PUBLIC/INTERFACE`，就掌握了现代 CMake 的 80%。基础见 [CMake
概览](0053_Build_Cmake.md)、[语法](0055_Build_Cmake_语法.md)。

## 什么是 target

``` mermaid
flowchart TD
    T["target 可执行 库 或 接口库"] --> P["属性 properties"]
    P --> S["源文件 SOURCES"]
    P --> I["头文件目录 INCLUDE_DIRECTORIES"]
    P --> D["编译定义 COMPILE_DEFINITIONS"]
    P --> O["编译选项 COMPILE_OPTIONS 与 特性 COMPILE_FEATURES"]
    P --> L["链接依赖 LINK_LIBRARIES"]
```

图中：**target 是一个带属性的对象**，创建它的命令是
`add_executable()`、`add_library()`；所有"需要什么才能编译/使用它"都作为属性挂在它上面，而不是散落在全局变量里。

| 创建 target                              | 说明                                         |
| -------------------------------------- | ------------------------------------------ |
| `add_executable(app main.cpp)`         | 可执行文件                                      |
| `add_library(core STATIC a.cpp b.cpp)` | 静态库（`SHARED` 动态库，`OBJECT` 对象库，`MODULE` 插件） |
| `add_library(headers INTERFACE)`       | **接口库**：没有编译产物，只传递使用要求（header-only 库）      |
| `add_library(Foo::foo ALIAS foo)`      | 别名，与导入库同样的命名空间风格                           |
| `add_library(ext IMPORTED)`            | 描述**预编译**的外部库                              |

## 可见性：PRIVATE / PUBLIC / INTERFACE

设置属性时用关键字说明"**这个需求谁需要**"：

| 关键字         | 本 target 自己编译时 | **依赖它的 target** 使用时 | 例                      |
| ----------- | -------------- | ------------------- | ---------------------- |
| `PRIVATE`   | 需要             | **不需要**             | `.cpp` 内部用的头文件、内部依赖    |
| `INTERFACE` | 不需要            | **需要**              | header-only 库的头文件目录    |
| `PUBLIC`    | 需要             | **也需要**             | 公共头文件中包含的依赖，对外 API 一部分 |

``` cmake
cmake_minimum_required(VERSION 3.20)
project(demo LANGUAGES CXX)

add_library(core src/core.cpp)
target_include_directories(core
    PUBLIC  include            # 公共头文件：core 自己和使用者都要
    PRIVATE src)               # 内部头文件：只有 core 自己用
target_compile_features(core PUBLIC cxx_std_17)         # 使用者也必须用 C++17
target_compile_definitions(core PRIVATE CORE_BUILD)
target_compile_options(core PRIVATE -Wall -Wextra)      # 警告选项只影响自己，见 警告选项

add_library(net src/net.cpp)
target_link_libraries(net PUBLIC core)                  # net 的头文件包含了 core 的头 → PUBLIC

add_executable(app main.cpp)
target_link_libraries(app PRIVATE net)                  # app 自动获得 net 与 core 的头文件目录、定义、依赖！
```

``` mermaid
flowchart LR
    core["core include PUBLIC"] --> net["net 链接 core PUBLIC"]
    net --> app["app 链接 net PRIVATE"]
    core -.->|"传递 include 目录 与 C++17"| app
```

图中：`app` 只写了 `target_link_libraries(app PRIVATE net)`，却自动获得了 `core` 的
`include/` 目录和 `cxx_std_17` 要求——这就是 **"使用要求（usage requirements）"沿
PUBLIC/INTERFACE 依赖传递**。依赖关系写清楚，编译参数就不用手动重复。

## 对比旧式（不要这样写）

``` cmake
# 旧式：全局污染，所有 target 都受影响
include_directories(${PROJECT_SOURCE_DIR}/include)
add_definitions(-DFOO)
link_directories(/opt/lib)
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++17 -Wall")
link_libraries(m pthread)
target_link_libraries(app m pthread)      # 没有关键字（PRIVATE/PUBLIC）的旧签名，语义含糊
```

| 旧式                         | 现代替代                                                                                                                |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `include_directories()`    | `target_include_directories(tgt PUBLIC/PRIVATE ...)`                                                                |
| `add_definitions()`        | `target_compile_definitions()`                                                                                      |
| `set(CMAKE_CXX_FLAGS ...)` | `target_compile_options()`、`target_compile_features(cxx_std_17)`，见 [优化选项](0499_Programing_Compiler_GCC_Optimize.md) |
| `link_directories()` + 库名  | `target_link_libraries(tgt PRIVATE Foo::foo)`，用导入 target 或完整路径                                                      |
| 变量如 `${FOO_LIBRARIES}`     | `find_package()` 提供的**导入 target** `Foo::Foo`，见 [find\_package](0510_Build_Cmake_FindPackage.md)                     |
| 手动 `-pthread`              | `find_package(Threads)` + `Threads::Threads`                                                                        |

## 导入 target 与命名空间

第三方库通过 **`Namespace::name`** 的导入 target 使用，一个依赖带来所有使用要求：

``` cmake
find_package(fmt REQUIRED)                    # 找到 fmt，提供 fmt::fmt target
find_package(Threads REQUIRED)
find_package(OpenMP)
target_link_libraries(app PRIVATE fmt::fmt Threads::Threads $<$<TARGET_EXISTS:OpenMP::OpenMP_CXX>:OpenMP::OpenMP_CXX>)
```

`::` 约定很有价值：若名字含 `::` 但 target 不存在，CMake 在配置阶段**报错**（而不是当成库文件名悄悄链接失败）。见
[FetchContent](0511_Build_Cmake_FetchContent.md)、[vcpkg](0518_Programing_Package_vcpkg.md)、[Conan](0519_Programing_Package_Conan.md)。

## 生成器表达式

`$<...>` 在**生成阶段**求值，用于依赖构建配置/平台的设置：

``` cmake
target_compile_options(app PRIVATE
    $<$<CXX_COMPILER_ID:GNU,Clang>:-Wall -Wextra>      # 编译器判断，见 警告选项
    $<$<CXX_COMPILER_ID:MSVC>:/W4>)
target_compile_definitions(app PRIVATE $<$<CONFIG:Debug>:DEBUG_BUILD>)
target_include_directories(core PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>      # 构建树内的路径
    $<INSTALL_INTERFACE:include>)                                # 安装后的相对路径
```

| 表达式                                                   | 含义                                              |
| ----------------------------------------------------- | ----------------------------------------------- |
| `$<CONFIG:Debug>`                                     | 当前配置是否为 Debug（多配置生成器必须用它而不是 `CMAKE_BUILD_TYPE`） |
| `$<BUILD_INTERFACE:...>` / `$<INSTALL_INTERFACE:...>` | 区分"构建时"与"安装后"的路径，使库可被安装、导出                      |
| `$<TARGET_FILE:tgt>`                                  | target 产物的路径                                    |
| `$<IF:cond,a,b>` / `$<BOOL:x>`                        | 条件                                              |
| `$<TARGET_EXISTS:x>`                                  | target 是否存在                                     |
| `$<LINK_LANGUAGE:CXX>`                                | 链接语言                                            |

## 目录结构与封装

``` text
project/
├── CMakeLists.txt              # 顶层：project()、add_subdirectory(...)、选项
├── cmake/                      # 自定义模块、Find 模块、工具链文件，见 工具链文件
├── include/mylib/api.h         # 公共头文件（带命名空间目录避免冲突）
├── src/CMakeLists.txt          # add_library(mylib ...)
├── apps/CMakeLists.txt
└── tests/CMakeLists.txt        # 见 CTest
```

  - 每个目录的 `CMakeLists.txt` **只管理自己目录的 target**；
  - 对外只暴露 target（`MyLib::mylib`），**内部实现细节保持 PRIVATE**；
  - `install(TARGETS ... EXPORT ...)` + `install(EXPORT ...)` 导出
    `Config.cmake`，让别人 `find_package(MyLib)`，见 [install
    规则](0059_Build_Cmake_InstallFiles.md)、[CPack](0062_Build_Cmake_cpack.md)；
  - 选项用 `option()`，见 [option 编译选项](0228_Build_Cmake_CMD_option.md)，变量见
    [变量](0056_Build_Cmake_VAR.md)，条件见 [if](0288_Build_Cmake_if.md)。

## 其他现代实践

1.  **不要用 `file(GLOB)` 收集源文件**（新增文件不会触发重新配置），明确列出或用 `CONFIGURE_DEPENDS`；
2.  **Out-of-source 构建**：`cmake -S . -B build`，源码目录保持干净；
3.  **使用 `cmake_minimum_required(VERSION 3.20+)`** 并启用新策略；
4.  设置 `CMAKE_EXPORT_COMPILE_COMMANDS ON`，供 [clangd 与
    LSP](0494_Tools_clangd.md) 使用；
5.  通过 [CMakePresets](0512_Build_Cmake_Presets.md) 固化构建配置；
6.  使用 [CTest](0547_Programing_test_CTest.md) 管理测试；用 [ccache
    加速](0517_Build_ccache.md) 加速编译；
7.  `target_sources()`、`target_precompile_headers()`、`set_target_properties(...
    POSITION_INDEPENDENT_CODE ON)`。

## 常见问题

1.  **包含目录没传到使用者**：用了 `PRIVATE`，改为 `PUBLIC`/`INTERFACE`。
2.  **链接顺序问题**：CMake 根据 `target_link_libraries` 的依赖图自动排序，不需要手动调整，见 [链接器
    ld lld](0503_Programing_Compiler_Linker.md)。
3.  **`CMAKE_BUILD_TYPE` 在 Visual Studio 生成器下无效**：多配置生成器，用 `--config`，见
    [Generators](0156_Build_Cmake_Generators.md)。
4.  **`target_link_libraries` 写了库名而不是 target**：会被当作 `-lname`，缺失 usage
    requirements。
5.  **接口库怎么写**：`add_library(hdr INTERFACE);
    target_include_directories(hdr INTERFACE include)`。

## 相关文章

  - [find\_package 与 Config 文件](0510_Build_Cmake_FindPackage.md)
  - [FetchContent](0511_Build_Cmake_FetchContent.md)
  - [CMakePresets](0512_Build_Cmake_Presets.md)
  - [CMake 概览](0053_Build_Cmake.md)

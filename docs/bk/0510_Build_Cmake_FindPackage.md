-----

| Title     | Build Cmake FindPackage                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:58:08Z`                               |
| Updated @ | `2026-11-30T19:58:08Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/510) |

-----

# find\_package 与 Config 文件

项目几乎都要用第三方库（Boost、OpenSSL、fmt、Qt、gtest）。CMake 用 **`find_package()`**
在系统里**查找库并导入其 target**，然后用 `target_link_libraries`
链接，头文件、编译选项、依赖库自动带上。要理解它，必须了解两种查找模式：\*\*Module
模式（`FindXxx.cmake`）\*\*与 **Config 模式（`XxxConfig.cmake`）**。target 概念见
[target 与现代 CMake](0509_Build_Cmake_Target.md)。

## 基本用法

``` cmake
find_package(fmt 10.0 REQUIRED)                          # 找 fmt >= 10.0，找不到报错
find_package(OpenSSL REQUIRED)
find_package(Boost 1.80 REQUIRED COMPONENTS filesystem system)   # 带组件
find_package(Threads REQUIRED)
find_package(ZLIB)                                       # 可选：找不到不报错，检查 ZLIB_FOUND

target_link_libraries(app PRIVATE fmt::fmt OpenSSL::SSL Boost::filesystem Threads::Threads)
if (ZLIB_FOUND)
    target_link_libraries(app PRIVATE ZLIB::ZLIB)
    target_compile_definitions(app PRIVATE HAVE_ZLIB)
endif()
```

| 参数                                            | 含义                                     |
| --------------------------------------------- | -------------------------------------- |
| 版本 `10.0`                                     | 最低版本（`EXACT` 要求精确匹配；`10.0...<11` 版本范围） |
| `REQUIRED`                                    | 找不到则配置失败                               |
| `QUIET`                                       | 不输出查找消息                                |
| `COMPONENTS a b` / `OPTIONAL_COMPONENTS`      | 需要的组件（模块）                              |
| `CONFIG` / `MODULE`                           | 强制使用某种模式                               |
| `NO_DEFAULT_PATH` / `PATHS ...` / `HINTS ...` | 控制搜索位置                                 |

## 两种查找模式

``` mermaid
flowchart TD
    F["find_package Foo"] --> M{"Module 模式 找 FindFoo.cmake 在 CMAKE_MODULE_PATH 与 CMake 自带 Modules"}
    M -->|"找到"| MR["运行 FindFoo.cmake 内部 find_library find_path 设置变量与导入 target"]
    M -->|"没找到"| C["Config 模式 找 FooConfig.cmake 或 foo-config.cmake"]
    C -->|"找到"| CR["包含它 库作者提供 带导入 target 与版本检查"]
    C -->|"没找到"| E["失败 或 Foo_FOUND 为假"]
```

图中：默认**先 Module 后 Config**：**Module 模式**用 CMake（或你自己）提供的 `FindFoo.cmake`
去**猜**库的位置；**Config 模式**使用**库自己安装的** `FooConfig.cmake`，由库作者保证正确。现代库普遍提供
Config 文件，更可靠。

|      | Module 模式                                                | Config 模式                                  |
| ---- | -------------------------------------------------------- | ------------------------------------------ |
| 脚本来源 | CMake 内置（Boost、OpenSSL、Threads、ZLIB…）或你自己写 `Find*.cmake` | **库自己提供** `XxxConfig.cmake`（随安装包带来）        |
| 做法   | 用 `find_path`/`find_library` 搜索文件                        | 直接包含库导出的 target 定义                         |
| 可靠性  | 依赖猜测，版本检测易出问题                                            | 精确，随库同步更新                                  |
| 适合   | 不提供 Config 的老库                                           | 绝大多数现代库（fmt、spdlog、Qt、gtest、Protobuf、LLVM） |

## 搜索位置

Config 模式按顺序在下列位置查找 `<Name>Config.cmake`（简化）：

1.  **`<Name>_DIR`**：直接指向包含 `Config.cmake` 的目录；
2.  **`CMAKE_PREFIX_PATH`**（变量或环境变量）：安装前缀，如 `/opt/fmt`、`~/.local`，会在其下
    `lib/cmake/<Name>*/`、`share/` 等位置寻找；
3.  系统路径：`/usr/lib/cmake/<Name>`、`/usr/lib/x86_64-linux-gnu/cmake/<Name>`、`/usr/local/lib/cmake/...`；
4.  包注册表（用户/系统）与 vcpkg/Conan 的工具链文件（会设置前缀路径）。

<!-- end list -->

``` bash
cmake -S . -B build -DCMAKE_PREFIX_PATH="/opt/fmt;/opt/boost"       # 指定库安装前缀（最常用）
cmake -S . -B build -Dfmt_DIR=/opt/fmt/lib/cmake/fmt                 # 直接指定 Config 所在目录
cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE=$VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake   # vcpkg
cmake --debug-find ...   # 或 --debug-find-pkg=fmt：打印查找过程（CMake 3.17+），排错利器
```

查找失败时，CMake 的错误信息会列出它试过的路径与 `Config.cmake` 名称。包管理器见
[vcpkg](0518_Programing_Package_vcpkg.md)、[Conan](0519_Programing_Package_Conan.md)、[系统包管理
apt](0520_Programing_Package_apt.md)（`libfmt-dev`
安装到系统路径，一般自动找到）；`pkg-config` 是另一条路径，见
[pkg-config](0064_Build_pkgconfig.md) 与 `pkg_check_modules`。

## 导入 target 与旧变量

| 成功后提供 | 现代方式（推荐）                        | 旧方式                   |
| ----- | ------------------------------- | --------------------- |
| 头文件目录 | 随 `fmt::fmt` 自动传递               | `${FMT_INCLUDE_DIRS}` |
| 库文件   | `fmt::fmt`                      | `${FMT_LIBRARIES}`    |
| 是否找到  | `fmt_FOUND` / `TARGET fmt::fmt` | `FMT_FOUND`           |
| 版本    | `fmt_VERSION`                   | `FMT_VERSION`         |

始终优先使用**导入 target**（含 `::` 的名字），它带有全部"使用要求"，见 [target 与现代
CMake](0509_Build_Cmake_Target.md)。

## 编写自己库的 Config 文件

让别人能 `find_package(MyLib)` 使用你的库：

``` cmake
# 在库的 CMakeLists.txt
add_library(mylib src/a.cpp)
add_library(MyLib::mylib ALIAS mylib)
target_include_directories(mylib PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>)

include(GNUInstallDirs)
install(TARGETS mylib EXPORT MyLibTargets
        LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
        ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
        INCLUDES DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})
install(DIRECTORY include/ DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})
install(EXPORT MyLibTargets NAMESPACE MyLib:: DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/MyLib)   # 导出 target 文件

include(CMakePackageConfigHelpers)
configure_package_config_file(cmake/MyLibConfig.cmake.in ${CMAKE_CURRENT_BINARY_DIR}/MyLibConfig.cmake
    INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/MyLib)
write_basic_package_version_file(MyLibConfigVersion.cmake VERSION 1.2.0 COMPATIBILITY SameMajorVersion)
install(FILES ${CMAKE_CURRENT_BINARY_DIR}/MyLibConfig.cmake ${CMAKE_CURRENT_BINARY_DIR}/MyLibConfigVersion.cmake
        DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/MyLib)
```

``` cmake
# cmake/MyLibConfig.cmake.in
@PACKAGE_INIT@
include(CMakeFindDependencyMacro)
find_dependency(fmt)                                      # 传递依赖：使用者也会 find fmt
include("${CMAKE_CURRENT_LIST_DIR}/MyLibTargets.cmake")   # 导入 MyLib::mylib
check_required_components(MyLib)
```

安装与打包流程见 [install
规则](0059_Build_Cmake_InstallFiles.md)、[CPack](0062_Build_Cmake_cpack.md)。使用者：`find_package(MyLib 1.2
REQUIRED)` + `target_link_libraries(app PRIVATE MyLib::mylib)`。

## 编写 Find 模块（给没有 Config 的老库）

``` cmake
# cmake/FindFoo.cmake
find_path(Foo_INCLUDE_DIR foo/foo.h HINTS ${Foo_ROOT} PATH_SUFFIXES include)
find_library(Foo_LIBRARY NAMES foo HINTS ${Foo_ROOT} PATH_SUFFIXES lib)
include(FindPackageHandleStandardArgs)
find_package_handle_standard_args(Foo REQUIRED_VARS Foo_LIBRARY Foo_INCLUDE_DIR)   # 设置 Foo_FOUND
if (Foo_FOUND AND NOT TARGET Foo::Foo)
    add_library(Foo::Foo UNKNOWN IMPORTED)
    set_target_properties(Foo::Foo PROPERTIES IMPORTED_LOCATION "${Foo_LIBRARY}"
                          INTERFACE_INCLUDE_DIRECTORIES "${Foo_INCLUDE_DIR}")
endif()
mark_as_advanced(Foo_INCLUDE_DIR Foo_LIBRARY)
```

放进 `cmake/`，并 `list(APPEND CMAKE_MODULE_PATH
${PROJECT_SOURCE_DIR}/cmake)`。

## 找不到库时怎么办

| 现象                                                              | 排查                                                                                                                                                  |
| --------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Could not find a package configuration file provided by "Foo"` | 设置 `CMAKE_PREFIX_PATH` 或 `Foo_DIR`；确认安装了 `-dev`/`-devel` 包                                                                                          |
| 找到了错误的版本（系统与自己编译的并存）                                            | 调整 `CMAKE_PREFIX_PATH` 顺序，`NO_DEFAULT_PATH`                                                                                                         |
| 交叉编译时找到宿主机的库                                                    | 设置 `CMAKE_FIND_ROOT_PATH` 与 `CMAKE_FIND_ROOT_PATH_MODE_*`，见 [交叉编译](0497_Programing_Compiler_CrossCompile.md)、[工具链文件](0513_Build_Cmake_Toolchain.md) |
| 想自动下载依赖                                                         | [FetchContent](0511_Build_Cmake_FetchContent.md)，或 vcpkg/Conan 清单模式                                                                                 |
| 同一个库有多个 Find 来源                                                 | `cmake --debug-find` 看实际生效的                                                                                                                         |
| 缓存导致不更新                                                         | 删除 `build/CMakeCache.txt` 或 `-U Foo_*`                                                                                                              |

## 常见问题

1.  **`find_package` 与 `find_library` 区别**：前者找"包"（含 target
    与变量），后者只找一个库文件。
2.  **找到包但链接失败**：缺少依赖（`find_dependency`），或库的 ABI/运行库不匹配（MSVC 的
    `/MD`、`/MT`），见 [MSVC](0501_Programing_Compiler_MSVC.md)。
3.  **版本号比较**：`10.0` 允许 `10.x`（取决于 `ConfigVersion` 的 `COMPATIBILITY`）。
4.  **子项目已定义同名 target**：用 `if(NOT TARGET fmt::fmt)` 保护，或
    `find_package(... FIND_PACKAGE_ARGS)` 与 FetchContent 配合。
5.  **Qt/Protobuf
    等有特殊宏**：使用其提供的命令（`qt_add_executable`、`protobuf_generate`）。

## 相关文章

  - [target 与现代 CMake](0509_Build_Cmake_Target.md)
  - [FetchContent](0511_Build_Cmake_FetchContent.md)
  - [vcpkg](0518_Programing_Package_vcpkg.md)
  - [CMake 概览](0053_Build_Cmake.md)

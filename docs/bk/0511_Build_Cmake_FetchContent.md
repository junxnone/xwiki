-----

| Title     | Build Cmake FetchContent                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:58:14Z`                               |
| Updated @ | `2026-11-30T19:58:14Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/511) |

-----

# FetchContent

`find_package()` 要求依赖已经**安装在系统里**。**FetchContent**（CMake 3.11+）则让 CMake
在**配置阶段自动下载依赖源码**（Git
仓库、压缩包），并把它们作为**子项目**加入当前构建——不需要手动安装，不需要外部包管理器，**克隆即可构建**。适合
googletest、fmt、nlohmann\_json 等纯 CMake 的小中型依赖。依赖查找见 [find\_package 与
Config 文件](0510_Build_Cmake_FindPackage.md)。

## 基本用法

``` cmake
cmake_minimum_required(VERSION 3.24)
project(demo LANGUAGES CXX)

include(FetchContent)

FetchContent_Declare(                            # 1. 声明：从哪里获取
    fmt
    GIT_REPOSITORY https://github.com/fmtlib/fmt.git
    GIT_TAG        11.0.2                        # 固定版本（标签或提交哈希，不要用分支名）
    GIT_SHALLOW    TRUE                          # 浅克隆加速
    FIND_PACKAGE_ARGS 10.0                       # 3.24+：先尝试系统已安装的 find_package(fmt 10.0)
)
FetchContent_MakeAvailable(fmt)                  # 2. 下载（如需要）并 add_subdirectory

add_executable(app main.cpp)
target_link_libraries(app PRIVATE fmt::fmt)      # 3. 像普通 target 一样使用
```

``` mermaid
flowchart TD
    D["FetchContent_Declare 记录 名称 URL 版本"] --> M["FetchContent_MakeAvailable"]
    M --> Q{"FIND_PACKAGE_ARGS 与 系统已有?"}
    Q -->|"有 满足版本"| S["使用系统安装的包 find_package"]
    Q -->|"没有"| G["配置阶段下载源码到 build/_deps"]
    G --> A["add_subdirectory 作为子项目参与构建"]
    S --> U["target 可用 fmt 双冒号 fmt"]
    A --> U
```

图中：`Declare` 只记录，`MakeAvailable` 才执行；若设置了
`FIND_PACKAGE_ARGS`，会**优先用系统已安装的库**，没有再下载——兼顾灵活性与构建速度。下载的源码放在
`build/_deps/<名>-src`，构建产物在 `<名>-build`。

## 来源类型

``` cmake
# Git
FetchContent_Declare(googletest GIT_REPOSITORY https://github.com/google/googletest.git GIT_TAG v1.15.2)
# 压缩包（可校验哈希，更可靠、不依赖 git）
FetchContent_Declare(json
    URL https://github.com/nlohmann/json/releases/download/v3.11.3/json.tar.xz
    URL_HASH SHA256=d6c65aca6b1ed68e7a182f4757257b107ae403032760ed6ef121c9d55e81757d
    DOWNLOAD_EXTRACT_TIMESTAMP TRUE)
# 本地路径（开发时覆盖）
FetchContent_Declare(mylib SOURCE_DIR ${CMAKE_SOURCE_DIR}/third_party/mylib)
```

| 选项                          | 说明                                                                       |
| --------------------------- | ------------------------------------------------------------------------ |
| `GIT_TAG`                   | 标签或**完整 commit 哈希**（不要用 `main`，否则不可复现）                                   |
| `URL` + `URL_HASH`          | 下载压缩包并校验，**首选**（可复现、可镜像）                                                 |
| `SOURCE_SUBDIR`             | 依赖的 CMakeLists 不在根目录时指定                                                  |
| `PATCH_COMMAND` / `PATCHES` | 应用补丁                                                                     |
| `OVERRIDE_FIND_PACKAGE`     | 让后续的 `find_package(Foo)` 重定向到 FetchContent                               |
| `EXCLUDE_FROM_ALL`          | 默认不构建依赖中未被使用的 target（缩短构建）                                               |
| `SYSTEM`                    | 把依赖的头文件当系统头，**抑制其警告**，见 [警告选项](0498_Programing_Compiler_GCC_Warnings.md) |

## 配置依赖的选项

依赖通常有 `option()`，**在 `MakeAvailable` 之前**设置，避免构建不需要的内容：

``` cmake
set(JSON_BuildTests OFF CACHE INTERNAL "")          # 不构建 json 的测试
set(BUILD_SHARED_LIBS OFF)                          # 影响所有后续 add_library
set(FMT_INSTALL OFF)                                # 不把 fmt 加入安装规则
set(INSTALL_GTEST OFF CACHE BOOL "" FORCE)
set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)  # MSVC：使用动态 CRT，与项目一致，见 MSVC
FetchContent_MakeAvailable(googletest json)         # 可同时声明多个
```

## 典型：给项目添加测试

``` cmake
include(FetchContent)
FetchContent_Declare(googletest URL https://github.com/google/googletest/archive/refs/tags/v1.15.2.zip
                     URL_HASH SHA256=...)
FetchContent_MakeAvailable(googletest)

enable_testing()
add_executable(unit_tests test_main.cpp)
target_link_libraries(unit_tests PRIVATE GTest::gtest_main)
include(GoogleTest)
gtest_discover_tests(unit_tests)                    # 与 CTest 集成，见 CTest
```

测试框架见
[googletest](0232_Programing_test_googletest.md)、[Catch2](0542_Programing_test_Catch2.md)、[CTest](0547_Programing_test_CTest.md)。

## 离线与可复现构建

| 需求       | 做法                                                                 |
| -------- | ------------------------------------------------------------------ |
| 离线构建     | `-DFETCHCONTENT_FULLY_DISCONNECTED=ON`（使用已有的源码，不联网）                |
| 复用已下载源码  | `-DFETCHCONTENT_SOURCE_DIR_FMT=/path/to/fmt`（覆盖某个依赖）               |
| 多个项目共享下载 | `-DFETCHCONTENT_BASE_DIR=~/.cache/deps`                            |
| 不更新      | `-DFETCHCONTENT_UPDATES_DISCONNECTED=ON`（避免每次配置检查更新）               |
| 公司内网/代理  | 使用 `URL` 指向内部镜像；Git 走代理，见 [Git 代理](0113_Tools_Git_config_proxy.md) |
| CI 缓存    | 缓存 `build/_deps` 目录，见 [缓存依赖](0485_Tools_Github_actions_Cache.md)   |

## 与其他方式对比

| 方式                   | 优点                                                                                                         | 缺点                                     |
| -------------------- | ---------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| **FetchContent**     | 零外部工具；源码构建，选项可控；跨平台一致                                                                                      | 每个项目**重复编译**依赖；只适合 CMake 友好的依赖；配置时需要网络 |
| `find_package`（系统安装） | 快，共享                                                                                                       | 版本因机器而异，需要先安装                          |
| **vcpkg / Conan**    | 二进制缓存、版本管理、传递依赖、更大生态，见 [vcpkg](0518_Programing_Package_vcpkg.md)、[Conan](0519_Programing_Package_Conan.md) | 引入额外工具与配置                              |
| git submodule        | 版本固定在仓库内，见 [submodule](0114_Tools_Git_submodule.md)                                                        | 克隆流程更繁琐，更新要手动                          |
| `ExternalProject`    | 构建时（非配置时）下载，**与主项目隔离**（独立构建），适合非 CMake 项目                                                                  | 不能在配置阶段使用其 target                      |
| 拷贝源码（vendoring）      | 完全可控、离线                                                                                                    | 升级与许可管理负担                              |

经验：**小型依赖/测试框架用 FetchContent；大型依赖（Boost、Qt、OpenCV）用
vcpkg/Conan/系统包**，避免每次重新编译。

## 常见问题

1.  **每次配置都重新下载**：`GIT_TAG` 是分支名会每次检查；用固定标签/哈希；设置
    `FETCHCONTENT_UPDATES_DISCONNECTED`。
2.  **子项目污染我的设置**：依赖的选项/`CMAKE_CXX_STANDARD`、`BUILD_SHARED_LIBS`
    会影响，使用前设置并关闭其 tests/install。
3.  **依赖里的警告太多/我开了 `-Werror`**：使用 `SYSTEM` 或只对自己的 target 设置选项，见 [target
    与现代 CMake](0509_Build_Cmake_Target.md)。
4.  **配置阶段网络失败**：提供镜像 URL、离线模式，或改用 vcpkg 二进制缓存。
5.  **Windows/MSVC 运行库不一致**：设置 `gtest_force_shared_crt`，见
    [MSVC](0501_Programing_Compiler_MSVC.md)。
6.  **`FetchContent_Populate` 警告 CMP0169**：新版本推荐
    `FetchContent_MakeAvailable`。

## 相关文章

  - [find\_package 与 Config 文件](0510_Build_Cmake_FindPackage.md)
  - [target 与现代 CMake](0509_Build_Cmake_Target.md)
  - [vcpkg](0518_Programing_Package_vcpkg.md)
  - [CTest](0547_Programing_test_CTest.md)

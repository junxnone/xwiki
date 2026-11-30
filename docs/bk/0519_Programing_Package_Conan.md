-----

| Title     | Programing Package Conan                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T20:05:02Z`                               |
| Updated @ | `2026-11-30T20:05:02Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/519) |

-----

# Conan

**Conan** 是一个**去中心化的 C/C++ 包管理器**，核心特点是**二进制包管理**：为每种"平台 + 编译器 +
配置"的组合构建并缓存**预编译二进制**，使用者直接下载，无需重复编译。配方（recipe）是
**Python** 脚本，灵活度高，适合需要私有仓库、复杂配置、企业级管理的场景。对比
[vcpkg](0518_Programing_Package_vcpkg.md)，Conan 更强调**包的发布与版本化**，vcpkg
更强调**从源码构建 + 与 CMake 集成**。

## 核心概念

``` mermaid
flowchart LR
    C["conanfile txt 或 py 声明依赖"] --> R["Conan 客户端 解析依赖图 与 profile"]
    P["profile 编译器 版本 build_type 平台"] --> R
    R -->|"二进制匹配 package_id"| L["本地缓存 .conan2"]
    R -->|"缺失则下载"| S["远程仓库 ConanCenter 或 私有 Artifactory"]
    R -->|"无预编译则 --build=missing"| B["本地从源码构建 并缓存"]
    L --> G["生成器 CMakeDeps CMakeToolchain 生成 find_package 文件"]
```

图中：Conan 读取依赖声明和 **profile（配置）**，计算每个包的
`package_id`（由设置、选项、依赖版本哈希而成）；先查本地缓存、再查远程仓库有没有匹配的**预编译二进制**，都没有才从源码构建；最后用**生成器**把依赖信息写成
CMake 能直接使用的文件。

| 概念                | 说明                                                                     |
| ----------------- | ---------------------------------------------------------------------- |
| **recipe（配方）**    | `conanfile.py`：描述如何获取源码、构建、打包                                          |
| **package（二进制包）** | 针对特定 settings/options 构建出的产物，由 `package_id` 标识                         |
| **settings**      | `os`、`arch`、`compiler`、`compiler.version`、`build_type`（影响 ABI，参与哈希）    |
| **options**       | 库自身选项（`shared`、`fPIC`、`with_ssl`）                                      |
| **profile**       | 一组 settings/options/环境，如 `default`、`linux-gcc13-release`、`arm64-cross` |
| **remote**        | 包仓库：**ConanCenter**（官方）、JFrog Artifactory、GitLab、自建                    |
| **lockfile**      | 锁定整个依赖图的精确版本，可复现                                                       |

## 安装与初始化

``` bash
pip install conan                                 # 或 pipx install conan，见 pipx
conan --version                                   # Conan 2.x
conan profile detect --force                      # 自动检测本机编译器，生成 ~/.conan2/profiles/default
conan profile show
conan remote list                                 # conancenter
```

Python 工具安装见
[pip](0095_Programing_Python_pip.md)、[pipx](0330_Programing_Python_Tools_pipx.md)、[uv](0315_Programing_Python_Tools_uv.md)。

## 使用：conanfile.txt 与 CMake

``` ini
# conanfile.txt
[requires]
fmt/11.0.2
spdlog/1.14.1
openssl/3.3.1

[options]
spdlog/*:shared=False

[generators]
CMakeDeps
CMakeToolchain

[layout]
cmake_layout
```

``` bash
conan install . --output-folder=build --build=missing -s build_type=Release
#   下载或编译依赖，并在 build/ 生成 conan_toolchain.cmake 与 Find 配置
cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE=build/conan_toolchain.cmake -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

``` cmake
# CMakeLists.txt：标准的 find_package，见 find_package
find_package(fmt REQUIRED)
find_package(spdlog REQUIRED)
target_link_libraries(app PRIVATE fmt::fmt spdlog::spdlog)
```

CMake 一侧与 [vcpkg](0518_Programing_Package_vcpkg.md) 相同使用 `find_package`
+ 导入 target，见 [find\_package 与 Config
文件](0510_Build_Cmake_FindPackage.md)、[工具链文件](0513_Build_Cmake_Toolchain.md)；也可在
[CMakePresets](0512_Build_Cmake_Presets.md) 中使用 `conan install` 生成的预设。

## conanfile.py：更灵活

``` python
from conan import ConanFile
from conan.tools.cmake import cmake_layout, CMake

class DemoConan(ConanFile):
    name = "demo"
    version = "1.0"
    settings = "os", "compiler", "build_type", "arch"
    generators = "CMakeDeps", "CMakeToolchain"

    def requirements(self):
        self.requires("fmt/11.0.2")
        if self.settings.os == "Linux":
            self.requires("libcurl/8.8.0")

    def build_requirements(self):
        self.tool_requires("cmake/[>=3.25]")      # 构建工具依赖（宿主机运行的工具）
        self.test_requires("gtest/1.15.0")

    def layout(self):
        cmake_layout(self)

    def build(self):
        cmake = CMake(self)
        cmake.configure()
        cmake.build()

    def package(self):
        CMake(self).install()
```

## 打包并发布自己的库

``` bash
conan create . --build=missing                    # 构建并放入本地缓存（含测试包验证）
conan test test_package demo/1.0@                 # 验证使用者能否正常使用
conan upload "demo/*" -r=myremote --confirm       # 上传到远程仓库（需登录：conan remote login）
conan list "demo/*:*"                             # 列出包与二进制
conan graph info .                                # 依赖图信息
conan lock create .                               # 生成 conan.lock，锁定版本
```

## Profile 与交叉编译

``` ini
# ~/.conan2/profiles/arm64-linux  —— host profile（目标）
[settings]
os=Linux
arch=armv8
compiler=gcc
compiler.version=13
compiler.libcxx=libstdc++11
build_type=Release
[buildenv]
CC=aarch64-linux-gnu-gcc
CXX=aarch64-linux-gnu-g++
```

``` bash
conan install . -pr:h=arm64-linux -pr:b=default --build=missing     # host/build 双 profile：构建机与目标机分离
```

**build profile**（运行工具的机器）与 **host profile**（程序运行的机器）的区分正对应
[交叉编译](0497_Programing_Compiler_CrossCompile.md) 里的概念。

## 与其他方案对比

| 维度      | Conan                   | vcpkg                     | FetchContent |
| ------- | ----------------------- | ------------------------- | ------------ |
| 核心      | **二进制包**，配方为 Python     | 源码构建 + 二进制缓存，端口为 CMake/脚本 | 源码，随项目一起构建   |
| 版本管理    | 语义化版本范围、lockfile        | baseline（git 提交）+ 覆盖      | 手动固定 tag     |
| 自建仓库    | **一流支持**（Artifactory 等） | registry（Git）             | 无            |
| 多配置/ABI | `package_id` 精确区分       | triplet                   | 无            |
| 学习曲线    | 稍陡                      | 较平缓                       | 最低           |
| 生态      | ConanCenter（\>1500 个库）  | \>2500 个                  | 任意 CMake 项目  |
| 适用      | 企业、多平台、私有库、需要精细控制       | 个人/中小团队，微软生态              | 小依赖          |

## 常见问题

1.  **`ERROR: Missing binary`**：没有匹配的预编译；加 `--build=missing` 本地构建。
2.  **GCC ≥ 5 的 ABI 报错**：`compiler.libcxx=libstdc++11`，profile 检测会设置。
3.  **MSVC 运行库不一致**：`compiler.runtime=dynamic/static`，对应 `/MD` `/MT`，见
    [MSVC](0501_Programing_Compiler_MSVC.md)。
4.  **想换版本**：`conan install . --lockfile=...`，或在 `conanfile` 里改版本范围。
5.  **Conan 1.x 与 2.x**：2.x 重构了命令与生成器（`CMakeToolchain`），不再使用
    `conan_basic_setup`。
6.  **公司内网**：配置 `conan remote add` 指向 Artifactory 镜像，代理见 [Git
    代理](0113_Tools_Git_config_proxy.md)。

## 相关文章

  - [vcpkg](0518_Programing_Package_vcpkg.md)
  - [find\_package 与 Config 文件](0510_Build_Cmake_FindPackage.md)
  - [FetchContent](0511_Build_Cmake_FetchContent.md)
  - [交叉编译](0497_Programing_Compiler_CrossCompile.md)

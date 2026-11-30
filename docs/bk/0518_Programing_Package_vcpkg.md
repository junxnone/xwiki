-----

| Title     | Programing Package vcpkg                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T20:04:57Z`                               |
| Updated @ | `2026-11-30T20:04:57Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/518) |

-----

# vcpkg

**vcpkg** 是微软开源的 **C/C++
包管理器**：从源码构建第三方库（fmt、openssl、boost、opencv、grpc……数千个），并与
[CMake](0053_Build_Cmake.md)、MSBuild 无缝集成。它解决了 C++
长期的痛点——**依赖获取与构建**——并支持跨平台（Windows、Linux、macOS、Android、iOS）。与
[Conan](0519_Programing_Package_Conan.md) 是 C++ 包管理的两大主流方案。

## 安装

``` bash
git clone https://github.com/microsoft/vcpkg.git ~/vcpkg
~/vcpkg/bootstrap-vcpkg.sh -disableMetrics          # Windows：bootstrap-vcpkg.bat
export VCPKG_ROOT=~/vcpkg
export PATH=$VCPKG_ROOT:$PATH
vcpkg version
```

vcpkg 本身是一个 **Git 仓库**（里面是各库的"端口 port"配方），更新依赖就是 `git pull` 该仓库，见 [Git
概览](0111_Tools_Git.md)。

## 两种使用模式

| 模式                     | 命令                        | 说明                                             |
| ---------------------- | ------------------------- | ---------------------------------------------- |
| **经典模式**               | `vcpkg install fmt`       | 全局安装到 `$VCPKG_ROOT/installed`，所有项目共享；简单，但版本不隔离 |
| **清单（manifest）模式**（推荐） | 项目里放 `vcpkg.json`，构建时自动安装 | **每个项目独立依赖**、版本可锁定，可复现                         |

``` bash
vcpkg search spdlog
vcpkg install fmt spdlog:x64-linux            # 经典模式，指定 triplet
vcpkg list
vcpkg remove fmt
vcpkg update ; vcpkg upgrade --no-dry-run
vcpkg integrate install                       # Visual Studio / MSBuild 集成（Windows）
```

## 清单模式 + CMake

``` json
{
  "name": "demo",
  "version": "1.0.0",
  "dependencies": [
    "fmt",
    { "name": "boost-asio", "version>=": "1.84.0" },
    { "name": "openssl", "platform": "!windows" },
    { "name": "opencv", "default-features": false, "features": ["jpeg", "png"] }
  ],
  "overrides": [ { "name": "fmt", "version": "10.2.1" } ],
  "builtin-baseline": "a1b2c3d4e5f6..."
}
```

``` bash
cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE=$VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake
# 配置阶段自动执行 vcpkg install，把依赖装到 build/vcpkg_installed
cmake --build build
```

``` cmake
# CMakeLists.txt：像普通 find_package 一样使用，见 find_package
find_package(fmt CONFIG REQUIRED)
find_package(OpenSSL REQUIRED)
target_link_libraries(app PRIVATE fmt::fmt OpenSSL::SSL)
```

`vcpkg install` 完成后会在输出里提示每个库应如何 `find_package`。工具链文件的设置通过
[CMakePresets](0512_Build_Cmake_Presets.md)、[工具链文件](0513_Build_Cmake_Toolchain.md)
固化，`find_package` 细节见 [find\_package 与 Config
文件](0510_Build_Cmake_FindPackage.md)。

| 清单字段                       | 作用                                                       |
| -------------------------- | -------------------------------------------------------- |
| `dependencies`             | 依赖列表：字符串，或带 `version>=`、`features`、`platform`、`host` 的对象 |
| **`builtin-baseline`**     | 固定到 vcpkg 仓库的某个提交（**所有未指定版本的库采用该提交时的版本**），保证可复现          |
| `overrides`                | 强制指定某依赖版本                                                |
| `features`                 | 本项目的可选功能，对应可选依赖                                          |
| `vcpkg-configuration.json` | 自定义注册表（私有包源）、overlay ports                               |

## Triplet（三元组）

决定**目标平台与链接方式**：

| triplet                             | 含义                        |
| ----------------------------------- | ------------------------- |
| `x64-windows`                       | Windows 64 位，动态库 + 动态 CRT |
| `x64-windows-static`                | 静态库 + 静态 CRT（`/MT`）       |
| `x64-windows-static-md`             | 静态库 + 动态 CRT（`/MD`）       |
| `x64-linux` / `arm64-linux`         | Linux；默认静态库               |
| `x64-osx` / `arm64-osx`             | macOS                     |
| `arm64-android`、`wasm32-emscripten` | 移动与 WebAssembly           |

``` bash
cmake ... -DVCPKG_TARGET_TRIPLET=x64-windows-static-md -DCMAKE_MSVC_RUNTIME_LIBRARY="MultiThreaded$<$<CONFIG:Debug>:Debug>DLL"
```

**依赖库的运行库设置必须与项目一致**，否则出现 MSVC 链接错误 LNK2038，见
[MSVC](0501_Programing_Compiler_MSVC.md)。自定义 triplet（`triplets/`
目录）可设置编译器、优化选项，用于[交叉编译](0497_Programing_Compiler_CrossCompile.md)。

## 二进制缓存

从源码构建大库（Boost、OpenCV）很慢，vcpkg 通过**二进制缓存**避免重复编译：

``` bash
export VCPKG_DEFAULT_BINARY_CACHE=~/.cache/vcpkg                 # 本地缓存目录（默认已启用）
export VCPKG_BINARY_SOURCES="clear;files,/mnt/share/vcpkg,readwrite;x-gha,readwrite"   # 文件共享、GitHub Actions 缓存
# 其他后端：nuget（GitHub Packages/Azure Artifacts）、http、s3、gcs
```

缓存 key 由"端口版本 + 依赖 + 编译器 + triplet + 选项"的哈希决定。CI 中使用见
[缓存依赖](0485_Tools_Github_actions_Cache.md)；编译层的缓存是 [ccache
加速](0517_Build_ccache.md)。

## 与其他方案对比

| 方案                                               | 特点                                                                         |
| ------------------------------------------------ | -------------------------------------------------------------------------- |
| **vcpkg**                                        | 微软出品，**源码构建 + 二进制缓存**，与 CMake/MSBuild 集成佳，库数量多（\>2500），版本管理基于 git baseline |
| [Conan](0519_Programing_Package_Conan.md)        | 去中心化、**二进制包管理**，灵活的 profile、自定义包与私有仓库，配方为 Python                           |
| [FetchContent](0511_Build_Cmake_FetchContent.md) | 配置时下载源码、随项目构建；适合小依赖，无二进制缓存                                                 |
| 系统包管理（apt/dnf/brew）                              | 快、共享，版本由发行版决定，见 [系统包管理 apt](0520_Programing_Package_apt.md)                |
| Hunter、CPM.cmake                                 | 其他 CMake 依赖方案                                                              |
| Bazel Central Registry                           | 见 [Bazel](0515_Build_Bazel.md)                                             |

## 常见问题

1.  **首次配置很慢**：从源码编译依赖；启用二进制缓存。
2.  **找不到某个包或版本**：`vcpkg search`；更新 vcpkg 仓库 `git pull`；基线版本不含该版本。
3.  **MSVC 运行库冲突**：triplet 与 `CMAKE_MSVC_RUNTIME_LIBRARY` 对齐。
4.  **Linux 上缺系统依赖**：vcpkg 会提示需要 `apt install` 的工具（如
    `pkg-config`、`autoconf`）。
5.  **Visual Studio 中使用**：`vcpkg integrate install` 或 CMake
    项目指定工具链文件；`vcpkg.json` 自动识别。
6.  **想用公司私有库**：自建**注册表（registry）**（Git 仓库）或 overlay ports。
7.  **代理环境**：设置 `HTTP_PROXY/HTTPS_PROXY`，见 [Git
    代理](0113_Tools_Git_config_proxy.md)。

## 相关文章

  - [Conan](0519_Programing_Package_Conan.md)
  - [find\_package 与 Config 文件](0510_Build_Cmake_FindPackage.md)
  - [工具链文件](0513_Build_Cmake_Toolchain.md)
  - [CMake 概览](0053_Build_Cmake.md)

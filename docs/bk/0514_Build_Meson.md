-----

| Title     | Build Meson                                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T20:04:34Z`                               |
| Updated @ | `2026-11-30T20:04:34Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/514) |

-----

# Meson

**Meson** 是一个注重**易用与速度**的现代构建系统：用**简洁的、非图灵完备的
DSL**（`meson.build`）描述项目，默认生成
[Ninja](0508_Build_Ninja.md) 构建文件。GNOME、GStreamer、Mesa、systemd、X.org
等大型开源项目已从 Autotools 迁移到 Meson。相比
[CMake](0053_Build_Cmake.md)，它的语法更统一、更不易写错，内置了测试、依赖查找、交叉编译、子项目（wrap）等功能。

## 安装与基本流程

``` bash
pip install meson ninja                  # 或 apt install meson ninja-build
meson --version

meson setup build                        # 配置：创建构建目录 build/（源码目录保持干净）
meson setup build --buildtype=release -Db_lto=true -Dprefix=/usr/local
meson compile -C build                   # 构建（等价 ninja -C build）
meson test -C build                      # 运行测试
meson install -C build --destdir /tmp/stage     # 安装
meson configure build                    # 查看/修改所有选项
meson configure build -Dwarning_level=3 -Dwerror=true
meson introspect build --targets | jq .  # 机器可读的项目信息
```

``` mermaid
flowchart LR
    A["meson.build 与 meson.options"] -->|"meson setup"| B["build/build.ninja 与 compile_commands.json"]
    B -->|"meson compile 即 ninja"| C["目标文件 可执行 库"]
    C -->|"meson test"| D["测试结果"]
    C -->|"meson install"| E["安装到 prefix"]
```

图中：Meson 只负责**配置**（读 `meson.build`、检测依赖、生成 Ninja 文件），实际构建由 Ninja
完成，因此速度与 CMake+Ninja 相当，并自动生成 `compile_commands.json` 供
[clangd 与 LSP](0494_Tools_clangd.md) 使用。

## meson.build 示例

``` meson
project('demo', 'cpp',
  version : '1.0.0',
  default_options : ['cpp_std=c++20', 'warning_level=3', 'buildtype=debugoptimized'])

fmt_dep = dependency('fmt', version : '>=10', fallback : ['fmt', 'fmt_dep'])   # 找不到则用子项目
threads = dependency('threads')

core_lib = static_library('core', 'src/core.cpp',
  include_directories : include_directories('include'),
  dependencies : [fmt_dep])

core_dep = declare_dependency(link_with : core_lib,
  include_directories : include_directories('include'))            # 对外暴露的依赖（相当于 CMake 的 PUBLIC 使用要求）

exe = executable('app', 'src/main.cpp',
  dependencies : [core_dep, threads],
  install : true)

test_exe = executable('unit', 'tests/unit.cpp', dependencies : [core_dep])
test('unit tests', test_exe, timeout : 60)
```

| 函数                                                                     | 作用                                                                        |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `project()`                                                            | 项目名、语言、版本、默认选项                                                            |
| `executable()` / `static_library()` / `shared_library()` / `library()` | 创建目标                                                                      |
| `dependency('name')`                                                   | 通过 **pkg-config**、CMake 或内置查找器找依赖，见 [pkg-config](0064_Build_pkgconfig.md) |
| `declare_dependency()`                                                 | 打包"链接 + 头文件目录 + 编译参数"，供上游使用                                               |
| `include_directories()`                                                | 头文件目录                                                                     |
| `test()` / `benchmark()`                                               | 声明测试                                                                      |
| `install_headers()` / `install_data()`                                 | 安装文件                                                                      |
| `configure_file()`                                                     | 生成 `config.h`                                                             |
| `custom_target()` / `generator()`                                      | 自定义命令                                                                     |
| `subdir('x')`                                                          | 进入子目录                                                                     |

## 选项

``` meson
# meson.options（旧版 meson_options.txt）
option('tests', type : 'boolean', value : true, description : '构建测试')
option('backend', type : 'combo', choices : ['gl', 'vulkan'], value : 'gl')
option('threads', type : 'integer', min : 1, max : 64, value : 4)
```

``` bash
meson setup build -Dtests=false -Dbackend=vulkan
meson configure build -Dthreads=8
```

内置选项：`buildtype`（plain/debug/debugoptimized/release/minsize，见
[优化选项](0499_Programing_Compiler_GCC_Optimize.md)）、`warning_level`（0–3，见
[警告选项](0498_Programing_Compiler_GCC_Warnings.md)）、`werror`、`b_sanitize=address,undefined`（见
[AddressSanitizer](0538_Programing_Debug_ASan.md)）、`b_lto`、`b_coverage`（见
[测试覆盖率](0545_Programing_test_Coverage.md)）、`default_library`、`prefix`。

## 子项目与 wrap

``` meson
# 依赖找不到时自动下载构建
fmt_dep = dependency('fmt', fallback : ['fmt', 'fmt_dep'])
```

``` ini
# subprojects/fmt.wrap
[wrap-file]
directory = fmt-11.0.2
source_url = https://github.com/fmtlib/fmt/archive/11.0.2.tar.gz
source_hash = ...
[provide]
fmt = fmt_dep
```

``` bash
meson wrap install fmt                 # 从 WrapDB 获取 wrap 文件
meson wrap update                      # 更新
```

**WrapDB** 收录了数百个库的 Meson 构建配方，类似 CMake 的
[FetchContent](0511_Build_Cmake_FetchContent.md)，但带有统一的 Meson 构建文件。

## 交叉编译

``` ini
# arm64.ini（cross file）
[binaries]
c = 'aarch64-linux-gnu-gcc'
cpp = 'aarch64-linux-gnu-g++'
ar = 'aarch64-linux-gnu-ar'
strip = 'aarch64-linux-gnu-strip'
pkgconfig = 'aarch64-linux-gnu-pkg-config'
exe_wrapper = 'qemu-aarch64'           # 运行目标程序的包装器
[host_machine]
system = 'linux'
cpu_family = 'aarch64'
cpu = 'cortex-a72'
endian = 'little'
```

``` bash
meson setup build-arm --cross-file arm64.ini
```

比 CMake 的 [工具链文件](0513_Build_Cmake_Toolchain.md) 更声明式；概念见
[交叉编译](0497_Programing_Compiler_CrossCompile.md)。

## 与 CMake、Make 对比

| 维度   | Meson                               | CMake                                    | Make/Autotools |
| ---- | ----------------------------------- | ---------------------------------------- | -------------- |
| 语言   | 受限 DSL，无循环函数定义（有 `foreach`），易读      | 完整脚本语言，灵活但易乱                             | Makefile / m4  |
| 后端   | Ninja（也可生成 VS/Xcode）                | Make/Ninja/VS/Xcode                      | Make           |
| 生态   | 开源 Linux 栈（GNOME、Mesa）强；商业 C++ 库少   | **最广**（几乎所有 C++ 库提供 CMake 支持）            | 传统             |
| 依赖管理 | pkg-config + wrap                   | find\_package + FetchContent/vcpkg/Conan | pkg-config     |
| 速度   | 配置快                                 | 配置较慢（大项目）                                | —              |
| 学习曲线 | 低                                   | 中高                                       | 高              |
| 适用   | 新的 C/C++/Rust/Vala 项目、想摆脱 Autotools | 需要广泛兼容的 C++ 项目                           | 老项目维护          |

## 常见问题

1.  **CMake 项目的依赖怎么用**：Meson 可通过 `dependency('Foo', method : 'cmake')`
    调用 CMake 的 `find_package`。
2.  **修改 `meson.build` 后需要重配置吗**：`ninja` 会自动重新运行配置。
3.  **选项修改不生效**：用 `meson configure` 或 `--reconfigure`/`--wipe`。
4.  **Windows/MSVC**：在 "Developer PowerShell" 中运行，或 `--backend=vs`，见
    [MSVC](0501_Programing_Compiler_MSVC.md)。
5.  **想看实际编译命令**：`meson compile -v`，或 `ninja -v`。
6.  **调试构建问题**：`build/meson-logs/meson-log.txt`。

## 相关文章

  - [Ninja](0508_Build_Ninja.md)
  - [CMake 概览](0053_Build_Cmake.md)
  - [FetchContent](0511_Build_Cmake_FetchContent.md)
  - [构建工具概览](0190_Build.md)

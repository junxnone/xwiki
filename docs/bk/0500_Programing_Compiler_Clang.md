-----

| Title     | Programing Compiler Clang                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:50:58Z`                               |
| Updated @ | `2026-11-30T19:50:58Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/500) |

-----

# Clang

**Clang** 是 LLVM 项目的 **C/C++/Objective-C 编译器前端**，与 LLVM
优化器和后端组合成完整的编译器（命令
`clang`/`clang++`）。它以**清晰的错误信息、快速编译、模块化的库设计**著称，并带来一整套周边工具：`clang-format`、`clang-tidy`、`clangd`、Sanitizer。LLVM
整体见 [LLVM](0227_Programing_Compiler_LLVM.md)，架构见 [前端 优化器
后端](0496_Programing_Compiler_Architecture.md)。

## 基本使用

``` bash
clang --version
clang hello.c -o hello                    # 选项与 gcc 基本兼容
clang++ -std=c++20 -O2 -Wall -Wextra main.cpp -o app
clang -S -emit-llvm hello.c -o hello.ll   # 输出 LLVM IR
clang -c -emit-llvm hello.c -o hello.bc   # 位码
clang --target=aarch64-linux-gnu --sysroot=/opt/sysroot hello.c -o hello_arm64   # 一个二进制多目标，见 交叉编译
clang -fuse-ld=lld -flto=thin a.c b.c     # 使用 lld 链接器与 ThinLTO，见 链接器
```

Clang 与 GCC 命令行**高度兼容**：多数项目只需设置 `CC=clang CXX=clang++` 即可切换；CMake 中
`-DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++`，见 [CMake
概览](0053_Build_Cmake.md)。

## 与 GCC 的主要区别

| 方面    | Clang                                                                   | GCC        |
| ----- | ----------------------------------------------------------------------- | ---------- |
| 诊断信息  | 精确指出列位置、带 `^~~~` 标记与 **fix-it** 建议                                      | 近年大幅改善，仍略逊 |
| 编译速度  | 通常更快、内存占用更低                                                             | 略慢，但优化有时更强 |
| 许可    | Apache 2.0 + LLVM 例外                                                    | GPL        |
| 工具生态  | clangd、clang-tidy、clang-format、Sanitizer、LibTooling 一体                  | 工具相对分散     |
| 默认标准库 | Linux 上用 libstdc++，也可用 **libc++**（`-stdlib=libc++`）                     | libstdc++  |
| 平台    | macOS/iOS 官方编译器、Android NDK、Windows（`clang-cl`）                         | Linux 传统   |
| 扩展    | 兼容大多数 GNU 扩展；个别 GCC 特性（嵌套函数、部分 `-m` 选项）不支持                              | —          |
| 警告    | `-Weverything` 可启用全部，见 [警告选项](0498_Programing_Compiler_GCC_Warnings.md) | 选项多但无总开关   |

``` text
$ clang -c bad.c
bad.c:3:12: error: use of undeclared identifier 'cnt'; did you mean 'count'?
    return cnt + 1;
           ^~~
           count
```

上例的 `did you mean` 与插入符标记是 Clang 诊断的特色。

## 周边工具

``` mermaid
flowchart TD
    L["libclang 与 LibTooling 编译器前端库"] --> F["clang-format 代码格式化"]
    L --> T["clang-tidy 静态分析与现代化"]
    L --> D["clangd 语言服务器 LSP"]
    L --> A["clang static analyzer scan-build"]
    C["Clang 编译器 + compiler-rt"] --> S["Sanitizers ASan UBSan TSan MSan"]
    C --> P["PGO 覆盖率 libFuzzer"]
```

图中：所有工具共享**同一个前端库**，所以它们对代码的理解和编译器一致——补全、检查、格式化的结果与真实编译相符。

| 工具                                      | 用途                    | 文章                                                                                                                                                              |
| --------------------------------------- | --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `clang-format`                          | 按 `.clang-format` 格式化 | [clang-format](0551_Programing_Format_clangformat.md)                                                                                                           |
| `clang-tidy`                            | 静态检查、现代化重构、命名规范       | [clang-tidy](0548_Programing_Lint_clangtidy.md)                                                                                                                 |
| `clangd`                                | 编辑器智能补全、跳转            | [clangd 与 LSP](0494_Tools_clangd.md)                                                                                                                            |
| `scan-build` / `--analyze`              | 静态分析器（路径敏感）           | —                                                                                                                                                               |
| **Sanitizers**                          | 运行时检查                 | [AddressSanitizer](0538_Programing_Debug_ASan.md)、[UndefinedBehaviorSanitizer](0539_Programing_Debug_UBSan.md)、[ThreadSanitizer](0540_Programing_Debug_TSan.md) |
| `libFuzzer`                             | 覆盖率引导的模糊测试            | `-fsanitize=fuzzer`                                                                                                                                             |
| `llvm-cov`/`llvm-profdata`              | 源码级覆盖率、PGO            | [测试覆盖率](0545_Programing_test_Coverage.md)                                                                                                                       |
| `lld` / `lldb`                          | 链接器 / 调试器             | [链接器 ld lld](0503_Programing_Compiler_Linker.md)、[LLDB](0534_Programing_Debug_LLDB.md)                                                                          |
| `llvm-objdump`/`llvm-nm`/`llvm-readelf` | 二进制工具                 | [库查看工具](0011_Programing_Library_Tools.md)                                                                                                                       |

## 常用选项速查

``` bash
clang -O2 -g -Wall -Wextra -Wpedantic main.c            # 与 gcc 相同
clang -Weverything -Wno-padded -Wno-c++98-compat main.cpp     # 全部警告再反选
clang -fsanitize=address,undefined -fno-omit-frame-pointer -g main.c    # sanitizer
clang -fcolor-diagnostics -fdiagnostics-show-option     # 彩色诊断与开关名
clang -ftime-trace main.cpp                              # 生成编译耗时火焰图 JSON，用 chrome://tracing 查看
clang -### main.c                                        # 显示实际调用的子命令，不执行
clang -E -dM - < /dev/null | sort                        # 预定义宏
clang -print-targets ; clang -print-supported-cpus
clang -Xclang -ast-dump -fsyntax-only a.cpp              # AST，见 前端 优化器 后端
clang -march=native -O3 -flto=thin ...                   # 优化，见 优化选项
```

`-ftime-trace` 是排查"为什么编译这么慢"的利器（哪个头文件/模板实例化最耗时）。

## 在 Windows 上

| 方式                                   | 说明                                                                                                                                                                       |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **clang-cl**                         | 兼容 MSVC 命令行（`/O2 /W4`）的驱动，使用 MSVC 的 STL 与 SDK，Visual Studio 可选（"C++ Clang tools"），见 [Visual Studio](0144_Tools_VisualStudio.md)、[MSVC](0501_Programing_Compiler_MSVC.md) |
| `clang`（GNU 风格）+ MinGW               | 用 MinGW-w64 运行时，见 [MinGW](0502_Programing_Compiler_MinGW.md)                                                                                                             |
| LLVM 官方安装包 / MSYS2 `mingw-w64-clang` | 获取 clang、lld、clangd                                                                                                                                                      |

## 安装

``` bash
sudo apt install clang clang-tidy clang-format clangd lld lldb     # Ubuntu；指定版本 clang-18
sudo update-alternatives --install /usr/bin/clang clang /usr/bin/clang-18 100    # 多版本管理
brew install llvm                      # macOS（注意 Apple 自带 clang 是另一个构建）
winget install LLVM.LLVM               # Windows
clang --version                        # Ubuntu clang version 18.1.3 Target: x86_64-pc-linux-gnu
```

## 常见问题

1.  **`clang: error: unsupported option '-mno-xxx'`**：GCC 专有选项（内核等项目），见
    [clangd 与 LSP](0494_Tools_clangd.md) 中 `CompileFlags.Remove` 或
    `LLVM=1` 构建内核。
2.  **找不到 `<iostream>`/libstdc++ 头文件**：未装对应 `libstdc++-dev`；Windows 下找不到
    SDK。
3.  **链接 libc++ 报错**：`-stdlib=libc++` 编译与链接两端要一致，并安装
    `libc++-dev`、`libc++abi-dev`。
4.  **macOS 的 clang 缺少 OpenMP/LLVM 工具**：安装 Homebrew 的 `llvm`，设置 PATH。
5.  **GCC 编译通过 Clang
    失败（或相反）**：常见于不规范代码、未定义行为、模板两阶段查找差异；两边都通过更能保证可移植性，可同时放进
    [矩阵构建](0484_Tools_Github_actions_Matrix.md)。
6.  **ABI 兼容**：Clang 与 GCC 在 Linux 上使用同一 Itanium C++ ABI，可混合链接（libstdc++
    前提）。

## 相关文章

  - [LLVM](0227_Programing_Compiler_LLVM.md)
  - [前端 优化器 后端](0496_Programing_Compiler_Architecture.md)
  - [clangd 与 LSP](0494_Tools_clangd.md)
  - [警告选项 -Wall -Wextra](0498_Programing_Compiler_GCC_Warnings.md)

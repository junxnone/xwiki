-----

| Title     | Programing Compiler MinGW                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:51:10Z`                               |
| Updated @ | `2026-11-30T19:51:10Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/502) |

-----

# MinGW

**MinGW（Minimalist GNU for Windows）**把 **GCC 工具链移植到 Windows**，生成**原生
Windows 可执行文件**（不依赖 Cygwin 的 POSIX 层）。当前主流是 **MinGW-w64**（支持 32/64 位、新的
Windows API 与 C++ 标准）。它让你在 Windows 上用熟悉的 `gcc`、`make`、`gdb` 开发，也常用于**在
Linux 上交叉编译 Windows 程序**。MSVC 方案见
[MSVC](0501_Programing_Compiler_MSVC.md)。

## MinGW 在 Windows 工具链中的位置

``` mermaid
flowchart TD
    A["Windows 上的 C/C++ 编译选择"] --> B["MSVC cl 微软 原生 ABI"]
    A --> C["MinGW-w64 GCC 或 Clang 原生 Windows 程序 GNU 风格"]
    A --> D["Cygwin POSIX 兼容层 依赖 cygwin1.dll"]
    A --> E["WSL 真 Linux 内核 运行 Linux 程序"]
    C --> F["生成 exe 直接调用 Windows API msvcrt 或 ucrt"]
```

图中：**MinGW-w64** 生成的是**原生 Windows 程序**（调用 Win32 API）；**Cygwin** 通过兼容 DLL
模拟 POSIX（程序依赖 `cygwin1.dll`）；**WSL** 是真正的 Linux 环境。三者不是同一概念：要在 Windows
上发布原生 exe 用 MSVC 或 MinGW；要运行 Linux 程序用 WSL，见
[WSL](https://junxnone.github.io/linux/#/0195_Linux_Install_WSL)。

| 方案            | 产物                   | 是否依赖运行时                                     | 典型用途             |
| ------------- | -------------------- | ------------------------------------------- | ---------------- |
| **MSVC**      | Windows 原生（MSVC ABI） | VC++ 运行库                                    | 官方首选，与微软库兼容最好    |
| **MinGW-w64** | Windows 原生（GNU ABI）  | 系统 CRT（msvcrt/ucrt）+ 可静态链接 libgcc/libstdc++ | 开源跨平台项目、GNU 构建系统 |
| Cygwin        | POSIX 程序             | `cygwin1.dll`                               | 移植 Unix 软件       |
| WSL           | Linux ELF            | 无（真内核）                                      | 开发与运行 Linux 软件   |

## 安装

最简单的是 **MSYS2**（提供 pacman 包管理器与多个环境）：

``` bash
# 1. 安装 MSYS2（https://www.msys2.org/），打开 "MSYS2 UCRT64" 终端
pacman -Syu                                   # 更新
pacman -S mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-gdb mingw-w64-ucrt-x86_64-cmake mingw-w64-ucrt-x86_64-ninja make
gcc --version                                 # x86_64-w64-mingw32 ... ucrt
which gcc                                     # /ucrt64/bin/gcc
```

| MSYS2 环境   | 前缀         | 说明                                                                      |
| ---------- | ---------- | ----------------------------------------------------------------------- |
| **UCRT64** | `/ucrt64`  | 现代 UCRT 运行库（Windows 10+ 自带），**推荐**                                      |
| MINGW64    | `/mingw64` | 旧 msvcrt 运行库                                                            |
| CLANG64    | `/clang64` | 使用 LLVM/clang 与 libc++/lld，见 [Clang](0500_Programing_Compiler_Clang.md) |
| MSYS       | `/usr`     | POSIX 层（用于 pacman、构建 MSYS 软件，**不要用它编译发布程序**）                            |

其他获取方式：**winlibs**（独立压缩包，解压即用）、**w64devkit**、Chocolatey/Scoop（见 [Scoop 与
Chocolatey](0524_Programing_Package_Scoop.md)）、[winget](0523_Programing_Package_winget.md)
`winget install MSYS2.MSYS2`、Linux 发行版仓库（`apt install mingw-w64`
用于交叉编译）。把 `C:\msys64\ucrt64\bin` 加入 PATH
后，PowerShell/cmd 也能直接使用 `gcc`。

## 基本使用

``` bash
gcc hello.c -o hello.exe                     # 原生 Windows 可执行文件
g++ -std=c++20 -O2 main.cpp -o app.exe
gcc -shared -o foo.dll foo.c -Wl,--out-implib,libfoo.dll.a      # 生成 DLL 与导入库
gcc main.c -L. -lfoo -o app.exe              # 链接 DLL（通过导入库）
ldd app.exe                                  # 查看依赖 DLL（MSYS2 提供）；或 objdump -p app.exe | grep 'DLL Name'
gcc -static main.c -o app_static.exe         # 静态链接运行库，单文件分发
gcc -mwindows gui.c -o gui.exe               # 子系统 GUI，不弹控制台
windres app.rc -o app_res.o                  # 编译 Windows 资源（图标、版本信息）
gdb app.exe                                  # 调试，见 GDB 断点
```

文件类型对应：`.dll`（动态库）、`.dll.a` 或 `.a`（导入库/静态库）、`.exe`；GCC 编译选项通用，见 [GCC
常用选项](0155_Programing_Compiler_GCC_UseCase.md)、[警告选项](0498_Programing_Compiler_GCC_Warnings.md)、[优化选项](0499_Programing_Compiler_GCC_Optimize.md)。

## 分发时的 DLL 问题

MinGW 程序在**没有安装 MSYS2 的电脑**上运行时，可能提示缺少
`libgcc_s_seh-1.dll`、`libstdc++-6.dll`、`libwinpthread-1.dll`：

| 解决          | 方法                                                                                                  |
| ----------- | --------------------------------------------------------------------------------------------------- |
| **静态链接运行库** | `-static` 或只静态 GCC 运行库 `-static-libgcc -static-libstdc++`；`-Wl,-Bstatic -lwinpthread -Wl,-Bdynamic` |
| 随程序带上 DLL   | 从 `C:\msys64\ucrt64\bin` 复制所需 DLL 到 exe 同目录                                                         |
| 自动收集        | 用 ldd 列出依赖后筛选非系统 DLL 批量复制                                                                           |
| 使用 UCRT     | UCRT 环境在 Win10+ 无需额外 CRT                                                                            |

查看依赖：`objdump -p app.exe | grep "DLL Name"`，或 Windows 下 `dumpbin
/dependents`，见 [Windows 查看依赖库](0279_Windows_CallLib.md)、[库查看工具 nm
objdump dumpbin](0011_Programing_Library_Tools.md)。

## 在 Linux 上交叉编译 Windows 程序

``` bash
sudo apt install mingw-w64
x86_64-w64-mingw32-gcc hello.c -o hello.exe              # 64 位 Windows
i686-w64-mingw32-gcc hello.c -o hello32.exe              # 32 位
file hello.exe                                           # PE32+ executable (console) x86-64, for MS Windows
wine hello.exe                                           # 用 Wine 在 Linux 上测试运行
# CMake 工具链文件
#   set(CMAKE_SYSTEM_NAME Windows) set(CMAKE_C_COMPILER x86_64-w64-mingw32-gcc) set(CMAKE_RC_COMPILER x86_64-w64-mingw32-windres)
```

这是在 Linux CI 里**为 Windows 出包**最便捷的方式，原理见
[交叉编译](0497_Programing_Compiler_CrossCompile.md)、[工具链文件](0513_Build_Cmake_Toolchain.md)。

## 与 CMake

``` bash
cmake -S . -B build -G "MinGW Makefiles"                 # 或 -G Ninja，在 MSYS2 终端中
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

Windows 上生成器的选择见 [Generators](0156_Build_Cmake_Generators.md)、[CMake on
Windows](0061_Build_Cmake_Windows.md)。Make 可以用 MSYS2 提供的 `make`，或
`mingw32-make`，见 [Make](0063_Build_Make.md)。

## 与 MSVC 的 ABI 差异

| 方面                | MinGW                                    | MSVC            |
| ----------------- | ---------------------------------------- | --------------- |
| C++ ABI           | **Itanium ABI**（与 GCC/Linux 相同）          | MSVC ABI        |
| C++ 对象/库          | **不能与 MSVC 编译的 C++ 库混用**（名字改编、异常、STL 不同） | —               |
| C 接口库             | 可以通过纯 C 接口或 DLL 导出 C 函数互通                | —               |
| 运行库               | msvcrt/ucrt + libstdc++                  | MSVCP/vcruntime |
| 调试符号              | DWARF（gdb）；PDB 支持有限                      | PDB（WinDbg/VS）  |
| 对 Windows SDK 新特性 | 头文件略滞后（COM、WinRT 受限）                     | 完整              |

**重要：不要把 MinGW 编译的 C++ 库与 MSVC 项目混用**；跨编译器用 **C 接口**（`extern "C"`）。

## 常见问题

1.  **`gcc` 不是内部命令**：PATH 未包含 `ucrt64\bin`；MSYS2 终端与系统终端 PATH 不同。
2.  **运行 exe 弹窗缺 DLL**：见上文分发。
3.  **路径问题**：MSYS2 的 `/c/Users/...` 与 Windows 的 `C:\Users\...` 互转用
    `cygpath -w`。
4.  **链接 MSVC 编译的 `.lib`**：C++ 库不兼容，C 库可行（需导入库格式转换）。
5.  **编译很慢**：杀毒软件扫描；排除 MSYS2 目录。
6.  **调试**：`gdb` 或 VS Code + MinGW 调试配置，见 [GDB
    断点](0528_Programing_Debug_GDB_Breakpoint.md)、[VS Code
    调试配置](0537_Programing_Debug_VSCode.md)。

## 相关文章

  - [MSVC cl](0501_Programing_Compiler_MSVC.md)
  - [交叉编译](0497_Programing_Compiler_CrossCompile.md)
  - [GCC](0159_Programing_Compiler_GCC.md)
  - [CMake on Windows](0061_Build_Cmake_Windows.md)

-----

| Title     | Programing Compiler MSVC                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:51:03Z`                               |
| Updated @ | `2026-11-30T19:51:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/501) |

-----

# MSVC cl

**MSVC（Microsoft Visual C++）**是 Windows 平台的**官方 C/C++ 编译器**，命令行为
`cl.exe`，链接器 `link.exe`，随 [Visual Studio](0144_Tools_VisualStudio.md) 或
**Build Tools for Visual Studio** 提供。绝大多数 Windows 原生软件、驱动、DirectX
游戏使用它构建。它的命令行风格（`/` 开头选项）与 GCC/Clang 不同，使用前要先设置**开发者环境**。

## 获取与环境

``` text
1. 安装 Visual Studio（Community 免费）或 "Build Tools for Visual Studio"（仅命令行构建工具）
   工作负载：使用 C++ 的桌面开发（含 MSVC 工具集、Windows SDK、CMake、Ninja）
2. 打开 "x64 Native Tools Command Prompt for VS 2022"（设置好 PATH/INCLUDE/LIB）
   或在任何终端中运行：
   "C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvars64.bat"
   PowerShell：& "...\Common7\Tools\Launch-VsDevShell.ps1" -Arch amd64
```

``` bat
cl                       :: 显示版本，如 Microsoft (R) C/C++ Optimizing Compiler Version 19.40 for x64
where cl link lib nmake
echo %INCLUDE%           :: 头文件搜索路径（vcvars 设置）
echo %LIB%
```

**为什么需要 vcvars**：MSVC 不使用固定安装路径，靠环境变量 `INCLUDE`、`LIB`、`PATH` 找到编译器、标准库与
Windows SDK；不先设置就会出现 `cl 不是内部命令` 或 `Cannot open include file:
'stdio.h'`。

## 基本用法

``` bat
cl hello.c                           :: 编译并链接，生成 hello.exe
cl /EHsc /std:c++20 /O2 /W4 main.cpp util.cpp /Fe:app.exe
cl /c main.cpp                       :: 只编译，生成 main.obj
link main.obj util.obj /OUT:app.exe  :: 链接
lib /OUT:foo.lib a.obj b.obj         :: 创建静态库
cl /LD foo.cpp /Fe:foo.dll           :: 生成 DLL
cl /?                                :: 帮助
```

编译阶段与文件类型（`.obj`、`.lib`、`.dll`、`.pdb`）对应 [预处理 编译 汇编
链接](0495_Programing_Compiler_Stages.md) 的概念；静态库与动态库见
[动态库与静态库](0010_Programing_Library.md)，Windows 查看依赖见
[Windows 查看依赖库](0279_Windows_CallLib.md)。

## GCC/Clang 与 MSVC 选项对照

| 目的    | GCC / Clang             | MSVC                                                                                        |
| ----- | ----------------------- | ------------------------------------------------------------------------------------------- |
| 输出文件名 | `-o app`                | `/Fe:app.exe`（可执行）、`/Fo:`（obj）                                                              |
| 只编译   | `-c`                    | `/c`                                                                                        |
| 优化    | `-O0 / -O2 / -O3 / -Os` | `/Od` 禁用、**`/O2`** 最大化速度、`/O1` 最小体积、`/Ox`                                                   |
| 调试信息  | `-g`                    | **`/Zi`**（生成 `.pdb`），`/Z7`（嵌入 obj），见 [调试符号 -g 与 PDB](0526_Programing_Debug_Symbols.md)      |
| 警告    | `-Wall -Wextra`         | `/W3`、**`/W4`**、`/Wall`（噪声大）；`/WX` 警告当错误，见 [警告选项](0498_Programing_Compiler_GCC_Warnings.md) |
| 标准    | `-std=c++20`            | `/std:c++20`、`/std:c11`、`/permissive-`（严格一致）                                                |
| 宏定义   | `-DNAME=1`              | `/DNAME=1`                                                                                  |
| 头文件路径 | `-Idir`                 | `/Idir`                                                                                     |
| 链接库   | `-lfoo -Ldir`           | `foo.lib`，`/link /LIBPATH:dir`                                                              |
| 运行库   | 动态/静态 libc              | **`/MD`（动态 CRT）/ `/MT`（静态 CRT）**，调试版 `/MDd /MTd`                                            |
| 异常    | 默认启用                    | **`/EHsc`（标准 C++ 异常）**，必须加                                                                  |
| 并行编译  | `make -j`               | `/MP`                                                                                       |
| LTO   | `-flto`                 | `/GL` + 链接 `/LTCG`                                                                          |
| SIMD  | `-mavx2`                | `/arch:AVX2`                                                                                |
| 预处理输出 | `-E`                    | `/E` 或 `/P`                                                                                 |
| 汇编输出  | `-S`                    | `/FA`                                                                                       |

表中最容易出错的两项是 **`/EHsc`**（忘记会让 C++ 异常语义出错并产生警告 C4530）与 **`/MD` 与 `/MT`
混用**（不同运行库混合链接会导致重复符号或运行时崩溃）。

## 运行库（CRT）选择

| 选项     | 含义                                          | 说明                         |
| ------ | ------------------------------------------- | -------------------------- |
| `/MD`  | 动态链接 CRT（`vcruntime140.dll`、`ucrtbase.dll`） | 发布常用；需要 VC++ 运行库           |
| `/MDd` | 同上，调试版                                      | Debug 配置                   |
| `/MT`  | 静态链接 CRT                                    | 单文件分发；**与依赖库的 CRT 设置必须一致** |
| `/MTd` | 静态调试版                                       | —                          |

CMake 中：`set(CMAKE_MSVC_RUNTIME_LIBRARY
"MultiThreaded$<$<CONFIG:Debug>:Debug>DLL")`，见 [CMake on
Windows](0061_Build_Cmake_Windows.md)。**所有参与链接的库（含第三方静态库）必须使用相同的 CRT
与调试/发布配置**。

## 与 CMake 集成

``` bat
cmake -S . -B build -G "Visual Studio 17 2022" -A x64          :: 生成 VS 解决方案（多配置生成器）
cmake --build build --config Release
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release        :: 在 vcvars 环境下用 Ninja（单配置，更快）
cmake -S . -B build -T ClangCL                                  :: 使用 clang-cl 工具集
```

生成器区别见 [Generators](0156_Build_Cmake_Generators.md)；MSVC 与 GCC 的编译选项在
CMake 中常需分支处理（`if(MSVC)`），见
[警告选项](0498_Programing_Compiler_GCC_Warnings.md)
末尾的示例，`CMakePresets` 可记录环境，见
[CMakePresets](0512_Build_Cmake_Presets.md)；Visual Studio 自带 CMake 项目支持。

## 调试与诊断

| 功能                   | 说明                                                                                                                                                                           |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PDB 符号文件             | `/Zi` 生成；调试器与崩溃分析必需，见 [调试符号 -g 与 PDB](0526_Programing_Debug_Symbols.md)、[WinDbg](0536_Programing_Debug_WinDbg.md)、[Visual Studio 调试器](0535_Programing_Debug_VisualStudio.md) |
| **AddressSanitizer** | `/fsanitize=address`（VS 2019 16.9+），见 [AddressSanitizer](0538_Programing_Debug_ASan.md)                                                                                      |
| 运行时检查                | `/RTC1`（栈与未初始化检查，Debug）                                                                                                                                                      |
| 静态分析                 | `/analyze`，或 Code Analysis、clang-tidy 集成，见 [clang-tidy](0548_Programing_Lint_clangtidy.md)                                                                                   |
| 缓冲区安全                | `/GS`（默认开）、`/guard:cf`（控制流保护）、`/sdl`                                                                                                                                         |
| 编译耗时分析               | `/Bt+`、`/d1reportTime`、**C++ Build Insights**                                                                                                                                |
| 依赖查看                 | `dumpbin /dependents app.exe`、`dumpbin /exports foo.dll`，见 [库查看工具 nm objdump dumpbin](0011_Programing_Library_Tools.md)                                                      |

## 常见问题

1.  **`LNK2019 unresolved external symbol`**：缺少 `.lib` 或函数未实现；C++
    名字改编（`extern "C"` 缺失）；`__declspec(dllimport/dllexport)`
    宏用错。
2.  **`LNK2038: mismatch detected for 'RuntimeLibrary'`**：`/MD` 与 `/MT`
    混用；统一 CRT。
3.  **`C4996 'strcpy': This function or variable may be unsafe`**：MSVC
    对旧 C 函数告警，加 `_CRT_SECURE_NO_WARNINGS` 或改用安全版本。
4.  **中文乱码**：源文件保存为 UTF-8 并加 `/utf-8`（同时设置源与执行字符集）。
5.  **`min`/`max` 宏冲突**：`<windows.h>` 定义了 `min/max`；加 `NOMINMAX`。
6.  **想在 Windows 上用 GCC 系工具链**：见
    [MinGW](0502_Programing_Compiler_MinGW.md)、[Clang](0500_Programing_Compiler_Clang.md)（`clang-cl`）。

## 相关文章

  - [MinGW](0502_Programing_Compiler_MinGW.md)
  - [Visual Studio](0144_Tools_VisualStudio.md)
  - [CMake on Windows](0061_Build_Cmake_Windows.md)
  - [预处理 编译 汇编 链接](0495_Programing_Compiler_Stages.md)

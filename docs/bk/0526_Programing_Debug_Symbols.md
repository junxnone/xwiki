-----

| Title     | Programing Debug Symbols                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T20:12:36Z`                               |
| Updated @ | `2026-11-30T20:12:36Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/526) |

-----

# 调试符号 -g 与 PDB

编译后的机器码只有**地址与指令**。调试器要能显示"这是 `main.c` 第 42 行"、"变量 `count` 的值是 5"、"函数
`parse()` 被 `main()` 调用"，需要额外的 **调试符号（debug symbols / debug
info）**：把机器码地址映射回源文件、行号、变量名、类型。Linux/GCC 使用 **DWARF**
格式（`-g`），Windows/MSVC 使用 **PDB**（`/Zi`）。没有符号时调试器只能给出十六进制地址。基本调试概念见
[断点与单步](0525_Programing_Debug_Breakpoint.md)。

## 符号里有什么

``` mermaid
flowchart TD
    S["调试信息"] --> L["行号表 地址到源文件行号"]
    S --> V["变量信息 名称 类型 位置 寄存器或栈偏移"]
    S --> T["类型信息 struct class enum typedef"]
    S --> F["函数信息 名称 范围 参数 局部变量"]
    S --> C["调用帧信息 CFI 用于栈回溯 展开"]
    S --> M["宏信息 可选 g3"]
```

图中：调试信息是**多张表**的集合——行号表使"地址→行号"成为可能，变量与类型信息让调试器能解释内存的含义，调用帧信息使**栈回溯**即使没有帧指针也能工作，见
[GDB backtrace](0529_Programing_Debug_GDB_Backtrace.md)。

| 信息                  | 有它才能…                                                                    |
| ------------------- | ------------------------------------------------------------------------ |
| 行号表                 | 按源码行下断点、单步、显示当前位置                                                        |
| 变量与类型               | 打印变量/结构体字段、观察点                                                           |
| 函数范围                | 函数名断点、`finish`、回溯显示函数名                                                   |
| 符号表（`.symtab`，另一回事） | 只含函数/全局名与地址（`nm` 可见），不含行号与类型，见 [库查看工具](0011_Programing_Library_Tools.md) |

## GCC/Clang：-g 选项

``` bash
gcc -g -O0 main.c -o app                  # 生成 DWARF 调试信息
gcc -g3 -O0 main.c                        # 包含宏定义信息（可在 gdb 中 print 宏）
gcc -ggdb3 main.c                         # 针对 gdb 的扩展信息
gcc -gdwarf-4 main.c ; gcc -gdwarf-5 ...  # 指定 DWARF 版本（旧调试器可能不支持 5）
gcc -gsplit-dwarf main.c                  # 把调试信息拆到 .dwo 文件，加快链接
gcc -g1 main.c                            # 最小：只有函数名与行号，足够回溯
gcc -Og -g main.c                         # 调试友好的优化，见 优化选项
gcc -O2 -g main.c                         # 发布优化 + 调试信息（-g 不改变生成的代码！）
```

| 级别          | 内容             | 用途         |
| ----------- | -------------- | ---------- |
| `-g0`       | 无              | 默认         |
| `-g1`       | 最小：函数、外部变量、行号表 | 只需回溯（崩溃报告） |
| `-g`（`-g2`） | 默认：加上局部变量、类型   | **日常调试**   |
| `-g3`       | 再加宏定义          | 想在调试器里用宏   |

**重要事实**：`-g` **不影响生成的指令**，只增加 `.debug_*`
段，二进制变大（有时数倍）。所以可以放心地在**发布构建也使用
`-O2 -g`**，再把调试信息分离保存（见下），这样线上崩溃也能还原到源码行，见 [core dump
分析](0532_Programing_Debug_GDB_Core.md)。

``` bash
readelf -S app | grep debug                  # .debug_info .debug_line .debug_str ...
readelf --debug-dump=info app | head         # 查看 DWARF
objdump --dwarf=decodedline app | head       # 地址→行号
addr2line -e app -f -C 0x401136              # 把地址翻译成 函数名 与 文件:行号
file app                                     # ... with debug_info, not stripped
size app
```

`addr2line` 常用于**把崩溃日志里的地址还原成源码位置**。

## 优化与调试的冲突

| 优化后的现象                 | 原因             |
| ---------------------- | -------------- |
| 变量显示 `<optimized out>` | 变量被放入寄存器/删除/合并 |
| 单步顺序"跳来跳去"             | 指令重排、循环展开、内联   |
| 断点绑不到某行                | 该行代码已被消除       |
| 回溯缺少函数                 | 内联或尾调用         |

调试时用 `-O0` 或 `-Og`；复现只有优化后才出现的问题时保留 `-O2 -g`，接受上述限制，见
[优化选项](0499_Programing_Compiler_GCC_Optimize.md)、[UndefinedBehaviorSanitizer](0539_Programing_Debug_UBSan.md)。

## 分离调试符号（发布实践）

发布给用户的二进制应**去掉符号**（体积小、不泄露内部信息），同时**保留调试符号文件**供事后分析：

``` bash
gcc -O2 -g main.c -o app
objcopy --only-keep-debug app app.debug          # 1. 提取调试信息到单独文件
objcopy --strip-debug --strip-unneeded app       # 2. 精简发布文件（或 strip app）
objcopy --add-gnu-debuglink=app.debug app        # 3. 记录 debug 文件的名称与校验
# 调试时：
gdb app -ex "symbol-file app.debug"              # 或把 app.debug 放在 /usr/lib/debug/.build-id/xx/yyyy.debug 自动发现
readelf -n app | grep 'Build ID'                 # Build ID：把二进制与其符号文件唯一对应
```

| 机制                     | 说明                                                                                                             |
| ---------------------- | -------------------------------------------------------------------------------------------------------------- |
| **Build ID**           | 链接时生成唯一指纹（`-Wl,--build-id`，默认开），符号文件按它匹配，避免"版本不一致"                                                             |
| `.gnu_debuglink`       | 在二进制里记录调试文件名与 CRC                                                                                              |
| `debuginfod`           | **网络符号服务器**：gdb/perf/systemd-coredump 按 Build ID 自动下载符号，`export DEBUGINFOD_URLS=https://debuginfod.ubuntu.com` |
| 发行版 `-dbg`/`-dbgsym` 包 | 系统库符号，`apt install libc6-dbg`，见 [系统包管理 apt](0520_Programing_Package_apt.md)                                    |

## Windows：PDB

``` bat
cl /Zi /Od main.cpp /link /DEBUG                :: 生成 main.pdb（程序数据库），exe 中记录 PDB 路径与 GUID
cl /Z7 main.cpp                                 :: 调试信息嵌入 obj，没有 pdb（并行构建友好，ccache 兼容）
cl /Zi /O2 /Fd:app.pdb ... /link /DEBUG /OPT:REF /OPT:ICF
```

| 选项            | 含义                             |
| ------------- | ------------------------------ |
| `/Zi`         | 生成独立 `.pdb`（编译期共享一个 vcxxx.pdb） |
| `/Z7`         | 调试信息嵌入对象文件                     |
| `/ZI`         | 编辑并继续（仅 Debug，x86/x64）         |
| `/DEBUG`（链接）  | 生成最终 PDB                       |
| `/PDBALTPATH` | 修改 exe 中记录的 PDB 路径（隐藏构建机路径）    |

PDB 由 exe 里记录的 **GUID + Age** 与之匹配；Windows 调试用
**符号服务器**：`_NT_SYMBOL_PATH=srv*C:\symbols*https://msdl.microsoft.com/download/symbols`，Visual
Studio、WinDbg 自动下载系统 DLL 符号，见
[WinDbg](0536_Programing_Debug_WinDbg.md)、[Visual Studio
调试器](0535_Programing_Debug_VisualStudio.md)、[MSVC](0501_Programing_Compiler_MSVC.md)。**发布时保存好每个版本的
PDB**（与对应安装包放一起），否则崩溃转储无法解析。

## 其他语言

| 语言     | 说明                                                                                                                        |
| ------ | ------------------------------------------------------------------------------------------------------------------------- |
| Python | 解释器直接有源码和行号，无需额外符号，见 [Python Debug](0321_Programing_Python_Debug.md)                                                      |
| Java   | `-g` 保留行号与变量表                                                                                                             |
| Go     | 默认带 DWARF；`-ldflags="-s -w"` 去掉                                                                                           |
| Rust   | `debug = true`（Cargo profile）；`split-debuginfo`                                                                           |
| 内核     | `CONFIG_DEBUG_INFO`，vmlinux 带符号才能被 gdb/kgdb/crash 解析，见 [kdump](https://junxnone.github.io/linux/#/0351_Linux_Debug_kdump) |

## CMake 中的配置

``` cmake
# CMAKE_BUILD_TYPE：Debug → -g；RelWithDebInfo → -O2 -g；Release → -O3 -DNDEBUG（无 -g）；MinSizeRel → -Os
set(CMAKE_BUILD_TYPE RelWithDebInfo)
# 发布时分离符号（CMake 3.x 不自带，可用 post-build）
add_custom_command(TARGET app POST_BUILD
    COMMAND ${CMAKE_OBJCOPY} --only-keep-debug $<TARGET_FILE:app> $<TARGET_FILE:app>.debug
    COMMAND ${CMAKE_STRIP} --strip-debug --strip-unneeded $<TARGET_FILE:app>
    COMMAND ${CMAKE_OBJCOPY} --add-gnu-debuglink=$<TARGET_FILE:app>.debug $<TARGET_FILE:app>)
```

见 [CMake 概览](0053_Build_Cmake.md)、[target 与现代
CMake](0509_Build_Cmake_Target.md)、[CPack](0062_Build_Cmake_cpack.md)（可生成
`-dbgsym` 分离包）。

## 常见问题

1.  **gdb 提示 `No symbol table is loaded`**：没有 `-g`，或被 strip。
2.  **`(No debugging symbols found in app)`**：同上，或符号文件没找到（Build ID 不匹配）。
3.  **行号对不上**：源码与二进制版本不同；`-fdebug-prefix-map` 改了路径后用 `set
    substitute-path`。
4.  **调试信息太大/链接慢**：`-g1`、`-gsplit-dwarf`、`-fdebug-types-section`，使用
    lld/mold，见 [链接器](0503_Programing_Compiler_Linker.md)。
5.  **想隐藏构建机路径**：`-ffile-prefix-map=/build/path=.`、MSVC
    `/pathmap`、`/PDBALTPATH`。
6.  **Strip 后还能回溯吗**：只有符号表时能显示函数名，但没有行号与变量；保留符号文件最稳妥。

## 相关文章

  - [断点与单步](0525_Programing_Debug_Breakpoint.md)
  - [GDB 断点](0528_Programing_Debug_GDB_Breakpoint.md)
  - [core dump 分析](0532_Programing_Debug_GDB_Core.md)
  - [优化选项 -O2 -march](0499_Programing_Compiler_GCC_Optimize.md)

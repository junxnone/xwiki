-----

| Title     | Programing Debug GDB Backtrace                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T20:12:53Z`                               |
| Updated @ | `2026-11-30T20:12:53Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/529) |

-----

# GDB backtrace

**backtrace（回溯，调用栈）**回答调试中最关键的问题之一：**"程序走到这里，是经过怎样的函数调用链来的？"**
程序崩溃时，栈回溯直接指出出错位置和调用路径，通常能定位 bug 的 80%。GDB 用
`backtrace`（`bt`）显示，并可在各个\*\*栈帧（frame）\*\*之间切换检查局部变量。断点设置见 [GDB
断点](0528_Programing_Debug_GDB_Breakpoint.md)。

## 栈帧与调用栈

``` mermaid
flowchart TD
    M["main 栈帧 局部变量 返回地址"] --> A["parse_args 栈帧"]
    A --> P["parse_line 栈帧"]
    P --> S["strcpy 栈帧 崩溃发生处 最内层"]
```

图中：每次函数调用在栈上压入一个**栈帧**，保存参数、局部变量和**返回地址**；栈从 `main`
向内逐层增长，**回溯就是从当前最内层帧沿返回地址逐级向外走**，列出每一层。`#0`
是当前（最内层）帧。

## 基本用法

``` text
(gdb) bt                       # backtrace：显示调用栈
#0  0x00007ffff7e3c3a0 in __strlen_avx2 () from /lib/x86_64-linux-gnu/libc.so.6
#1  0x0000555555555189 in parse_line (line=0x0) at demo.c:12
#2  0x00005555555551d4 in main (argc=1, argv=0x7fffffffe0c8) at demo.c:25
(gdb) bt 3                     # 只显示最内层 3 帧
(gdb) bt -3                    # 只显示最外层 3 帧
(gdb) bt full                  # 同时显示每帧的局部变量
(gdb) bt -full 5
(gdb) where                    # bt 的同义词
(gdb) info frame               # 当前帧的详细信息：地址、保存的寄存器、调用者
```

读法：`#1 parse_line (line=0x0) at demo.c:12` 表示 `main` 在 demo.c:25 调用了
`parse_line`，参数 `line` 是**空指针**（0x0），并在第 12 行出事——传入空指针就是根本原因。**`#0`
在库函数里（无源码）**时，往外找**第一个属于自己代码的帧**（`#1`）。

## 在栈帧间移动

``` text
(gdb) frame 1                  # 选择帧 1（简写 f 1）；之后 list、print、info locals 都针对该帧
(gdb) up                       # 向调用者方向（外层）移动一帧
(gdb) down                     # 向被调用者方向（内层）
(gdb) up 2
(gdb) info locals              # 当前帧的局部变量
(gdb) info args                # 当前帧的参数
(gdb) print line               # 查看当前帧作用域下的变量
(gdb) list                     # 显示该帧对应的源码
(gdb) frame function main      # 按函数名选择帧
(gdb) frame level 2
```

``` text
(gdb) f 2
#2  0x00005555555551d4 in main (argc=1, argv=...) at demo.c:25
25        parse_line(buf);
(gdb) p buf
$1 = 0x0                       # 根因：buf 没有分配！
```

典型流程：**`bt` 找到崩溃位置 → `frame N` 切到自己的代码帧 → `info locals`/`print` 检查变量 → 向
`up` 追根溯源**，见 [查看变量与内存](0530_Programing_Debug_GDB_Inspect.md)。

## 崩溃后立刻回溯

``` bash
gdb ./app
(gdb) run
# ... Program received signal SIGSEGV, Segmentation fault.
# 0x0000555555555138 in main () at demo.c:7
(gdb) bt
(gdb) info registers rip
(gdb) x/3i $pc                 # 当前指令附近的汇编，见 查看变量与内存
```

``` bash
# 不进入交互：一次性输出崩溃栈（CI/脚本常用）
gdb -batch -ex run -ex bt --args ./app
gdb -batch -ex bt ./app core                  # 分析核心转储，见 core dump 分析
```

## 回溯看不全的原因

| 现象                                                                       | 原因与对策                                                                                                                                  |
| ------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------- |
| 帧显示 `?? ()` 或 `in ?? ()`                                                 | 缺少符号/没有调用帧信息；安装对应库的调试符号（`libc6-dbg`），见 [调试符号 -g 与 PDB](0526_Programing_Debug_Symbols.md)；使用 debuginfod                                 |
| 只有一两帧就结束了                                                                | **栈被破坏**（缓冲区溢出覆盖返回地址）或使用了 `-fomit-frame-pointer` 且无 CFI；可用 `-fno-omit-frame-pointer`、[AddressSanitizer](0538_Programing_Debug_ASan.md) |
| 缺少某些函数                                                                   | **内联**或**尾调用优化**消除了帧，见 [优化选项](0499_Programing_Compiler_GCC_Optimize.md)；`-O0`/`-fno-inline` 重现                                         |
| `Backtrace stopped: previous frame inner to this frame (corrupt stack?)` | 栈指针异常/栈溢出/越界写                                                                                                                          |
| 栈很深（递归）                                                                  | `bt 10` 看最内层，或 `bt -10` 看最外层；无限递归的特征是同一函数重复上千次                                                                                         |
| 回溯中混合多个线程                                                                | 每个线程有自己的栈，见 [多线程调试](0531_Programing_Debug_GDB_Thread.md)                                                                               |

## 显示格式与控制

``` text
(gdb) set print frame-arguments all        # 显示完整参数（默认 scalars 对结构体显示 ...）
(gdb) set print frame-info short-location
(gdb) set backtrace limit 100              # 限制最大深度
(gdb) set backtrace past-main on           # 显示 main 之前的帧（__libc_start_main）
(gdb) set print entry-values both
(gdb) set print pretty on                  # 结构体整齐显示
(gdb) bt -frame-arguments presence
(gdb) frame apply all -q print $pc         # 对所有帧执行命令
```

## 与其他工具的栈回溯

| 工具                                                                   | 用途                                                                                                                                                 |
| -------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `bt`（GDB）                                                            | 交互式                                                                                                                                                |
| `pstack <pid>` / `gdb -p <pid> -batch -ex "thread apply all bt"`     | **不中断服务**地获取运行进程所有线程的栈（排查卡死）                                                                                                                       |
| `eu-stack -p <pid>`                                                  | elfutils 版本                                                                                                                                        |
| `perf record -g` + 火焰图                                               | 采样调用栈做性能分析，见 [FlameGraph](0285_Doc_FlameGraph.md)                                                                                                  |
| `backtrace()`（glibc `execinfo.h`）、`std::stacktrace`(C++23)、libunwind | **在程序内**输出栈，用于崩溃处理器                                                                                                                                |
| AddressSanitizer 报告                                                  | 自动打印出错与分配/释放的栈，见 [AddressSanitizer](0538_Programing_Debug_ASan.md)                                                                                 |
| `addr2line`                                                          | 把地址翻译为文件:行，见 [调试符号 -g 与 PDB](0526_Programing_Debug_Symbols.md)                                                                                     |
| Windows                                                              | Visual Studio Call Stack 窗口、WinDbg `k`/`kb`，见 [WinDbg](0536_Programing_Debug_WinDbg.md)、[Visual Studio 调试器](0535_Programing_Debug_VisualStudio.md) |
| Python                                                               | `traceback`、`faulthandler`，见 [Python Debug](0321_Programing_Python_Debug.md)                                                                       |

``` c
#include <execinfo.h>
void dump_stack(void) {
    void *buf[64];
    int n = backtrace(buf, 64);
    backtrace_symbols_fd(buf, n, 2);      // 输出到 stderr；编译加 -rdynamic 才能看到函数名
}
```

## 常见问题

1.  **`bt` 中参数值是错的**：优化后的参数可能不在原位置；用 `-O0`；`bt` 里 `<optimized out>`。
2.  **崩溃在库函数（libc）里**：回溯到自己代码的那一帧检查传入参数（空指针、越界）。
3.  **多线程程序栈很多**：`thread apply all bt` 一次看全部线程。
4.  **解析不了 C++ 名**：`set print demangle on`（默认开），`c++filt`。
5.  **脚本里需要栈**：`gdb -batch -ex "thread apply all bt full" -p PID`。

## 相关文章

  - [GDB 断点](0528_Programing_Debug_GDB_Breakpoint.md)
  - [查看变量与内存](0530_Programing_Debug_GDB_Inspect.md)
  - [core dump 分析](0532_Programing_Debug_GDB_Core.md)
  - [多线程调试](0531_Programing_Debug_GDB_Thread.md)

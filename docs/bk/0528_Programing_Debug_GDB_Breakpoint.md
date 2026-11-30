-----

| Title     | Programing Debug GDB Breakpoint                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T20:12:46Z`                               |
| Updated @ | `2026-11-30T20:12:46Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/528) |

-----

# GDB 断点

**GDB（GNU Debugger）**是 Linux 上最主要的命令行调试器，支持 C/C++/Rust/Go
等。最重要的第一课就是**设置与管理断点**。基础概念见
[断点与单步](0525_Programing_Debug_Breakpoint.md)，Linux 侧的 gdb 概览见
[gdb](https://junxnone.github.io/linux/#/0350_Linux_Debug_gdb)；被调试程序需带符号编译，见
[调试符号 -g 与 PDB](0526_Programing_Debug_Symbols.md)。

## 启动

``` bash
gcc -g -O0 demo.c -o demo
gdb ./demo                         # 启动 gdb 并加载程序
gdb --args ./demo arg1 arg2        # 带命令行参数
gdb -p 1234                        # 附加到运行中的进程
gdb ./demo core                    # 分析核心转储，见 core dump 分析
gdb -tui ./demo                    # 文本界面，同时显示源码（或 gdb 内按 Ctrl-x a）
gdb -q -ex 'b main' -ex 'run' --args ./demo     # 脚本化启动

(gdb) run                          # 运行（简写 r），可带参数：run arg1
(gdb) start                        # 在 main 处临时断点并运行
(gdb) quit                         # 退出（q）
```

## 设置断点

``` text
(gdb) break main                   # 在函数入口（简写 b）
(gdb) b demo.c:42                  # 文件:行号
(gdb) b 42                         # 当前文件的行号
(gdb) b parse_line                 # 函数
(gdb) b Foo::bar                   # C++ 成员函数
(gdb) b *0x401136                  # 精确地址（无调试信息时）
(gdb) b demo.c:42 if i == 100      # 条件断点
(gdb) tbreak main                  # 临时断点（命中一次后删除）
(gdb) rbreak ^parse_               # 正则：给所有匹配的函数下断点
(gdb) b +3 / b -2                  # 相对当前行
(gdb) b file.c:func                # 限定文件中的函数
```

| 命令                            | 作用                                          |
| ----------------------------- | ------------------------------------------- |
| `break <位置>` / `b`            | 设置断点                                        |
| `tbreak`                      | 临时断点                                        |
| `rbreak <正则>`                 | 批量断点                                        |
| `hbreak`                      | **硬件断点**（使用 CPU 调试寄存器，不修改代码，适合只读内存/早期启动/内核） |
| `condition N <表达式>`           | 为已有断点 N 添加/修改条件；`condition N` 清除条件          |
| `ignore N M`                  | 忽略断点 N 的前 M 次命中                             |
| `commands N ... end`          | 断点命中时自动执行命令（可实现日志点）                         |
| `enable`/`disable`/`delete N` | 启用/禁用/删除断点                                  |
| `info breakpoints`（`i b`）     | 列出所有断点与命中次数                                 |
| `clear <位置>`                  | 删除该位置的断点                                    |

``` text
(gdb) i b
Num  Type           Disp Enb Address            What
1    breakpoint     keep y   0x0000000000401136 in main at demo.c:5
        breakpoint already hit 1 time
2    hw watchpoint  keep y                      counter
```

## 运行控制

| 命令                                     | 含义                         |
| -------------------------------------- | -------------------------- |
| `continue`（`c`）                        | 继续运行到下一个断点                 |
| `next`（`n`）                            | 单步，**跳过**函数调用              |
| `step`（`s`）                            | 单步，**进入**函数                |
| `finish`                               | 运行到当前函数返回，并显示返回值           |
| `until` / `advance <位置>`               | 运行到某位置（`until` 不倒退，跳出循环常用） |
| `stepi`/`nexti`（`si`/`ni`）             | 按**汇编指令**单步                |
| `return [值]`                           | 立即从当前函数返回（可指定返回值）          |
| `call func(args)` / `print func(args)` | 在被调试进程中调用函数                |
| `jump <位置>`                            | 跳转到某行继续执行（慎用）              |
| `kill` / `run`                         | 终止/重新运行                    |

## 条件断点与命中次数

``` text
(gdb) b process_item if item->id == 42 && strcmp(item->name, "x") == 0
(gdb) b loop.c:10 if i >= 1000        # 循环到第 1000 次才停
(gdb) ignore 1 99                      # 忽略断点 1 的前 99 次，第 100 次停
(gdb) condition 1 count > 5            # 修改条件
```

条件由调试器**每次命中都求值**，所以热点循环里的条件断点会让程序变得很慢；此时可把条件写进代码里：

``` c
if (i == 1000) { volatile int stop = 1; (void)stop; }   // 在这行下断点；或 __builtin_trap()/raise(SIGTRAP)
```

## 观察点（watchpoint）

追踪"**谁修改了这个变量**"：

``` text
(gdb) watch counter                  # 写观察点：值变化时暂停（硬件，几乎无开销）
(gdb) watch -l ptr->len              # -location：观察该地址而不是表达式（指针变化也不丢）
(gdb) watch arr[5] if arr[5] > 100   # 带条件
(gdb) rwatch flag                    # 读观察点
(gdb) awatch flag                    # 读或写
(gdb) info watchpoints
```

硬件观察点数量有限（x86 通常 4 个，每个最多 8 字节）；超出会退化为单步软件观察点（**极慢**）。命中时 gdb
显示旧值与新值及发生修改的代码位置，能直接指出破坏者，是排查**内存被覆盖、野指针写入**的利器。

## 捕获事件：catchpoint

``` text
(gdb) catch syscall write            # 进入/退出 write 系统调用时停
(gdb) catch syscall openat close
(gdb) catch signal SIGSEGV           # 收到信号
(gdb) catch throw / catch catch      # C++ 异常抛出/捕获
(gdb) catch fork / catch exec
(gdb) catch load libfoo              # 加载共享库
```

`catch throw` 配合 `bt` 可以立刻看到 C++ 异常从哪里抛出；系统调用级的观察也可用 `strace`，见
[strace](https://junxnone.github.io/linux/#/0343_Tools_Trace_strace)。

## 命令列表：实现日志点与自动化

``` text
(gdb) b demo.c:42
(gdb) commands
> silent                              # 不打印"命中断点"信息
> printf "i=%d sum=%d\n", i, sum      # 打印并继续
> continue
> end
```

等价于不改代码的 `printf`（见 [日志调试](0527_Programing_Debug_Logging.md)）。更强的
**dprintf**：

``` text
(gdb) dprintf demo.c:42,"i=%d sum=%d\n", i, sum    # 动态 printf 断点
```

脚本化：把命令写进文件 `gdb -x script.gdb`；或 `.gdbinit`；Python API 可编写自定义命令与漂亮打印器。

## 断点失败的常见原因

| 现象                                                       | 原因与处理                                                               |
| -------------------------------------------------------- | ------------------------------------------------------------------- |
| `No symbol table is loaded` / `No source file named x.c` | 缺少 `-g`，见 [调试符号 -g 与 PDB](0526_Programing_Debug_Symbols.md)         |
| `Breakpoint 1 (demo.c:42) pending.`                      | 共享库还没加载；输入 `y` 允许挂起断点，加载后自动解析                                       |
| 断点地址落在别的行                                                | 该行没有可执行代码或被优化掉，gdb 把断点移到最近有代码的行                                     |
| 命中但变量 `<optimized out>`                                  | 用 `-O0`/`-Og` 重编，见 [优化选项](0499_Programing_Compiler_GCC_Optimize.md) |
| 断点没命中                                                    | 代码路径没执行；源文件与二进制不匹配；PIE 下地址随机化（gdb 会自动处理）                            |
| 对 `static` 函数/内联函数下断点                                    | 内联会有多个位置，`i b` 显示多个位置（`1.1`、`1.2`）                                  |
| 想在库函数里下断点                                                | 先 `start` 让库加载，再 `b libc 的函数`；无符号可 `b *地址`                          |

## 常用的辅助命令

``` text
(gdb) list                           # 显示源码（l）；list 42 / list func / list 10,20
(gdb) info source ; info line demo.c:42
(gdb) info functions parse           # 搜索符号
(gdb) set listsize 30
(gdb) set pagination off             # 不分页
(gdb) set confirm off
(gdb) tui enable                     # 文本窗口：Ctrl-x a；layout src / layout asm / layout regs
(gdb) help break                     # 命令帮助
(gdb) shell make                     # 执行 shell 命令；make 之后 gdb 自动重新加载
(gdb) source script.gdb
```

## 常见问题

1.  **断点在循环外，但想"第 N 次循环"停**：条件断点 `if i == N` 或 `ignore`。
2.  **程序启动后立刻退出，来不及设断点**：`b main` 后 `run`，或 `starti`（停在第一条指令）。
3.  **多线程程序断点所有线程都停**：默认 all-stop，见
    [多线程调试](0531_Programing_Debug_GDB_Thread.md)。
4.  **调试子进程**：`set follow-fork-mode child`、`set detach-on-fork off`。
5.  **想保存断点**：`save breakpoints bps.txt`，之后 `source bps.txt`。
6.  **图形前端**：VS Code（见 [VS Code
    调试配置](0537_Programing_Debug_VSCode.md)）、CLion（见
    [CLion](0492_Tools_IDE_CLion.md)）、gdbgui、`gdb-dashboard`。

## 相关文章

  - [GDB backtrace](0529_Programing_Debug_GDB_Backtrace.md)
  - [查看变量与内存](0530_Programing_Debug_GDB_Inspect.md)
  - [多线程调试](0531_Programing_Debug_GDB_Thread.md)
  - [断点与单步](0525_Programing_Debug_Breakpoint.md)

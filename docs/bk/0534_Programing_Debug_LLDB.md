-----

| Title     | Programing Debug LLDB                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:15:18Z`                               |
| Updated @ | `2026-12-01T01:15:18Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/534) |

-----

# LLDB

**LLDB** 是 LLVM 项目的调试器，是 macOS/iOS（Xcode）、Android Studio 与许多 LLVM
系工具链的默认调试器；在 Linux 上也可作为 GDB 的替代。它基于 LLVM/Clang 的库构建，**对
C++ 表达式求值、类型理解尤其准确**（直接使用 Clang 解析表达式），命令结构更规整。GDB 对照见 [GDB
断点](0528_Programing_Debug_GDB_Breakpoint.md)，调试概念见
[断点与单步](0525_Programing_Debug_Breakpoint.md)。

## GDB 与 LLDB 命令对照

| 操作        | GDB                      | LLDB                                             |
| --------- | ------------------------ | ------------------------------------------------ |
| 启动        | `gdb ./app`              | `lldb ./app`                                     |
| 带参数运行     | `run a b`                | `run a b`（或 `process launch -- a b`）             |
| 设断点（函数）   | `break main`             | `breakpoint set -n main`（简写 `b main`）            |
| 设断点（行）    | `break demo.c:42`        | `b demo.c:42`                                    |
| 条件断点      | `break f if x > 5`       | `b f -c 'x > 5'`                                 |
| 临时断点      | `tbreak`                 | `b -o true`（one-shot）                            |
| 列出断点      | `info breakpoints`       | `breakpoint list`（`br l`）                        |
| 删除/禁用     | `delete 1` / `disable 1` | `br delete 1` / `br disable 1`                   |
| 继续        | `continue`               | `continue`（`c`）                                  |
| 单步跳过 / 进入 | `next` / `step`          | `next`（`n`）/ `step`（`s`）                         |
| 跳出函数      | `finish`                 | `finish` / `thread step-out`                     |
| 指令级单步     | `stepi` / `nexti`        | `si` / `ni`                                      |
| 调用栈       | `bt`                     | `bt` / `thread backtrace`                        |
| 选择帧       | `frame 2`                | `frame select 2`（`f 2`）                          |
| 局部变量      | `info locals`            | `frame variable`（`fr v`）                         |
| 打印表达式     | `print x`                | `expression x`（`expr x`，`p x`）                   |
| 打印并格式化    | `p/x x`                  | `p/x x`                                          |
| 查看内存      | `x/8xb addr`             | `memory read -fx -c8 -s1 addr`（`x/8xb addr` 也支持） |
| 观察点       | `watch var`              | `watchpoint set variable var`                    |
| 反汇编       | `disassemble`            | `disassemble`（`di`）                              |
| 线程列表      | `info threads`           | `thread list`                                    |
| 切换线程      | `thread 2`               | `thread select 2`                                |
| 所有线程栈     | `thread apply all bt`    | `bt all`                                         |
| 附加进程      | `gdb -p PID`             | `lldb -p PID`                                    |
| 核心转储      | `gdb app core`           | `lldb app -c core`                               |
| 帮助        | `help`                   | `help`；`apropos` 搜索命令                            |

LLDB 命令遵循 **`<名词> <动词>`** 的规整结构（`breakpoint set`、`thread list`、`process
launch`），常用的都有 GDB 风格的简写；也提供 **`gdb-format`** 兼容层，初学者可直接输入多数 GDB 命令。

## 基本使用

``` bash
clang -g -O0 demo.c -o demo                # 带调试信息编译，见 调试符号 -g 与 PDB
lldb ./demo
(lldb) b main
(lldb) run
(lldb) n
(lldb) s
(lldb) p count
(lldb) frame variable                      # 当前帧所有局部变量（含值与类型）
(lldb) bt
(lldb) up ; down                           # 切换栈帧
(lldb) expr count = 10                     # 修改变量
(lldb) expr -- std::vector<int>{1,2,3}.size()    # 完整 C++ 表达式求值
(lldb) watchpoint set variable counter
(lldb) c
(lldb) quit
```

``` bash
lldb -b -o 'b main' -o 'run' -o 'bt' -- ./demo         # 批处理，适合脚本/CI
lldb -s commands.lldb ./demo                           # 从文件读取命令
lldb -- ./demo arg1 arg2
lldb -p $(pidof myservice)                             # 附加
```

## 断点管理

``` text
(lldb) breakpoint set --name main
(lldb) br s -f demo.c -l 42
(lldb) br s -r '^parse_'                    # 正则函数名
(lldb) br s -n foo -c 'i == 100'            # 条件
(lldb) br modify -c 'x > 5' 1               # 修改条件
(lldb) br command add 1                     # 命中时执行命令（可做日志点）
> frame variable i
> continue
> DONE
(lldb) br list
(lldb) br disable 1 ; br enable 1 ; br delete 1
(lldb) breakpoint set --selector viewDidLoad    # Objective-C 方法
(lldb) breakpoint set -E c++                    # 所有 C++ 异常抛出处
(lldb) watchpoint set expression -w write -- ptr->len     # 观察点
```

`-E c++`/`-E objc` 的**异常断点**很实用：定位异常从哪里抛出。

## 数据格式与可视化

``` text
(lldb) frame variable -T                   # 显示类型
(lldb) p/x flags ; p/t flags ; p/c ch      # 格式：x 十六进制 t 二进制 c 字符 d 十进制
(lldb) type summary add ...                # 自定义显示格式
(lldb) po object                           # Objective-C/Swift：打印对象描述
(lldb) memory read --size 4 --format x --count 8 0x7ffe...
(lldb) memory find -s "token" -- 0x1000 0x2000
(lldb) image list                          # 加载的模块（库）
(lldb) image lookup -a 0x401136            # 地址到符号
(lldb) register read ; register read rip
(lldb) disassemble -n main -m              # 混合源码与汇编
```

C++ STL 容器的\*\*数据格式化器（data formatters）\*\*随 LLDB 提供（libc++ 与 libstdc++
都有），`p vec` 会显示元素；LLDB 也支持用 **Python 脚本**自定义格式化与命令。

## Python 脚本

LLDB 内置 Python API（`lldb` 模块），可编写自动化与分析脚本：

``` python
# my_cmds.py
import lldb
def print_args(debugger, command, result, internal_dict):
    frame = debugger.GetSelectedTarget().GetProcess().GetSelectedThread().GetSelectedFrame()
    for v in frame.GetVariables(True, False, False, True):      # 参数
        print(v.GetName(), "=", v.GetValue())
def __lldb_init_module(debugger, internal_dict):
    debugger.HandleCommand('command script add -f my_cmds.print_args pargs')
```

``` text
(lldb) command script import my_cmds.py
(lldb) pargs
```

## 远程调试与平台

``` bash
# 目标机：lldb-server（对应 GDB 的 gdbserver，见 gdbserver 远程调试）
lldb-server platform --listen "*:1234" --server
lldb-server gdbserver :2345 -- ./app
# 开发机
lldb
(lldb) platform select remote-linux
(lldb) platform connect connect://board:1234
(lldb) file ./app
(lldb) process connect connect://board:2345      # 或 gdb-remote board:2345（连接 gdbserver）
```

LLDB 也能用 `gdb-remote` 协议连接 **gdbserver**、QEMU gdbstub、OpenOCD，见
[gdbserver 远程调试](0533_Programing_Debug_GDB_Server.md)。macOS/iOS 用
`debugserver`；Android 用 `lldb-server`。

## 与 IDE 集成

| 环境                 | 说明                                                                                                                           |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| **Xcode**          | 内置 LLDB，图形界面与控制台（`(lldb)` 提示符）                                                                                               |
| **VS Code**        | **CodeLLDB** 扩展（`vadimcn.vscode-lldb`），支持表达式求值、Rust/C++/Swift；或 `lldb-dap`，见 [VS Code 调试配置](0537_Programing_Debug_VSCode.md) |
| **CLion**          | 可选 LLDB 作为调试器（macOS 默认），见 [CLion](0492_Tools_IDE_CLion.md)                                                                   |
| **Android Studio** | NDK 调试使用 LLDB                                                                                                                |
| **Rust**           | `rust-lldb` 包装器（带 Rust 数据格式化）                                                                                                |

## 对比与选择

| 维度         | LLDB                                  | GDB                                                                                                     |
| ---------- | ------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| 平台         | macOS/iOS 官方；Linux/Windows/FreeBSD 可用 | **Linux 传统**，嵌入式与内核调试更成熟                                                                                |
| C++ 表达式    | **使用 Clang 解析，更准确**                   | 自带解析，复杂模板较弱                                                                                             |
| 内核/嵌入式     | 较少                                    | **kgdb、OpenOCD、gdb-multiarch** 生态完整，见 [kgdb](https://junxnone.github.io/linux/#/0463_Driver_Debug_kgdb) |
| 反向调试       | 不支持                                   | 支持（record/rr 配合）                                                                                        |
| 命令风格       | 规整的 noun-verb                         | 简短历史悠久                                                                                                  |
| 脚本         | Python API                            | Python API                                                                                              |
| 与 LLVM 工具链 | **一体**（Clang、lld、sanitizer、DWARF）     | 与 GCC 搭配历史更久                                                                                            |

GCC 编译的 DWARF 信息 LLDB 通常也能读；调试 **Rust/Swift/Objective-C** 时 LLDB 常是首选。

## 常见问题

1.  **`error: no such command`**：LLDB 命令名与 GDB 不同，用 `apropos` 搜索，或查对照表。
2.  **断点未解析**：缺调试信息、`-O2` 优化，见 [调试符号 -g 与
    PDB](0526_Programing_Debug_Symbols.md)。
3.  **macOS 提示 `process exited ... SIP`/权限**：调试系统保护程序需要关闭 SIP
    或使用开发者签名；附加进程需调试权限。
4.  **看不到 STL 内容**：格式化器未加载，确认 libc++/libstdc++ 与 LLDB 版本匹配。
5.  **Linux 上 LLDB 与 GDB 选哪个**：普通应用两者皆可；内核/嵌入式用 GDB，Rust/Swift/Clang
    工具链用 LLDB。
6.  **想用 Sanitizer 结合调试**：`clang -fsanitize=address -g`，在 lldb 中断点于
    `__asan::ReportGenericError`，见
    [AddressSanitizer](0538_Programing_Debug_ASan.md)。

## 相关文章

  - [GDB 断点](0528_Programing_Debug_GDB_Breakpoint.md)
  - [Clang](0500_Programing_Compiler_Clang.md)
  - [VS Code 调试配置](0537_Programing_Debug_VSCode.md)
  - [调试符号 -g 与 PDB](0526_Programing_Debug_Symbols.md)

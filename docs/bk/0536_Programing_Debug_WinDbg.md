-----

| Title     | Programing Debug WinDbg                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:15:30Z`                               |
| Updated @ | `2026-12-01T01:15:30Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/536) |

-----

# WinDbg

**WinDbg** 是微软的**底层调试器**，属于 Windows 调试工具包（Debugging Tools for Windows）。与
[Visual Studio 调试器](0535_Programing_Debug_VisualStudio.md)
偏向应用开发不同，WinDbg
擅长：**崩溃转储（dump）分析、蓝屏（BSOD）与内核调试、驱动开发、无源码时的逆向与死锁/内存问题排查、线上事后分析**。新版
\*\*WinDbg（原 WinDbg Preview）\*\*界面现代，并支持 **Time Travel
Debugging（时间旅行调试）**。对应 Linux 的工具见 [GDB
断点](0528_Programing_Debug_GDB_Breakpoint.md)、[core dump
分析](0532_Programing_Debug_GDB_Core.md)。

## 安装与组成

``` powershell
winget install Microsoft.WinDbg                 # 新版 WinDbg（Microsoft Store 版本），见 winget
# 经典版：Windows SDK / WDK 的 "Debugging Tools for Windows"：windbg.exe、cdb.exe（控制台）、kd.exe（内核）、ntsd.exe
```

| 组件                              | 说明                     |
| ------------------------------- | ---------------------- |
| **WinDbg**（图形）                  | 新版带 UI，工具栏、窗口、脚本       |
| **cdb.exe / ntsd.exe**          | 命令行调试器，适合自动化与 CI（引擎相同） |
| **kd.exe / WinDbg 内核模式**        | 内核调试                   |
| **dbgeng / dbghelp / DbgModel** | 调试引擎与 API（可编写扩展）       |
| **dumpchk / minidump 工具**       | 校验转储                   |

## 符号配置（最关键的一步）

没有符号只能看到地址；设置符号路径后 WinDbg 自动下载系统 DLL 的 PDB：

``` text
.symfix                                    # 设置为微软公共符号服务器（缓存到默认目录）
.sympath srv*C:\symbols*https://msdl.microsoft.com/download/symbols
.sympath+ D:\myapp\pdb                     # 追加自己的 PDB 路径（用 + 追加）
.srcpath D:\myapp\src                      # 源码路径
.reload /f                                 # 重新加载符号
lm                                         # 列出模块；lm m myapp
!sym noisy                                 # 打印符号加载过程（排查失败）
!lmi myapp                                 # 模块信息：时间戳、校验和、PDB 路径
```

环境变量
`_NT_SYMBOL_PATH=srv*C:\symbols*https://msdl.microsoft.com/download/symbols`
可全局生效。**自己的程序必须保留每个发布版本对应的 PDB**，见 [调试符号 -g 与
PDB](0526_Programing_Debug_Symbols.md)、[MSVC](0501_Programing_Compiler_MSVC.md)。

## 分析崩溃转储

``` mermaid
flowchart LR
    A["程序崩溃 或 蓝屏"] --> B["生成转储 dmp 用户态 Minidump 完整 或 内核 Complete Kernel"]
    B --> C["WinDbg 打开 dmp 并加载 PDB"]
    C --> D["analyze -v 自动分析 给出崩溃原因与调用栈"]
    D --> E["手工检查 线程 变量 堆 锁"]
```

图中：Windows 通过 **WER（Windows 错误报告）**、`procdump`、任务管理器"创建转储文件"、应用自身的
`MiniDumpWriteDump` 生成 `.dmp`；用 WinDbg 打开后先 `!analyze -v` 让引擎自动分析，再按需深入。

``` text
# File → Open crash dump → 选择 .dmp
0:000> !analyze -v                           # 自动分析：异常代码、出错模块、可能的原因与栈
0:000> k                                     # 调用栈（stack）
0:000> kb                                    # 带前三个参数
0:000> kn                                    # 带帧号；kP 完整参数
0:000> ~* k                                  # 所有线程的栈（~ 线程命令）
0:000> ~3s                                   # 切换到线程 3
0:000> .ecxr                                 # 切换到异常记录的上下文（崩溃现场）
0:000> r                                     # 寄存器
0:000> dv                                    # 显示局部变量（dv /t 带类型）
0:000> dt myapp!Node 0x1234abcd              # 按类型显示结构体
0:000> dd 0x1234abcd L8                      # 显示内存（dd=双字，db=字节，dq=四字，da=ASCII，du=Unicode）
0:000> u rip L10                             # 反汇编（unassemble）
0:000> .lastevent                            # 最后事件
0:000> !peb ; !teb                           # 进程/线程环境块
0:000> lm                                    # 模块与符号状态
```

| 常用命令                       | 含义                                                                           |
| -------------------------- | ---------------------------------------------------------------------------- |
| `!analyze -v`              | **第一条命令**：自动诊断                                                               |
| `k` / `kb` / `kn` / `~* k` | 调用栈（对应 gdb 的 `bt`，见 [GDB backtrace](0529_Programing_Debug_GDB_Backtrace.md)） |
| `r` / `dv` / `dt`          | 寄存器 / 局部变量 / 类型化显示，对应 [查看变量与内存](0530_Programing_Debug_GDB_Inspect.md)        |
| `d*` / `e*`                | 显示 / 修改内存                                                                    |
| `~`                        | 线程命令（`~*` 所有，`~2s` 切换）                                                       |
| `.` 开头                     | 元命令（`.reload`、`.symfix`、`.ecxr`、`.dump`）                                     |
| `!` 开头                     | 扩展命令（`!analyze`、`!heap`、`!locks`、`!address`）                                 |
| `bp`/`bu`/`ba`             | 断点（`bu` 延迟断点，`ba` 数据断点）                                                      |
| `g` / `p` / `t` / `gu`     | 继续 / 单步跳过 / 单步进入 / 跳出                                                        |

## 常见问题类型与扩展

``` text
0:000> !locks                      # 临界区死锁：谁持有、谁等待（用户态）
0:000> !cs -l                      # 列出被锁定的临界区
0:000> !heap -s ; !heap -stat      # 堆概况与统计；!heap -l 检测泄漏
0:000> !address -summary           # 虚拟内存使用概览（看内存泄漏/碎片）
0:000> !handle                     # 句柄泄漏
0:000> !runaway                    # 各线程 CPU 时间：谁在吃 CPU
0:000> !threads / !clrstack        # .NET：加载 SOS 扩展 .loadby sos clr
0:000> !pool / !irp / !devobj      # 内核/驱动
```

| 问题                      | 方法                                                                        |
| ----------------------- | ------------------------------------------------------------------------- |
| **崩溃（访问冲突 0xC0000005）** | `.ecxr` → `k` → 看寄存器指向的非法地址，`!analyze -v`                                 |
| **死锁/挂起**               | 手动抓两份 dump（或挂起时）：`~* k` 看每个线程等什么，`!locks`                                 |
| **CPU 100%**            | `!runaway` 找线程，`~Ns` + `k` 看栈                                             |
| **内存泄漏**                | 两次转储对比 `!heap -s`；UMDH 工具；`!address -summary`                             |
| **句柄泄漏**                | `!handle 0 f` 统计类型                                                        |
| **蓝屏 BSOD**             | 打开 `C:\Windows\MEMORY.DMP` 或 `Minidump`，`!analyze -v` 给出 bugcheck 代码与出错驱动 |
| **.NET 应用**             | SOS 扩展 `!dumpheap -stat`、`!gcroot`、`!clrstack`、`!pe`                      |

## 获取转储

``` powershell
procdump -ma -e 1 -f "" -x C:\dumps myapp.exe       # Sysinternals ProcDump：崩溃时生成完整转储
procdump -ma <pid>                                   # 立即为运行中进程生成
procdump -ma -h <pid>                                # 进程挂起（hung window）时生成
# 开启 WER 本地转储：
reg add "HKLM\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps" /v DumpFolder /t REG_EXPAND_SZ /d C:\dumps
reg add ...LocalDumps /v DumpType /t REG_DWORD /d 2        # 2 = 完整转储
# 任务管理器：详细信息 → 右键进程 → 创建转储文件
```

对应 Linux 的 [core dump 分析](0532_Programing_Debug_GDB_Core.md)；Visual
Studio 也可打开 `.dmp`，见 [Visual Studio
调试器](0535_Programing_Debug_VisualStudio.md)。

## 实时调试与内核调试

  - **启动并调试**：`File → Launch executable`，或 `windbg -g
    app.exe`；**附加**：`File → Attach to process`；
  - **设为 JIT 调试器**（崩溃时自动弹出）：`windbg -I`；
  - **内核调试**：两台机器（或虚拟机）通过网络（KDNET）、串口、USB 连接；`bcdedit /debug on` +
    `bcdedit /dbgsettings net hostip:... port:50000`，WinDbg → Attach to
    kernel；本机内核调试 `bcdedit /debug on` 后 `kd -kl`。驱动开发见 WDK。
  - 对比 Linux：[QEMU
    调试内核](https://junxnone.github.io/linux/#/0464_Driver_Debug_QEMU)、[kgdb](https://junxnone.github.io/linux/#/0463_Driver_Debug_kgdb)、[oops
    与 panic
    分析](https://junxnone.github.io/linux/#/0462_Driver_Debug_Oops)。

## Time Travel Debugging（TTD）

``` text
File → Launch executable (advanced) → 勾选 "Record process with Time Travel Debugging"
录制完成后得到 .run 文件，可以"向前向后"任意执行：
0:000> g-          # 反向运行（向后继续）
0:000> p- / t-     # 反向单步
0:000> !tt 50      # 跳转到时间线 50%
0:000> dx @$cursession.TTD.Calls("myapp!parse")      # 用 LINQ 查询所有函数调用
```

对应 Linux 的
`rr`；适合**无法重现的偶发崩溃**——录制一次，反复回放，设置**内存访问断点**并反向运行，找出"谁在之前把这个值改坏了"。代价：录制慢
10\~20 倍，文件大。

## 脚本与自动化

``` powershell
cdb -z crash.dmp -c "!analyze -v; k; q" > report.txt           # 批处理分析转储
cdb -c "g;q" -o -G -g myapp.exe                                 # 无界面运行并在崩溃时输出
```

``` text
# 数据模型（dx）与 JavaScript 脚本
0:000> dx Debugger.State.Scripts
0:000> dx @$curprocess.Threads.Select(t => t.Id)
```

\*\*dx（数据模型）\*\*用 LINQ 风格查询调试器对象；JavaScript 扩展可编写自定义命令；与 CI 结合自动符号化崩溃，类似
Linux 的 `gdb -batch`，见 [gdbserver
远程调试](0533_Programing_Debug_GDB_Server.md)。

## 常见问题

1.  **栈上全是 `ntdll!` 与 `??`**：符号没加载或路径不对；`.symfix` + `.reload /f`，`!sym
    noisy` 看原因。
2.  **`!analyze -v` 说 "no symbols"**：缺少该版本的 PDB；确认 `!lmi` 的 PDB GUID 与
    PDB 一致。
3.  **转储太大**：Minidump（`-mp`）较小但信息少；完整转储（`-ma`）最全。
4.  **32 位程序在 64 位转储里栈错乱**：`.load wow64exts` + `!wow64exts.sw` 切到 32
    位上下文。
5.  **想从 Visual Studio 调试转储**：`File → Open → Dump`，更适合有源码的应用调试。
6.  **WinDbg 太复杂**：先掌握 `!analyze -v`、`k`、`~* k`、`dv`、`dt`、`.ecxr` 六个命令。

## 相关文章

  - [Visual Studio 调试器](0535_Programing_Debug_VisualStudio.md)
  - [core dump 分析](0532_Programing_Debug_GDB_Core.md)
  - [调试符号 -g 与 PDB](0526_Programing_Debug_Symbols.md)
  - [MSVC cl](0501_Programing_Compiler_MSVC.md)

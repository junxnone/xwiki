-----

| Title     | Programing Debug VisualStudio                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:15:24Z`                               |
| Updated @ | `2026-12-01T01:15:24Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/535) |

-----

# Visual Studio 调试器

**Visual Studio 调试器**是 Windows 开发者最主要的图形化调试环境，覆盖
C/C++、C\#、Python、JavaScript 等，并能调试**本地进程、远程设备、Linux（通过
SSH/WSL）、崩溃转储**。它把断点、调用栈、监视窗口、内存/反汇编、线程、诊断工具整合在一起，直观易用。概念见
[断点与单步](0525_Programing_Debug_Breakpoint.md)，对应的命令行调试器见 [GDB
断点](0528_Programing_Debug_GDB_Breakpoint.md)、[WinDbg](0536_Programing_Debug_WinDbg.md)。

## 启动调试

| 操作             | 快捷键                                            |
| -------------- | ---------------------------------------------- |
| 开始调试（F5）       | `F5`                                           |
| 不调试运行          | `Ctrl+F5`                                      |
| 停止调试           | `Shift+F5`                                     |
| 重启             | `Ctrl+Shift+F5`                                |
| 附加到进程          | `Ctrl+Alt+P`（Debug → Attach to Process）        |
| 单步进入 / 跳过 / 跳出 | `F11` / `F10` / `Shift+F11`                    |
| 运行到光标处         | `Ctrl+F10`                                     |
| 设置/取消断点        | `F9`                                           |
| 设置下一语句（改变执行位置） | `Ctrl+Shift+F10`                               |
| 全部中断           | `Ctrl+Alt+Break`                               |
| 打开监视/局部变量/调用堆栈 | `Ctrl+Alt+W,1` / `Ctrl+Alt+V,L` / `Ctrl+Alt+C` |

**配置**：Debug 配置使用 `/Od /Zi`（禁用优化，生成 PDB），Release 配置优化后调试体验差（变量被优化），见
[MSVC](0501_Programing_Compiler_MSVC.md)、[调试符号 -g 与
PDB](0526_Programing_Debug_Symbols.md)、[MSBuild](0516_Build_MSBuild.md)。

## 窗口一览

``` mermaid
flowchart TD
    V["Visual Studio 调试窗口"] --> A["自动窗口 Autos 局部变量 Locals 监视 Watch"]
    V --> C["调用堆栈 Call Stack"]
    V --> T["线程 Threads 并行堆栈 Parallel Stacks 任务"]
    V --> M["内存 Memory 寄存器 反汇编 Disassembly"]
    V --> B["断点 Breakpoints 异常设置"]
    V --> D["诊断工具 CPU 使用率 内存使用 事件"]
    V --> I["即时窗口 Immediate 输出 Output"]
```

图中：这些窗口都在**暂停（Break）状态**下展示当前程序状态；监视/即时窗口可以**计算表达式**甚至调用函数，诊断工具在运行时实时绘制
CPU 与内存曲线。

| 窗口                            | 用途                                                                     |
| ----------------------------- | ---------------------------------------------------------------------- |
| **Autos / Locals**            | 当前行附近的变量 / 当前函数所有局部变量，值变化时标红                                           |
| **Watch 1-4**                 | 自定义表达式（`arr[i]`、`ptr->len`、`vec.size()`），可展开结构体；**添加监视**后持续显示          |
| **Call Stack**                | 调用链，双击帧切换上下文，见 [GDB backtrace](0529_Programing_Debug_GDB_Backtrace.md) |
| **Immediate**                 | 即时执行表达式、调用函数、修改变量（`? x + 1`、`x = 5`）                                   |
| **Memory 1-4**                | 原始内存十六进制视图，输入地址或变量名（`&buf`）                                            |
| **Disassembly**               | 反汇编，可按指令单步；与源码交错                                                       |
| **Registers**                 | 寄存器                                                                    |
| **Threads / Parallel Stacks** | 各线程当前位置、**并行堆栈图**直观显示多线程调用关系                                           |
| **Modules**                   | 已加载的 DLL 与符号加载状态（是否加载了 PDB）                                            |
| **Breakpoints**               | 管理所有断点，设置条件/动作                                                         |
| **Diagnostic Tools**          | 实时 CPU、内存、事件；**堆快照**对比泄漏                                               |
| **Exception Settings**        | 配置哪些异常类型中断                                                             |

## 断点的高级功能

``` text
右键断点 → Conditions…：
  - 条件表达式（Conditional Expression）：i == 100 && name == "x"
  - 命中次数（Hit Count）：等于 / 倍数 / 大于等于
  - 筛选器（Filter）：ThreadId = 1234、ProcessName
右键断点 → Actions…：Log a message "i={i}"（日志点：不暂停打印，参数用大括号）
依赖断点（Dependent Breakpoint）：只有先命中另一个断点后才启用
```

| 断点类型                      | 说明                                                                                      |
| ------------------------- | --------------------------------------------------------------------------------------- |
| 行/函数断点                    | 常用                                                                                      |
| **条件断点**                  | 表达式为真才中断                                                                                |
| **日志点（Tracepoint）**       | "命中时记录消息" 并继续，见 [日志调试](0527_Programing_Debug_Logging.md)                                |
| **数据断点（Data Breakpoint）** | 在**内存地址**变化时中断（C++ 本机代码，类似 `watch`），见 [GDB 断点](0528_Programing_Debug_GDB_Breakpoint.md) |
| **异常断点**                  | Debug → Windows → Exception Settings，勾选抛出时中断（Break When Thrown）                         |
| 函数断点                      | `Ctrl+B`，输入函数名/`Class::Method`                                                          |
| 断点组与导入导出                  | 方便共享                                                                                    |

## 数据提示与可视化

  - **DataTips**：暂停时鼠标悬停在变量上显示值，可展开、固定；
  - **Natvis（`.natvis` 文件）**：自定义类型的显示方式（C++ 的 STL 容器内置支持），用 XML
    描述"如何展示某个类的内容"；
  - 图像/大数组可视化器（Image Watch、DataFrame 查看器）；
  - **Make Object ID**：给对象打标记（`1#`），追踪托管对象的生命周期。

## 线程、异步与并行

多线程调试要点：

``` text
Debug → Windows → Threads：  冻结/解冻线程、切换到某线程、给线程命名（Flag）
Parallel Stacks：            用图把所有线程的调用栈合并成树，快速定位谁卡在锁上
Parallel Watch：             同时监视各线程中的同一表达式
Tasks（C#/ async）：          异步任务的堆栈
```

`Debug → Break All` 后看 **Parallel Stacks** 可迅速发现死锁：多个线程停在
`EnterCriticalSection`/`WaitForSingleObject`，见
[多线程调试](0531_Programing_Debug_GDB_Thread.md)；数据竞争可用
[ThreadSanitizer](0540_Programing_Debug_TSan.md) 思路（MSVC 暂无 TSan，可用
Intel Inspector、`/fsanitize=address` 等其他手段）。

## 诊断与分析

| 工具                                            | 功能                                                                                                                          |
| --------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **Diagnostic Tools**                          | 调试时实时 CPU/内存，**Memory Usage → Take Snapshot** 对比托管/本机堆，找泄漏                                                                  |
| **性能探查器（Alt+F2）**                             | CPU Usage、Memory、Instrumentation、.NET 对象分配、数据库                                                                              |
| **IntelliTrace / Time Travel Debugging**（企业版） | 记录历史，可"向后"查看；WinDbg Preview 有 TTD                                                                                           |
| **AddressSanitizer**                          | 项目属性 → C/C++ → 启用 AddressSanitizer（`/fsanitize=address`），见 [AddressSanitizer](0538_Programing_Debug_ASan.md)                |
| **运行时检查**                                     | `/RTC1`（栈与未初始化检查），Debug 默认开                                                                                                 |
| **崩溃转储（.dmp）**                                | `File → Open` 打开转储，看到崩溃线程与调用栈，见 [core dump 分析](0532_Programing_Debug_GDB_Core.md)、[WinDbg](0536_Programing_Debug_WinDbg.md) |
| **代码分析**                                      | `/analyze`、clang-tidy，见 [clang-tidy](0548_Programing_Lint_clangtidy.md)                                                     |

## 符号与源码

``` text
Tools → Options → Debugging → Symbols：
  - 添加符号服务器：Microsoft Symbol Servers（系统 DLL 符号自动下载）
  - 添加本地 PDB 路径与缓存目录
Debug → Windows → Modules：右键 → Load Symbols / Symbol Load Information
Tools → Options → Debugging → General：Enable Just My Code（隐藏库代码）、Enable Source Server Support
```

没有 PDB 时只能看到汇编；**保存每个发布版本的 PDB** 才能分析线上崩溃，见 [调试符号 -g 与
PDB](0526_Programing_Debug_Symbols.md)。

## 调试 Linux 程序

| 方式                | 说明                                                                                                                                        |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **WSL**           | 项目目标选 WSL，直接在本机 Linux 子系统里构建调试（CMake 项目），见 [WSL](https://junxnone.github.io/linux/#/0195_Linux_Install_WSL)                               |
| **远程 Linux（SSH）** | 连接管理器添加主机，VS 在远程用 GDB/gdbserver 调试，见 [gdbserver 远程调试](0533_Programing_Debug_GDB_Server.md)                                                |
| **Docker 容器**     | 容器工具支持调试                                                                                                                                  |
| **CMake 项目**      | `CMakePresets.json` 同时定义 Windows 与 Linux 配置，见 [CMakePresets](0512_Build_Cmake_Presets.md)、[CMake on Windows](0061_Build_Cmake_Windows.md) |

## 远程调试 Windows 设备

``` text
目标机：安装并运行 "Remote Debugger"（msvsmon.exe），配置权限与端口
本机：  项目属性 → Debugging → Debugger to launch：Remote Windows Debugger；设置 Remote Command、Remote Server Name
        或 Debug → Attach to Process → Connection target 填 "机器名:4026"
```

## 常见问题

1.  **断点是空心圆（未命中）**：符号未加载（PDB 不匹配）、代码是优化后的 Release、模块还没加载；看 Modules 窗口。
2.  **`The breakpoint will not currently be hit. No symbols have been
    loaded`**：确认编译为 Debug，清理重建，PDB 与 exe 在同一目录。
3.  **变量 `optimized away`**：Release 优化，改 Debug 或 `/Od`，见
    [优化选项](0499_Programing_Compiler_GCC_Optimize.md) 中的原理。
4.  **调试极慢**：条件断点/数据断点过多、监视了大容器；关闭 "Enable Diagnostic Tools"、限制断点。
5.  **想编辑代码继续运行**：**Edit and Continue**（`/ZI`，仅 x86/x64 Debug）。
6.  **调用第三方库没有源码**：关闭 Just My Code 并配置符号服务器；或看反汇编。
7.  **与 VS Code 的区别**：VS 的调试窗口更丰富，Windows/.NET/C++ 一体化；VS Code 轻量、跨平台，见
    [VS Code 调试配置](0537_Programing_Debug_VSCode.md)。

## 相关文章

  - [WinDbg](0536_Programing_Debug_WinDbg.md)
  - [MSVC cl](0501_Programing_Compiler_MSVC.md)
  - [Visual Studio](0144_Tools_VisualStudio.md)
  - [调试符号 -g 与 PDB](0526_Programing_Debug_Symbols.md)

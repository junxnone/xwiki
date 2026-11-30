---
Title | Programing Debug Breakpoint
-- | --
Created @ | `2026-11-30T20:12:30Z`
Updated @| `2026-11-30T20:12:30Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/525)

---
# 断点与单步

**调试（debugging）**是让程序"慢下来"，在特定位置**暂停**，检查变量、调用栈与内存，一步步观察执行流程，从而定位 bug 的过程。**断点（breakpoint）**与**单步（stepping）**是所有调试器（GDB、LLDB、Visual Studio、VS Code、PyCharm）共有的核心概念，学会它们比反复 `printf` 高效得多。具体工具见 [GDB 断点](0528_Programing_Debug_GDB_Breakpoint.md)、[LLDB](0534_Programing_Debug_LLDB.md)、[Visual Studio 调试器](0535_Programing_Debug_VisualStudio.md)。

## 断点是什么

```mermaid
flowchart LR
    A["程序正常运行"] --> B["到达断点位置"]
    B --> C["调试器接管 程序暂停"]
    C --> D["检查 变量 调用栈 内存 寄存器"]
    D --> E{"下一步"}
    E -->|"继续"| A
    E -->|"单步"| F["执行一行或一条指令 再次暂停"]
    F --> D
```

图中：断点让程序在**指定位置暂停**，控制权交给调试器；你可以检查状态，然后选择**继续运行**到下一个断点，或**单步**一步一步前进。

**实现原理**（以 x86 为例）：调试器把断点处的第一个字节**替换成 `int3` 指令（`0xCC`）**；CPU 执行到该处触发异常，操作系统通知调试器，调试器恢复原字节、展示状态，继续时再还原；还有**硬件断点**（使用 CPU 调试寄存器 DR0–DR3，数量有限但**不修改代码**，可监视内存读写）。

## 断点的种类

| 类型 | 说明 | 用途 |
| -- | -- | -- |
| **行断点** | 在源码某一行 | 最常用 |
| **函数断点** | 在函数入口 | 不知道在哪一行时 |
| **条件断点** | 仅当条件为真时暂停（`i == 100`） | 循环中的第 N 次、特定输入 |
| **命中次数** | 第 N 次命中才停 | 偶发问题 |
| **日志点（logpoint/tracepoint）** | 命中时**打印消息但不暂停** | 替代 `printf`，无需改代码重编译 |
| **观察点（watchpoint）/数据断点** | **变量被读/写时**暂停 | 追查"谁把这个值改坏了" |
| **异常断点** | 抛出异常/崩溃信号时暂停 | 定位异常来源 |
| **临时断点** | 命中一次后自动删除（`tbreak`） | "运行到这里" |
| **事件断点** | 系统调用、加载库、线程创建 | 底层问题，见 [GDB 断点](0528_Programing_Debug_GDB_Breakpoint.md) |

观察点尤其强大：不知道哪段代码破坏了某个全局变量或缓冲区时，对它设置写观察点，**每个写入者都会暴露**。

## 单步命令

| 操作 | 含义 | GDB | VS Code / Visual Studio |
| -- | -- | -- | -- |
| **继续（Continue）** | 运行到下一个断点或结束 | `c` | `F5` |
| **单步跳过（Step Over）** | 执行当前行，**不进入**被调用函数 | `n`（next） | `F10` |
| **单步进入（Step Into）** | 如果当前行有函数调用，**进入**该函数 | `s`（step） | `F11` |
| **单步跳出（Step Out）** | 运行到当前函数返回 | `finish` | `Shift+F11` |
| **运行到光标** | 运行到指定行 | `until`/`tbreak + c` | `Ctrl+F10` |
| **指令级单步** | 按汇编指令走 | `si`/`ni` | 反汇编视图中单步 |
| **重新开始/停止** | | `run` / `kill` | `Ctrl+Shift+F5` / `Shift+F5` |

选择技巧：**Step Over 为默认**，只有想看某个函数内部时才 Step Into；已经进入不想看了就 Step Out。

```c
int compute(int x) { return x * 2; }       // 第 1 行
int main(void) {
    int a = 5;                              // 第 4 行
    int b = compute(a);                     // 第 5 行：Step Over → 直接到第 6 行；Step Into → 进入 compute
    printf("%d\n", b);                      // 第 6 行
}
```

## 调试时检查什么

| 窗口 | 内容 |
| -- | -- |
| **调用栈（Call Stack）** | 当前函数是被谁调用的，沿栈帧切换查看局部变量，见 [GDB backtrace](0529_Programing_Debug_GDB_Backtrace.md) |
| **局部变量/自动变量（Locals/Autos）** | 当前作用域的变量值，自上次步骤改变的会高亮 |
| **监视（Watch）** | 自定义表达式（`arr[i]`、`ptr->len`、`a+b`），每次暂停重新计算 |
| **内存视图** | 原始字节，查看缓冲区、结构体布局，见 [查看变量与内存](0530_Programing_Debug_GDB_Inspect.md) |
| **寄存器/反汇编** | 底层问题、优化后代码 |
| **线程** | 多线程程序的各线程状态，见 [多线程调试](0531_Programing_Debug_GDB_Thread.md) |
| **断点列表** | 管理（启用/禁用/条件/日志） |
| **调试控制台** | 在当前上下文执行表达式或命令 |

## 调试的基本方法

1. **复现**：先找到**稳定复现**的步骤与最小输入；偶发问题用日志点、条件断点、[AddressSanitizer](0538_Programing_Debug_ASan.md) 辅助。
2. **缩小范围**：在可疑区域的**入口与出口**各放一个断点，检查数据是否在此区间内变坏（**二分法**，与 [bisect](0471_Tools_Git_bisect.md) 类似的思想）。
3. **提出假设再验证**：看到异常值时问"这个值是谁写的？"，用观察点或回溯调用栈找到来源。
4. **关注变化**：单步观察每一步前后变量如何变化，**哪一步和预期不符，bug 就在那一步附近**。
5. **修复后验证**：重新跑复现步骤，并补一个回归测试，见 [测试概览](0231_Programing_test.md)。
6. **记录**：把结论写进提交信息，见 [提交信息规范](0469_Tools_Git_ConventionalCommits.md)。

## 让程序可调试

| 要求 | 说明 |
| -- | -- |
| **带调试信息编译**（`-g`/`/Zi`） | 否则只能看到汇编与地址，见 [调试符号 -g 与 PDB](0526_Programing_Debug_Symbols.md) |
| **关闭或降低优化**（`-O0`/`-Og`） | 优化后变量会 `<optimized out>`、代码重排、函数内联，单步会"跳行"，见 [优化选项](0499_Programing_Compiler_GCC_Optimize.md) |
| 保留符号文件 | 发布版保留 `.debug`/PDB 以便线上崩溃分析，见 [core dump 分析](0532_Programing_Debug_GDB_Core.md) |
| 源码与二进制版本一致 | 否则行号错位 |

## 其他调试手段

| 手段 | 适合 |
| -- | -- |
| **日志调试** | 生产环境、并发/时序问题，见 [日志调试](0527_Programing_Debug_Logging.md) |
| 断言 `assert` | 尽早暴露不变量被破坏 |
| 运行时检查 | [AddressSanitizer](0538_Programing_Debug_ASan.md)、[UndefinedBehaviorSanitizer](0539_Programing_Debug_UBSan.md)、[ThreadSanitizer](0540_Programing_Debug_TSan.md)、[Valgrind](0541_Programing_Debug_Valgrind.md) |
| 核心转储 | 崩溃后事后分析 |
| 反向调试（rr、GDB reverse） | 回放时间，找"谁在之前改了它" |
| 跟踪 | `strace`、`ltrace`、`perf`、eBPF，见 [strace](https://junxnone.github.io/linux/#/0343_Tools_Trace_strace) |

## 常见问题

1. **断点显示灰色/"未绑定"**：没有调试信息、源文件与二进制不匹配、代码被优化掉或模块还没加载。
2. **断点命中但变量值不对（`<optimized out>`）**：优化导致，用 `-O0`/`-Og` 重编。
3. **Step Into 进了库函数看不到源码**：用 Step Out，或设置"仅我的代码"，GDB 用 `skip`/`step` 与 `finish`。
4. **条件断点让程序极慢**：每次命中都要由调试器判断；对热点循环用硬件断点或在代码里加 `if` 条件。
5. **多线程时单步被其他线程打断**：设置"只在当前线程运行"（scheduler-locking），见 [多线程调试](0531_Programing_Debug_GDB_Thread.md)。
6. **想在无源码的二进制中调试**：在反汇编视图下断点、单步指令，使用符号与 [库查看工具](0011_Programing_Library_Tools.md)。

## 相关文章

- [GDB 断点](0528_Programing_Debug_GDB_Breakpoint.md)
- [调试符号 -g 与 PDB](0526_Programing_Debug_Symbols.md)
- [日志调试](0527_Programing_Debug_Logging.md)
- [VS Code 调试配置](0537_Programing_Debug_VSCode.md)


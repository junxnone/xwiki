-----

| Title     | Programing Debug GDB Thread                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T20:13:05Z`                               |
| Updated @ | `2026-11-30T20:13:05Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/531) |

-----

# 多线程调试

多线程程序的 bug（数据竞争、死锁、线程间时序）最难调试：**问题随时序出现、难以稳定复现**，调试本身（暂停、单步）又会改变时序。GDB
提供**线程管理**命令，可以查看所有线程的栈、在线程间切换、控制哪些线程运行。基础断点见 [GDB
断点](0528_Programing_Debug_GDB_Breakpoint.md)，栈回溯见 [GDB
backtrace](0529_Programing_Debug_GDB_Backtrace.md)。

## 查看线程

``` text
(gdb) info threads
  Id   Target Id                                   Frame
* 1    Thread 0x7ffff7d8a740 (LWP 4120) "app"      main () at demo.c:30
  2    Thread 0x7ffff7d89640 (LWP 4124) "worker-1" 0x00007ffff7e9a117 in __futex_abstimed_wait_common64 () from libc.so.6
  3    Thread 0x7ffff7588640 (LWP 4125) "worker-2" consume (q=0x5555555592a0) at queue.c:77
(gdb) thread 3                    # 切换当前线程为 3（之后 bt、print、frame 针对它）
(gdb) thread name worker-A        # 给当前线程命名
(gdb) thread apply all bt         # 对所有线程执行 bt：一次看清每个线程在干什么
(gdb) thread apply all bt full
(gdb) thread apply 2 3 bt         # 指定线程
(gdb) taas p errno                # thread apply all -s：忽略错误
(gdb) info threads -gid
```

`*` 标记当前线程；`Target Id` 含 pthread 标识和 **LWP（轻量进程号，即 Linux 内核线程 ID）**，对应
`ps -L`/`top -H` 中的 TID，见 [线程与
futex](https://junxnone.github.io/linux/#/0369_Linux_Kernel_Futex)。线程名（`pthread_setname_np`、`prctl(PR_SET_NAME)`）让输出更可读。

**用 `thread apply all bt` 看全部线程的栈**是排查**卡死、死锁**的第一招：

``` text
Thread 2: __lll_lock_wait → pthread_mutex_lock(&mutex_a) in transfer() at bank.c:41
Thread 3: __lll_lock_wait → pthread_mutex_lock(&mutex_b) in transfer() at bank.c:42
```

两个线程各自等待对方持有的锁，典型的 **AB-BA 死锁**，见
[死锁](https://junxnone.github.io/linux/#/0352_Linux_Debug_Deadlock)。

## 断点与线程

``` text
(gdb) b worker.c:50 thread 3          # 仅线程 3 命中该断点
(gdb) b worker.c:50 thread 3 if id == 5
(gdb) b consume if $_thread == 2      # $_thread：当前线程号变量
(gdb) tbreak main
(gdb) info breakpoints
```

``` mermaid
flowchart TD
    S["多线程程序运行中"] --> B["某线程命中断点"]
    B --> M{"调度模式"}
    M -->|"all-stop 默认"| A["所有线程都停止 检查全部"]
    M -->|"non-stop"| N["只停命中的线程 其他继续运行"]
    A --> C["继续 c 时所有线程恢复"]
    N --> D["可单独恢复某线程"]
```

图中：GDB 默认 **all-stop 模式**——任一线程触发断点就**停止所有线程**，便于一致地观察全局状态；**non-stop
模式**只停该线程，其余继续运行，更接近真实时序，但使用更复杂。

## 控制线程调度：scheduler-locking

单步（`next`/`step`）时，其他线程也在运行，可能"抢走"控制或让变量被别的线程改变。用 `scheduler-locking`
控制：

``` text
(gdb) set scheduler-locking on        # 只让当前线程运行（其他线程冻结）；单步行为可预测
(gdb) set scheduler-locking step      # 仅在单步时锁定，continue 时全部运行（推荐折中）
(gdb) set scheduler-locking off       # 默认：所有线程自由运行
(gdb) show scheduler-locking
```

| 值         | 效果                        | 适用                      |
| --------- | ------------------------- | ----------------------- |
| `off`（默认） | 继续/单步时所有线程都运行             | 观察真实并发                  |
| `step`    | 单步时只运行当前线程，`continue` 时全部 | **日常推荐**：单步不被打扰         |
| `on`      | 一直只运行当前线程                 | 严格逐线程检查；其他线程被冻结可能引起死锁假象 |
| `replay`  | 回放时                       | 反向调试                    |

## 切换线程调试与线程事件

``` text
(gdb) set print thread-events on      # 线程创建/退出时提示 "[New Thread ...]"
(gdb) catch syscall futex             # 观察同步原语的系统调用
(gdb) catch clone                     # 线程创建
(gdb) set follow-fork-mode child      # fork 时跟随子进程
(gdb) set detach-on-fork off          # 同时调试父子进程
(gdb) info inferiors                  # 进程（inferior）列表
(gdb) inferior 2                      # 切换被调试进程
(gdb) handle SIGUSR1 nostop noprint pass     # 控制信号处理
```

信号见
[信号机制](https://junxnone.github.io/linux/#/0370_Linux_Kernel_Signal)；线程库与调试支持依赖
`libthread_db`，`info threads` 显示 `Thread 0x... (LWP ...)` 说明 thread\_db
已加载。

## 排查并发 bug 的方法

| 问题          | 方法                                                                                                       |
| ----------- | -------------------------------------------------------------------------------------------------------- |
| **死锁/卡住**   | `gdb -p PID`，`thread apply all bt`，找出每个线程等待的锁与持有者；打印互斥锁内部 `p mutex`（`__data.__owner` 是持有者线程的 LWP）        |
| **数据竞争**    | 用 [ThreadSanitizer](0540_Programing_Debug_TSan.md) 自动检测；`watch` 变量观察是哪个线程写入，`info threads` 看写入线程         |
| **偶发崩溃**    | core dump 后 `thread apply all bt`，见 [core dump 分析](0532_Programing_Debug_GDB_Core.md)；检查崩溃线程与其他线程共享对象的状态 |
| **时序问题**    | 日志（带线程 ID 与时间戳）而不是断点，见 [日志调试](0527_Programing_Debug_Logging.md)；`rr` 录制回放                                |
| **线程泄漏/过多** | 用 `info threads` 统计线程数量；检查创建点（`catch clone` + `bt`）                                                      |
| **线程池任务丢失** | 在入队/出队处设条件断点（线程号/任务 id）                                                                                  |

``` text
(gdb) p mutex
$1 = {__data = {__lock = 2, __count = 0, __owner = 4125, ...}}     # owner=4125 即 LWP 4125 的线程持有锁
(gdb) thread find 4125                                              # 找到 LWP 对应线程
Thread 3 has target id 'Thread 0x7ffff7588640 (LWP 4125)'
```

## 其他工具

| 工具                                   | 用途                                                                                                                                      |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| **rr**                               | 录制运行（单线程化调度），之后**确定性地重放**，可反向单步（`reverse-continue`），非常适合重现竞态                                                                            |
| **Helgrind / DRD**（Valgrind）         | 检测数据竞争与锁序问题，见 [Valgrind](0541_Programing_Debug_Valgrind.md)                                                                             |
| **ThreadSanitizer**                  | 编译插桩，低开销检测竞争，见 [ThreadSanitizer](0540_Programing_Debug_TSan.md)                                                                         |
| `pstack`/`eu-stack`                  | 不打断进程地获取线程栈                                                                                                                             |
| `top -H`、`ps -L`、`/proc/<pid>/task/` | 查看线程 CPU 与状态，见 [ps 与 pstree](https://junxnone.github.io/linux/#/0246_Tools_Process_ps)                                                  |
| Visual Studio / VS Code              | Threads、Parallel Stacks 窗口，见 [Visual Studio 调试器](0535_Programing_Debug_VisualStudio.md)、[VS Code 调试配置](0537_Programing_Debug_VSCode.md) |
| 内核                                   | `lockdep` 检测内核死锁                                                                                                                        |

## 常见问题

1.  **单步时程序行为变了**：其他线程在运行；`set scheduler-locking step`。
2.  **断点命中太多/被别的线程触发**：断点加 `thread N` 或条件 `$_thread == N`。
3.  **`Cannot find new threads: generic error`**：缺少
    libthread\_db，或权限（ptrace 限制 `kernel.yama.ptrace_scope`）。
4.  **加断点后 bug 消失**：时序依赖（海森堡 bug），用日志/TSan/rr。
5.  **想只让一个线程停，其他继续**：`set non-stop on`（需在连接前设置），并用 `continue
    -a`/`interrupt`。
6.  **协程/异步框架看不到"逻辑线程"**：协程多路复用到少量线程上，用语言/框架的调试器视图（如 Python asyncio、Rust
    tokio-console）。

## 相关文章

  - [GDB backtrace](0529_Programing_Debug_GDB_Backtrace.md)
  - [ThreadSanitizer](0540_Programing_Debug_TSan.md)
  - [core dump 分析](0532_Programing_Debug_GDB_Core.md)
  - [GDB 断点](0528_Programing_Debug_GDB_Breakpoint.md)

-----

| Title     | Programing Debug GDB Core                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T20:13:11Z`                               |
| Updated @ | `2026-11-30T20:13:11Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/532) |

-----

# core dump 分析

程序崩溃（段错误、`abort`、未捕获异常）时，操作系统可以把进程当时的**内存、寄存器、栈**保存成一个 **core
文件（核心转储）**。之后无需复现，用 GDB 加载 core
就能**事后还原崩溃现场**：看崩溃的指令、调用栈、变量值。这对**线上偶发崩溃**与无法附加调试器的环境至关重要。内核侧机制见
[core
dump](https://junxnone.github.io/linux/#/0349_Linux_Debug_CoreDump)。

## 生成 core 文件

``` mermaid
flowchart LR
    A["进程收到致命信号 SIGSEGV SIGABRT SIGBUS SIGFPE"] --> B["内核检查 ulimit -c 与 core_pattern"]
    B -->|"ulimit -c 为 0"| X["不生成"]
    B -->|"允许"| C["写 core 文件 或 管道交给 coredumpctl apport"]
    C --> D["gdb 程序 core 事后分析"]
```

图中：是否生成 core 由**资源限制 `ulimit -c`**
决定，写到哪里/如何处理由\*\*`kernel.core_pattern`\*\*
决定；很多发行版把 core 交给 systemd-coredump 或 apport 管理，而不是直接写文件。

``` bash
ulimit -c                              # 0 表示禁用
ulimit -c unlimited                    # 当前 shell 允许生成 core（只对此 shell 及子进程）
cat /proc/sys/kernel/core_pattern      # core 如何命名/处理
# 示例输出：
#   core                               ← 当前目录下生成 core
#   |/lib/systemd/systemd-coredump %P %u %g %s %t %c %h   ← 交给 systemd-coredump
#   |/usr/share/apport/apport ...      ← Ubuntu 的 apport
sudo sysctl -w kernel.core_pattern=/var/crash/core.%e.%p.%t        # 自定义：程序名.pid.时间戳
echo '/var/crash/core.%e.%p.%t' | sudo tee /proc/sys/kernel/core_pattern
sudo sysctl -w kernel.core_uses_pid=1
sudo sysctl -w fs.suid_dumpable=2      # 允许 setuid 程序 dump（注意安全）
# 在服务中：systemd 单元 LimitCORE=infinity
# 永久：/etc/security/limits.conf  *  soft  core  unlimited
```

| `core_pattern` 占位符 | 含义        |
| ------------------ | --------- |
| `%e`               | 可执行文件名    |
| `%p`               | 进程 PID    |
| `%t`               | UNIX 时间戳  |
| `%s`               | 触发信号编号    |
| `%h`               | 主机名       |
| `%u` / `%g`        | UID / GID |

测试生成：

``` c
// crash.c
int main(void) { int *p = 0; *p = 42; return 0; }
```

``` bash
gcc -g -O0 crash.c -o crash
ulimit -c unlimited && ./crash        # Segmentation fault (core dumped)
ls core*                               # 或 coredumpctl list
```

## 使用 GDB 分析

``` bash
gdb ./crash core                       # 程序可执行文件必须与产生 core 时的版本一致（含符号）
# 输出：Program terminated with signal SIGSEGV, Segmentation fault.
#       #0  0x0000555555555138 in main () at crash.c:1
(gdb) bt                               # 崩溃时的调用栈，见 GDB backtrace
(gdb) frame 0
(gdb) info locals ; p p                # p = (int *) 0x0 → 对空指针写入
(gdb) info registers
(gdb) x/5i $pc                         # 崩溃指令附近的汇编
(gdb) thread apply all bt              # 多线程：看全部线程，见 多线程调试
(gdb) info sharedlibrary               # 加载的库
(gdb) p $_siginfo                      # 信号详情（崩溃地址 si_addr）
```

``` bash
# 一次性批处理输出（CI/脚本）
gdb -batch -ex "bt" -ex "info threads" -ex "thread apply all bt full" ./crash core > report.txt
```

核心流程：**`bt` 找崩溃位置 → 切到自己的帧 → 查看变量/指针 → 推断原因**。分析所需的符号信息见 [调试符号 -g 与
PDB](0526_Programing_Debug_Symbols.md)；**没有符号时只有地址**，需要匹配的调试符号或
`addr2line`。

## 用 systemd-coredump / coredumpctl

现代发行版（Fedora、Arch、Ubuntu 可选）使用 **systemd-coredump** 集中保存与管理：

``` bash
coredumpctl list                       # 所有崩溃记录：时间、PID、信号、程序
coredumpctl info 1234                  # 某次崩溃详情（含栈回溯摘要）
coredumpctl gdb 1234                   # 直接用 gdb 打开该 core（自动取可执行文件）
coredumpctl dump 1234 -o core.1234     # 导出为文件
coredumpctl debug                      # 最近一次崩溃
journalctl -u myapp --since today      # 日志中的崩溃信息，见 journalctl
# 配置：/etc/systemd/coredump.conf：Storage=external  Compress=yes  MaxUse=2G  ExternalSizeMax=...
```

core 存放在 `/var/lib/systemd/coredump/`（压缩）。系统管理见
[journalctl](https://junxnone.github.io/linux/#/0257_Tools_OS_journalctl)。Ubuntu
默认使用 **apport**（`/var/crash`，`apport-unpack`），也可改为传统 core 文件：`sudo
systemctl disable apport`。

## 符号与环境匹配

| 要求         | 说明                                                                                                                  |
| ---------- | ------------------------------------------------------------------------------------------------------------------- |
| **同一份二进制** | 版本、构建完全一致；用 **Build ID** 对应：`file core`、`eu-unstrip -n --core core`                                                 |
| **调试符号**   | 发布版 `strip` 后需要另存的 `.debug` 文件，见 [调试符号 -g 与 PDB](0526_Programing_Debug_Symbols.md)                                  |
| **系统库符号**  | `apt install libc6-dbg`；或 **debuginfod**：`export DEBUGINFOD_URLS=https://debuginfod.ubuntu.com`，gdb 自动按 Build ID 下载 |
| **共享库版本**  | 崩溃机器的库与分析机器不同会导致栈错乱；使用 `set sysroot`/`set solib-search-path`，或在同镜像容器中分析                                             |
| **架构一致**   | 跨架构分析用 `gdb-multiarch`                                                                                              |

``` text
(gdb) set sysroot /path/to/target-rootfs
(gdb) set solib-search-path /path/to/libs
(gdb) set debug-file-directory /usr/lib/debug
```

## 容器与服务中的 core

| 场景         | 注意                                                                                             |
| ---------- | ---------------------------------------------------------------------------------------------- |
| Docker     | core 由**宿主机**的 `core_pattern` 决定；容器内 `ulimit -c` 需 `--ulimit core=-1`；pattern 为管道时需宿主机处理       |
| Kubernetes | 需要挂载 core 目录或使用崩溃收集工具；注意磁盘占用                                                                   |
| systemd 服务 | `LimitCORE=infinity`；崩溃由 systemd-coredump 收集                                                   |
| 容器内分析      | 使用与生产相同的镜像（含符号）进入调试，见 [Docker](https://junxnone.github.io/linux/#/0295_Linux_Container_Docker) |

## 主动生成 core（不杀死进程）

``` bash
gcore -o /tmp/snap 1234                # 对运行中进程生成 core 快照（进程继续运行，短暂暂停）
(gdb) generate-core-file               # gdb 内：附加后生成
kill -ABRT 1234                        # 让进程 abort 并产生 core（会终止进程）
kill -QUIT 1234                        # 某些程序（Java）打印线程栈，C 程序默认 core
echo 0x33 > /proc/1234/coredump_filter # 控制包含哪些内存类型（共享内存、大页…）
```

适合**卡死/高 CPU/内存异常**的线上进程：先 `gcore` 保存现场，再重启服务恢复业务，离线慢慢分析；死锁分析见
[多线程调试](0531_Programing_Debug_GDB_Thread.md)、[死锁](https://junxnone.github.io/linux/#/0352_Linux_Debug_Deadlock)。

## 安全与体积

  - core 包含**进程全部内存**，可能有**密码、密钥、个人数据**：限制访问权限、加密保存、及时清理；
  - 体积等于进程内存（GB 级常见）：`coredump_filter`
    排除不需要的映射，压缩（`Compress=yes`），限制保留量；
  - `madvise(MADV_DONTDUMP)`、`prctl(PR_SET_DUMPABLE, 0)` 标记敏感内存不入 core；
  - 崩溃处理程序（Breakpad/Crashpad/Sentry）生成**更小的 minidump**
    并上传，适合客户端分发软件，Windows 对应 **dump +
    PDB**，见 [WinDbg](0536_Programing_Debug_WinDbg.md)、[Visual Studio
    调试器](0535_Programing_Debug_VisualStudio.md)。

## 常见问题

1.  **`ulimit -c unlimited` 后仍无 core**：`core_pattern` 管道到处理程序（用
    `coredumpctl`）；磁盘权限/空间；程序是 setuid；容器限制；在服务中需 `LimitCORE`。
2.  **gdb 提示 `warning: core file may not match specified executable
    file`**：二进制与 core 不匹配，找对应版本的构建与符号。
3.  **`bt` 全是 `??`**：缺符号或库不匹配；debuginfod、`set sysroot`。
4.  **core 太大无法传输**：`gzip`/`zstd`，或在崩溃机上直接批处理 `gdb -batch` 只带回报告。
5.  **非 C 程序**：Python 崩溃用 `faulthandler`、`python-dbg`（`py-bt` 显示 Python
    栈）；Java 用 hs\_err 日志、`jstack`。
6.  **想要崩溃时自动报告**：安装信号处理器调用 `backtrace()`，或使用 Crashpad/Breakpad；见
    [日志调试](0527_Programing_Debug_Logging.md)。

## 相关文章

  - [GDB backtrace](0529_Programing_Debug_GDB_Backtrace.md)
  - [调试符号 -g 与 PDB](0526_Programing_Debug_Symbols.md)
  - [多线程调试](0531_Programing_Debug_GDB_Thread.md)
  - [AddressSanitizer](0538_Programing_Debug_ASan.md)

-----

| Title     | Programing Debug Logging                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T20:12:41Z`                               |
| Updated @ | `2026-11-30T20:12:41Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/527) |

-----

# 日志调试

**日志调试**（俗称"printf
调试"）是通过在程序里输出信息来观察执行过程：不暂停程序，适用于**并发/时序问题、生产环境、无法附加调试器的场景**。它简单、普适，但随意堆
`printf` 会让代码杂乱；用**结构化的日志系统**（级别、时间戳、上下文、可开关）才是工程化的做法。与交互式调试互补，见
[断点与单步](0525_Programing_Debug_Breakpoint.md)。

## 为什么用日志

| 场景             | 为何适合日志                                                                                                |
| -------------- | ----------------------------------------------------------------------------------------------------- |
| **多线程/竞态**     | 断点会改变时序、掩盖 bug（海森堡 bug）；日志干扰小，见 [ThreadSanitizer](0540_Programing_Debug_TSan.md)                      |
| **生产环境**       | 不能暂停服务，不能挂调试器；日志是唯一可见性                                                                                |
| **长时间运行/偶发**   | 断点无法一直守着；日志记录下现场                                                                                      |
| **分布式系统**      | 多个进程协作，需要跨服务关联日志                                                                                      |
| **无调试信息/远程设备** | 嵌入式设备串口日志，内核 `printk`，见 [printk 与 dmesg](https://junxnone.github.io/linux/#/0459_Driver_Debug_printk) |
| 复盘             | 事后分析问题发生前的过程                                                                                          |

## 日志级别

| 级别                 | 含义          | 例子        |
| ------------------ | ----------- | --------- |
| `TRACE`            | 极详细的流程      | 每次函数进入    |
| `DEBUG`            | 调试信息（开发时开启） | 变量值、分支选择  |
| `INFO`             | 重要的正常事件     | 服务启动、请求完成 |
| `WARN`             | 异常但可恢复      | 重试、配置缺省   |
| `ERROR`            | 操作失败        | 请求处理失败、异常 |
| `FATAL`/`CRITICAL` | 程序无法继续      | 初始化失败     |

通过**配置级别**控制输出量：开发用 `DEBUG`，生产用 `INFO`；出问题时动态调到 `DEBUG` 取证。

## 好日志的要素

``` text
2025-03-01T10:15:30.123+08:00 ERROR [worker-3] order-service req=7f3a9c order=1024 user=88  payment failed: timeout after 3000ms (attempt 2/3)
```

| 要素                              | 说明                             |
| ------------------------------- | ------------------------------ |
| **时间戳**（带时区与毫秒，推荐 ISO 8601/UTC） | 还原顺序、对齐多机日志                    |
| **级别**                          | 过滤                             |
| **线程/进程 ID**、模块名                | 并发问题定位                         |
| **请求/追踪 ID（correlation id）**    | **串起一个请求经过的所有服务**，分布式排错关键      |
| **上下文字段**                       | 用户、订单、参数（避免敏感信息）               |
| **明确的消息**                       | 说明**发生了什么、为什么、做了什么**，包含关键值与错误码 |
| **一行一事件**                       | 便于 `grep`/解析                   |

**结构化日志**（JSON）更适合机器处理：

``` json
{"ts":"2025-03-01T02:15:30.123Z","level":"error","msg":"payment failed","order":1024,"user":88,"err":"timeout","elapsed_ms":3000,"trace_id":"7f3a9c"}
```

## 各语言的日志库

| 语言         | 库                                                                                                                 |
| ---------- | ----------------------------------------------------------------------------------------------------------------- |
| C/C++      | `spdlog`、`glog`、`log4cplus`、Boost.Log；简易宏 `LOG_DEBUG(fmt, ...)` 附带 `__FILE__`/`__LINE__`                          |
| Python     | 标准库 `logging`、`loguru`、`structlog`，见 [Python Debug](0321_Programing_Python_Debug.md)                              |
| Java       | SLF4J + Logback/Log4j2                                                                                            |
| JavaScript | `pino`、`winston`、浏览器 `console`                                                                                    |
| Go         | `log/slog`、zap、zerolog                                                                                            |
| Rust       | `log` + `env_logger`，`tracing`                                                                                    |
| Shell      | `logger` 命令写 syslog，`set -x` 跟踪，见 [脚本调试 set -x](https://junxnone.github.io/linux/#/0220_Tools_Shell_Script_Debug) |

``` c
// C：简易可开关日志宏
#include <stdio.h>
#include <time.h>
extern int g_log_level;
#define LOG(lvl, fmt, ...) do { if ((lvl) >= g_log_level) \
    fprintf(stderr, "[%s] %s:%d %s(): " fmt "\n", #lvl, __FILE__, __LINE__, __func__, ##__VA_ARGS__); } while (0)
#define LOG_DEBUG(...) LOG(0, __VA_ARGS__)
#define LOG_INFO(...)  LOG(1, __VA_ARGS__)
#define LOG_ERROR(...) LOG(3, __VA_ARGS__)
// 用法：LOG_ERROR("open %s failed: %s", path, strerror(errno));
```

``` python
# Python logging
import logging
logging.basicConfig(level=logging.INFO,
    format="%(asctime)s %(levelname)s [%(threadName)s] %(name)s: %(message)s")
log = logging.getLogger("order")
log.info("start order=%s user=%s", order_id, user_id)       # 用参数而非字符串拼接（未输出时不求值）
try:
    pay(order_id)
except Exception:
    log.exception("payment failed order=%s", order_id)      # 自动带完整栈回溯
```

## 日志调试的技巧

1.  **在边界处记录**：函数入口/出口、外部调用前后（输入输出与耗时）、分支决策点；
2.  **记录"为什么"与关键值**，不只写"here1"、"here2"；
3.  **`stderr` 无缓冲**，崩溃前的最后日志不会丢；`stdout` 重定向到文件时是**全缓冲**，程序崩溃可能丢失尾部，必要时
    `fflush` 或 `setvbuf`；
4.  **采样/限速**：热点路径用计数或周期性输出，防止拖慢（日志是同步 I/O 时尤其明显）；
5.  **不要记录密码、令牌、个人隐私**，必要时脱敏；
6.  **异步日志**：高吞吐服务用异步队列，避免阻塞业务线程；
7.  **日志本身有 bug**：在日志参数里调用有副作用的函数、字符串化大对象会影响性能与行为。

## 内核与系统日志

``` bash
dmesg -T | tail                            # 内核环形缓冲，见 dmesg
journalctl -u myservice -f --since "10 min ago" -p warning     # systemd 服务日志，见 journalctl
journalctl -b -1                           # 上次启动的日志
tail -f /var/log/syslog | grep -i error    # 传统文件日志，见 rsyslog
logger -t myapp "message"                  # 命令行写系统日志
strace -f -e trace=openat,connect ./app 2>&1 | tee trace.log      # 不改代码的"系统调用日志"
ltrace ./app                               # 库函数调用
```

动态调试输出（不改代码、不重编译）：内核 `dynamic debug`，用户态的 **uprobe/USDT/bpftrace**
可在运行中的进程上插入"日志点"，见 [dynamic
debug](https://junxnone.github.io/linux/#/0460_Driver_Debug_DynamicDebug)、[strace](https://junxnone.github.io/linux/#/0343_Tools_Trace_strace)。调试器的\*\*日志点（logpoint）\*\*与
VS Code 的 Logpoint 同理，见 [VS Code 调试配置](0537_Programing_Debug_VSCode.md)。

## 集中化日志与分析

| 层次     | 工具                                                                                            |
| ------ | --------------------------------------------------------------------------------------------- |
| 本地轮转   | `logrotate`（防止磁盘写满），见 [logrotate](https://junxnone.github.io/linux/#/0276_Tools_OS_logrotate) |
| 收集     | Filebeat、Fluent Bit、Vector、journald                                                           |
| 存储与检索  | Elasticsearch、**Loki**、ClickHouse                                                             |
| 可视化与告警 | Kibana、Grafana                                                                                |
| 追踪     | OpenTelemetry、Jaeger（跨服务调用链，配合 trace id）                                                      |

## 日志与其他调试手段的选择

| 手段                                          | 优点                                                         | 缺点                           |
| ------------------------------------------- | ---------------------------------------------------------- | ---------------------------- |
| **日志**                                      | 不暂停、可在生产使用、保留历史                                            | 需要预先埋点；需重新部署；可能影响性能；信息量取决于预见 |
| [断点调试](0525_Programing_Debug_Breakpoint.md) | 交互、可看任意状态、无需改代码                                            | 暂停程序，改变时序；不适合生产              |
| [Sanitizer](0538_Programing_Debug_ASan.md)  | 自动发现内存/UB/竞争                                               | 性能开销，需重新编译                   |
| 断言                                          | 早期暴露错误                                                     | 发布版常被关闭                      |
| 核心转储                                        | 事后完整现场，见 [core dump 分析](0532_Programing_Debug_GDB_Core.md) | 体积大、需符号                      |
| 跟踪（eBPF/strace/perf）                        | 无侵入                                                        | 需要权限与经验                      |

经验：**开发期用调试器，生产期靠日志与监控，崩溃靠 core dump，内存/并发问题上 Sanitizer**。

## 常见问题

1.  **日志太多找不到关键信息**：用级别与模块过滤、结构化字段与 `grep/jq`，减少冗余。
2.  **加了日志 bug 消失了**：典型的时序/竞态或未初始化内存问题（日志改变了内存布局/时序）；用 TSan/ASan 查，见
    [ThreadSanitizer](0540_Programing_Debug_TSan.md)。
3.  **日志占满磁盘**：轮转、压缩、按大小/时间保留，限制 DEBUG 级别在生产的使用。
4.  **多线程日志交错**：日志库对单条记录加锁/原子写；每条日志一次 `write`。
5.  **时间对不齐**：统一 UTC，机器时间同步（chrony/NTP）。
6.  **如何在 Release 里临时开启调试日志**：运行时配置（环境变量、信号触发、管理接口）动态调整级别。

## 相关文章

  - [断点与单步](0525_Programing_Debug_Breakpoint.md)
  - [调试符号 -g 与 PDB](0526_Programing_Debug_Symbols.md)
  - [Python Debug](0321_Programing_Python_Debug.md)
  - [AddressSanitizer](0538_Programing_Debug_ASan.md)

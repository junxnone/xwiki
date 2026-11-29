-----

| Title     | Hardware CPU Timer                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T13:39:45Z`                               |
| Updated @ | `2026-11-29T13:39:45Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/427) |

-----

# 时钟与计时

测量程序耗时、做性能基准、设计超时与定时器，都依赖**计算机里的"时间"**。但"几点了"和"过了多久"在硬件上是**不同的东西**，由多种时钟源提供，精度、开销、是否稳定都不同。选错计时方法，得到的数据可能偏差很大。本文讲
CPU 与平台上的时钟硬件、Linux
如何使用它们，以及**基准测试时怎样可靠地计时**。性能测量方法见《[性能分析与基准](/0405_Hardware_Perf)》，频率变化见《[主频
睿频与功耗](/0358_Hardware_CPU_Frequency)》。

## 时间的两种含义

| 类型                               | 含义                       | 特点                      | 用途              |
| -------------------------------- | ------------------------ | ----------------------- | --------------- |
| **墙上时钟（Wall Clock / Real Time）** | 日历时间，如"2026-11-29 12:00" | 可以被 NTP 调整、可能**跳变甚至倒退** | 日志、文件时间戳        |
| **单调时钟（Monotonic Clock）**        | 自某个任意起点以来经过的时间           | **只增不减**，不受系统时间修改影响     | **测量耗时、超时、定时器** |
| **CPU 时间**                       | 进程实际占用 CPU 的时间           | 不含等待、睡眠                 | 分析 CPU 使用量      |

表中四列：「类型」是名称，「含义」是定义，「特点」是性质，「用途」是场景。**测耗时一律使用单调时钟**，墙上时钟因 NTP
校时、手动修改可能导致负数耗时。

## 硬件时钟源

| 时钟源                                  | 说明                                            | 分辨率                        | 读取开销                         | 特点                                     |
| ------------------------------------ | --------------------------------------------- | -------------------------- | ---------------------------- | -------------------------------------- |
| **TSC（Time Stamp Counter）**          | CPU 内部的 64 位计数器，每个周期（或固定参考周期）加 1；用 `rdtsc` 读取 | 约 0.3\~1 ns                | **极低，约 20\~40 个周期**，在用户态直接读  | 最快最精确，现代 CPU 上是**恒定速率**（Invariant TSC） |
| **HPET（High Precision Event Timer）** | 主板上的定时器，通过 MMIO 读取                            | 约 10\~100 ns               | **较高，约几百 ns \~ 1 μs**（需访问总线） | 较旧；作为 TSC 的后备                          |
| **ACPI PM Timer**                    | 主板的固定频率（3.579545 MHz）计数器                      | 约 280 ns                   | 高（I/O 端口读取，微秒级）              | 老旧后备                                   |
| **LAPIC Timer**                      | 每个核心本地的定时器，用于触发定时中断                           | 取决于模式                      | \-                           | 内核调度时钟与定时器的来源；TSC-Deadline 模式使用 TSC 计时 |
| **RTC（实时时钟）**                        | 主板电池供电的日历时钟                                   | 秒                          | 高                            | 关机后保持时间，开机时给系统初值                       |
| **Arm 通用计时器（Generic Timer）**         | Arm 的系统计数器，`CNTVCT_EL0`                       | 取决于频率（常见 24\~100 MHz，部分更高） | 低                            | Arm 上对应 TSC                            |

表中五列：「时钟源」是名称，「说明」是特性，「分辨率」「读取开销」是数量级，「特点」是补充。

### TSC 为什么重要

TSC 过去有严重问题：**随 CPU 频率变化、核心休眠时停止、多核之间不同步**。现代 CPU 的 **Invariant
TSC**（CPUID `0x80000007` EDX bit 8）解决了这些：

  - **恒定速率**：不受 P-state 频率变化和睿频影响，**每秒增加固定次数**（接近基础频率），所以 TSC
    计数**不再等于实际执行的周期数**，见《[主频
    睿频与功耗](/0358_Hardware_CPU_Frequency)》。
  - **不会因休眠停止**（C-state 下继续计数）。
  - **核间同步**（同一 Socket 内，多路系统由固件同步）。

<!-- end list -->

``` bash
grep -o -w -E 'constant_tsc|nonstop_tsc|tsc_reliable|tsc' /proc/cpuinfo | sort -u    # constant_tsc + nonstop_tsc 即为 Invariant TSC
lscpu | grep -i tsc
```

将 TSC 计数换算成时间：

$$ t = \\frac{\\Delta \\text{TSC}}{f\_{\\text{TSC}}} $$

其中：

  - $t$：经过的时间（秒）
  - $\\Delta \\text{TSC}$：两次读取 TSC 的差值
  - $f\_{\\text{TSC}}$：TSC 频率（Hz），**可以从 `/proc/cpuinfo` 的 `model
    name`、`turbostat` 的 `TSC_MHz`，或 Linux 内核启动日志（`dmesg | grep -i
    tsc`）得到**

例如 TSC 频率 2.4 GHz，两次读数差 $4.8 \\times 10^{7}$：$t = 4.8 \\times 10^{7} /
2.4 \\times 10^{9} = 0.02$ s = 20 ms。

## Linux 如何选择时钟源

``` bash
cat /sys/devices/system/clocksource/clocksource0/available_clocksource
# 例：tsc hpet acpi_pm
cat /sys/devices/system/clocksource/clocksource0/current_clocksource
# 例：tsc
sudo dmesg | grep -i -E "clocksource|tsc"
```

  - 内核默认优先使用 **TSC**；如果检测到 TSC 不可靠（不稳定、核间不同步），**回退到 HPET 或 ACPI
    PM**，系统调用 `clock_gettime` 会明显变慢。
  - **虚拟机**里通常使用 `kvm-clock`（半虚拟化时钟）或 `tsc`，由 Hypervisor
    提供，见《[虚拟化硬件支持](/0417_Hardware_CPU_Virtualization)》。
  - 想强制使用某个时钟源：`echo tsc | sudo tee .../current_clocksource`，或内核参数
    `clocksource=tsc`。

### vDSO：快速读取时间

`clock_gettime(CLOCK_MONOTONIC)` 如果每次都陷入内核，开销约几百 ns。Linux 通过
**vDSO（虚拟动态共享对象）** 把一小段内核代码映射到用户空间，**直接在用户态读取 TSC
并换算**，不发生系统调用：

| 调用                                             | 开销（量级）         | 说明               |
| ---------------------------------------------- | -------------- | ---------------- |
| `rdtsc` 指令                                     | 约 7\~10 ns     | 直接读 TSC，原始周期数    |
| `clock_gettime(CLOCK_MONOTONIC)`（vDSO，TSC 时钟源） | 约 20\~30 ns    | **推荐的高精度计时**     |
| `clock_gettime`（系统调用，HPET 时钟源）                 | 约 0.5\~1 μs 以上 | TSC 不可用时的退化情况    |
| `gettimeofday`                                 | 同 vDSO         | **墙上时钟**，不应用于测耗时 |

表中三列：「调用」是方法，「开销」是数量级，「说明」是备注。**计时本身的开销**要在测量**非常短**的代码（几十 ns）时考虑进去。

## 在程序里计时

### C++

``` cpp
#include <chrono>

auto t0 = std::chrono::steady_clock::now();      // steady_clock 是单调时钟
run();
auto t1 = std::chrono::steady_clock::now();
double ms = std::chrono::duration<double, std::milli>(t1 - t0).count();
```

  - 用 **`std::chrono::steady_clock`**（单调），**不要用
    `system_clock`**（墙上时钟）测耗时；`high_resolution_clock`
    在某些实现里就是 `system_clock` 的别名，**也要避开**。

### C / POSIX

``` c
#include <time.h>
struct timespec a, b;
clock_gettime(CLOCK_MONOTONIC, &a);
run();
clock_gettime(CLOCK_MONOTONIC, &b);
double ns = (b.tv_sec - a.tv_sec) * 1e9 + (b.tv_nsec - a.tv_nsec);
```

### 周期级计时：rdtsc

``` c
#include <x86intrin.h>

unsigned aux;
_mm_lfence();                                 // 防止 rdtsc 被乱序执行提前或推迟
unsigned long long t0 = __rdtsc();
_mm_lfence();

run();                                        // 被测代码

unsigned long long t1 = __rdtscp(&aux);       // rdtscp 等待之前的指令执行完
_mm_lfence();
unsigned long long cycles = t1 - t0;          // 注意：是 TSC 周期，不是实际核心周期
```

**为什么需要 `lfence` / `rdtscp`**：CPU 是乱序执行的，`rdtsc`
本身不会等待前面的指令完成，也不阻止后面的指令提前开始，**读到的时间可能与实际代码执行区间错位**，见《[超标量与乱序执行](/0360_Hardware_CPU_Superscalar)》。`lfence`
序列化指令流；`rdtscp` 会等前面的指令完成再读取。

### 计时的典型陷阱

| 陷阱              | 说明                      | 对策                                                          |
| --------------- | ----------------------- | ----------------------------------------------------------- |
| 用墙上时钟测耗时        | NTP 校时导致负值或跳变           | 用 `steady_clock` / `CLOCK_MONOTONIC`                        |
| **编译器把被测代码优化掉** | 结果没被使用，整个计算被删除          | 使用结果（输出、`volatile` 汇点、`benchmark::DoNotOptimize`）           |
| 只测一次            | 第一次有冷缓存、缺页、频率爬升         | **预热 + 多次重复**，取最小值或中位数，见《[性能分析与基准](/0405_Hardware_Perf)》    |
| 测量的代码太短         | 计时开销与分辨率接近被测时间          | 循环多次后平均，或使用硬件计数器                                            |
| TSC 周期 ≠ 核心周期   | 频率变化后，TSC 周期数与实际执行周期数不同 | 需要核心周期数时，用 PMU 的 `cycles` 事件，见《[PMUs](/0243_Hardware_PMUs)》 |
| 线程迁移            | 多核间 TSC 若不同步，迁移后读数不连续   | 绑核；确认 Invariant TSC                                         |
| 频率与温度变化         | 结果随环境波动                 | 固定频率、记录温度，见《[电源管理](/0415_Hardware_CPU_PowerMgmt)》           |
| 虚拟机里时钟漂移        | 宿主机调度、时钟源差异             | 使用稳定时钟源，物理机上做精确测量                                           |

表中三列：「陷阱」是问题，「说明」是原因，「对策」是做法。使用成熟的基准框架（Google
Benchmark、`criterion`）可以自动处理预热、重复和统计，见 [opt 的
RoadMap](https://junxnone.github.io/opt/#/0077_RoadMap) 的"方法论与度量"。

## 定时器与时钟中断

| 机制                    | 说明                                                                  |
| --------------------- | ------------------------------------------------------------------- |
| **定时中断（tick）**        | LAPIC 定时器周期性（如 250 Hz / 1000 Hz）产生中断，驱动调度与计时                        |
| **NO\_HZ / Tickless** | 空闲或单任务运行时**停止周期中断**，减少唤醒、省电，见《[电源管理](/0415_Hardware_CPU_PowerMgmt)》 |
| **高精度定时器（hrtimer）**   | 以纳秒精度设置一次性定时事件，`nanosleep`、`timerfd` 的基础                            |
| 定时器合并（slack）          | 把相近的定时事件合并，降低唤醒频率；也导致 `sleep` 的**实际精度只有几十到几百微秒**                    |

表中两列：「机制」是名称，「说明」是内容。实时场景需要精确的睡眠，可以使用 `PREEMPT_RT` 内核、绑核、关闭深度 C-state。

## 时间同步

| 协议                     | 精度                      | 说明                     |
| ---------------------- | ----------------------- | ---------------------- |
| **NTP**（chrony / ntpd） | 毫秒级（局域网可到亚毫秒）           | 通用的互联网校时               |
| **PTP（IEEE 1588）**     | **微秒到亚微秒级**，需要网卡硬件时间戳支持 | 金融、电信、分布式系统；`linuxptp` |
| GPS / 原子钟              | 纳秒级                     | 数据中心的时间源               |

表中三列：「协议」是名称，「精度」是量级，「说明」是内容。**跨机器比较时间戳**（如分布式追踪、日志对齐）依赖这些。

## Reference

  - [Time Stamp Counter -
    Wikipedia](https://en.wikipedia.org/wiki/Time_Stamp_Counter)
  - [clock\_gettime(2)](https://man7.org/linux/man-pages/man2/clock_gettime.2.html)
  - [vDSO - vdso(7)](https://man7.org/linux/man-pages/man7/vdso.7.html)
  - [How to Benchmark Code Execution Time (Intel White
    Paper)](https://www.intel.com/content/dam/www/public/us/en/documents/white-papers/ia-32-ia-64-benchmark-code-execution-paper.pdf)
  - [Linux timers - Linux Kernel
    Documentation](https://docs.kernel.org/timers/index.html)

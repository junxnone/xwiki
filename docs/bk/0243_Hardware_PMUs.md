-----

| Title     | Hardware PMUs                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2023-05-25T08:21:52Z`                               |
| Updated @ | `2026-11-29T12:10:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/243) |

-----

# PMUs

  - PMUs - Performance Monitoring Units - 性能监控单元
  - PMUs 是 CPU 内核中的专用逻辑块，用于记录计算系统上发生的特定硬件事件。
      - 例如 `Cache Misses` / `Branch Mispredictions`
  - 根据时间创建一些高级指标, 例如 `CPI`

**PMU
让软件能够"看见"硬件内部发生了什么**：程序执行了多少条指令、占用了多少个时钟周期、缓存缺失了多少次、分支预测错了多少次。性能分析工具（`perf`、VTune、PCM）几乎都建立在
PMU 之上。

## 计数器的组成

``` mermaid
flowchart LR
    EV["硬件事件<br/>指令退休 · 周期 · 缓存缺失 · 分支预测失败"] --> SEL["事件选择寄存器<br/>选择要统计什么"]
    SEL --> CNT["性能计数器<br/>每发生一次事件加 1"]
    CNT --> RD["软件读取<br/>rdpmc / MSR"]
    CNT -->|溢出| INT["触发中断<br/>用于采样"]
```

图中：

  - **硬件事件**由核心各部分产生，如前端、后端、缓存、分支预测等，见《[前端与后端](/0361_Hardware_CPU_FrontBack)》《[分支预测](/0219_Hardware_CPU_BP)》。
  - **事件选择寄存器**配置每个计数器统计哪一种事件，以及在什么条件下统计（用户态、内核态等）。
  - **性能计数器**是硬件寄存器，事件发生时自动加 1，**几乎没有运行开销**。
  - 软件可以直接读取计数器，也可以让计数器**溢出时触发中断**，用于采样。

| 类型                   | 说明                                                              |
| -------------------- | --------------------------------------------------------------- |
| 固定计数器（Fixed）         | 固定统计某一事件，如已退休的指令数（Instructions Retired）、核心周期、参考周期，**不占用可编程计数器** |
| 可编程计数器（Programmable） | 可以配置成统计任意事件，数量有限（每核通常 4\~8 个，超线程开启时会被两个线程分摊）                    |
| 非核心（Uncore）PMU       | 统计缓存 L3、内存控制器、互联等**核心之外**的事件，如内存带宽                              |
| 功耗相关                 | 读取能量计数，见《[RAPL 功耗](/0398_Hardware_PMUs_RAPL)》                   |

表中两列：「类型」是计数器种类，「说明」是特点。**可编程计数器数量有限**，当要统计的事件多于计数器时，工具会分时轮流统计（多路复用），结果是估算值。

## 两种使用方式

| 方式               | 做法                                    | 用途                       |
| ---------------- | ------------------------------------- | ------------------------ |
| **计数（Counting）** | 开始时清零，运行一段时间后读取总数                     | 整体指标，如 IPC、缓存缺失率         |
| **采样（Sampling）** | 设置"每 N 次事件产生一次中断"，中断时记录当前**指令地址与调用栈** | 找出热点：哪段代码产生了最多的缓存缺失 / 周期 |

表中三列：「方式」是类别，「做法」是机制，「用途」是目的。采样的精度有"滑移（skid）"问题：中断发生时指令已经执行了几条，Intel 的
**PEBS**、AMD 的 **IBS** 等机制可以得到精确的指令位置。

## 常见事件

| 事件                                      | 含义                                                                 |
| --------------------------------------- | ------------------------------------------------------------------ |
| `cycles`（周期）                            | CPU 核心实际运行的时钟周期                                                    |
| `instructions`（指令）                      | 已退休的指令数                                                            |
| `branches` / `branch-misses`            | 分支指令数 / 预测失败数                                                      |
| `L1-dcache-loads` / `-load-misses`      | L1 数据缓存加载与缺失                                                       |
| `LLC-loads` / `LLC-load-misses`         | 末级缓存（L3）加载与缺失                                                      |
| `dTLB-load-misses` / `iTLB-load-misses` | 数据 / 指令 TLB 缺失，见《[虚拟内存与 TLB](/0374_Hardware_Memory_VirtualMemory)》 |
| `cache-references` / `cache-misses`     | 通用缓存引用与缺失（含义随平台而异）                                                 |
| `page-faults`                           | 缺页次数（软件事件）                                                         |

表中两列：「事件」是名称，「含义」是说明。具体的事件名称随微架构不同，需要用 `perf list` 查看。

## 衍生指标

通过计数器的组合可以得到几个最常用的指标：

$$ IPC = \\frac{\\text{instructions}}{\\text{cycles}}, \\quad CPI =
\\frac{1}{IPC}, \\quad \\text{MPKI} =
\\frac{\\text{misses}}{\\text{instructions}} \\times 1000 $$

其中：

  - $IPC$：每周期指令数，越高说明核心利用越充分，见《[超标量与乱序执行](/0360_Hardware_CPU_Superscalar)》
  - $CPI$：每条指令的周期数，是 IPC 的倒数，见《[冯诺依曼结构](/0340_Hardware_VonNeumann)》
  - $\\text{MPKI}$：每千条指令的缺失次数（Misses Per Kilo
    Instructions），用于**不同程序间公平比较**缓存、分支缺失情况
  - $\\text{misses}$：某一类缺失的计数，如 LLC 缺失、分支预测失败

另外：

  - **缓存缺失率** = 缺失数 ÷ 访问数，如 `LLC-load-misses / LLC-loads`；
  - **分支预测失败率** = `branch-misses /
    branches`，见《[分支预测](/0219_Hardware_CPU_BP)》。

## 使用示例

``` bash
# 整体计数：IPC、分支预测失败率、缓存缺失率
perf stat -e cycles,instructions,branches,branch-misses,L1-dcache-load-misses,LLC-load-misses ./app

# 采样：找出产生最多周期的函数
perf record -e cycles -g ./app
perf report

# 采样缓存缺失，定位热点
perf record -e LLC-load-misses ./app && perf report

# 列出本机支持的事件
perf list
```

`perf stat` 输出中的 `insn per cycle` 就是
IPC。如果开启了超线程，同一核心上的两个线程共享计数器，应该查看每线程的值而不是整个核心。

## 自顶向下分析（TMA）

单看某个事件不容易判断瓶颈。Intel 的 **TMA（Top-down Microarchitecture Analysis）**
把周期归入四个类别（前端受限、后端受限、错误推测、正常退休），详见《[前端与后端](/0361_Hardware_CPU_FrontBack)》和
[TMA](https://junxnone.github.io/opt/#/0047_OPT_TMA)，通过 VTune 或 `perf
stat --topdown` 可以得到。

## 工具

| 工具                                     | 说明                                                                                     |
| -------------------------------------- | -------------------------------------------------------------------------------------- |
| `perf`                                 | Linux 自带，命令行，计数与采样，最通用                                                                 |
| Intel VTune                            | 图形化分析，内置 TMA、热点、内存访问等分析类型，见 [VTune](https://junxnone.github.io/opt/#/0006_Tools_Vtune) |
| Intel PCM（Performance Counter Monitor） | 实时读取核心与非核心事件，如内存带宽、UPI 流量、功耗                                                           |
| `turbostat`                            | 读取频率、C-state、功耗，见《[turbostat](/0399_Hardware_PMUs_Turbostat)》                          |
| PTAT                                   | 平台级的监测工具，见《[PTAT](/0328_Hardware_PTAT)》                                                |
| likwid                                 | HPC 常用，按预定义的指标组统计                                                                      |

表中两列：「工具」是名称，「说明」是特点。

## 局限与注意事项

| 事项         | 说明                                                                           |
| ---------- | ---------------------------------------------------------------------------- |
| 计数器数量有限    | 事件过多时多路复用，数值是估算                                                              |
| 事件定义随微架构变化 | 同名事件在不同代际含义可能略有不同，要查对应的手册                                                    |
| 虚拟机        | 需要宿主机开启 PMU 虚拟化，否则只能读到软件事件                                                   |
| 容器 / 权限    | 非 root 需要 `perf_event_paranoid` 设置允许，如 `sysctl kernel.perf_event_paranoid=1` |
| 采样有滑移      | 使用精确事件（PEBS、`:pp` / `:ppp` 后缀）减少偏差                                           |
| 超线程        | 一个物理核的两个线程会争抢计数器，且部分事件按物理核统计                                                 |
| 安全         | 精确的计数器可被用于侧信道，部分环境限制访问                                                       |

表中两列：「事项」是注意点，「说明」是原因与对策。

## Reference

  - [Hardware performance counter -
    Wikipedia](https://en.wikipedia.org/wiki/Hardware_performance_counter)
  - [perf: Linux profiling with performance
    counters](https://perf.wiki.kernel.org/)
  - [perf-stat(1)](https://man7.org/linux/man-pages/man1/perf-stat.1.html)
  - [Intel PCM - GitHub](https://github.com/intel/pcm)
  - Intel 64 and IA-32 Architectures Software Developer's Manual, Volume
    3, Chapter 20 (Performance Monitoring)

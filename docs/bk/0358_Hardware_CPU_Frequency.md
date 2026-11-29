-----

| Title     | Hardware CPU Frequency                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:36:31Z`                               |
| Updated @ | `2026-11-29T11:36:31Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/358) |

-----

# 主频 睿频与功耗

CPU 的**频率**决定它每秒能执行多少个时钟周期，而**功耗和温度**限制了频率能开多高。现代 CPU
不是固定在一个频率上运行，而是**根据负载、温度和功耗预算，不停地动态调整频率和电压**。理解这套机制，才能解释"为什么同一颗
CPU 跑分差很多""为什么笔记本越跑越慢"。

## 几个基本概念

| 术语                        | 含义                                    |
| ------------------------- | ------------------------------------- |
| 主频 / 基础频率（Base Frequency） | 在厂商规定的功耗（TDP）下，所有核心能持续稳定运行的频率         |
| 睿频 / 加速频率（Turbo / Boost）  | 在功耗、温度、电流允许时，临时超过基础频率运行               |
| 最大睿频（Max Turbo）           | 单核（或少数核心）活跃时能达到的最高频率                  |
| 全核睿频（All-core Turbo）      | 所有核心都在工作时能维持的频率，通常低于最大睿频              |
| TDP（Thermal Design Power） | 热设计功耗，是散热设计的目标值，不等于实际功耗上限             |
| PL1 / PL2                 | Intel 的长时 / 短时功耗上限（Power Limit 1 / 2） |
| Tau                       | PL2 允许持续的时间窗口                         |
| 降频（Throttling）            | 因过热、过流或功耗限制而被迫降低频率                    |

表中两列：「术语」是名称，「含义」是定义。厂商宣传的"最高 5.x GHz"指的是**最大睿频**，且只在特定条件下出现。

## 频率与性能

程序执行时间可以写成：

$$ T = \\frac{IC \\times CPI}{f} $$

其中：

  - $T$：程序运行时间
  - $IC$：指令总数
  - $CPI$：平均每条指令的周期数
  - $f$：主频，单位 Hz

在 $IC$ 和 $CPI$ 不变时，提高频率直接缩短时间。**但访存受限的程序提速有限**：内存延迟（纳秒）不随 CPU
频率变化，频率翻倍后，同样的访存等待相当于更多个周期，$CPI$
反而变大。详见《[冯诺依曼结构](/0340_Hardware_VonNeumann)》。

## 功耗与频率的关系

CMOS 芯片的**动态功耗**为：

$$ P\_{\\text{dyn}} = \\alpha , C , V^{2} f $$

其中：

  - $P\_{\\text{dyn}}$：动态功耗，单位 W
  - $\\alpha$：活动因子，即每周期有多少比例的晶体管发生翻转，负载越重越大
  - $C$：被驱动的总电容，由电路规模和工艺决定
  - $V$：工作电压，单位 V
  - $f$：时钟频率

关键结论：**频率升高通常需要同时升高电压（频率与电压近似成正比），所以功耗大致随 $f^{3}$ 增长**。

$$ P \\propto f \\cdot V^{2} ;\\approx; f^{3} $$

这解释了为什么：

  - 频率从 3 GHz 提到 4 GHz（+33%），功耗可能增加 70% 以上，而性能最多提高 33%。
  - **多核低频比少核高频更节能**，这也是服务器 CPU 频率不高但核心很多的原因。
  - 除了动态功耗，还有**静态（漏电）功耗**，随温度升高而增大，高温会形成"越热越耗电"的恶性循环。

## 动态调频：DVFS 与 P-state

**DVFS（Dynamic Voltage and Frequency Scaling）** 是根据负载同时调整电压和频率的技术。

``` mermaid
flowchart LR
    L[负载变化] --> G[调频策略<br/>操作系统 governor<br/>硬件 HWP]
    G --> P[选择 P-state<br/>频率 / 电压组合]
    P --> C[CPU 核心运行]
    C --> T[温度 · 功耗 · 电流]
    T -->|超出限制则降频| G
```

图中：

  - **负载变化**触发调频策略：操作系统的 governor（如 Linux 的
    `performance`、`powersave`、`schedutil`），或 Intel 的硬件自主调频
    **HWP（Hardware P-states）**。
  - 策略选择一个 **P-state**（性能状态，对应一组频率与电压）。
  - 运行后，温度、功耗、电流的监测结果会反馈回来：一旦超出限制就降频。

| 状态                 | 含义                                 |
| ------------------ | ---------------------------------- |
| P-state（P0、P1…）    | 运行时的频率档位，P0 最高                     |
| C-state（C0、C1、C6…） | 空闲时的休眠深度，C0 是运行，数字越大越省电但唤醒越慢       |
| EIST / SpeedStep   | Intel 的动态调频技术名称                    |
| Turbo Boost        | Intel 睿频技术；AMD 对应为 Precision Boost |

表中两列：「状态」是名称，「含义」是作用。可以在 BIOS 里开关这些功能，见《[BIOS
常用设置](/0344_X_BIOS_Settings)》。

## 功耗墙：PL1、PL2 与 Tau

Intel 平台用功耗限制控制长短时的性能：

``` mermaid
flowchart LR
    S[突发负载] -->|功耗可达 PL2<br/>持续不超过 Tau| H[高性能短时间]
    H -->|超过 Tau 后回落到 PL1| L[长时稳定运行]
```

图中：

  - 突发负载到来时，CPU 可以在**PL2**（较高功耗）下运行一小段时间 Tau，获得更高的瞬时性能。
  - 超过 Tau 后功耗回落到 **PL1**，也就是长时间可持续的功耗，频率相应下降。
  - 笔记本和迷你主机的 PL1 往往很低，所以**跑分前几十秒很高，之后掉下来**。

| 限制              | 来源                  |
| --------------- | ------------------- |
| PL1 / PL2 / Tau | 主板、整机厂商在 BIOS 中设置   |
| 电流限制（ICCmax）    | 供电模块能力              |
| 温度限制（Tjmax）     | 芯片允许的最高结温，常见约 100 ℃ |
| 散热能力            | 散热器、机箱风道、环境温度       |

表中两列：「限制」是类型，「来源」是它由谁决定。**任何一项先触及上限，频率就会被拉低**。

## 影响实测频率的因素

  - **负载类型**：AVX-512、AMX 等重指令负载功耗更高，部分平台会进一步降低频率。
  - **活跃核心数**：核心越多，每个核心的睿频越低。
  - **温度**：温度升高后漏电增加，可用的睿频空间变小。
  - **电源模式**：Windows 的"节能 / 平衡 / 最佳性能"、笔记本的"静音 / 性能"模式会改变功耗墙与调频策略。
  - **大小核调度**：Hybrid 架构中，P-Core 和 E-Core 的频率不同，见《[Hybrid
    架构](/0302_Hardware_CPU_Hybrid)》。

## 查看频率与功耗

``` bash
# Linux
lscpu | grep -E "MHz|Model name"
watch -n1 "grep MHz /proc/cpuinfo"
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_cur_freq

# 切换 governor（需要 root）
sudo cpupower frequency-set -g performance
```

  - Windows 可以用任务管理器 → 性能 → CPU 查看速度，或用厂商工具（如 Intel
    XTU）和第三方工具（HWiNFO）查看更详细的频率、功耗、温度。
  - 性能计数器与平台功耗的细致采样，见《[PMU](/0243_Hardware_PMUs)》《[PTAT](/0328_Hardware_PTAT)》。

## 性能测试时的建议

  - **固定电源模式**：先把 governor 设为 `performance`，避免频率抖动影响对比。
  - **监控频率与温度**：记录测试期间的实际频率，才能判断是否因降频导致结果差异。
  - **预热与多次测量**：等温度稳定后再取数；注意 Tau 窗口内的数据比稳态高。
  - **说明测试条件**：报告结果时注明功耗设置、散热和 BIOS 设置。

## 相关文章

  - CPU 总览见《[CPU 概览](/0002_Hardware_CPU)》。
  - 微架构层面的 IPC 提升（频率之外的另一条路）见《[流水线](/0359_Hardware_CPU_Pipeline)》。

## Reference

  - [Dynamic voltage scaling -
    Wikipedia](https://en.wikipedia.org/wiki/Dynamic_voltage_scaling)
  - [Intel Turbo Boost Technology -
    Intel](https://www.intel.com/content/www/us/en/architecture-and-technology/turbo-boost/turbo-boost-technology.html)
  - [CPU frequency scaling -
    ArchWiki](https://wiki.archlinux.org/title/CPU_frequency_scaling)
  - [Thermal Design Power -
    Wikipedia](https://en.wikipedia.org/wiki/Thermal_design_power)

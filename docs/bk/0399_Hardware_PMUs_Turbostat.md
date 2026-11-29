-----

| Title     | Hardware PMUs Turbostat                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T12:10:10Z`                               |
| Updated @ | `2026-11-29T12:10:10Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/399) |

-----

# turbostat

**`turbostat`** 是 Linux 内核源码自带的 x86
处理器监控工具，可以实时显示**每个核心的实际频率、忙碌程度、C-state
驻留、温度和功耗**。它直接读取 CPU 的 MSR
寄存器和计数器，开销极小，是**分析睿频、降频、功耗墙、空闲状态**的首选工具之一。相关概念见《[主频
睿频与功耗](/0358_Hardware_CPU_Frequency)》《[RAPL
功耗](/0398_Hardware_PMUs_RAPL)》，计数器基础见《[PMUs](/0243_Hardware_PMUs)》。

## 安装与基本用法

``` bash
# Ubuntu / Debian
sudo apt install linux-tools-common linux-tools-$(uname -r)

# 运行（需要 root，因为要读 MSR）
sudo turbostat                              # 默认每 5 秒输出一次
sudo turbostat --quiet --interval 1         # 每秒一次，只显示常用列
sudo turbostat --quiet -- sleep 10          # 只监测 sleep 10 的这段时间，打印总体结果
sudo turbostat --quiet -- ./myapp           # 监测某个程序运行期间的整体情况
sudo turbostat --cpu 0-3 --show Core,CPU,Avg_MHz,Busy%,Bzy_MHz,PkgWatt   # 指定 CPU 与列
```

如果提示找不到 MSR，需要加载内核模块：`sudo modprobe msr`。

## 一个输出示例

下面是一个**示意**输出（列和数值随平台不同）：

    Core CPU Avg_MHz Busy% Bzy_MHz TSC_MHz IRQ  SMI  C1% C6% CoreTmp PkgTmp PkgWatt
    -    -   3250    85.2  3815    3000    2400 0    4.1  8.3  74      76     65.20
    0    0   3890    99.5  3910    3000    300  0    0.3  0.1  76      76     -
    0    1   120     3.1   3870    3000    80   0    0.9  95.0 76      76     -
    1    2   3800    97.2  3910    3000    280  0    1.2  0.4  73      76     -

第一行 `-` 是**整个系统的汇总**，后面按核心（Core）和逻辑 CPU 分行。可以看到 CPU 0 忙碌（Busy% 99.5%，接近
3.9 GHz），而它的超线程兄弟 CPU 1 几乎空闲，C6 驻留 95%，见《[超线程](/0295_Hardware_CPU_HT)》。

## 主要列的含义

| 列                                             | 含义                                |
| --------------------------------------------- | --------------------------------- |
| `Core` / `CPU` / `Package`                    | 物理核心号 / 逻辑 CPU 号 / 封装号            |
| `Avg_MHz`                                     | 整个采样期间的**平均频率**（包含空闲时间，所以被空闲拉低）   |
| `Busy%`                                       | 处于 C0（运行）状态的时间占比                  |
| `Bzy_MHz`                                     | **忙碌时的平均频率**（只统计 C0 期间），反映实际睿频    |
| `TSC_MHz`                                     | 时间戳计数器频率，约等于基础频率，是计时基准            |
| `IRQ`                                         | 采样期间的中断数                          |
| `SMI`                                         | 系统管理中断数（固件处理，对延迟敏感程序有害）           |
| `C1%`、`C6%` 等                                 | 各级 C-state 的驻留比例，数字越大休眠越深         |
| `CoreTmp` / `PkgTmp`                          | 核心 / 封装温度（摄氏度）                    |
| `PkgWatt` / `CorWatt` / `GFXWatt` / `RAMWatt` | 封装 / 核心 / 集成显卡 / 内存的功耗（由 RAPL 读取） |
| `POLL`、`C1`、`C1E`、`C6`                        | C-state 的使用次数或驻留（取决于参数）           |

表中两列：「列」是输出字段，「含义」是说明。可以用 `--show` 选择要显示的列，用 `--hide` 隐藏。

## 频率的计算

三个频率相关列来自两个硬件计数器：**APERF**（实际工作周期）和 **MPERF**（按固定参考频率计的周期），以及 TSC：

$$ \\text{Avg\_MHz} = \\frac{\\Delta \\text{APERF}}{\\Delta t}, \\qquad
\\text{Busy%} = \\frac{\\Delta \\text{MPERF}}{\\Delta \\text{TSC}},
\\qquad \\text{Bzy\_MHz} = \\text{TSC\_MHz} \\times \\frac{\\Delta
\\text{APERF}}{\\Delta \\text{MPERF}} $$

其中：

  - $\\Delta \\text{APERF}$：采样期间核心**实际**运行的时钟周期数（只在 C0 状态计数，随实际频率变化）
  - $\\Delta \\text{MPERF}$：采样期间在 C0 状态下、按**固定参考频率**累计的周期数
  - $\\Delta \\text{TSC}$：采样期间时间戳计数器的增量，对应总时间（含空闲）
  - $\\Delta t$：采样时间间隔，$\\text{TSC\_MHz}$：TSC 频率

直观理解：**`APERF/MPERF` 是"相对于参考频率，核心跑的快慢倍数"**，乘以参考频率就是忙碌时的实际频率
`Bzy_MHz`；`Busy%` 是核心没睡觉的时间比例；两者相乘就是平均频率。所以**核心大部分时间空闲时，`Avg_MHz` 很低但
`Bzy_MHz` 仍可能很高**，这是读输出时最容易混淆的地方。

## 怎么用它分析问题

### 1\. 是否真的跑在睿频

``` bash
sudo turbostat --quiet --interval 1 --show Core,CPU,Busy%,Bzy_MHz,TSC_MHz
```

  - `Bzy_MHz` 超过 `TSC_MHz`（基础频率），说明在睿频；
  - 多核同时忙碌时 `Bzy_MHz` 下降，是**全核睿频低于单核睿频**的表现。

### 2\. 是否被功耗墙或温度限制

| 观察                                          | 判断                                                                                    |
| ------------------------------------------- | ------------------------------------------------------------------------------------- |
| `PkgWatt` 持续接近 PL1（如 65 W）且 `Bzy_MHz` 随时间下降 | 受\*\*功耗墙（PL1）\*\*限制，睿频预算用完，见《[RAPL 功耗](/0398_Hardware_PMUs_RAPL)》                     |
| `PkgTmp` 接近 Tjmax（约 100 ℃）且频率下降             | **过热降频**，检查散热                                                                         |
| 频率低但功耗和温度都不高                                | 可能是电源模式（governor）、BIOS 设置或 EPP 偏好限制，见《[BIOS 常用设置](/0344_X_BIOS_Settings)》             |
| 运行 AVX-512 / AMX 时频率明显低于普通负载                | 重指令的频率偏移，见《[AVX-512](/0382_Hardware_SIMD_AVX_AVX512)》《[AMX](/0384_Hardware_SIMD_AMX)》 |

表中两列：「观察」是看到的现象，「判断」是可能的原因。

### 3\. 空闲状态与省电

  - `C6%`、`PC6%` 等高，说明核心和封装能进入深度休眠，空闲功耗低。
  - `C1%` 高而 `C6%` 低，可能是某些设备或驱动阻止深度休眠，或者 BIOS 限制了 C-state。
  - 用于排查**笔记本待机耗电高**的问题。

### 4\. 延迟抖动的来源

  - `SMI` 计数持续增加：固件的系统管理中断在抢占 CPU，会造成**微秒到毫秒级的延迟尖峰**，实时系统要重点关注。
  - `IRQ` 在某些核心上集中：中断亲和性设置问题。

### 5\. 性能测试时的辅助记录

``` bash
sudo turbostat --quiet --interval 1 --Summary --show Time_Of_Day_Seconds,Avg_MHz,Busy%,Bzy_MHz,PkgTmp,PkgWatt > turbostat.log &
./benchmark
kill %1
```

把频率、温度、功耗记录下来，**才能解释不同次测试结果的差异**，也可以判断测试期间是否发生降频。

## 常用选项

| 选项                   | 作用                   |
| -------------------- | -------------------- |
| `--interval N`（`-i`） | 采样间隔，单位秒             |
| `--quiet`（`-q`）      | 不打印冗长的头部信息，只输出数据行    |
| `--Summary`（`-S`）    | 只显示系统汇总一行，不显示每核心     |
| `--cpu LIST`（`-c`）   | 只监测指定 CPU，如 `0-3,8`  |
| `--show` / `--hide`  | 选择显示 / 隐藏的列          |
| `--num_iterations N` | 采样次数后退出              |
| `--debug`            | 输出更多调试信息（如各级缓存、平台信息） |

表中两列：「选项」是写法，「作用」是功能。完整选项见 `man turbostat`。

## 与其他工具的对比

| 工具                                  | 特点                                                                                        |
| ----------------------------------- | ----------------------------------------------------------------------------------------- |
| `turbostat`                         | 直接读 MSR，**最贴近硬件**，给出实际频率、C-state、功耗、温度，需要 root                                            |
| `lscpu` / `/proc/cpuinfo` 的 MHz     | 只给出当前或标称频率的快照，不够准确，见《[lscpu 与 lspci](/0401_Hardware_Info_Lscpu)》                          |
| `cpupower monitor`                  | 类似功能，来自 `cpupower` 工具集                                                                    |
| `perf stat`                         | 事件计数，更偏性能分析，见《[PMUs](/0243_Hardware_PMUs)》                                                |
| `powertop`                          | 面向省电的分析，列出唤醒来源                                                                            |
| Windows：HWiNFO、Intel XTU、Intel PTAT | Windows 上的类似工具，见《[CPU-Z 与 HWiNFO](/0402_Hardware_Info_CPUZ)》《[PTAT](/0328_Hardware_PTAT)》 |

表中两列：「工具」是名称，「特点」是定位。

## 常见问题

| 问题                          | 原因与处理                                                               |
| --------------------------- | ------------------------------------------------------------------- |
| `turbostat: no MSR` / 读不到数据 | 需要 root，并加载 `msr` 模块：`sudo modprobe msr`                            |
| 虚拟机里数据不全或为 0                | 虚拟机通常不暴露 MSR 与功耗计数器，需要在物理机上运行                                       |
| 新处理器上显示不全                   | `turbostat` 版本太旧，用与内核版本匹配的新版本，或从内核源码 `tools/power/x86/turbostat` 编译 |
| Secure Boot / 内核锁定导致无法读 MSR | 在锁定模式下 `/dev/cpu/*/msr` 访问受限，需要调整系统设置                               |
| 看到的功耗低于整机功耗                 | RAPL 只测处理器，不含电源转换损耗、风扇、硬盘等，见《[RAPL 功耗](/0398_Hardware_PMUs_RAPL)》   |

表中两列：「问题」是现象，「原因与处理」是对策。

## Reference

  - [turbostat(8) - Linux man
    page](https://man7.org/linux/man-pages/man8/turbostat.8.html)
  - [turbostat 源码 - Linux kernel
    tools/power/x86/turbostat](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/tools/power/x86/turbostat)
  - [Intel Performance Counter Monitor
    (PCM)](https://github.com/intel/pcm)
  - [cpupower -
    ArchWiki](https://wiki.archlinux.org/title/CPU_frequency_scaling)

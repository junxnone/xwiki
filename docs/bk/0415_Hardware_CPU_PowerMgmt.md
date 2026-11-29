-----

| Title     | Hardware CPU PowerMgmt                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T13:21:03Z`                               |
| Updated @ | `2026-11-29T13:21:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/415) |

-----

# 电源管理

现代 CPU
的功耗和性能不是固定的，而是由**一整套电源管理机制**随负载动态调节：忙的时候升频，闲的时候降频、休眠，温度或功耗超限时降频保护。理解这套机制，才能解释"为什么同一台机器跑出不同结果""笔记本为什么待机耗电""服务器如何在节能与低延迟之间取舍"。频率与功耗的物理关系见《[主频
睿频与功耗](/0358_Hardware_CPU_Frequency)》，测量工具见《[turbostat](/0399_Hardware_PMUs_Turbostat)》《[RAPL
功耗](/0398_Hardware_PMUs_RAPL)》，本文讲**状态体系、操作系统与固件如何协作，以及怎么配置**。

## ACPI 定义的电源状态

**ACPI（Advanced Configuration and Power Interface）** 是 PC
平台电源管理的标准，把状态分成几个层次：

| 层次             | 状态                                                | 含义              |
| -------------- | ------------------------------------------------- | --------------- |
| 全局（G-state）    | G0 工作、G1 睡眠、G2 软关机、G3 机械关机                        | 整机级别            |
| 睡眠（S-state）    | S0 运行、S3 挂起到内存（Suspend-to-RAM）、S4 休眠（挂起到磁盘）、S5 关机 | 系统级睡眠深度         |
| 处理器性能（P-state） | P0 最高性能、P1、P2…，数字越大频率越低                           | **运行时**的频率与电压档位 |
| 处理器空闲（C-state） | C0 执行指令、C1、C1E、C3、C6、C7、C10…，数字越大休眠越深             | **空闲时**的休眠深度    |
| 设备（D-state）    | D0 全功率…D3 关闭                                      | 单个设备的电源状态       |

表中三列：「层次」是类别，「状态」是编号，「含义」是说明。本文重点是 **P-state（运行时的频率档位）** 和
**C-state（空闲时的休眠深度）**。

## P-state：运行时的频率控制

``` mermaid
flowchart LR
    LOAD["负载变化"] --> GOV["调频策略<br/>Linux cpufreq governor<br/>或 Intel HWP 硬件自主"]
    GOV --> PST["选择 P-state<br/>频率 / 电压组合"]
    PST --> CORE["CPU 核心按此频率运行"]
    CORE --> FB["温度 · 功耗 · 电流反馈"]
    FB -->|"超限则降频"| GOV
```

图中：

  - 负载变化时，**调频策略**决定目标频率：可以是操作系统的 **governor**，也可以是 Intel **HWP（Hardware
    P-states，硬件自主 P-state）**，由处理器内部根据负载自己决定，**更快（微秒级）**。
  - 选定 P-state（频率与电压的组合）后核心按此运行，运行状况（温度、功耗、电流）反馈给策略，**超过限制就降频**，见《[主频
    睿频与功耗](/0358_Hardware_CPU_Frequency)》。

### Linux 的 cpufreq 与 governor

``` bash
cpupower frequency-info                              # 当前驱动、governor、频率范围
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_driver     # intel_pstate / acpi-cpufreq / amd-pstate
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_available_governors
sudo cpupower frequency-set -g performance           # 切换 governor
```

| governor                    | 行为                                                      | 适合                        |
| --------------------------- | ------------------------------------------------------- | ------------------------- |
| `performance`               | 始终保持最高频率（允许睿频）                                          | 性能测试、低延迟服务、HPC            |
| `powersave`                 | 偏向最低频率；**在 `intel_pstate` 驱动下并非固定最低频**，而是由 HWP 与 EPP 决定 | 省电                        |
| `schedutil`                 | 根据内核调度器的负载信号调频，响应快                                      | 通用桌面、笔记本                  |
| `ondemand` / `conservative` | 根据 CPU 使用率升降频，`conservative` 更平缓                        | 较老的内核 / `acpi-cpufreq` 驱动 |
| `userspace`                 | 由用户程序指定固定频率                                             | 特殊实验                      |

表中三列：「governor」是策略名称，「行为」是说明，「适合」是场景。

### Intel P-state 驱动与 EPP

较新的 Intel 平台默认使用 **`intel_pstate`** 驱动，并启用 **HWP**：

  - 操作系统只设置**最小 / 最大频率**和一个**能效偏好（EPP，Energy Performance
    Preference）**，硬件在此范围内自主调频。
  - **EPP** 取值从 0（偏向性能）到 255（偏向省电），也有预设名称：

| EPP 预设                      | 倾向            |
| --------------------------- | ------------- |
| `performance`               | 最倾向性能，频率拉升很积极 |
| `balance_performance`       | 偏性能的平衡        |
| `default` / `balance_power` | 平衡 / 偏省电      |
| `power`                     | 最省电           |

表中两列：「EPP 预设」是名称，「倾向」是行为。

``` bash
cat /sys/devices/system/cpu/cpu0/cpufreq/energy_performance_preference
echo balance_performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/energy_performance_preference
cat /sys/devices/system/cpu/intel_pstate/no_turbo          # 1 表示关闭睿频
echo 1 | sudo tee /sys/devices/system/cpu/intel_pstate/no_turbo      # 关闭睿频（测试用）
```

AMD 平台对应 `amd-pstate`（含 EPP 支持），Arm 平台使用 `cpufreq-dt`、`scmi` 等驱动。

## C-state：空闲时的休眠

CPU 没有任务时会执行 `HLT` 或 `MWAIT` 进入 **C-state**：越深越省电，**但唤醒越慢**。

| 状态       | 休眠内容                    | 典型退出延迟      | 节省 |
| -------- | ----------------------- | ----------- | -- |
| C0       | 正在执行指令                  | \-          | \- |
| C1 / C1E | 核心停止取指，时钟门控；C1E 同时降电压   | 约 1\~10 μs  | 小  |
| C3       | 刷新 L1/L2 缓存，关闭核心时钟      | 约数十 μs      | 中  |
| C6       | 保存核心状态到 SRAM，**关闭核心电源** | 约 100 μs 以上 | 大  |
| C7 / C10 | 更深，甚至关闭部分共享缓存、封装级休眠     | 数百 μs 到 ms  | 最大 |

表中四列：「状态」是名称，「休眠内容」是动作，「典型退出延迟」是数量级，「节省」是相对省电程度。不同微架构的具体延迟差异很大。**还有"封装级
C-state"（PC2、PC6、PC10）**：所有核心都休眠时，整个封装包括缓存、内存控制器都可以进入更深休眠，这是笔记本待机省电的关键。

### 休眠深度与延迟的权衡

深度休眠省电，但**唤醒需要时间，会增加响应延迟**，对**延迟敏感**的程序（交易系统、实时音视频、网络转发）不利：

| 目标             | 做法                                                                                                     |
| -------------- | ------------------------------------------------------------------------------------------------------ |
| 省电（笔记本、批处理服务器） | 允许深度 C-state，使用 `powersave` / `schedutil`                                                              |
| 低延迟（交易、网络数据面）  | 限制 C-state，如内核参数 `intel_idle.max_cstate=1` 或 `processor.max_cstate=1`，或通过 `/dev/cpu_dma_latency` 请求低延迟 |
| 吞吐优先、不在意延迟     | 默认设置                                                                                                   |

``` bash
cpupower idle-info                                   # 各 C-state 的名称、延迟、使用次数
grep . /sys/devices/system/cpu/cpu0/cpuidle/state*/name
grep . /sys/devices/system/cpu/cpu0/cpuidle/state*/latency      # 退出延迟（μs）
sudo cpupower idle-set -d 2                          # 禁用 state2（及以上需逐个禁用）

# 在程序里请求低延迟：打开 /dev/cpu_dma_latency 并写入最大可接受延迟（μs），保持文件打开
```

**BIOS 里通常也有 C-state 开关**，见《[BIOS
常用设置](/0344_X_BIOS_Settings)》。关闭后空闲功耗和温度升高，睿频空间减小，要权衡。

## 软件层面的电源管理

| 机制                          | 作用                                                                                                                            |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **Tickless / NO\_HZ**       | 空闲时停止周期性时钟中断，让 CPU 睡得更久                                                                                                       |
| **定时器合并（Timer Coalescing）** | 把多个唤醒合并，减少唤醒次数                                                                                                                |
| **`powertop`**              | 找出频繁唤醒 CPU 的进程与设备，并给出省电建议                                                                                                     |
| **设备运行时电源管理**               | PCIe ASPM（链路状态管理）、USB 自动挂起、硬盘休眠，见《[PCIe 基础](/0342_Hardware_PCIe)》                                                             |
| **cgroup / 调度器的能效感知**       | 在 Hybrid 架构里把任务放到合适的核心，见《[Hybrid 架构](/0302_Hardware_CPU_Hybrid)》《[Thread Director](/0364_Hardware_CPU_Hybrid_ThreadDirector)》 |
| **功耗封顶（Power Capping）**     | 通过 RAPL 限制封装功耗，见《[RAPL 功耗](/0398_Hardware_PMUs_RAPL)》                                                                         |

表中两列：「机制」是名称，「作用」是功能。

``` bash
sudo powertop                           # 交互式查看唤醒来源与可调参数
sudo powertop --auto-tune               # 自动应用推荐的省电设置（可能影响某些设备的性能）
```

## 在 BIOS / 固件里的相关选项

| 选项                                      | 作用          | 影响                                                 |
| --------------------------------------- | ----------- | -------------------------------------------------- |
| Intel SpeedStep（EIST）/ AMD Cool'n'Quiet | 允许动态调频      | 关闭则固定频率，功耗高                                        |
| Turbo Boost / Precision Boost           | 允许睿频        | 关闭可降低功耗和发热，单核性能下降                                  |
| C-states（C1E、C6 等）                      | 允许空闲休眠      | 关闭降低延迟抖动，增加空闲功耗                                    |
| HWP / Speed Shift                       | 硬件自主调频      | 响应更快，通常保持开启                                        |
| Power Limit（PL1 / PL2 / Tau）            | 长时 / 短时功耗上限 | 影响持续性能，见《[主频 睿频与功耗](/0358_Hardware_CPU_Frequency)》 |
| 电源计划 / 性能模式（OEM 提供）                     | 一键切换一组参数    | 笔记本常见"静音 / 平衡 / 性能"                                |

表中三列：「选项」是名称，「作用」是功能，「影响」是后果。

## 典型配置方案

| 场景           | governor / EPP                    | C-state        | 睿频    | 说明                                                       |
| ------------ | --------------------------------- | -------------- | ----- | -------------------------------------------------------- |
| 性能基准测试       | `performance`                     | 可限制深度休眠        | 视需要固定 | 固定条件，减少波动                                                |
| 低延迟服务（交易、实时） | `performance`，EPP `performance`   | **限制到 C1**或 C0 | 开启或固定 | 避免唤醒延迟与频率爬升延迟                                            |
| 通用服务器        | `schedutil` / 默认 EPP              | 默认             | 开启    | 平衡                                                       |
| 笔记本日常        | `schedutil` / `powersave`（EPP 平衡） | 允许深度           | 开启    | 续航优先                                                     |
| 节能 / 夜间批处理   | `powersave`，EPP `power`           | 深度休眠           | 可关闭   | 功耗最低                                                     |
| 云上虚拟机        | 通常由宿主机管理                          | 由宿主机管理         | \-    | 客户机内调整无效，见《[虚拟化硬件支持](/0417_Hardware_CPU_Virtualization)》 |

表中各列：「场景」是使用情境，「governor / EPP」「C-state」「睿频」是推荐设置，「说明」是理由。

## 观察效果

  - 用 `turbostat` 同时看**频率（Bzy\_MHz）、C-state
    驻留（C6%、PC6%）和功耗（PkgWatt）**，见《[turbostat](/0399_Hardware_PMUs_Turbostat)》。
  - 用 `perf stat -e power/energy-pkg/` 测量一段负载的能耗，见《[RAPL
    功耗](/0398_Hardware_PMUs_RAPL)》。
  - 对延迟敏感的程序，用 `cyclictest`（rt-tests）测量唤醒延迟分布，比较不同 C-state 设置的影响。
  - Linux 系统层面的电源与性能观测，见 [Linux
    RoadMap](https://junxnone.github.io/linux/#/0130_Linux_RoadMap)
    的"性能与排错 → CPU"。

## 相关文章

  - 功耗物理与功耗墙见《[主频 睿频与功耗](/0358_Hardware_CPU_Frequency)》。
  - 排查频率 /
    功耗问题见《[性能问题排查清单](/0423_Hardware_Practice_Troubleshooting)》《[功耗与散热预算](/0452_Hardware_Practice_PowerThermal)》。

## Reference

  - [ACPI -
    Wikipedia](https://en.wikipedia.org/wiki/Advanced_Configuration_and_Power_Interface)
  - [CPU Performance Scaling - Linux Kernel
    Documentation](https://docs.kernel.org/admin-guide/pm/cpufreq.html)
  - [intel\_pstate CPU Performance Scaling Driver - Linux Kernel
    Documentation](https://docs.kernel.org/admin-guide/pm/intel_pstate.html)
  - [CPU Idle Time Management - Linux Kernel
    Documentation](https://docs.kernel.org/admin-guide/pm/cpuidle.html)
  - [powertop - GitHub](https://github.com/fenrus75/powertop)

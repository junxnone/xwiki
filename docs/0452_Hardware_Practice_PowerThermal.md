---
Title | Hardware Practice PowerThermal
-- | --
Created @ | `2026-11-29T15:37:05Z`
Updated @| `2026-11-29T15:37:05Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/452)

---
# 功耗与散热实战

现代处理器与 GPU 的实际性能**很大程度由功耗和温度决定**：硬件会在达到**功耗上限（Power Limit）**或**温度上限（Thermal Limit）**时自动降频，所以一台机器的"持续性能"往往低于它的"峰值性能"。本文把前面分散在功耗管理、板级供电、板级散热、PMU 中的知识串起来，给出一套**测量、判断、调整**的实战方法：怎么读功耗和温度，怎么识别被限频的原因，怎么做稳定性与热测试，怎么优化性能/瓦。原理部分见《[CPU 功耗管理](/0415_Hardware_CPU_PowerMgmt)》《[板级供电](/0425_Hardware_Board_Power)》《[板级散热](/0426_Hardware_Board_Thermal)》。

## 基本关系

处理器的动态功耗近似为：

$$
P_{\text{dyn}} \approx \alpha\, C\, V^{2} f
$$

其中：

- $P_{\text{dyn}}$：动态功耗，单位 W；
- $\alpha$：活动因子，即每个周期翻转的晶体管比例，**取决于负载**（AVX-512/矩阵运算活动因子高，功耗更大）；
- $C$：电路总电容，由芯片设计决定；
- $V$：供电电压；
- $f$：时钟频率。

因为提高频率通常**需要同时提高电压**，所以功耗随频率近似按**三次方**增长（$P\propto f^3$）。这有两个实践含义：

1. **略微降低频率，功耗可以大幅下降**，所以**性能/瓦**最佳点往往不在最高频率；
2. 受功耗/温度限制时，处理器只能降频，持续性能取决于**散热能力（能带走多少瓦）**。

稳态温度可以用热阻模型估算：

$$
T_{\text{die}} = T_{\text{amb}} + P \cdot R_{\theta}
$$

其中：

- $T_{\text{die}}$：芯片结温（核心温度）；
- $T_{\text{amb}}$：环境（进风）温度；
- $P$：持续功耗；
- $R_{\theta}$：从芯片到环境的总热阻，单位 °C/W，包含封装、导热材料、散热器、风流，**散热器越好、风量越大，$R_{\theta}$ 越小**。

例：环境 25 °C，功耗 150 W，$R_\theta = 0.4$ °C/W 时 $T_{\text{die}}\approx 85$ °C；若机房进风升到 35 °C，则升到约 95 °C，更接近降频阈值。

## 限频的几种原因

```mermaid
flowchart TB
    LIM["实际频率低于预期"] --> Q1{"功耗达到 PL1/PL2？"}
    Q1 -->|是| P["功耗限制<br/>(Power Limit Throttling)"]
    Q1 -->|否| Q2{"温度达到阈值？"}
    Q2 -->|是| T["过热降频<br/>(Thermal Throttling)"]
    Q2 -->|否| Q3{"电流/电压达到上限？"}
    Q3 -->|是| C["电气限制<br/>(EDP / VR 限流)"]
    Q3 -->|否| O["其他：负载类型(AVX 偏移)、<br/>活跃核数、OS 策略、BMC 封顶"]
```

图中：

- 从"实际频率低于预期"出发，依次判断是**功耗**、**温度**、**电气**还是其他原因（如 AVX 重负载下的频率偏移、活跃核数多导致 Turbo 倍频下降、操作系统/BMC 的功耗封顶）；
- **不同原因对应不同的解决办法**：功耗限制可以通过调整限值或提高散热，过热要改善散热，电气限制只能改配置或接受。

### 功耗限值（以 Intel 为例）

| 名称 | 含义 |
| -- | -- |
| **PL1** | 长期功率限值（接近 TDP），持续负载下的目标功耗 |
| **PL2** | 短期（Turbo）功率限值，可高于 PL1，持续时间由 **Tau** 窗口限制 |
| **Tau** | PL2 可持续的时间窗口（滑动平均能量预算） |
| **PL4** | 瞬时峰值上限（部分平台） |
| **TjMax** | 核心最高允许结温，达到后强制降频 |

表中两列：「名称」，「含义」。笔记本与小型机常把 PL1 设得比桌面/服务器低，**持续性能随之下降**；服务器主板和 BMC 也可能设置整机功耗封顶，见《[BMC](/0445_Hardware_Management_BMC)》。AMD 对应的有 PPT/TDC/EDC 等限制，见《[AMD CPU](/0431_Hardware_CPU_AMD)》。

## 测量

```bash
# 频率、功耗、温度、C-state、限频原因（Intel）
sudo turbostat --quiet --interval 2 \
  --show Core,CPU,Avg_MHz,Busy%,Bzy_MHz,PkgTmp,PkgWatt,CorWatt,RAMWatt
# RAPL 能量计数器
cat /sys/class/powercap/intel-rapl:0/energy_uj
# 温度与风扇
sensors
# GPU：功耗、温度、时钟与降频原因
nvidia-smi --query-gpu=power.draw,temperature.gpu,clocks.sm,clocks_throttle_reasons.active --format=csv -l 2
# 整机功耗与传感器（带外）
ipmitool sdr type Temperature; ipmitool dcmi power reading
```

要点：

- **turbostat** 同时给出实际频率（`Bzy_MHz`）、封装温度与功耗，是判断限频的首选，见《[Turbostat](/0399_Hardware_PMUs_Turbostat)》《[RAPL](/0398_Hardware_PMUs_RAPL)》；
- RAPL 计数器记录**累计能量**，功率 = 能量差 ÷ 时间；
- GPU 的 `clocks_throttle_reasons` 会说明当前降频的原因（功耗上限、过热、同步提升等）；
- 带外读数来自 BMC，可以与 OS 内读数对照，看传感器是否一致；
- 方法论见《[性能分析总览](/0405_Hardware_Perf)》，工具见《[PTAT](/0328_Hardware_PTAT)》。

## 稳定性与热测试流程

1. **记录环境**：进风温度、机箱/机架位置、风扇模式；
2. **空载基线**：记录空载温度和功耗；
3. **持续满载**：用代表性的负载（真实应用优先，其次 `stress-ng`、HPL、GPU 的 `gpu-burn`）运行至少**热平衡所需的时间**（通常 15–30 分钟以上，大机箱更长）；
4. **同时监控**频率、温度、功耗与错误（`dmesg`、MCE、ECC 计数，见《[内存 ECC](/0414_Hardware_Memory_ECC)》）；
5. **判断**：频率是否稳定在预期、温度余量是否足够（距 TjMax 留 10 °C 以上较稳妥）、是否出现 WHEA/MCE/Xid 等硬件错误；
6. **改变一个变量**（风扇曲线、功耗限制、堆叠密度）后重复。

注意：

- **只测几分钟会高估性能**：Turbo 期间处于 PL2，热量尚未积累；
- 稳定性测试要覆盖**不同类型的负载**（整数、AVX、内存、I/O），因为不同负载压力的位置不同；
- **超频/降压（undervolt）后的稳定性问题**可能表现为偶发崩溃或静默数据错误，需要长时间测试，且在生产环境不建议使用。

## 优化方向

| 目标 | 做法 |
| -- | -- |
| **提升持续性能** | 改善散热（风道、清灰、导热硅脂、风扇曲线）、降低进风温度，必要时提高功耗限值 |
| **提高性能/瓦** | 适当**降低功耗上限或频率**；多数负载在 70–80% 功耗下仍能保持 90% 以上性能（需实测） |
| **降低抖动** | 固定频率策略、限制 C-state 深度、避免多负载抢占，见《[系统配置清单](/0451_Hardware_Practice_Config)》 |
| **控制整机功耗（数据中心）** | 功耗封顶（Power Capping）、按负载动态分配、避开峰值同时启动 |
| **降低噪声（桌面/工作站）** | 调整风扇曲线，用略低的限值换取更安静 |
| **节能（空闲）** | 启用深度 C-state、ASPM，关闭未使用的设备 |

表中两列：「目标」，「做法」。

### 数据中心视角

- **PUE（Power Usage Effectiveness）**：数据中心总耗电 ÷ IT 设备耗电，越接近 1 越好；
- 机柜功率密度（每柜 kW）受供电与制冷限制，**GPU 服务器常需要液冷或更强的风冷设计**；
- **电源转换效率**（80 PLUS 等级）影响总功耗；
- 选型时把电力与散热成本计入 TCO，见《[硬件选型指南](/0450_Hardware_Practice_Selection)》。

## 常见问题速查

| 现象 | 可能原因 | 检查 |
| -- | -- | -- |
| 开始很快，几十秒后变慢 | PL2 → PL1 切换或过热降频 | `turbostat` 看功耗与温度曲线 |
| 多核比单核频率低很多 | 活跃核数增加，Turbo 倍频表下降，或 AVX 偏移 | 对照 CPU 规格的倍频表 |
| 同型号机器性能不一 | 散热/硅脂差异、BIOS 功耗限值不同、风扇模式不同 | 对比 BIOS 设置与温度 |
| GPU 利用率高但速度低 | 功耗上限或过热降频 | `nvidia-smi` 的 throttle reasons |
| 夏季性能下降 | 进风温度升高 | 记录环境温度并对比 |
| 随机重启/掉卡 | 电源容量不足、瞬时功耗尖峰 | BMC 事件日志、电源冗余，见《[硬件问题排查](/0423_Hardware_Practice_Troubleshooting)》 |

表中三列：「现象」，「可能原因」，「检查」。

## 小结

- 功耗近似 $\alpha C V^2 f$，**降频能显著降功耗**，性能/瓦最佳点不在最高频率；
- 持续性能受**功耗限值（PL1/PL2）** 与**散热（热阻）** 共同约束，先判断**是哪一个**在限频；
- 用 **turbostat / RAPL / nvidia-smi / BMC** 测量，用**足够长的满载**验证稳态；
- 优化可以从**散热、限值、配置策略**三方面入手，并把**电力成本计入 TCO**。

## Reference

- [Linux kernel: intel_pstate 与功耗管理](https://www.kernel.org/doc/html/latest/admin-guide/pm/intel_pstate.html)


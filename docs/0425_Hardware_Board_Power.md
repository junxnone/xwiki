---
Title | Hardware Board Power
-- | --
Created @ | `2026-11-29T13:39:37Z`
Updated @| `2026-11-29T13:39:37Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/425)

---
# 电源与供电

处理器和 GPU 的性能，最终受限于**能拿到多少电**。电从墙上的交流电到芯片内部的晶体管要经过**多级转换**：电源供应器（PSU）把交流电转成直流，主板上的**VRM（电压调节模块）** 再把 12 V 降到 CPU 需要的约 1 V 并提供几百安培的电流。电源和供电不足，会表现为**降频、死机、重启、性能不稳**。功耗与频率的关系见《[主频 睿频与功耗](/0358_Hardware_CPU_Frequency)》，功耗限制见《[RAPL 功耗](/0398_Hardware_PMUs_RAPL)》，整机预算见《[功耗与散热预算](/0452_Hardware_Practice_PowerThermal)》。

## 供电链路

```mermaid
flowchart LR
    AC["市电<br/>交流 100~240 V"] --> PSU["电源 PSU<br/>AC → DC：12 V / 5 V / 3.3 V"]
    PSU -->|"12 V 主供电<br/>EPS 8pin"| VRM["主板 VRM<br/>12 V → 约 0.5~1.5 V"]
    PSU -->|"12 V PCIe 供电"| GPUV["显卡自带 VRM"]
    PSU -->|"5 V / 3.3 V / 12 V"| OTH["硬盘、风扇、主板外设"]
    VRM --> CPU["CPU 核心 Vcore<br/>数十 ~ 几百安培"]
    VRM --> MEMV["内存 VDD / VDDQ / SoC 电压"]
    GPUV --> GPU["GPU 核心与显存"]
```

图中：

- **PSU** 把市电转换成直流，主要输出 **12 V**（现代 PC 中绝大多数功率走这一路），另有 5 V、3.3 V。
- **主板 VRM** 把 12 V 降压为 CPU 核心电压（约 1 V，**电流可达几百安培**）、内存电压、SoC 电压等。
- **显卡**从 PSU 的 PCIe 供电接口取 12 V，由显卡自己的 VRM 转成 GPU 所需的低压大电流。
- 压降越大、电流越大，**转换损耗和发热**就越大，这就是 VRM 需要散热片的原因。

## 电源（PSU）

### 关键参数

| 参数 | 含义 | 选购要点 |
| -- | -- | -- |
| **额定功率（W）** | 能持续输出的总功率 | 应大于系统峰值功耗并留余量 |
| **80 PLUS 认证** | 转换效率等级：白牌 / 铜 / 银 / 金 / 白金 / 钛 | 效率越高，**浪费的热量越少、电费越低** |
| **12 V 输出能力** | 12 V 路能提供的功率 | 现代系统几乎全用 12 V，要关注这一路 |
| **接口** | EPS（CPU）、PCIe 6+2、**12VHPWR / 12V-2x6**（新一代 GPU）、SATA | 与硬件匹配，高功率 GPU 需要正确的接口和线材 |
| **保护** | OVP、UVP、OCP、OPP、SCP、OTP | 防止过压、欠压、过流、过功率、短路、过热 |
| **纹波与噪声** | 输出电压的波动幅度 | 低纹波对稳定性重要 |
| **瞬态响应** | 负载突变时的电压稳定能力 | 现代 GPU 负载瞬间可跳变，对电源提出更高要求 |

表中三列：「参数」是指标，「含义」是定义，「选购要点」是关注点。

### 效率与墙上功率

PSU 把交流电转成直流电会有损耗，**从墙上取的功率比系统实际使用的更大**：

$$
P_{\text{wall}} = \frac{P_{\text{DC}}}{\eta}
$$

其中：

- $P_{\text{wall}}$：从墙上插座取用的交流功率（电表会计量的）
- $P_{\text{DC}}$：电源输出给整机的直流总功率（CPU + GPU + 内存 + 其他）
- $\eta$：电源效率，**与负载有关**，80 PLUS 白金在 50% 负载时约 92%，铜牌约 85%

例如系统直流功耗 400 W，$\eta = 0.90$：$P_{\text{wall}} = 400 / 0.90 \approx 444$ W，**损耗约 44 W 变成了电源的热量**。

| 80 PLUS 等级 | 50% 负载时的最低效率（115 V） | 说明 |
| -- | -- | -- |
| 标准（White） | 82% | 入门 |
| 铜牌（Bronze） | 85% | 常见 |
| 银牌（Silver） | 88% | |
| **金牌（Gold）** | **90%** | **性价比较高，主流选择** |
| 白金（Platinum） | 92% | 服务器、高端 |
| 钛金（Titanium） | 94% | 数据中心 |

表中三列：「80 PLUS 等级」是认证级别，「50% 负载时的最低效率」是该级别要求的数值（115 V 市电，数值取自标准），「说明」是定位。效率**在 20%~80% 负载区间最佳**，过大的电源在低负载下效率反而下降。

### 如何估算需要多大功率

$$
P_{\text{PSU}} \;\ge\; \bigl(P_{\text{CPU,peak}} + P_{\text{GPU,peak}} + P_{\text{other}}\bigr) \times (1.2 \sim 1.5)
$$

其中：

- $P_{\text{CPU,peak}}$：处理器的**峰值功耗**（不是 TDP），Intel 看 PL2（Turbo Power），见《[主频 睿频与功耗](/0358_Hardware_CPU_Frequency)》
- $P_{\text{GPU,peak}}$：GPU 的板卡总功耗（TBP / TGP），并考虑**瞬时尖峰可达标称值的 1.5~2 倍**，持续时间极短但电源要扛住
- $P_{\text{other}}$：内存、硬盘、风扇、外设、主板，常取 50~100 W
- $(1.2 \sim 1.5)$：余量，兼顾电源老化、效率最佳区间和瞬时尖峰

**例子**：CPU PL2 = 250 W，GPU = 450 W，其他 80 W：$(250 + 450 + 80) \times 1.3 \approx 1014$ W，选 1000~1200 W 的电源。

## VRM：主板上的"最后一公里"

VRM 把 12 V 降为 CPU 所需的低电压大电流，**核心是降压转换器（Buck Converter）**，每一路称为一个**相（Phase）**：

| 组件 | 作用 |
| -- | -- |
| **MOSFET / Power Stage** | 高速开关，把 12 V 斩成脉冲 |
| **电感（Inductor）** | 平滑脉冲电流，储能 |
| **电容（Capacitor）** | 滤波，稳定输出电压 |
| **PWM 控制器** | 控制开关的占空比，使输出稳定在目标电压（CPU 通过 VID 信号告知需要多少电压） |

输出电压与占空比的关系（理想降压转换）：

$$
V_{\text{out}} = D \times V_{\text{in}}
$$

其中：

- $V_{\text{out}}$：输出电压（如 1.1 V）
- $D$：开关的**占空比**（0~1）
- $V_{\text{in}}$：输入电压（12 V）

例如 12 V 转 1.1 V，占空比约 $1.1 / 12 \approx 9\%$。**相数多**意味着每一相承担的电流小、纹波小、发热分散，供电更稳；高端主板有十几到二十多相。

### VRM 的限制

| 因素 | 影响 |
| -- | -- |
| **电流能力** | 总电流 = 功率 ÷ 电压，如 250 W / 1.2 V ≈ 208 A；**VRM 能持续提供的电流决定了 CPU 能持续运行的功率（PL1 / PL2）** |
| **散热** | VRM 过热会触发限流，导致 CPU 降频；散热片和气流很关键，见《[散热与热设计](/0426_Hardware_Board_Thermal)》 |
| **负载线（Load-line）** | CPU 负载变大时电压会有预期的下降，**过强的补偿会让电压过高**，影响功耗与稳定性 |
| **瞬态响应** | CPU 从空闲到满载在微秒内电流大幅变化，VRM 与电容要稳住电压，否则出现崩溃 |

表中两列：「因素」是方面，「影响」是后果。**主板厂商在 BIOS 里设置的功耗限制（PL1/PL2/ICCmax）有时会受 VRM 能力限制**，同一款 CPU 在不同主板上性能不同往往源于此，见《[BIOS 常用设置](/0344_X_BIOS_Settings)》。

## GPU 供电与新接口

| 接口 | 最大供电 | 说明 |
| -- | -- | -- |
| PCIe 插槽 | 75 W | 主板通过插槽供电 |
| 6-pin | 75 W | |
| 8-pin（6+2） | 150 W | 常见，多个组合 |
| **12VHPWR / 12V-2x6**（16-pin） | 最高 600 W | 新一代高功率 GPU；**必须完全插紧，避免接触不良过热**；12V-2x6 是改进的版本 |

表中三列：「接口」是类型，「最大供电」是规范上限，「说明」是注意事项。

## 常见供电问题

| 现象 | 可能原因 | 排查与处理 |
| -- | -- | -- |
| 高负载时重启或黑屏 | 电源功率不足、过流保护触发、瞬态尖峰、线材接触不良 | 换更大功率的电源；检查 PCIe 接口插紧；查看 `dmesg` / 事件日志里的错误 |
| CPU 频率达不到标称睿频 | **VRM 或主板功耗限制**，PL1 / PL2 被限制，见《[turbostat](/0399_Hardware_PMUs_Turbostat)》 | 检查 BIOS 功耗设置；改善 VRM 散热；换更强的主板 |
| 性能随时间下降 | VRM 或 CPU 过热降频 | 检查温度与散热 |
| 电感啸叫（coil whine） | 电感 / 电容在特定负载电流下振动发声 | 通常不影响功能；改变负载（如限帧）可缓解 |
| 电费高 | 电源效率低、待机功耗高 | 选高效率电源；用 `powertop`、`turbostat` 观察，见《[电源管理](/0415_Hardware_CPU_PowerMgmt)》 |
| 市电波动、断电丢数据 | 缺少不间断电源 | 配 UPS；服务器使用冗余电源（1+1），文件系统与 `fsync` 保证持久化，见《[I/O 栈](/0419_Hardware_Storage_IOStack)》 |

表中三列：「现象」是症状，「可能原因」是根源，「排查与处理」是做法。

## 服务器与数据中心

| 特性 | 说明 |
| -- | -- |
| **冗余电源（1+1、N+1）** | 两个或更多 PSU 并联，**一个故障不影响运行**；可热插拔 |
| **PMBus / BMC 监测** | 通过 BMC 读取各路电压、电流、功耗、温度，见《[BMC IPMI 与 Redfish](/0445_Hardware_Management_BMC)》 |
| **功率封顶（Power Capping）** | 在机柜或整机级限制总功耗，由 BMC、RAPL 执行，见《[RAPL 功耗](/0398_Hardware_PMUs_RAPL)》 |
| **48 V 机架供电 / 高压直流** | 减少转换损耗，提高效率 |
| **PUE（电能使用效率）** | 数据中心总耗电 ÷ IT 设备耗电，越接近 1 越好，见《[散热与热设计](/0426_Hardware_Board_Thermal)》 |

表中两列：「特性」是名称，「说明」是内容。

## 如何测量功耗

| 方法 | 测的是什么 | 说明 |
| -- | -- | -- |
| **墙插功率计** | **整机**从墙上取用的功率 | 最准确，含电源损耗 |
| `turbostat` / RAPL | CPU 封装、核心、内存的功耗 | **只含处理器，不含主板、硬盘、风扇和电源损耗**，见《[RAPL 功耗](/0398_Hardware_PMUs_RAPL)》 |
| `nvidia-smi` | GPU 板卡功耗 | 见《[nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)》 |
| BMC / IPMI | 服务器各路与整机功耗 | `ipmitool sdr`、`ipmitool dcmi power reading` |
| 笔记本电池放电率 | 放电功率 | 粗略 |

表中三列：「方法」是手段，「测的是什么」是范围，「说明」是特点。**不同来源的数字不能直接相加或比较**：RAPL 的包功耗加 GPU 的板卡功耗，仍然小于整机墙上功耗。

## Reference

- [80 Plus - Wikipedia](https://en.wikipedia.org/wiki/80_Plus)
- [Voltage regulator module - Wikipedia](https://en.wikipedia.org/wiki/Voltage_regulator_module)
- [Buck converter - Wikipedia](https://en.wikipedia.org/wiki/Buck_converter)
- [ATX specification - Wikipedia](https://en.wikipedia.org/wiki/ATX)
- [PCI Express 12VHPWR - Wikipedia](https://en.wikipedia.org/wiki/12VHPWR)


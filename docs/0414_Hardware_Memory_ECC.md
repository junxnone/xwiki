---
Title | Hardware Memory ECC
-- | --
Created @ | `2026-11-29T13:21:00Z`
Updated @| `2026-11-29T13:21:00Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/414)

---
# ECC 与 RAS

DRAM 和缓存里的比特**会出错**：宇宙射线、芯片内的 α 粒子、电气噪声、制造缺陷、DRAM 单元漏电都可能让一个 0 变成 1。在内存几百 GB、数千台机器的集群里，这类错误**天天都在发生**。**ECC（Error-Correcting Code，纠错码）** 在数据旁边多存一些校验位，使硬件能**检测并自动纠正**一定范围内的错误；**RAS（Reliability, Availability, Serviceability，可靠性、可用性、可维护性）** 则是围绕它建立的一整套错误处理机制。内存基础见《[DDR 与通道](/0372_Hardware_Memory_DDR)》，Xeon 与 Core 在这方面的差别见《[Xeon 与 Core 的区别](/0366_Hardware_CPU_Intel_XeonCore)》。

## 内存错误的类型

| 类型 | 含义 | 原因 | 是否可恢复 |
| -- | -- | -- | -- |
| **软错误（Soft Error）** | 比特被翻转，但硬件本身没有损坏 | 宇宙射线、α 粒子、电气噪声 | 重写数据即可恢复，是**瞬时**的 |
| **硬错误（Hard Error）** | 某个存储单元永久损坏，总是读出错误值 | 制造缺陷、老化、过热 | **持续出现**，必须更换或屏蔽该区域 |
| **可纠正错误（CE，Correctable Error）** | ECC 检测到并**已纠正**的错误 | 通常是单比特错误 | 硬件自动修复，对程序透明 |
| **不可纠正错误（UCE / UE）** | ECC **检测到但无法纠正**（如多比特错误） | 多比特翻转、芯片整体失效 | 可能导致数据损坏，系统通常触发机器检查异常（MCE）、可能崩溃 |
| **静默数据损坏（SDC）** | 错误**未被检测**，数据悄悄变错 | 无 ECC，或错误比特数超过检测能力 | 最危险，因为没有任何告警 |

表中四列：「类型」是名称，「含义」是定义，「原因」是成因，「是否可恢复」是后果。**没有 ECC 的内存只会发生 SDC**——错误悄悄地污染计算结果。

## 汉明码：单比特纠错的原理

ECC 的核心是 **汉明码（Hamming Code）**。基本思想：给 $m$ 位数据加上 $r$ 位校验位，使得**任意一个比特出错，都会产生一个独特的"症状"（syndrome）**，由症状直接指出出错的位置。所需校验位数满足：

$$
2^{r} \;\ge\; m + r + 1
$$

其中：

- $m$：数据位数
- $r$：校验位数
- $m + r$：码字总位数；$+1$ 表示"没有错误"这个状态也需要一个症状值来表示

例如：

| 数据位 $m$ | 所需校验位 $r$ | 总位数 | 开销 |
| -- | -- | -- | -- |
| 4 | 3 | 7 | 75%（经典的 Hamming(7,4)） |
| 64 | 7 | 71 | 约 11% |

表中各列：「数据位」是要保护的位数，「所需校验位」由上式得到，「总位数」是码字长度，「开销」是校验位相对数据位的比例。**数据越长，相对开销越小**，所以内存里一次保护 64 位数据。

### 工作过程（以 Hamming(7,4) 为例）

1. **编码**：把 4 位数据放到码字的非 2 的幂位置，在第 1、2、4 位放校验位，每个校验位等于它负责的那些数据位的**异或**（XOR）。
2. **读取时重新计算**：对收到的 7 位重新计算三个校验值，得到一个 3 位二进制数，即**症状**。
3. **症状为 0**：没有错误；**症状非 0**：它的数值**就是出错比特的位置**，翻转该位即可纠正。

这个例子体现了 ECC 的本质：**用冗余信息换取纠错能力**。

## 内存里的 ECC：SECDED

服务器内存里最常见的是 **SECDED（Single Error Correction, Double Error Detection，单错纠正，双错检测）**：对每 64 位数据额外存 8 位校验（共 72 位），因此 ECC 内存条是 **72 位宽**（9 颗 x8 芯片，而不是 8 颗）。

| 能力 | 说明 |
| -- | -- |
| 纠正 | 任意**1 个**比特错误 |
| 检测 | 任意**2 个**比特错误（但不能纠正） |
| 无法保证 | 3 个及以上比特的错误可能被误判为 1 比特错误并"纠错"出错误数据，或者漏检 |

表中两列：「能力」是类别，「说明」是范围。DDR5 还在每个 DRAM 芯片**内部**加了片上 ECC（On-die ECC），用于提高芯片出厂良率和抵抗单比特错误，但**它对系统不可见，不能替代内存条上的 ECC**。

## 更强的保护：Chipkill / SDDC

SECDED 防不住**整颗 DRAM 芯片失效**（一次错一整颗芯片的 4 或 8 位）。更强的方案：

| 技术 | 能力 | 说明 |
| -- | -- | -- |
| **Chipkill / SDDC（Single Device Data Correction）** | 纠正**整颗 DRAM 芯片**的故障 | 把每个字的位分散到多个芯片，使一颗芯片损坏只影响每个纠错字里的少量位 |
| **ADDDC（自适应双设备数据纠正）** | 在出现故障芯片后，动态地用冗余重新映射，保持后续保护 | Intel Xeon 提供的增强 RAS 特性 |
| **内存镜像（Mirroring）** | 数据在两块内存里各存一份 | 一块失效，另一块继续使用，容量减半 |
| **备用内存（Sparing）** | 预留备用 rank，故障 rank 的数据迁移到备用 rank | 在故障扩大前主动替换 |
| **内存巡检（Patrol Scrub）** | 后台定期读取并纠正全部内存，防止错误累积成不可纠正 | 默认开启，几乎无性能影响 |
| **需求巡检（Demand Scrub）** | 读到错误时，**把纠正后的数据写回** | 防止同一位置错误反复出现 |

表中三列：「技术」是名称，「能力」是效果，「说明」是做法。

## 错误如何上报

```mermaid
flowchart LR
    ERR["内存读取遇到错误"] --> ECC["内存控制器 ECC 逻辑"]
    ECC -->|"可纠正 CE"| FIX["自动修正数据<br/>计数 + 记录地址"]
    ECC -->|"不可纠正 UCE"| MCE["触发机器检查异常 MCE<br/>或不可纠正错误中断"]
    FIX --> LOG["EDAC / MCA 寄存器<br/>操作系统读取并记录"]
    MCE --> OS["操作系统决策<br/>杀死受影响进程 / 隔离页 / 重启"]
    LOG --> MON["监控系统<br/>告警、预测性更换"]
```

图中：

- **可纠正错误（CE）**：控制器自动修正并继续运行，同时**计数并记录出错的地址**，由操作系统读取。
- **不可纠正错误（UCE）**：控制器触发 **机器检查异常（MCE，Machine Check Exception）**，操作系统可以选择**杀死使用该页的进程**、把该物理页标记为不可用（页面隔离）、或者让系统崩溃/重启，避免继续使用损坏的数据。
- 所有错误通过 **MCA（Machine Check Architecture）** 寄存器和 Linux 的 **EDAC** 子系统暴露，供监控系统使用。

## 在 Linux 里查看

```bash
# 是否启用了 ECC（dmidecode 读取内存条信息）
sudo dmidecode -t memory | grep -E "Error Correction Type|Total Width|Data Width"
#   Total Width: 72 bits, Data Width: 64 bits → 带 ECC 的内存条

# EDAC：内存错误计数
ls /sys/devices/system/edac/mc/
cat /sys/devices/system/edac/mc/mc0/ce_count        # 可纠正错误累计数
cat /sys/devices/system/edac/mc/mc0/ue_count        # 不可纠正错误累计数
edac-util -v                                         # 汇总（edac-utils 包）

# 内核日志中的错误
sudo dmesg | grep -i -E "edac|mce|machine check|hardware error"
sudo ras-mc-ctl --errors                             # rasdaemon：错误详细记录
sudo mcelog --client                                 # 老工具，读取 MCE 记录
```

字段说明：

| 字段 | 含义 |
| -- | -- |
| `Total Width` / `Data Width` | 总位宽 / 数据位宽。72 与 64 说明有 8 位校验，即 **ECC 内存**；两者相等（64 / 64）则**不带 ECC** |
| `ce_count` | 累计的可纠正错误数 |
| `ue_count` | 累计的不可纠正错误数（**非零要立即处理**） |

## 如何对待错误计数

| 现象 | 判断 | 处理 |
| -- | -- | -- |
| 偶发、少量 CE（每月几次以内） | 正常的软错误 | 记录即可 |
| **同一内存条 / 同一地址的 CE 持续增加** | 很可能是**硬错误**，内存条劣化 | **预防性更换**，不要等到变成 UCE |
| 出现 UCE | 数据可能已受损 | 立即隔离该内存条，检查受影响的服务和数据，更换硬件 |
| CE 突然暴增 | 过热、电源 / 信号问题、插槽接触不良 | 检查散热与电源，重新插拔内存条 |

表中三列：「现象」是观察，「判断」是推断，「处理」是行动。**监控 CE 的趋势比等到 UCE 更有价值**，因为 CE 增多通常是故障的前兆，云厂商常用它做预测性维护。

## ECC 的代价

| 方面 | 影响 |
| -- | -- |
| 成本 | ECC 内存条多一颗芯片，价格高；需要 CPU 与主板支持（Xeon / 部分工作站平台；多数消费级平台不支持，见《[Xeon 与 Core 的区别](/0366_Hardware_CPU_Intel_XeonCore)》） |
| 容量 | 额外的校验位约占 12.5%，但对用户不可见（用户看到的容量不变） |
| 性能 | 编码 / 校验引入少量延迟，通常对整体性能影响小于 1%~2% |
| 功耗 | 多一颗芯片，功耗略增 |
| 内存条规格 | ECC UDIMM、RDIMM、LRDIMM；**RDIMM 一般都带 ECC**，见《[DDR 与通道](/0372_Hardware_Memory_DDR)》 |

表中两列：「方面」是维度，「影响」是影响。

## 缓存与其他部件的保护

内存只是错误来源之一，处理器内部也有保护：

| 部件 | 保护方式 |
| -- | -- |
| L1 数据缓存 | 奇偶校验 + 可重取（脏数据需要 ECC） |
| L2 / L3 缓存 | ECC |
| 总线 / 互联（PCIe、UPI） | CRC + 重传，见《[PCIe 基础](/0342_Hardware_PCIe)》 |
| 存储（SSD / HDD） | 纠错码（LDPC、BCH）+ 端到端数据保护，见《[HDD 与 SSD](/0377_Hardware_Storage_HDDSSD)》 |
| 软件层 | 文件系统校验和（ZFS、Btrfs）、数据库页校验 |

表中两列：「部件」是位置，「保护方式」是机制。**端到端的数据完整性需要每一层都有保护**。

## 什么时候需要 ECC

| 场景 | 建议 |
| -- | -- |
| 服务器、数据库、虚拟化、存储系统 | **必须**使用 ECC |
| 科学计算、AI 训练（长时间运行） | 强烈建议：一次比特翻转可能毁掉数天的训练 |
| 工作站、专业创作 | 建议 |
| 普通办公、游戏 | 通常不必，成本与平台限制考虑 |
| 无 ECC 但数据重要 | 应用层做校验、定期校验文件、有备份 |

表中两列：「场景」是使用情境，「建议」是是否使用。

## 相关文章

- 服务器的 RAS 特性和管理见《[BMC IPMI 与 Redfish](/0445_Hardware_Management_BMC)》。
- 内存的整体介绍见《[Memory](/0004_Hardware_Memory)》，故障排查见《[性能问题排查清单](/0423_Hardware_Practice_Troubleshooting)》。

## Reference

- [Error correction code - Wikipedia](https://en.wikipedia.org/wiki/Error_correction_code)
- [Hamming code - Wikipedia](https://en.wikipedia.org/wiki/Hamming_code)
- [EDAC - Linux Kernel Documentation](https://docs.kernel.org/driver-api/edac.html)
- [DRAM Errors in the Wild: A Large-Scale Field Study (Schroeder et al., 2009)](https://research.google/pubs/dram-errors-in-the-wild-a-large-scale-field-study/)
- [rasdaemon - GitHub](https://github.com/mchehab/rasdaemon)


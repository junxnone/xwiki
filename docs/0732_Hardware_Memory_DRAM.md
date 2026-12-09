---
Title | Hardware Memory DRAM
-- | --
Created @ | `2026-12-09T10:48:28Z`
Updated @| `2026-12-09T10:56:20Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/732)

---
# DRAM 原理 内存控制器 训练与 RowHammer

DDR 内存条表面是「地址进、数据出」，内部却是**按行读出、需要刷新、有时序约束**的模拟-数字混合阵列；内存控制器要在这些约束下调度请求，开机时还要做**训练**才能稳定工作；而它的物理特性又带来 RowHammer 这类安全问题。本文讲这四项。DDR 基础见《[DDR 与通道](/0372_Hardware_Memory_DDR)》，带宽延迟见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》。

## DRAM 原理 Bank Row 与刷新

**存储单元**：1 个晶体管加 1 个电容（1T1C）。电容里有电荷表示 1，无电荷表示 0。电容会**漏电**，所以必须定期**刷新**；读出是**破坏性**的（读取会放电），所以读后要**写回**。

**阵列组织**（从大到小）：

| 层次 | 说明 |
| -- | -- |
| 通道（channel） | 独立的数据总线与控制器 |
| 排（rank） | 同一通道上共享数据总线、片选不同的一组芯片 |
| 芯片（chip / device） | 一个 DRAM 颗粒，位宽 x4、x8、x16 |
| **Bank 组与 Bank** | 芯片内部可并行操作的阵列；DDR4 起有 bank group，同组访问时序更长 |
| **行（row）与列（column）** | 一个 bank 是二维阵列：先「激活」一行，再读写其中的列 |

表中两列：「层次」「说明」。**访问流程**：

```mermaid
flowchart LR
    ACT["ACT 激活：把整行读到行缓冲 sense amp"] --> RW["RD / WR：在行缓冲里按列读写"]
    RW --> PRE["PRE 预充电：关闭该行，写回阵列"]
    RW --> RW2["同一行的后续访问：行命中，只需 CAS"]
```

图中：**行缓冲命中**（同一已打开行）延迟最短，**行缺失**（需要先 PRE 再 ACT）延迟最长，**空闲 bank**（只需 ACT）居中。关键时序参数：

| 参数 | 含义 |
| -- | -- |
| tCL（CAS Latency） | 列命令到数据输出的周期数 |
| tRCD | ACT 到 RD/WR 的延迟 |
| tRP | PRE 的时间 |
| tRAS | 行激活最短保持时间 |
| tRC | 同一 bank 两次 ACT 的最小间隔（约 tRAS + tRP） |
| tFAW | 滑动窗口内最多 4 次 ACT（限制电流） |
| tRFC | 一次刷新命令的占用时间，**随芯片容量增大而变长** |

表中两列：「参数」「含义」。**内存条标注 CL**（如 DDR5-6000 CL30）是 tCL 的周期数；延迟的绝对时间 = 周期数 × 时钟周期，所以**高频高 CL 不一定比低频低 CL 延迟更低**。

**刷新**：每行必须在刷新窗口（常见 64 ms，高温时 32 ms）内刷新一次。控制器周期性发 REF 命令（平均每 tREFI 约 7.8 µs 一次，高温下更频繁），刷新期间对应 bank 或整个 rank 不可访问，造成**延迟尖刺与带宽损失**，容量越大 tRFC 越长，损失越明显；DDR5 引入 **same-bank refresh**（只刷新单个 bank）减轻影响。

## 内存控制器与调度

**内存控制器**把 CPU 的读写请求翻译成 DRAM 命令，并调度以最大化吞吐、满足时序。

| 功能 | 说明 |
| -- | -- |
| 地址映射 | 物理地址拆成通道、rank、bank group、bank、行、列的位域；映射方式（交织）决定**并行度**，常把低位（缓存行内之后）用于通道与 bank 交织，使顺序访问分散到多个通道与 bank |
| **命令调度** | **FR-FCFS**（先就绪、先到先服务）：优先服务行命中请求，再按到达顺序；读优先于写，写请求批量排空以减少总线方向切换 |
| 页策略 | 开页（open-page，保持行打开等待命中）与闭页（close-page，访问后立即预充电）；自适应策略 |
| 刷新管理 | 在空闲时插入刷新，或推迟允许的次数 |
| 时序与电源 | 满足所有 t* 约束；空闲时进入掉电（power-down）与自刷新状态 |
| 公平与 QoS | 多核、多设备争用时的优先级与带宽分配，见《[缓存与带宽分配 RDT](/0733_Hardware_Memory_Types)》 |
| **RAS** | ECC 编码、巡检擦洗、错误上报，见《[内存 ECC 与 RAS](/0414_Hardware_Memory_ECC)》与《[CPU 可靠性](/0728_Hardware_CPU_RAS)》 |

表中两列：「功能」「说明」。**性能含义**：访问模式决定行命中率——顺序访问高命中，随机访问以行缺失为主；多线程的混合流会相互破坏行局部性；**排队**使延迟随带宽利用率上升而陡增（接近峰值时延迟成倍增加），见《[排队论与尾延迟](/0775_Hardware_Lab_Method)》。位于 CPU 内的控制器与「通道数」是带宽的上限，见《[DDR 与通道](/0372_Hardware_Memory_DDR)》。

## 内存训练与 SPD XMP

**SPD（Serial Presence Detect）**：内存条上一颗小 EEPROM，存储容量、位宽、时序、支持的频率等信息，BIOS 通过 I2C/SMBus（DDR5 用 I3C）读取，作为配置依据。**JEDEC 标准档**（如 DDR5-4800）保证兼容，**XMP（Intel）/ EXPO（AMD）**是厂商存储在 SPD 里的**超频档**，开启后以更高频率与更紧时序运行（需要主板与 CPU 内存控制器支持，不属于规格保证）。

**内存训练（Memory Training）**：高频下，信号在 PCB 与封装上的**延迟与偏斜**不可忽略，需要在**每次启动**（或使用保存的结果快速启动）时校准：

| 训练项 | 目的 |
| -- | -- |
| 写均衡（Write Leveling） | 对齐时钟与 DQS（数据选通）到达 DRAM 的时间 |
| 读/写 DQ-DQS 对齐与读写眼图训练 | 找到数据采样的最佳时间点与参考电压 |
| 命令/地址训练（CA Training） | 对齐命令信号 |
| ZQ 校准 | 校准输出驱动与片上终结电阻 |
| 参考电压（VREF）训练 | 找到最佳判决电平 |
| 均衡（DFE 等，DDR5） | 补偿信道损耗 |

表中两列：「训练项」「目的」。**现象**：开机慢（首次或更换内存后训练耗时数十秒到数分钟，服务器内存多更久）；**内存兼容性与稳定性**问题大多与训练或时序余量有关；BIOS 的「Memory Context Restore / Fast Boot」缓存训练结果以加快启动，**更换内存、BIOS 升级或主板异常后需要重训**。排查：看 POST 码、尝试降低频率、减少内存条数量、逐条测试，测试工具见《[memtest](/0737_Hardware_Memory_Measure)》。

## RowHammer

**现象**：反复**快速激活**（hammer）某一行（攻击行），其相邻行（受害行）的电容会因**电磁耦合与漏电**而加速丢失电荷，导致**比特翻转**，无需访问受害行。由于 DRAM 工艺微缩，单元间距变小，该现象日益严重（2014 年被系统研究）。

| 方面 | 说明 |
| -- | -- |
| 攻击方式 | 单边、双边（夹击受害行）、多边（TRRespass 等绕过缓解的模式）；用 `clflush` 或非临时访问绕过缓存持续命中 DRAM |
| 利用 | 翻转页表项实现**权限提升**、翻转密钥位、云上跨 VM 攻击；也有**远程**（JS、RDMA）变体 |
| **硬件缓解** | **TRR（目标行刷新）**：检测高频激活行并额外刷新其邻居；DDR5 的 **RFM（刷新管理）**与 **PRAC**（按行激活计数）；ECC 可纠正单比特翻转，但**多比特翻转可绕过**（ECCploit） |
| **系统缓解** | 提高刷新频率（有性能与功耗代价）、禁止用户态 `clflush`（不现实）、物理页隔离（CATT 等研究）、内存隔离 |
| 现状 | 厂商缓解不断被新攻击模式绕过，**不应认为现代 DRAM 完全免疫** |

表中两列：「方面」「说明」。**实践意义**：对高安全要求的系统，用 **ECC 内存**，保持内存固件与 BIOS 更新（部分缓解依赖固件设置的刷新率），关注厂商公告；性能测试时也要认识到**反复访问同一行**既是攻击模式也是极端的行冲突工作负载。安全模型见《[CPU 安全](/0418_Hardware_CPU_Security)》。

## 相关文章

- 其他内存类型见《[内存类型 LPDDR GDDR 持久内存与缓存分配](/0733_Hardware_Memory_Types)》；GPU 显存见《[显存与带宽](/0391_Hardware_GPU_Memory)》。

## Reference

- JEDEC DDR5 SDRAM Standard (JESD79-5)
- Kim et al., *Flipping Bits in Memory Without Accessing Them*, ISCA 2014
- Jacob, Ng, Wang, *Memory Systems: Cache, DRAM, Disk*
- [Google Project Zero: Exploiting the DRAM rowhammer bug](https://googleprojectzero.blogspot.com/2015/03/exploiting-dram-rowhammer-bug-to-gain.html)


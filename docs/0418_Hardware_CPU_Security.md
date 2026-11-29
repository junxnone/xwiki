---
Title | Hardware CPU Security
-- | --
Created @ | `2026-11-29T13:32:25Z`
Updated @| `2026-11-29T13:32:25Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/418)

---
# CPU 安全与侧信道

硬件为了性能做了大量优化：缓存、推测执行、乱序、超线程、共享资源。**这些优化会留下"痕迹"，攻击者可以通过观察这些痕迹（计时、功耗、缓存状态）推断出本不该看到的数据**，这就是**侧信道攻击**。2018 年的 Spectre / Meltdown 让整个行业意识到：**性能优化与安全之间存在根本张力**，缓解措施又会反过来**降低性能**。本文说明硬件安全的主要机制、漏洞类型，以及它们对性能的影响。推测执行见《[超标量与乱序执行](/0360_Hardware_CPU_Superscalar)》，缓存见《[L1 L2 L3 缓存层次](/0368_Hardware_CPU_Cache_Hierarchy)》。

## 硬件提供的基础保护

| 机制 | 作用 |
| -- | -- |
| **特权级（ring 0~3）** | 用户程序不能直接执行特权指令或访问内核内存 |
| **虚拟内存与页权限** | 每页有可读 / 可写 / 可执行 / 用户可访问位，实现进程隔离，见《[虚拟内存与 TLB](/0374_Hardware_Memory_VirtualMemory)》 |
| **NX / XD（不可执行位）** | 数据页不可执行，防止缓冲区溢出后执行注入的代码 |
| **SMEP / SMAP** | 内核不能执行或意外访问用户空间的页，缓解内核漏洞利用 |
| **Secure Boot** | 启动链签名校验，见《[UEFI](/0343_X_BIOS_UEFI)》 |
| **TPM / fTPM** | 密钥保存、度量启动，BIOS 里的开关见《[BIOS 常用设置](/0344_X_BIOS_Settings)》 |
| **内存加密** | Intel TME / MKTME、AMD SME 加密内存，防冷启动攻击和物理探测 |
| **IOMMU** | 限制设备 DMA 能访问的内存，见《[虚拟化硬件支持](/0417_Hardware_CPU_Virtualization)》 |
| **控制流保护** | Intel CET（影子栈、间接分支跟踪）、Arm PAC / BTI，防止 ROP / JOP 攻击 |

表中两列：「机制」是名称，「作用」是功能。

## 侧信道的基本原理

```mermaid
flowchart LR
    V["受害者程序<br/>访问秘密相关的数据"] --> S["共享的微架构资源<br/>缓存 · 分支预测器 · TLB · 端口 · 功耗"]
    A["攻击者程序"] --> S
    S --> T["攻击者观察到的差异<br/>访问耗时、命中 / 缺失、功耗"]
    T --> I["推断出秘密"]
```

图中：

- **受害者**的行为会改变共享资源的状态：访问了某个数据，该缓存行就被加载进缓存。
- **攻击者**没有权限读取受害者的数据，但可以**测量自己访问同一个共享资源时的耗时差异**：某个地址访问得快，说明已在缓存里，说明受害者访问过它。
- 共享的资源包括**缓存、分支预测器、TLB、执行端口、功耗**等；共享得越多（如超线程的两个线程共享一整个核心），泄漏机会越大。

### 经典方法：Flush+Reload

```c
// 攻击者：测量对某个共享地址的访问时间
flush(addr);                    // 1. 把目标缓存行冲出缓存（clflush）
/* 等待受害者运行 */
t = time(); access(addr);       // 2. 重新访问并计时（rdtsc）
if (t < THRESHOLD) → 缓存命中，说明受害者访问过 addr
```

时间差的来源就是缓存命中约几十个周期，缺失约几百个周期，见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》。

## 主要的漏洞类型

### 瞬态执行攻击

**推测执行**让 CPU 在分支结果未知时先沿预测路径执行；预测错误时**架构状态（寄存器、内存）被回滚，但缓存状态不回滚**，攻击者可以从缓存读出被"错误执行"访问的秘密。

| 漏洞 | 年份 | 原理 | 影响 |
| -- | -- | -- | -- |
| **Spectre v1**（边界检查绕过） | 2018 | 训练分支预测器，使 CPU 在边界检查完成前推测地越界读取 | 读取同一进程内任意内存；影响几乎所有现代 CPU |
| **Spectre v2**（分支目标注入） | 2018 | 污染间接分支预测器，让受害者推测执行攻击者选定的代码片段（gadget） | 跨进程 / 跨 VM 读取 |
| **Meltdown** | 2018 | 乱序执行里，**权限检查晚于数据读取**，用户态推测读内核内存 | 读取任意内核内存；主要影响 Intel 和部分 Arm |
| **L1TF / Foreshadow** | 2018 | 在页表项无效时，仍从 L1 读取数据 | 打破 SGX 与虚拟机隔离 |
| **MDS / ZombieLoad / RIDL** | 2019 | 从核心内部的微架构缓冲（填充缓冲、存储缓冲）中推测地读取其他线程的数据 | 同一核心上线程间泄漏（超线程尤其危险） |
| **Retbleed、Downfall（Gather Data Sampling）、Inception** 等 | 2022~2023 | 针对返回预测、向量 gather 指令缓冲、分支预测等的新变种 | 持续出现的新变种 |

表中四列：「漏洞」是名称，「年份」是披露时间，「原理」是机制，「影响」是范围。**这是一个持续演进的领域**，新变种不断出现，具体受影响的型号与缓解状态以厂商公告和 `lscpu` 输出为准。

### 其他侧信道

| 类型 | 说明 |
| -- | -- |
| **Prime+Probe** | 攻击者填满缓存组后观察被受害者挤出多少，不需要共享内存 |
| **分支预测器侧信道** | 观察分支预测器状态推断受害者的分支走向 |
| **端口争用（如 SMoTher、PortSmash）** | 同一核心上超线程的线程争用执行端口，通过时间差推断指令类型，见《[执行端口](/0362_Hardware_CPU_Ports)》 |
| **功耗 / 频率侧信道（PLATYPUS、Hertzbleed）** | 通过 RAPL 能耗读数或频率变化推断数据，见《[RAPL 功耗](/0398_Hardware_PMUs_RAPL)》 |
| **Rowhammer** | 反复访问 DRAM 的相邻行，引起相邻行的比特翻转，可绕过隔离提权；与 ECC 的关系见《[ECC 与 RAS](/0414_Hardware_Memory_ECC)》 |

表中两列：「类型」是名称，「说明」是机制。

## 缓解措施与性能代价

缓解方案来自**硬件（新 CPU 内置）、微码、操作系统和编译器**多个层面：

| 缓解 | 做法 | 性能影响 |
| -- | -- | -- |
| **KPTI（内核页表隔离）** | 用户态与内核态使用**不同的页表**，用户态页表里不映射内核内存（针对 Meltdown） | 每次系统调用 / 中断需要切换页表；PCID 可降低 TLB 冲刷开销。**系统调用密集的负载影响明显**，新硬件已修复 Meltdown 则无需启用 |
| **Retpoline** | 编译器把间接跳转改写成不会被预测器利用的"蹦床"序列（针对 Spectre v2） | 间接调用变慢 |
| **IBRS / STIBP / IBPB** | 微码提供的分支预测器隔离 / 屏障指令，在特权级切换或上下文切换时使用 | 上下文切换变慢；STIBP 在超线程下有开销 |
| **SSBD（推测存储绕过禁用）** | 禁止存储转发的推测（Spectre v4） | 影响访存吞吐 |
| **VERW 清缓冲（MDS 缓解）** | 切换特权级时清除核心内部缓冲 | 每次切换有额外开销 |
| **关闭超线程（SMT）** | 避免与不可信线程共享核心 | 吞吐明显下降（10%~30%），见《[超线程](/0295_Hardware_CPU_HT)》 |
| **边界检查掩码 / `lfence`** | 在敏感访问前阻止推测执行 | 局部变慢 |
| **硬件修复（新微架构）** | 把保护直接做进芯片，如 eIBRS、新一代 CPU 的 Meltdown 免疫 | **开销最小**，是长期方向 |

表中三列：「缓解」是措施，「做法」是机制，「性能影响」是代价。**不同代际的处理器受影响程度不同，较新的硬件内置了很多保护，开销小得多**。

## 在 Linux 里查看状态

```bash
lscpu | grep -A20 Vulnerabilities
# 例：
# Meltdown:        Not affected
# Spectre v1:      Mitigation; usercopy/swapgs barriers and __user pointer sanitization
# Spectre v2:      Mitigation; Enhanced IBRS, IBPB conditional, RSB filling
# Mds:             Not affected
# ...

grep . /sys/devices/system/cpu/vulnerabilities/*          # 每项漏洞与缓解状态
cat /proc/cmdline                                         # 查看内核启动参数
```

输出含义：

| 状态 | 含义 |
| -- | -- |
| `Not affected` | 该 CPU 不受此漏洞影响（硬件已修复） |
| `Mitigation: ...` | 已启用缓解措施，括号里是具体措施 |
| `Vulnerable` | 受影响且**未**缓解（可能被用户关闭或缺少微码） |

### 控制缓解（谨慎使用）

内核参数 `mitigations=off` 可以**关闭全部缓解**以换取性能，**只适用于完全可信、隔离的环境**（如离线 HPC 节点、单租户基准测试）；可以选择性关闭，如 `nopti`、`spectre_v2=off`。**云环境、多用户系统、运行不可信代码时不应关闭**。

## 对性能分析的影响

| 场景 | 影响 |
| -- | -- |
| 系统调用密集（网络、小文件 I/O） | KPTI、屏障使每次系统调用变慢，可能出现 `sys` 时间上升 |
| 上下文切换密集 | IBPB、微码缓冲清除的开销 |
| 虚拟化环境 | VM Exit 时额外的缓解，见《[虚拟化硬件支持](/0417_Hardware_CPU_Virtualization)》 |
| 基准对比 | **比较不同机器 / 内核版本的结果时，要核对缓解状态是否一致**，否则差异可能来自缓解而不是硬件 |
| 超线程 | 不可信环境关闭 SMT 会影响核数与吞吐，见《[超线程](/0295_Hardware_CPU_HT)》 |

表中两列：「场景」是情形，「影响」是后果。性能测试时把 `/sys/devices/system/cpu/vulnerabilities/*` 的结果一并记录，见《[性能分析与基准](/0405_Hardware_Perf)》。

## 机密计算

**机密计算（Confidential Computing）** 把保护范围从"用户与内核的隔离"扩展到**"连云服务商或 Hypervisor 也无法看到你的数据"**：

| 技术 | 厂商 | 做法 |
| -- | -- | -- |
| **SGX** | Intel | 在进程内创建加密的"飞地（Enclave）"，内存加密并受完整性保护；因容量限制和多次侧信道攻击，在客户端已退出，服务器保留 |
| **TDX（Trust Domain Extensions）** | Intel | **整个虚拟机**作为信任域运行，内存加密，Hypervisor 无法读取 |
| **SEV / SEV-ES / SEV-SNP** | AMD | 虚拟机内存加密；SNP 加入完整性保护，防止 Hypervisor 篡改 |
| **CCA（Confidential Compute Architecture）** | Arm | 以"Realm"隔离虚拟机 |

表中三列：「技术」是名称，「厂商」是提供者，「做法」是机制。这些技术**会带来一定的内存加密和地址翻译开销**（通常个位数百分比），并需要平台、固件、Hypervisor、客户机一起支持。

## 对开发者的建议

| 建议 | 说明 |
| -- | -- |
| 不要自己实现加密 | 使用经过审计的库（OpenSSL、libsodium），它们已经考虑**常数时间**实现，避免计时侧信道 |
| 敏感数据用**常数时间**操作 | 避免依赖秘密的分支和数组下标 |
| 编译时启用加固选项 | `-fstack-protector-strong`、`-D_FORTIFY_SOURCE=2`、`-fcf-protection`、PIE、RELRO |
| 保持微码、内核、固件更新 | 缓解措施依赖于微码，见《[微码与固件更新](/0434_Hardware_CPU_Microcode)》 |
| 评估多租户风险 | 共享核心 / 缓存的不同信任域，考虑隔离（专用核心、关闭 SMT、缓存分区） |
| 区分"性能测试"与"生产" | 基准环境可能关闭缓解，生产环境不应照搬 |

表中两列：「建议」是做法，「说明」是理由。

## Reference

- [Spectre (security vulnerability) - Wikipedia](https://en.wikipedia.org/wiki/Spectre_(security_vulnerability))
- [Meltdown (security vulnerability) - Wikipedia](https://en.wikipedia.org/wiki/Meltdown_(security_vulnerability))
- [Hardware vulnerabilities - Linux Kernel Documentation](https://docs.kernel.org/admin-guide/hw-vuln/index.html)
- [Spectre Attacks: Exploiting Speculative Execution (Kocher et al., 2018)](https://spectreattack.com/spectre.pdf)
- [Intel: Security Advisories and Guidance](https://www.intel.com/content/www/us/en/security-center/default.html)


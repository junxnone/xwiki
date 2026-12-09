-----

| Title     | Hardware Practice Operations                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:51:16Z`                               |
| Updated @ | `2026-12-09T10:58:41Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/754) |

-----

# 运维工程：容量规划 虚拟化调优 容器隔离与固件升级

把硬件知识落到运维，要回答四个问题：**需要多少资源**（容量规划），**虚拟机里怎么调**（vCPU
绑定与大页），**容器里怎么隔离**（cgroup
与硬件），**固件怎么安全地升级**。本文逐一讲。前置见《[硬件选型指南](/0450_Hardware_Practice_Selection)》《[系统配置清单](/0451_Hardware_Practice_Config)》。

## 容量规划与性能预算

**容量规划**：根据业务增长与服务目标，提前确定需要的资源量。基本方法：

1.  **定义 SLO**：延迟（P99）、吞吐、可用性；
2.  **刻画负载**：峰值与平均、日周期、增长率、请求大小分布；
3.  **测单位资源能力**：用压测得到**单台（或单核）在满足 SLO
    下的最大吞吐**，注意要在**接近生产的条件**（数据量、缓存状态）；
4.  **留余量**（headroom）：峰值时利用率不超过 60% 到 70%（排队论：利用率接近 100% 时延迟急剧上升，见《[排队论
    Little 定律与尾延迟](/0775_Hardware_Lab_Method)》）；
5.  **冗余**：N+1 或 N+2（容忍节点或机架故障）、跨可用区；
6.  **预测增长**：趋势外推加业务计划，计算**购买与上线的提前量**（采购周期、机房上架）；
7.  **定期复盘**：实际使用与预测的差异。

**性能预算（performance budget）**：把端到端目标**分摊到各环节**（如 200 ms 总延迟 = 网络 20 + 应用
80 + 数据库 60 + 其他），在设计与评审中跟踪每一环的实测值，防止「积少成多」。硬件层面的预算还包括：

| 资源    | 估算要点                                                                                                 |
| ----- | ---------------------------------------------------------------------------------------------------- |
| CPU   | 每请求 CPU 时间 × QPS ÷ 目标利用率；考虑 SMT（不是线性 2 倍）与睿频，见《[CPI IPC 与 Amdahl 定律](/0731_Hardware_CPU_Perf_Model)》 |
| 内存    | 常驻集 + 缓存 + 峰值 + 页缓存；每核或每连接的内存                                                                        |
| 内存带宽  | 访存密集服务按 STREAM 实测带宽的七八成计，见《[内存测量](/0737_Hardware_Memory_Measure)》                                    |
| 存储    | 容量（含冗余、增长、快照）、IOPS、吞吐、**写放大与 DWPD**，见《[存储运维](/0735_Hardware_Storage_Operations)》                     |
| 网络    | 带宽（含峰值与突发）、PPS、连接数、**收敛比**，见《[网络性能](/0752_Hardware_Network_Stack)》                                   |
| 功耗与机架 | 每机架 kW 上限、散热能力，见《[机架与供电 PDU](/0759_Hardware_Datacenter_Infra)》                                       |
| GPU   | 显存（模型与 KV cache）、算力、卡间互连，见《[典型模型的算力与带宽需求估算](/0766_Hardware_AI_Reference)》                            |

表中两列：「资源」「估算要点」。工具：Little 定律 $L = \\lambda W$（并发 = 到达率 ×
时延）估算连接数与线程数；`sar`、`perf`、Prometheus
采集真实利用率，见《[观测进阶](/0747_Hardware_Tools_Observability)》；成本核算见《[TCO
计算案例](/0761_Hardware_Datacenter_Cost)》。

## 虚拟化性能调优 vCPU 绑定与大页

以 KVM/QEMU（libvirt）为例：

| 调优项                  | 做法                                                                                                 | 收益                                                                                                    |
| -------------------- | -------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| **vCPU 绑定（pinning）** | libvirt 的 `<cputune><vcpupin vcpu='0' cpuset='4'/>`；`emulatorpin`、`iothreadpin` 把 QEMU 辅助线程放在专用核   | 避免 vCPU 在物理核间迁移与被抢占，减少 steal，见《[虚拟化下的 vCPU 与 steal time](/0731_Hardware_CPU_Perf_Model)》              |
| **NUMA 对齐**          | `<numatune>`，把 vCPU 与内存绑到同一物理节点；向客户机暴露 `<numa>` 拓扑                                                 | 本地内存访问，见《[NUMA](/0158_Hardware_NUMA)》                                                                 |
| **大页**               | 宿主机预留 HugeTLB（`vm.nr_hugepages` 或启动参数），libvirt `<memoryBacking><hugepages/>`；客户机内同样开 THP 或 HugeTLB | 减少两维页表遍历与 TLB 缺失，见《[大页](/0375_Hardware_Memory_HugePage)》《[特权级与 MMU](/0725_Hardware_CPU_Privilege)》    |
| **CPU 型号**           | `host-passthrough` 暴露宿主 CPU 全部特性（含 AVX-512）；`host-model` 兼容迁移                                      | 向量指令可用性，注意迁移兼容                                                                                        |
| **超线程拓扑**            | 把同一物理核的两个线程给同一 VM，或每核只给一个 vCPU                                                                     | 避免跨租户共享核的干扰与侧信道                                                                                       |
| **半虚拟化驱动**           | virtio-net、virtio-blk/scsi（`iothread`）、vhost-net、vhost-user                                        | 降低 I/O 开销                                                                                             |
| **设备直通**             | VFIO 把 NIC/NVMe/GPU 直通；SR-IOV VF                                                                   | 近乎原生，但失去热迁移灵活性，见《[IOMMU](/0725_Hardware_CPU_Privilege)》《[GPU 虚拟化](/0439_Hardware_GPU_Virtualization)》 |
| **中断**               | 直通设备的中断绑定到 VM 的 vCPU 所在核；`posted interrupts`                                                       | 减少 VM Exit                                                                                            |
| **时钟**               | `kvm-clock`、稳定的 TSC                                                                                | 时间精度                                                                                                  |
| **关闭不需要的特性**         | 去掉未用的设备模拟、气球（ballooning）、KSM（页合并，侧信道风险）                                                            | 减少开销与风险                                                                                               |

表中三列：「调优项」「做法」「收益」。**验证**：客户机内 `lscpu` 看拓扑；宿主 `virsh vcpuinfo`、`numastat
-p <qemu pid>`、`perf kvm stat`（统计 VM Exit 原因）；`top` 的
`st`。**取舍**：绑定提高确定性但降低资源利用率与灵活性，**延迟敏感 VM 绑定，普通 VM
共享**。

## 容器 cgroup 与硬件隔离

容器共享内核，隔离靠 \*\*namespace（视图隔离）\*\*与 **cgroup（资源限制）**。cgroup v2 的主要控制器：

| 控制器         | 作用与关键文件                                                                                                       |
| ----------- | ------------------------------------------------------------------------------------------------------------- |
| **cpu**     | `cpu.max`（CFS 带宽，格式 `配额 周期`）、`cpu.weight`（相对份额）；**限制过严引起 CFS throttling**（`cpu.stat` 的 `nr_throttled`），造成延迟尖刺 |
| **cpuset**  | `cpuset.cpus`、`cpuset.mems`：绑定核与 NUMA 节点；`cpuset.cpus.partition` 做独占分区                                        |
| **memory**  | `memory.max`（硬上限，超过触发 cgroup 内 OOM）、`memory.high`（软限制，触发回收）、`memory.swap.max`、`memory.min`（保护）；页缓存也算在内        |
| **io**      | `io.max`、`io.weight`（块设备带宽与 IOPS 限制，需要设备与调度器支持）                                                               |
| **pids**    | 限制进程数                                                                                                         |
| **hugetlb** | 大页配额                                                                                                          |
| **rdma**    | RDMA 资源                                                                                                       |
| **PSI**     | `cpu.pressure`、`memory.pressure`、`io.pressure`：压力停顿信息                                                         |

表中两列：「控制器」「作用与关键文件」。**Kubernetes 的映射**：Pod 的 `requests/limits` 对应
cgroup；**QoS 类**（Guaranteed、Burstable、BestEffort）；**CPU Manager
`static` 策略**给 Guaranteed Pod 独占整数核；**Topology Manager** 让 CPU、内存（Memory
Manager）、设备（**Device Plugin**：GPU、SR-IOV VF、RDMA）在同一 NUMA
节点上协同分配；**HugePages** 作为资源请求；**GPU 共享**：MIG、时间片、MPS，见《[多
GPU](/0741_Hardware_GPU_MultiGPU)》。**局限与注意**：cgroup **不隔离**共享缓存与内存带宽，需要
**RDT/resctrl**（见《[内存类型与缓存带宽分配](/0733_Hardware_Memory_Types)》）；容器看到的
`/proc/cpuinfo`、`lscpu` 常是宿主全量，应用（JVM、Go）要识别 cgroup 限制（`GOMAXPROCS`、JVM
的容器感知）；**噪声邻居**（共享 LLC、内存、I/O）依然存在；**安全**：容器隔离弱于 VM，高威胁场景用
**gVisor、Kata Containers**（轻量 VM）。排查：`systemd-cgtop`、`cat
/sys/fs/cgroup/.../cpu.stat`。

## 固件升级与回滚流程

固件（BIOS/UEFI、BMC、CPU 微码、NIC、HBA、SSD、GPU
VBIOS、CPLD、PSU）升级能修复安全与稳定性问题，也有变砖风险。**流程**：

1.  **盘点与基线**：记录当前所有固件版本（`dmidecode -t bios`、`ipmitool mc info`、`nvme
    id-ctrl`、`ethtool -i`、`nvidia-smi -q`、厂商工具如 Dell iDRAC、HPE
    iLO、Redfish API 统一查询）；
2.  **阅读发布说明**：修复了什么、**已知问题**、依赖的驱动版本、**升级顺序**要求（如先 BMC 后 BIOS）；
3.  **灰度与测试**：先在**测试机与少量生产节点**升级，运行验证与压测，观察一段时间（含稳定性、性能、功耗）；
4.  **备份配置**：导出 BIOS 设置与 BMC 配置（升级常重置为默认）；
5.  **确认回滚路径**：**双 BIOS / 备份固件分区**（许多服务器有主备
    ROM）；保留旧版本镜像；了解\*\*防回滚（anti-rollback，安全版本号）\*\*机制——**升级到带更高安全版本的固件后可能无法降级**；
6.  **安全升级**：电源稳定（UPS）、**签名校验**（见《[ACPI
    设备树与安全启动](/0718_Hardware_Firmware_ACPI)》）、只用厂商官方镜像；**不要中途断电**；
7.  **分批滚动**：按故障域分批，每批升级后验证再继续；有冗余的服务摘流量；
8.  **自动化**：Redfish/OpenBMC、Ansible、厂商的 OneView/OpenManage、`fwupd` +
    **LVFS**（Linux 固件更新服务）；
9.  **验证**：版本是否生效、功能与性能、日志无新增错误（MCE、EDAC）；
10. **回滚演练与记录**：升级窗口、变更单、结果；回滚触发条件事先约定。

| 风险     | 缓解                                                                                      |
| ------ | --------------------------------------------------------------------------------------- |
| 变砖     | 双固件、BMC 带外刷写（SPI 编程器作最后手段）                                                              |
| 行为改变   | 微码与 BIOS 更新可能改变性能（如安全缓解默认开启，见《[缓解措施与性能代价](/0767_Hardware_Security_SideChannel)》）、功耗、兼容性 |
| 设置丢失   | 事先备份与升级后恢复                                                                              |
| 版本不一致  | 机队按基线统一，见《[机队管理与固件合规](/0759_Hardware_Datacenter_Infra)》                                 |
| 依赖顺序错误 | 按厂商给出的更新包（bundle）或严格顺序                                                                  |

表中两列：「风险」「缓解」。参考《[启动流程](/0424_Hardware_Boot)》《[CPU
微码](/0434_Hardware_CPU_Microcode)》。

## 相关文章

  - 部署场景见《[部署：故障案例
    边缘与云实例](/0755_Hardware_Practice_Deployment)》；监控见《[观测进阶](/0747_Hardware_Tools_Observability)》。

## Reference

  - [Linux cgroup
    v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)
  - [libvirt: CPU Tuning / NUMA
    Tuning](https://libvirt.org/formatdomain.html#cpu-tuning)
  - [Kubernetes CPU Management
    Policies](https://kubernetes.io/docs/tasks/administer-cluster/cpu-management-policies/)
  - [LVFS / fwupd](https://fwupd.org/)

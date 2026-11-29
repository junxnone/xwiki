-----

| Title     | Hardware Practice Config                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T15:37:02Z`                               |
| Updated @ | `2026-11-29T15:37:02Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/451) |

-----

# 系统配置清单

同一台机器，**BIOS 与操作系统配置不同，性能可能相差 20% 甚至更多**：电源模式、频率调节器、NUMA
绑定、大页、内存通道、中断分布、虚拟化开关等都会影响结果。本文给出一份**面向性能与稳定性的配置清单**，从
BIOS
到内核、从内存到存储与网络，并说明**每一项的作用、查看方式和代价**。目标不是"全部开到最大"，而是**根据负载（延迟型、吞吐型、带宽型）选择，并做到可记录、可回退**。选型见《[硬件选型指南](/0450_Hardware_Practice_Selection)》，问题排查见《[硬件问题排查](/0423_Hardware_Practice_Troubleshooting)》。

## 配置原则

1.  **先测基线再改**：每次只改一项，用同一基准前后对比，见《[标准基准套件](/0448_Hardware_Perf_Suites)》；
2.  **记录所有改动**：BIOS 版本与设置、内核参数、sysctl、governor，便于复现与回退；
3.  **区分目标**：**吞吐型**（尽量用满核心与带宽）、**延迟型**（避免抖动，固定频率、隔离核心）、**节能型**；
4.  **配置要持久化**：运行时修改的 `/sys`、`sysctl` 值重启后会丢失，需要写入服务或 tuned 配置；
5.  **改完要验证**：用 `lscpu`、`turbostat`、`numactl` 等确认实际生效，见《[Linux
    硬件信息命令](/0400_Hardware_Info)》。

## BIOS 设置

| 设置                                       | 影响                  | 建议                                                                               |
| ---------------------------------------- | ------------------- | -------------------------------------------------------------------------------- |
| **性能/电源配置（Performance / Balanced）**      | 影响频率策略、C-state 深度   | 性能与延迟型选 Performance；节能型选 Balanced                                                |
| **C-state（深度休眠）**                        | 节能，但唤醒带来延迟抖动        | **延迟敏感负载限制到 C1/C2 或关闭**；吞吐型可保持                                                   |
| **Turbo / Boost**                        | 单核/少核加速             | 通常开启；做稳定性对比测试时可关闭以降低波动，见《[CPU 频率](/0358_Hardware_CPU_Frequency)》                 |
| **超线程（SMT）**                             | 一个物理核两个线程           | 吞吐型常有益；部分计算密集或延迟型负载关闭更稳定，也有安全考虑，见《[CPU 安全](/0418_Hardware_CPU_Security)》         |
| **NUMA / Sub-NUMA Clustering（SNC）/ NPS** | 把大 CPU 拆分成多个 NUMA 域 | 能降低延迟，但要求应用做 NUMA 感知，见《[NUMA](/0158_Hardware_NUMA)》                              |
| **内存频率与交织（Interleaving）**                | 带宽                  | 确认运行在额定频率；**插满通道并保持各通道容量一致**                                                     |
| **PCIe 代际 / 链路速度 / ASPM**                | 设备带宽、延迟             | 设备带宽型负载设为自动或指定最高代际；低延迟场景关闭 ASPM，见《[板级互连](/0444_Hardware_Board_Interconnect)》     |
| **虚拟化（VT-x/AMD-V、IOMMU/VT-d）**           | 虚拟机、设备直通            | 需要 VM/直通时开启；裸机追求最低开销时可关闭 IOMMU                                                   |
| **Resizable BAR / Above 4G Decoding**    | GPU 访问显存方式          | 多 GPU、大显存设备需开启 Above 4G，见《[Resizable BAR](/0313_Hardware_GPU_iGPU_ResizableBAR)》 |
| **功耗限制（PL1/PL2、cTDP）**                   | 持续/短时功耗             | 取决于散热能力，见《[功耗与散热实战](/0452_Hardware_Practice_PowerThermal)》                       |
| **安全启动 / TPM**                           | 安全                  | 按合规要求；第三方驱动签名需注意                                                                 |

表中三列：「设置」，「影响」，「建议」。不同厂商命名不同，BIOS 基础见《[BIOS 设置](/0344_X_BIOS_Settings)》。

## 操作系统：CPU 与调度

``` bash
# 查看与设置频率调节器（governor）
cpupower frequency-info
sudo cpupower frequency-set -g performance
# intel_pstate 下查看状态
cat /sys/devices/system/cpu/intel_pstate/status
# 关闭/开启某些核心（排查或隔离时）
echo 0 | sudo tee /sys/devices/system/cpu/cpu7/online
# 绑核运行
taskset -c 0-7 ./app
numactl --cpunodebind=0 --membind=0 ./app
```

要点：

  - **governor**：`performance` 固定在高频，延迟抖动最小；`powersave`/`schedutil`
    更节能但会升降频。在 `intel_pstate`（Intel 的 P-state 驱动）下 `powersave`
    也能较快升频，详见《[CPU 功耗管理](/0415_Hardware_CPU_PowerMgmt)》；
  - **绑核与 NUMA 绑定**：让线程与其访问的内存在同一 NUMA 节点，避免跨节点访问，是带宽型/延迟型负载最常见的有效优化；
  - **核隔离**：内核参数 `isolcpus=`、`nohz_full=`、`rcu_nocbs=`
    可以把核心从调度器与时钟中断中隔离出来，专供实时任务/DPDK
    使用；
  - **中断亲和性**：把网卡/NVMe 中断绑定到设备所在 NUMA 节点的核，并避免与业务线程争用，见《[网卡
    NIC](/0442_Hardware_Network_NIC)》；
  - **混合架构（P 核/E 核）** 的调度与绑核见《[Thread
    Director](/0364_Hardware_CPU_Hybrid_ThreadDirector)》。

## 操作系统：内存

``` bash
# 透明大页（THP）
cat /sys/kernel/mm/transparent_hugepage/enabled
echo madvise | sudo tee /sys/kernel/mm/transparent_hugepage/enabled
# 预留静态大页（HugeTLB），如 2MB 页 1024 个
echo 1024 | sudo tee /proc/sys/vm/nr_hugepages
# swap 倾向与脏页
sysctl vm.swappiness vm.dirty_ratio vm.dirty_background_ratio
# NUMA 自动平衡（可能带来抖动）
cat /proc/sys/kernel/numa_balancing
```

| 选项               | 说明                                                                       |
| ---------------- | ------------------------------------------------------------------------ |
| **大页（HugePage）** | 减少 TLB 缺失，对大内存、数据库、DPDK 与大模型加载有益，见《[大页](/0375_Hardware_Memory_HugePage)》 |
| **THP 模式**       | `always` 可能引起延迟尖峰（内存整理/合并）；`madvise` 只对显式请求的区域使用，是更稳妥的默认                 |
| **swappiness**   | 降低可减少把热数据换出的倾向；**延迟敏感服务通常避免使用 swap**                                     |
| **NUMA 自动平衡**    | 自动迁移页面到访问它的节点；在手动绑定的场景里可能带来额外开销，可考虑关闭                                    |
| **内存预热/锁定**      | `mlock` 或预先触摸页面，避免首次访问的缺页延迟                                              |

表中两列：「选项」，「说明」。

## 存储与文件系统

``` bash
cat /sys/block/nvme0n1/queue/scheduler      # I/O 调度器
echo none | sudo tee /sys/block/nvme0n1/queue/scheduler
cat /sys/block/nvme0n1/queue/nr_requests
mount | grep ' / '                          # 挂载选项
```

  - **NVMe 通常用 `none` 调度器**（设备自己有多队列并行），HDD 用 `mq-deadline` 等；
  - 文件系统选择与挂载选项（`noatime`
    等）见《[文件系统](/0435_Hardware_Storage_Filesystem)》，I/O
    路径与队列深度见《[存储 I/O 栈](/0419_Hardware_Storage_IOStack)》；
  - **预留空间（Over-provisioning）与 TRIM** 对 SSD 稳态性能有影响，见《[SSD
    FTL](/0436_Hardware_Storage_FTL)》；
  - 数据库/日志类写入需要权衡 `fsync` 的持久性与性能，不要为了跑分关闭持久化保证。

## 网络

  - 增大 Ring buffer、设置队列数与中断亲和性，见《[网卡 NIC](/0442_Hardware_Network_NIC)》；
  - 高速链路考虑 **Jumbo Frame**（需要整条链路一致）、`net.core.rmem_max`/`wmem_max`、TCP
    缓冲区自动调整范围；
  - RDMA 环境检查 MTU、PFC/ECN 配置，见《[RDMA](/0443_Hardware_Network_RDMA)》。

## GPU

``` bash
nvidia-smi -q -d CLOCK,POWER,PERFORMANCE   # 时钟、功耗、降频原因
sudo nvidia-smi -pm 1                      # 持久模式，降低初始化延迟
sudo nvidia-smi -pl 300                    # 设置功耗上限（W）
nvidia-smi topo -m                         # 拓扑
```

  - 持久模式避免每次任务启动时重新加载驱动；
  - 功耗上限与时钟锁定需要结合散热能力，见《[nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)》；
  - 多 GPU 注意与 CPU/网卡的 NUMA
    亲和，见《[板级互连](/0444_Hardware_Board_Interconnect)》。

## 自动化配置

  - **tuned**（RHEL 系）或 **power-profiles-daemon**：提供
    `throughput-performance`、`latency-performance`、`network-latency`
    等预置配置，可作为起点；
  - 用 **Ansible/脚本** 把配置纳入版本管理；
  - **验证脚本**：一个简单的检查脚本输出 BIOS 版本、governor、THP、NUMA 状态、内存频率、PCIe
    链路，部署后自动比对基线。

## 小结

  - **BIOS → OS → 设备**逐层检查；核心是**电源/频率策略、NUMA 绑定、大页、中断亲和性**；
  - **按负载类型选择配置**：延迟型限制 C-state、固定频率、隔离核；吞吐型开 SMT/Turbo；带宽型插满内存通道；
  - **每次一项、前后对比、记录与持久化**；
  - 配置之后做稳定性与热验证，见《[功耗与散热实战](/0452_Hardware_Practice_PowerThermal)》。

## Reference

  - [Linux kernel: CPU frequency
    scaling](https://www.kernel.org/doc/html/latest/admin-guide/pm/cpufreq.html)
  - [Linux kernel: HugeTLB 与
    THP](https://www.kernel.org/doc/html/latest/admin-guide/mm/transhuge.html)
  - [Red Hat: Performance Tuning
    Guide](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/)

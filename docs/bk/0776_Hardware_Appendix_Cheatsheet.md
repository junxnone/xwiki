-----

| Title     | Hardware Appendix Cheatsheet                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:53:52Z`                               |
| Updated @ | `2026-12-09T11:01:06Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/776) |

-----

# 速查附录：术语 延迟数量级 命令与常见误区

本文是硬件学习的速查表：术语表、常用延迟数量级、常用命令、常见误区。**数值是量级参考，因代际与型号而异，需实测核对**。详细原理见《[系统分层](/0717_Hardware_System_Layers)》《[规格表单位外形与术语](/0720_Hardware_Spec_Reading)》。

## 术语表

| 术语                    | 含义                          |
| --------------------- | --------------------------- |
| **IPC / CPI**         | 每周期指令数 / 每指令周期数             |
| **μop**               | 微操作，x86 指令译码后的内部操作          |
| **ROB**               | 重排序缓冲，乱序执行并按序退休             |
| **TLB**               | 页表项缓存，加速虚实地址转换              |
| **LLC**               | 末级缓存（通常 L3）                 |
| **MESI**              | 缓存一致性协议的四个状态：修改、独占、共享、无效    |
| **NUMA**              | 非一致内存访问，访问延迟取决于内存所在节点       |
| **ECC**               | 纠错码，纠 1 位检 2 位              |
| **HBM**               | 高带宽内存，3D 堆叠 DRAM            |
| **DMA / IOMMU**       | 设备直接访问内存 / 对设备 DMA 做地址转换与隔离 |
| **MMIO / PIO**        | 内存映射 I/O / 端口 I/O           |
| **NVMe / PCIe**       | 基于 PCIe 的存储协议 / 高速串行总线      |
| **SIMD / FMA**        | 单指令多数据 / 融合乘加               |
| **Roofline**          | 以算术强度为横轴的性能上界模型             |
| **TDP / PL1 / PL2**   | 热设计功耗 / 持续与短时功耗限制           |
| **P-state / C-state** | 性能（频率）状态 / 空闲睡眠状态           |
| **SMT**               | 同时多线程（超线程）                  |
| **RAS**               | 可靠性、可用性、可维护性                |
| **TPM / SGX / SEV**   | 可信平台模块 / 英特尔与 AMD 的机密计算技术   |
| **SM / Warp**         | GPU 流式多处理器 / 32 线程的执行单元     |
| **Tensor Core**       | GPU 上的矩阵乘专用单元               |
| **NVLink / NVSwitch** | NVIDIA GPU 互连与交换芯片          |
| **KV Cache**          | LLM 推理中缓存的注意力键值             |
| **MFU**               | 模型 FLOPs 利用率，实际 FLOPs 占峰值之比 |
| **PUE**               | 数据中心电能使用效率，总能耗 / IT 能耗      |
| **TCO**               | 总拥有成本                       |

表中两列：「术语」「含义」。

## 常用延迟数量级表

经典的 **「每个程序员都该知道的延迟」**，以现代服务器为量级（**会随代际变化**）：

| 操作            | 数量级                |
| ------------- | ------------------ |
| 一个时钟周期（3 GHz） | 约 0.3 ns           |
| 寄存器与简单整数运算    | 1 周期               |
| L1 缓存命中       | 约 1 ns（4 到 5 周期）   |
| 分支误预测         | 约 5 ns（15 到 20 周期） |
| L2 缓存命中       | 约 3 到 5 ns         |
| L3 缓存命中       | 约 10 到 20 ns       |
| 主内存（DRAM）访问   | 约 80 到 100 ns      |
| 远端 NUMA 内存    | 约 130 到 200 ns     |
| 互斥锁争用（用户态）    | 约 25 ns 到数 μs      |
| 系统调用          | 约 100 ns 到 1 μs    |
| 上下文切换         | 约 1 到 5 μs         |
| NVMe SSD 随机读  | 约 50 到 100 μs      |
| 同机房网络往返（RTT）  | 约 50 μs 到 500 μs   |
| 机械硬盘寻道        | 约 3 到 10 ms        |
| 跨洲网络往返        | 约 70 到 150 ms      |

表中两列：「操作」「数量级」。**带宽量级**：L1 每核数百 GB/s；DRAM 单通道 DDR5-4800 约 38 GB/s；HBM3
单卡数 TB/s；PCIe 5.0 x16 单向约 63 GB/s；NVMe PCIe 4.0 盘顺序读约 7 GB/s；100 GbE
约 12.5 GB/s。**用法**：做估算时先看**数量级**，相邻层级相差约 10 倍。

## 常用命令速查

| 目标         | Linux                                                | Windows                                                     |
| ---------- | ---------------------------------------------------- | ----------------------------------------------------------- |
| CPU 信息     | `lscpu`、`cat /proc/cpuinfo`、`cpuid`                  | `wmic cpu get name`、`Get-CimInstance Win32_Processor`、任务管理器 |
| 缓存与拓扑      | `lscpu -C`、`lstopo`、`getconf -a`| grep CACHE\`       | `coreinfo`（Sysinternals）                                    |
| 内存         | `free -h`、`dmidecode -t memory`、`numactl --hardware` | `Get-CimInstance Win32_PhysicalMemory`、`systeminfo`         |
| 存储         | `lsblk`、`nvme list`、`smartctl -a`、`fio`              | `Get-PhysicalDisk`、`diskspd`                                |
| PCIe 设备与链路 | `lspci -vvv`（看 LnkSta）、`lspci -tv`                   | 设备管理器、`Get-PnpDevice`                                       |
| GPU        | `nvidia-smi`、`nvidia-smi topo -m`、`rocm-smi`         | `nvidia-smi`、任务管理器 GPU 页                                    |
| 性能计数器      | `perf stat`、`perf record`、`perf top`                 | `wpr`/`xperf`、VTune、`typeperf`                              |
| 频率与功耗      | `turbostat`、`cpupower frequency-info`、`sensors`      | HWiNFO、`powercfg /energy`                                   |
| 硬件错误       | `dmesg`、`rasdaemon`、`edac-util`、`mcelog`             | 事件查看器 WHEA-Logger                                           |
| 固件与 BIOS   | `dmidecode`、`fwupdmgr`                               | `msinfo32`、`Get-CimInstance Win32_BIOS`                     |
| 网络         | `ethtool`、`ip -s link`、`ss`、`iperf3`                 | `Get-NetAdapter`、`netstat`、`iperf3`                         |
| 综合监控       | `htop`、`vmstat`、`iostat`、`sar`、`bpftrace`            | 资源监视器、性能监视器 `perfmon`                                       |

表中三列：「目标」「Linux」「Windows」。更多见《[观测与测量](/0747_Hardware_Tools_Observability)》《[测量工具](/0748_Hardware_Tools_Measurement)》。

## 常见误区

| 误区                        | 事实                                                                  |
| ------------------------- | ------------------------------------------------------------------- |
| **主频越高越快**                | 性能看 **IPC × 频率**，不同微架构不能只比 GHz                                      |
| **核数越多越快**                | 受 Amdahl 定律与内存带宽限制，不是所有程序都能扩展                                       |
| **缓存越大越好**                | 大缓存延迟更高，收益取决于工作集                                                    |
| **超线程等于两倍核**              | 只提高 20% 到 30% 左右的吞吐，共享执行资源                                          |
| **标称带宽就是实测带宽**            | 实测通常 70% 到 90%，且与访问模式有关                                             |
| **SSD 没有磨损问题**            | NAND 有 P/E 寿命，写放大影响寿命与性能                                            |
| **TRIM 或删除等于安全擦除**        | 不是，见《[磁盘加密与安全擦除](/0769_Hardware_Security_Data)》                     |
| **GPU 一定比 CPU 快**         | 小规模与分支多的任务，传输与启动开销可能抵消                                              |
| **FLOPS 高就是推理快**          | LLM Decode 受带宽限制，见《[推理服务](/0764_Hardware_AI_Inference_Serving)》     |
| **多线程一定更快**               | 锁争用、False Sharing、NUMA 可能更慢                                         |
| **平均延迟代表体验**              | 尾延迟（P99）才决定体验，见《[实验方法](/0775_Hardware_Lab_Method)》                  |
| **跑分等于真实性能**              | 基准与工作负载不一致，要在真实负载上测，见《[性能基准](/0751_Hardware_Perf_Benchmarks)》       |
| **升级 BIOS 或开 Turbo 只有好处** | 可能降低稳定性、增加功耗与发热                                                     |
| **虚拟化没有开销**               | 内存访问（嵌套页表）、I/O 都有开销，见《[CPU 虚拟化](/0417_Hardware_CPU_Virtualization)》 |

表中两列：「误区」「事实」。

## 相关文章

  - 资料导航见《[资料导航](/0777_Hardware_Appendix_Resources)》；实验见《[微基准实验](/0773_Hardware_Lab_Cache)》。

## Reference

  - Jeff Dean, *Numbers Everyone Should Know*
  - [Latency Numbers Every Programmer Should
    Know](https://colin-scott.github.io/personal_website/research/interactive_latency.html)
  - Brendan Gregg, [Linux
    Performance](https://www.brendangregg.com/linuxperf.html)

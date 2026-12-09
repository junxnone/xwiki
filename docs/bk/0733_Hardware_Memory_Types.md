-----

| Title     | Hardware Memory Types                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:48:36Z`                               |
| Updated @ | `2026-12-09T10:56:26Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/733) |

-----

# 内存类型：LPDDR GDDR 持久内存 V-Cache 与带宽分配

主流 DDR 之外，还有为功耗优化的 LPDDR、为显存优化的 GDDR、介于内存与存储之间的持久内存，以及通过堆叠增加缓存容量的 3D
V-Cache；多租户场景则需要**分配缓存与带宽**（RDT）；写入密集的程序还会用到**非临时存储与写合并**。本文覆盖这五项。基础见《[Memory](/0004_Hardware_Memory)》《[HBM](/0376_Hardware_Memory_HBM)》《[CXL](/0422_Hardware_Memory_CXL)》。

## LPDDR 与 GDDR

| 类型                   | 目标        | 特点                                             | 典型应用                                                  |
| -------------------- | --------- | ---------------------------------------------- | ----------------------------------------------------- |
| **DDR（DIMM）**        | 通用、容量与可扩展 | 64 位通道（DDR5 是两个 32 位子通道），可插拔                   | 服务器、PC                                                |
| **LPDDR**（4/4X/5/5X） | **低功耗**   | 低电压、更窄的通道（16 位）、焊接在板上或封装旁、深度节能状态、更高的每引脚速率      | 手机、笔记本、轻薄设备；部分服务器（NVIDIA Grace 使用 LPDDR5X）            |
| **GDDR**（6/6X/7）     | **高带宽**   | 高速率（每引脚几十 Gbps），32 位宽的芯片，多颗并联形成 256 位到 512 位总线 | 显卡、游戏主机                                               |
| **HBM**              | 极高带宽、堆叠   | 3D 堆叠、极宽接口（每堆栈 1024 位），封装内通过硅中介层连接             | 数据中心 GPU 与 AI 加速器，见《[HBM](/0376_Hardware_Memory_HBM)》 |

表中四列：「类型」「目标」「特点」「典型应用」。**带宽与容量的取舍**：

| 方案        | 带宽            | 容量       | 功耗     | 成本    |
| --------- | ------------- | -------- | ------ | ----- |
| DDR5 DIMM | 中（每通道几十 GB/s） | 大、可扩展    | 中      | 低     |
| LPDDR5X   | 中到较高（宽总线配置）   | 中，焊死     | **低**  | 中     |
| GDDR6X/7  | 高             | 中        | 高      | 中到高   |
| HBM3/3E   | **最高**        | 受堆叠与封装限制 | 每比特能耗低 | **高** |

表中五列：方案与四个维度。**使用要点**：LPDDR 的 **LPCAMM2** 等新模块形态让笔记本可更换内存；统一内存的
SoC（Apple M 系列用 LPDDR）CPU 与 GPU 共享，见《[Apple GPU
与统一内存](/0438_Hardware_GPU_Apple)》；GDDR 与 HBM 的差异决定了消费 GPU
与数据中心 GPU 的定位，见《[显存与带宽](/0391_Hardware_GPU_Memory)》。带宽计算：位宽 ×
速率 / 8，见《[规格表单位外形与术语](/0720_Hardware_Spec_Reading)》。

## 持久内存与 NVDIMM

**持久内存**（Persistent Memory，PMem）：**字节寻址、断电不丢**，速度介于 DRAM 与 SSD。

| 产品                                            | 说明                                                                                |
| --------------------------------------------- | --------------------------------------------------------------------------------- |
| **NVDIMM-N**                                  | DRAM 加闪存与超级电容，断电时把 DRAM 内容转存到闪存，容量与 DRAM 相同、速度同 DRAM，成本高                          |
| **Intel Optane DC Persistent Memory（傲腾持久内存）** | 基于 3D XPoint，插在 DIMM 槽，容量大于 DRAM，延迟约为 DRAM 的数倍；**Intel 已宣布终止 Optane 业务**，现有部署仍在维护 |
| **CXL 附加持久内存/内存扩展**                           | 通过 CXL.mem 接入，延续这一方向，见《[CXL](/0422_Hardware_Memory_CXL)》                          |

表中两列：「产品」「说明」。**工作模式**（以 Optane 为例）：**Memory Mode**（把 DRAM 当缓存，PMem
当大容量易失内存，对软件透明）、**App Direct**（PMem
作为字节寻址持久设备，由应用或文件系统管理）。**编程模型**：用
**DAX**（直接访问，绕过页缓存，见《[SPDK 与
io\_uring](/0734_Hardware_Storage_Advanced)》）挂载文件系统，应用 `mmap` 后直接
load/store；**持久化语义**需要显式指令把数据推到持久域：`CLWB`（回写缓存行不驱逐）、`CLFLUSHOPT`、`SFENCE`；库用
**PMDK**（libpmem、libpmemobj）封装事务与分配；注意**崩溃一致性**（需要日志或原子更新保证）。ADR/eADR
平台特性决定哪一级缓存在断电时被保护。该方向的现状：产品化受挫，但**软件模型**（持久内存、CXL 内存池）仍在影响系统设计。

## 3D V-Cache 与大容量缓存

**3D V-Cache**（AMD 的叫法）：在计算裸片上通过 **TSV（硅通孔）与混合键合**堆叠一层额外的 SRAM 裸片，使 L3
容量成倍增加（例如单个 CCD 的 L3 从 32 MB 增到 96 MB），而不必扩大主芯片面积。

| 方面      | 说明                                                                                                                                                         |
| ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 收益      | **工作集落进 L3 的负载**显著受益：游戏、EDA 仿真、部分科学计算、数据库的热数据；减少访问 DRAM，降低平均延迟与功耗                                                                                          |
| 代价      | 堆叠带来散热阻力与电压/频率限制（早期型号的频率与超频受限）；成本更高                                                                                                                        |
| 适用判断    | 用 `perf` 的 LLC 缺失率与访存停顿判断，缓存缺失占比高才有收益，见《[TMA](https://junxnone.github.io/opt/#/0047_OPT_TMA)》                                                              |
| 其他大缓存方案 | Intel 的 Xeon Max（HBM 作缓存/内存）、IBM POWER 与 Z 的大容量 eDRAM 缓存、**Intel Foveros / EMIB 的封装内缓存（base tile）**、Apple 的系统级缓存（SLC）、AMD Infinity Cache（GPU 与 CPU 的片上大缓存） |

表中两列：「方面」「说明」。缓存背景见《[L1 L2 L3
层次](/0368_Hardware_CPU_Cache_Hierarchy)》。软件层面不需要改动，但
**NUMA/调度拓扑**会因缓存分布不对称（只有部分 CCD 有大缓存）而复杂，需要把对缓存敏感的线程放到带大缓存的 CCD
上，见《[调度 中断亲和 实时性与核隔离](/0730_Hardware_CPU_Scheduling)》。

## 缓存与带宽分配 RDT CAT MBA

多租户（云、容器、混合负载）下，**共享 LLC 与内存带宽**会引起**吵闹邻居**干扰。Intel \*\*RDT（Resource
Director Technology）\*\*提供一组监控与分配能力：

| 功能      | 全称                           | 作用                                                |
| ------- | ---------------------------- | ------------------------------------------------- |
| CMT     | Cache Monitoring Technology  | 监控各任务占用的 LLC 大小                                   |
| MBM     | Memory Bandwidth Monitoring  | 监控各任务的内存带宽                                        |
| **CAT** | Cache Allocation Technology  | 把 LLC 按\*\*路（way）\*\*划分给不同的类（CLOS），限制某类任务能使用的缓存容量 |
| CDP     | Code and Data Prioritization | 代码与数据使用独立的路                                       |
| **MBA** | Memory Bandwidth Allocation  | 限制某类任务的内存带宽（用请求节流实现）                              |

表中三列：「功能」「全称」「作用」。AMD 有对应的 **QoS 扩展**（PQoS），Arm 有 **MPAM**。**Linux
接口**：`resctrl` 文件系统（`mount -t resctrl resctrl
/sys/fs/resctrl`），创建目录即创建一个资源组，写 `schemata` 文件设置各缓存与带宽的分配，写
`tasks` 加入进程，读 `mon_data` 得监控数据；`pqos` 工具（intel-cmt-cat
包）。**使用场景与要点**：为延迟敏感任务**预留**缓存路，限制批处理任务；避免过度划分导致整体缓存利用率下降；MBA
是**节流**而非严格保证；结合 NUMA 与核隔离使用，见《[核隔离](/0730_Hardware_CPU_Scheduling)》。

## 非临时存储与写合并

普通 store
经过缓存：写入时需要先读入整行（**写分配**，RFO），再改写，最后在驱逐时写回——对**只写不再读**的大块数据，这会白白占用缓存与读带宽。

| 机制                                     | 说明                                                                                             |
| -------------------------------------- | ---------------------------------------------------------------------------------------------- |
| **非临时存储**（Non-temporal store，NT store） | 绕过缓存层次，数据**直接写向内存**；x86 的 `MOVNTDQ`、`MOVNTI`、`_mm_stream_si128`、`_mm512_stream_*`；Arm 的 `STNP` |
| **写合并缓冲（WC buffer）**                   | 把对同一缓存行的多个小写合并成一次整行写入，避免 RFO；NT store 与 WC 内存类型（显存映射、帧缓冲）使用                                    |
| **写合并内存类型（WC）**                        | 页表属性：写合并，读很慢，适合写入 GPU 显存或帧缓冲                                                                   |
| **`memcpy` 的实现**                       | 大块拷贝（超过一定阈值，通常与 LLC 大小相关）切换为 NT store                                                          |
| 预取与写                                   | 对要写的行用 `PREFETCHW` 提前取得所有权                                                                     |

表中两列：「机制」「说明」。**何时使用**：大于缓存的流式写（如数组清零、大块拷贝、视频帧输出），且之后短期内**不会再被 CPU
读取**；若后续马上读取，NT store 反而更慢（要从内存取回）。**注意**：NT store 的内存序较弱，需要
`SFENCE`
保证顺序，见《[内存模型](/0408_Hardware_CPU_MemoryModel)》；写满整行才能避免读取（部分写仍会触发读）；对齐到缓存行。测量见《[STREAM
带宽测试](/0407_Hardware_Perf_STREAM)》，其 copy/scale 内核的写带宽就受此影响。

## 相关文章

  - 内存测量见《[内存测量与错误测试](/0737_Hardware_Memory_Measure)》；DRAM 内部原理见《[DRAM
    原理 内存控制器 训练与 RowHammer](/0732_Hardware_Memory_DRAM)》。

## Reference

  - [JEDEC LPDDR5 / GDDR6 standards](https://www.jedec.org/)
  - [Linux resctrl
    documentation](https://docs.kernel.org/arch/x86/resctrl.html)
  - [PMDK: Persistent Memory Development Kit](https://pmem.io/pmdk/)
  - Intel 64 and IA-32 Architectures Optimization Reference
    Manual（非临时存储与 Cache Allocation 章节）

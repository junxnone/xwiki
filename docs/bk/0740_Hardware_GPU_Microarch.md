-----

| Title     | Hardware GPU Microarch                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:49:27Z`                               |
| Updated @ | `2026-12-09T10:57:11Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/740) |

-----

# GPU 微架构：Warp 调度 共享内存 Tensor Core 与光追

理解 GPU 性能，要进入\*\*流式多处理器（SM）\*\*内部：warp 怎样被调度来隐藏延迟，寄存器与共享内存怎样限制并行度，L2
与共享内存的 bank 怎样影响访存，Tensor Core 各代有什么差异，光线追踪单元做什么。以 NVIDIA
术语为主，其他厂商给出对照。基础见《[SIMT
执行模型](/0390_Hardware_GPU_SIMT)》《[显存与带宽](/0391_Hardware_GPU_Memory)》《[GPU
优化要点](/0413_Hardware_GPU_Optimize)》。

## Warp 调度与寄存器文件

**Warp** 是 32 个线程组成的调度单位（AMD 称 wavefront，宽度 32 或 64；Intel 称
sub-group）。SM 内有多个**warp 调度器**，每个周期从**就绪 warp** 中选一个发射一条指令。

| 概念                 | 说明                                                                             |
| ------------------ | ------------------------------------------------------------------------------ |
| **延迟隐藏**           | 一个 warp 因访存等待时，调度器切换到另一个就绪 warp，**切换零开销**（所有 warp 的状态常驻在寄存器中）                  |
| **Occupancy（占用率）** | SM 上驻留的 warp 数 / 最大值；越高越能隐藏延迟，但**并非越高越好**                                      |
| **寄存器文件**          | 每个 SM 有大容量寄存器堆（如 64K 个 32 位寄存器量级），被所有驻留线程**静态划分**；每线程用的寄存器越多，驻留线程越少            |
| **共享内存与 L1**       | 每个 SM 的一块片上 SRAM，可配置为共享内存与 L1 缓存的比例；每个 block 的共享内存用量也限制驻留 block 数              |
| **Block 与 SM 的映射** | block 整体分配到一个 SM，直到完成；SM 最大驻留 block 数、warp 数、线程数各有上限                           |
| 发射限制               | 每周期每调度器最多发射一条（或双发射）指令；不同类型指令用不同功能单元（FP32、INT32、FP64、SFU、Tensor、LD/ST）          |
| **分支发散**           | warp 内线程走不同分支时，**两个分支顺序执行**，用活动掩码屏蔽；Volta 起有独立线程调度（可以交错执行不同分支，需要 `__syncwarp`） |
| 停顿原因               | 等待内存（长记分牌）、依赖（短记分牌）、同步（barrier）、取指、资源冲突（pipe busy）                             |

表中两列：「概念」「说明」。**占用率与性能的关系**：低占用率隐藏不了延迟；但**每线程更多寄存器**（ILP
更高、更少溢出到本地内存）有时比更高占用率更快。工具：CUDA 的
`cudaOccupancyMaxPotentialBlockSize`，Nsight Compute 的 Occupancy 与 Warp
State Statistics，编译选项
`-maxrregcount`、`__launch_bounds__`。**寄存器溢出（spilling）**：寄存器不足时数据放到本地内存（物理上在
L1/L2/显存），会显著变慢，`nvcc --ptxas-options=-v` 可见。

## 共享内存 Bank 与 L2 缓存

**共享内存**被划分为 **32 个 bank**，每个 bank 每周期服务一个 4 字节字；连续的 4 字节字映射到连续的 bank。

| 情形                            | 结果                                   |
| ----------------------------- | ------------------------------------ |
| 一个 warp 的 32 个线程访问**不同 bank** | 一个周期完成                               |
| 多个线程访问**同一 bank 的不同地址**       | **bank 冲突**，序列化为多次事务（$n$ 路冲突慢 $n$ 倍） |
| 多个线程访问**同一地址**                | **广播**，无冲突                           |
| 步长访问（如按列访问 32 宽的二维数组）         | 步长为 32 的倍数时全部落在同一 bank，32 路冲突        |

表中两列：「情形」「结果」。**解决**：数组**加一列填充**（如 `float tile[32][33]`），使列访问错开 bank；或用
swizzle（异或打乱地址）。矩阵转置、归约、直方图、卷积的 tile 都会遇到。

**L2 缓存**：所有 SM 共享，GPU 上最后一级片上缓存（再往后是显存）。特点：容量近年大幅增加（数十 MB，Ada 与 Hopper
起尤其，AMD 的 Infinity Cache
更大）；**分片**，通过交叉开关与各显存控制器相连；有**持久化（persisting）**访问策略（CUDA
的 `accessPolicyWindow`、`cudaLimitPersistingL2CacheSize`），可以把热数据钉在
L2；一致点：原子操作在 L2 完成。**全局内存访问的合并**：同一 warp 的访问落在连续对齐的 32/128
字节段内，才能合并成少量事务，见《[显存与带宽](/0391_Hardware_GPU_Memory)》。对比 CPU：GPU
缓存相对小，设计**重视带宽而非延迟**，大量线程分摊缓存。

## Tensor Core 代际对比

矩阵乘加的专用单元，见《[Tensor
Core](/0420_Hardware_GPU_NVIDIA_TensorCore)》。各代新增的数据类型与特性（NVIDIA
为例）：

| 架构（代）        | 新增的 Tensor Core 能力                                                                                                              |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------- |
| Volta（V100）  | 首代，FP16 输入、FP32 累加；$4 \\times 4$ 矩阵乘加                                                                                           |
| Turing       | 加 INT8、INT4、INT1 推理                                                                                                             |
| Ampere（A100） | **TF32**、**BF16**、FP64 Tensor Core；**2:4 结构化稀疏**（理论两倍吞吐）；异步拷贝（`cp.async`，global 到 shared 不经寄存器）                                 |
| Hopper（H100） | **FP8**（E4M3、E5M2）；**Transformer Engine**（逐层自动选择 FP8/FP16）；\*\*warp group 级 MMA（WGMMA）\*\*异步矩阵指令；**TMA**（张量内存加速器）；线程块集群与分布式共享内存 |
| Blackwell    | **FP4/FP6**、微缩放（MX、NVFP4）格式；第二代 Transformer Engine；TMEM（Tensor Memory）；更大的 MMA 指令                                               |

表中两列：「架构（代）」「新增的 Tensor Core 能力」。**趋势**：**数据类型越来越窄**（FP16 → FP8 →
FP4）以换吞吐与能效；**异步化**（数据搬运与计算重叠）；**矩阵形状越来越大**；与内存层次紧耦合。其他厂商：AMD
**Matrix Core**（MFMA 指令，CDNA 与 RDNA 的 WMMA）、Intel **XMX**（见《[Xe 核与
XMX](/0394_Hardware_GPU_iGPU_Xe)》）、Arm 与高通 NPU。详细的低比特格式见《[FP4
与结构化稀疏](/0745_Hardware_GPU_LLM_Architecture)》。

## 光线追踪单元

**RT Core**（NVIDIA，AMD 称 Ray Accelerator，Intel 称
RTU）是加速**光线与场景求交**的固定功能硬件：

| 能力         | 说明                                                                                     |
| ---------- | -------------------------------------------------------------------------------------- |
| **BVH 遍历** | 场景用**包围体层次（BVH）**组织；RT Core 硬件遍历 BVH，对每个节点做**光线与包围盒**求交，叶子处做**光线与三角形**求交，用硬件替代数百条着色器指令 |
| 编程接口       | DirectX Raytracing（DXR）、Vulkan Ray Tracing、OptiX、Metal RT                              |
| 代际增强       | 更高的求交吞吐、**运动模糊**硬件支持、**位移微网格**、**透明度/不透明度微图**、\*\*着色器执行重排（SER）\*\*以减少线程发散              |
| 非图形用途      | 光线求交可当作**最近邻与空间查询**加速器（碰撞检测、粒子、体渲染、科学计算的 BVH 查询），OptiX 与 Vulkan 的通用用法                  |
| 与降噪        | 实时光追每像素采样少，配合**AI 降噪与超分**（DLSS 等）使用 Tensor Core                                        |

表中两列：「能力」「说明」。性能瓶颈常在 **BVH 遍历的内存访问**与**线程发散**，不是算术；所以 RT Core
与缓存、遍历栈紧密设计。

## 相关文章

  - 多 GPU 与统一内存见《[GPU 多卡](/0741_Hardware_GPU_MultiGPU)》；编程模型见《[CUDA
    编程模型](/0392_Hardware_GPU_NVIDIA_CUDA)》。

## Reference

  - [NVIDIA CUDA C++ Programming
    Guide](https://docs.nvidia.com/cuda/cuda-c-programming-guide/)
  - NVIDIA Architecture Whitepapers（Volta、Ampere、Hopper、Blackwell）
  - [Dissecting the NVIDIA Volta GPU Architecture via
    Microbenchmarking](https://arxiv.org/abs/1804.06826)
  - [Chips and Cheese](https://chipsandcheese.com/)

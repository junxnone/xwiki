-----

| Title     | Hardware GPU Optimize                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T13:20:57Z`                               |
| Updated @ | `2026-11-29T13:20:57Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/413) |

-----

# GPU 优化实战

GPU 程序"能跑"和"跑得快"之间往往差一个数量级。原理已经在《[SIMT
执行模型](/0390_Hardware_GPU_SIMT)》《[显存与带宽](/0391_Hardware_GPU_Memory)》《[CUDA
编程模型](/0392_Hardware_GPU_NVIDIA_CUDA)》里讲过，本文是**实战手册**：先判断瓶颈，再按症状套用一组经典优化手法，并用代码说明。示例用
CUDA 语法，**思想对 SYCL、HIP、OpenCL 同样适用**（文末给出对应关系）。

## 优化流程

``` mermaid
flowchart TB
    A["1 正确性第一<br/>先得到可验证的基线"] --> B["2 测量<br/>Nsight Systems 看整体 · Nsight Compute 看内核"]
    B --> C{"瓶颈是什么？"}
    C -->|"整体：GPU 空闲多、拷贝占比大"| D["系统级：流、拷贝与计算重叠、减少启动次数"]
    C -->|"内核：显存带宽受限"| E["合并访存、共享内存复用、算子融合、低精度"]
    C -->|"内核：算力受限"| F["Tensor Core、减少指令、提高占用率"]
    C -->|"内核：延迟 / 同步受限"| G["提高并行度、减少同步、warp 级原语"]
    D --> H["4 重新测量验证"]
    E --> H
    F --> H
    G --> H
```

图中：

  - 先区分是**系统级**问题（GPU 经常闲着）还是**内核级**问题（某个内核本身慢）。
  - 内核级再用 **Roofline** 判断是**带宽受限**还是**算力受限**，见《[Roofline
    模型](/0406_Hardware_Perf_Roofline)》，两类的优化方向完全不同。
  - 每次优化后**重新测量**，确认收益。

## 第一步：用工具找瓶颈

| 工具                                 | 回答的问题                                                      |
| ---------------------------------- | ---------------------------------------------------------- |
| **Nsight Systems**（`nsys profile`） | 时间线：内核执行、拷贝、CPU 等待之间有无空隙；有没有可以重叠的部分                        |
| **Nsight Compute**（`ncu`）          | 单个内核：算力与带宽利用率、占用率、分歧、访存效率、Roofline                         |
| `nvidia-smi dmon`                  | 长期功耗、利用率、时钟，见《[nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)》 |
| `compute-sanitizer`                | 检查越界、竞争、未初始化                                               |

``` bash
nsys profile -o report ./app               # 生成时间线
ncu --set full -o kernel_report ./app      # 对内核做完整的指标采集
ncu --metrics sm__throughput.avg.pct_of_peak_sustained_elapsed,dram__throughput.avg.pct_of_peak_sustained_elapsed ./app
```

两个关键指标（Nsight Compute 里）：

  - **SM 吞吐占峰值百分比**和 **DRAM
    吞吐占峰值百分比**：**哪个高，说明受限于哪个**；两个都低，说明**延迟受限**（并行度不够、同步多、访存不合并等）。

## 手法 1：合并访存（Coalescing）

Warp 内的 32 个线程访问**连续对齐**的地址，才会合并成少量事务；步长大或随机则浪费带宽，见《[SIMT
执行模型](/0390_Hardware_GPU_SIMT)》。

``` cuda
// 差：相邻线程步长为 stride，每次访问落在不同的 128 字节段
out[i] = in[i * stride];

// 好：相邻线程访问相邻元素
out[i] = in[i];
```

**有效带宽**是评估访存效率的指标：

$$ BW\_{\\text{eff}} = \\frac{\\text{Bytes}*{\\text{read}} +
\\text{Bytes}*{\\text{written}}}{t} $$

其中：

  - $BW\_{\\text{eff}}$：内核实际达到的有效带宽（GB/s）
  - $\\text{Bytes}*{\\text{read}}$、$\\text{Bytes}*{\\text{written}}$：内核**必须**读写的数据量（不含因不合并产生的额外传输）
  - $t$：内核耗时

把它与显存理论带宽比较，**逐元素运算的内核应达到 80%\~90%**；如果只有 10%\~30%，几乎一定是访存不合并或并行度不足。

**数据结构**也要配合：用**SoA（数组结构体）** 而不是
AoS，让同一字段连续存放，见《[自动向量化](/0387_Hardware_SIMD_AutoVec)》中的对应说明。

## 手法 2：共享内存分块

当一份数据被**多个线程重复使用**，或者访问模式无法合并时，先**以合并方式**载入共享内存（片上高速存储），再在片上随意访问。经典例子：**矩阵转置**。

``` cuda
#define TILE 32
__global__ void transpose(float* out, const float* in, int N) {
    __shared__ float tile[TILE][TILE + 1];       // +1 的填充：避免 bank 冲突（见下）

    int x = blockIdx.x * TILE + threadIdx.x;
    int y = blockIdx.y * TILE + threadIdx.y;
    if (x < N && y < N)
        tile[threadIdx.y][threadIdx.x] = in[y * N + x];     // 按行读：合并

    __syncthreads();                                         // 等块内所有线程搬完

    x = blockIdx.y * TILE + threadIdx.x;                     // 交换块坐标
    y = blockIdx.x * TILE + threadIdx.y;
    if (x < N && y < N)
        out[y * N + x] = tile[threadIdx.x][threadIdx.y];     // 从共享内存转置读，写出时仍是合并的
}
```

要点：读和写在**全局内存**上都是合并的，转置发生在**共享内存**里。

### Bank 冲突

共享内存被划分为 **32 个 bank**，每个 bank 每周期服务一个 4 字节字。**同一个 warp 内的多个线程访问同一个 bank
的不同地址，会被串行化**：

| 访问模式                  | bank 冲突    | 说明                    |
| --------------------- | ---------- | --------------------- |
| `s[threadIdx.x]`      | 无          | 32 个线程各访问不同 bank      |
| `s[threadIdx.x * 2]`  | 2 路冲突      | 每个 bank 被 2 个线程访问     |
| `s[threadIdx.x * 32]` | **32 路冲突** | 所有线程访问同一个 bank，慢 32 倍 |
| 同一地址（广播）              | 无          | 所有线程读同一个字，硬件广播        |

表中三列：「访问模式」是代码，「bank 冲突」是冲突程度，「说明」是原因。解决办法是**填充（padding）**：二维数组多加一列（如上面的
`TILE + 1`），让列方向的元素分散在不同 bank 里。

## 手法 3：Warp 级原语

同一个 warp 内的线程可以**不经过共享内存**直接交换寄存器数据（shuffle），延迟低、不需要 `__syncthreads()`：

``` cuda
// warp 内求和：5 步折半，32 个线程的值归约到线程 0
__inline__ __device__ float warpSum(float v) {
    for (int offset = 16; offset > 0; offset >>= 1)
        v += __shfl_down_sync(0xffffffff, v, offset);
    return v;
}
```

典型的块内归约：每个 warp 先用 shuffle 归约，再把 32 个 warp 的结果放到共享内存，由第一个 warp 再做一次
shuffle 归约，**比纯共享内存归约快且同步更少**。

## 手法 4：控制占用率与寄存器

占用率是 SM 上驻留 warp 数与上限之比，见《[SIMT 执行模型](/0390_Hardware_GPU_SIMT)》：

| 限制因素    | 影响                   | 调整办法                                                                   |
| ------- | -------------------- | ---------------------------------------------------------------------- |
| 每线程寄存器数 | 寄存器用得多，驻留的线程就少       | `__launch_bounds__`、`-maxrregcount`；注意过度限制会让寄存器**溢出到本地内存**（实际是显存），反而更慢 |
| 每块共享内存  | 用得多，驻留的块就少           | 缩小 tile                                                                |
| 每块线程数   | 过小（\< 64）浪费，过大受寄存器限制 | 取 128 / 256，用 `cudaOccupancyMaxPotentialBlockSize` 推荐                  |

表中三列：「限制因素」是资源，「影响」是后果，「调整办法」是做法。**占用率不是越高越好**：如果每线程有足够的指令级并行（多个独立的访存/计算），较低的占用率也能隐藏延迟；以
Nsight Compute 的实际性能为准。

## 手法 5：减少内核数量与中间结果

小而多的内核会受**启动开销**（每次约几微秒）和**反复读写显存**拖累：

| 做法              | 说明                                                                                                                                    |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **算子融合**        | 把相邻的逐元素运算合并成一个内核，中间结果留在寄存器，减少显存读写；框架里的 `torch.compile`、TensorRT、OpenVINO 的图优化都在做这件事，见《[oneDNN](/0404_Programing_Library_oneDNN)》中融合部分 |
| **CUDA Graphs** | 把一串内核的启动录制成图，一次提交，降低 CPU 启动开销，适合内核很多、很小的推理                                                                                            |
| **持久化内核**       | 一个内核长时间运行，从队列取任务，避免反复启动                                                                                                               |

表中两列：「做法」是手段，「说明」是原理。

## 手法 6：传输与计算重叠

主机与设备之间的拷贝经过 PCIe，见《[GPU 与 CPU 的区别](/0389_Hardware_GPU_VsCPU)》《[PCIe
基础](/0342_Hardware_PCIe)》，要尽量**与计算重叠**：

``` cuda
cudaHostAlloc(&h_buf, bytes, cudaHostAllocDefault);        // 锁页（pinned）内存，拷贝才能真正异步
for (int i = 0; i < nChunks; i++) {
    cudaStream_t s = streams[i % 2];
    cudaMemcpyAsync(d_in[i % 2], h_buf + i * chunk, chunkBytes, cudaMemcpyHostToDevice, s);
    kernel<<<grid, block, 0, s>>>(d_in[i % 2], d_out[i % 2], chunk);
    cudaMemcpyAsync(h_out + i * chunk, d_out[i % 2], chunkBytes, cudaMemcpyDeviceToHost, s);
}
```

  - 双缓冲 / 多流让**第 $i$ 块的计算与第 $i+1$ 块的传输同时进行**。
  - **锁页内存**（`cudaHostAlloc`）是异步拷贝的前提；普通 `malloc`
    内存会先被拷贝到临时锁页缓冲，**无法重叠**。
  - 减少传输量：尽量把数据留在显存、使用统一内存或零拷贝（集成显卡），见《[显存与带宽](/0391_Hardware_GPU_Memory)》。

## 手法 7：使用 Tensor Core / 矩阵单元

矩阵乘和卷积应使用矩阵单元，吞吐比普通 CUDA Core 高数倍到十余倍：

  - **直接调用库**：cuBLAS、cuDNN、CUTLASS 已经使用 Tensor Core，见《[Tensor Core
    与矩阵单元](/0420_Hardware_GPU_NVIDIA_TensorCore)》。
  - **使用低精度**：FP16 / BF16 / FP8 / INT8，见《[FP16 与
    BF16](/0351_Hardware_Precision_FP16BF16)》《[FP8](/0352_Hardware_Precision_FP8)》。
  - 维度要满足对齐要求（通常是 8 或 16 的倍数），否则可能回落到普通核心。

## 优化清单（按症状）

| 症状                      | 可能原因                 | 优先尝试                                                           |
| ----------------------- | -------------------- | -------------------------------------------------------------- |
| DRAM 吞吐很低，SM 吞吐也低       | 访存不合并、并行度不足、线程太少     | 合并访存；增加线程数；检查 `blockDim`                                       |
| DRAM 吞吐高（\>80%）而 SM 吞吐低 | 带宽受限                 | 算子融合、共享内存复用、低精度、减少数据                                           |
| SM 吞吐高但距峰值仍远            | 指令效率低、分歧、整数 / 特殊函数过多 | 用 Tensor Core、减少分歧、使用 `fma`、`__expf` 等快速函数                     |
| 占用率很低                   | 寄存器 / 共享内存用量过大、块太小   | 调整资源用量与块大小                                                     |
| 大量 `warp divergence`    | 分支条件依赖线程编号 / 数据      | 按数据分组、用选择代替分支，见《[SIMT 执行模型](/0390_Hardware_GPU_SIMT)》          |
| 整体时间线空隙大                | CPU 启动开销、同步、拷贝       | 融合内核、CUDA Graphs、多流重叠                                          |
| 多卡扩展差                   | 通信占比大                | 重叠通信与计算、检查拓扑，见《[多 GPU 互联与通信](/0421_Hardware_GPU_Interconnect)》 |

表中三列：「症状」是观察到的指标，「可能原因」是推断，「优先尝试」是首选动作。

## 在其他平台上的对应

| 概念           | CUDA                    | SYCL                                         | Intel GPU 说明                                                                             |
| ------------ | ----------------------- | -------------------------------------------- | ---------------------------------------------------------------------------------------- |
| 线程块          | Block                   | work-group                                   | 一个 work-group 映射到一个 Xe 核，见《[Xe 核与 XMX](/0394_Hardware_GPU_iGPU_Xe)》                      |
| Warp         | Warp（32）                | sub-group（8 / 16 / 32）                       | 通过 `[[sycl::reqd_sub_group_size(16)]]` 指定                                                |
| 共享内存         | `__shared__`            | `local_accessor`                             | SLM，见《[Intel GPU 架构](/0225_Hardware_GPU_iGPU_Arch)》                                      |
| Warp shuffle | `__shfl_*_sync`         | `sycl::select_from_group`、`shift_group_left` | 子组内的寄存器交换                                                                                |
| 矩阵单元         | Tensor Core（WMMA / MMA） | `joint_matrix`                               | XMX                                                                                      |
| 性能分析         | Nsight                  | VTune GPU Hotspots、`intel_gpu_top`           | 见 [VTune GPU Hotspots](https://junxnone.github.io/opt/#/0069_Tools_Vtune_AT_GPUHotspots) |

表中四列：「概念」是通用名称，后三列是不同平台上的对应物。其他平台的执行模型见
[SYCL](https://junxnone.github.io/opt/#/0031_PARA_SYCL)、[NDRange](https://junxnone.github.io/opt/#/0018_PARA_NDRange)，GPU
优化的路线见 [opt 的 RoadMap](https://junxnone.github.io/opt/#/0077_RoadMap) 第
8 章。

## Reference

  - [CUDA C++ Best Practices Guide -
    NVIDIA](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
  - [Nsight Compute
    Documentation](https://docs.nvidia.com/nsight-compute/)
  - [How to Optimize a CUDA Matmul Kernel (Simon
    Boehm)](https://siboehm.com/articles/22/CUDA-MMM)
  - [Using Shared Memory in CUDA C/C++ - NVIDIA Developer
    Blog](https://developer.nvidia.com/blog/using-shared-memory-cuda-cc/)
  - [CUTLASS - GitHub](https://github.com/NVIDIA/cutlass)

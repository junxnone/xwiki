-----

| Title     | Hardware GPU Software                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:49:49Z`                               |
| Updated @ | `2026-12-09T10:57:24Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/742) |

-----

# GPU 软件优化：Stream Graph FlashAttention 与 Triton CUTLASS

GPU 编程模型提供了「多个流并发」「把一串 kernel
录成图」等手段降低开销；算法层面有**与硬件亲和**的写法（FlashAttention）；工具层面有比
CUDA C++ 更高层的 **Triton** 与更底层的 **CUTLASS**。本文讲这三类。基础见《[CUDA
编程模型](/0392_Hardware_GPU_NVIDIA_CUDA)》《[GPU
优化要点](/0413_Hardware_GPU_Optimize)》。

## CUDA Stream 与 Graph

**Stream（流）**：一条**按序执行**的操作队列；**不同流的操作可以并发**。默认流（legacy default
stream）与其他阻塞流同步；`cudaStreamNonBlocking` 创建的流不与默认流隐式同步，或编译时用
`--default-stream per-thread`。

| 用途          | 做法                                                                                                               |
| ----------- | ---------------------------------------------------------------------------------------------------------------- |
| **拷贝与计算重叠** | 使用**页锁定内存**（`cudaHostAlloc`/`cudaMallocHost`）与 `cudaMemcpyAsync`，把数据分块，在流 A 计算块 $i$ 时流 B 拷贝块 $i+1$（GPU 有独立的拷贝引擎） |
| 并发 kernel   | 小 kernel 不能占满 GPU 时，多个流上的 kernel 可同时执行                                                                           |
| 依赖          | `cudaEvent_t` + `cudaStreamWaitEvent` 建立跨流依赖；`cudaEventElapsedTime` 计时                                           |
| 优先级         | `cudaStreamCreateWithPriority`                                                                                   |
| 异步错误        | 错误可能在后续调用才报告，调试时设 `CUDA_LAUNCH_BLOCKING=1`                                                                       |

表中两列：「用途」「做法」。**CUDA Graph**：把一串 kernel
与拷贝的**依赖图**一次性捕获（`cudaStreamBeginCapture`
或显式构图 API），实例化后**重复启动一次提交整张图**。

| 好处              | 说明                                                                                         |
| --------------- | ------------------------------------------------------------------------------------------ |
| 降低 **CPU 启动开销** | 每个 kernel 启动约几微秒的 CPU 成本，对小 kernel 密集的工作负载（如 LLM 解码一个 token 含数百个小 kernel）开销占比显著；图启动把成本摊薄   |
| 降低 GPU 空泡       | 驱动可优化图的调度，减少 kernel 间的间隙                                                                   |
| 限制              | 图内**参数固定**（可更新节点参数 `cudaGraphExecKernelNodeSetParams`），**形状变化需重新捕获**，捕获期间不能有同步或隐式分配        |
| 框架支持            | PyTorch 的 `torch.cuda.CUDAGraph`、`torch.compile(mode="reduce-overhead")`，TensorRT、vLLM 都用到 |

表中两列：「好处」「说明」。排查工具：`nsys` 时间线上看 kernel 之间的**间隙**，间隙大说明 CPU
启动是瓶颈，见《[Nsight 与 ROCm
剖析工具](/0743_Hardware_GPU_DebugTools)》。

## FlashAttention 与硬件亲和算法

标准自注意力 $O = \\operatorname{softmax}(QK^T/\\sqrt{d})V$ 需要物化 $N \\times N$
的中间矩阵 $S$ 与 $P$，序列长度 $N$ 大时：**显存占用 $O(N^2)$**，且读写 HBM
次数多。注意力的计算强度低（受显存带宽限制），瓶颈在**HBM
访存**而非算力。

**FlashAttention 的思想**：**分块（tiling）**加**在线 softmax**，让中间结果**始终留在片上
SRAM（共享内存与寄存器）**，只读写一次 $Q$、$K$、$V$、$O$：

1.  把 $Q$ 切成块，对每个 $Q$ 块，遍历 $K$、$V$ 的块；
2.  对每个块计算局部分数，用**在线 softmax**维护运行中的最大值 $m$ 与归一化项 $\\ell$，增量更新输出；
3.  不写出 $N \\times N$ 矩阵；反向传播时**重计算**需要的块（以算力换访存）。

在线 softmax 的递推（对新到的块，分数的块最大值 $m\_{\\text{blk}}$）：

$$ m' = \\max(m, m\_{\\text{blk}}), \\quad \\ell' = e^{m - m'} \\ell +
\\sum\_j e^{s\_j - m'}, \\quad O' = \\frac{e^{m - m'} \\ell, O +
\\sum\_j e^{s\_j - m'} v\_j}{\\ell'} $$

其中：$m$ 为已处理部分的分数最大值，$\\ell$ 为已处理部分的 $\\sum e^{s - m}$，$s\_j$
为新块的分数，$v\_j$ 为对应的 value 行，带撇的量为更新后的值。结果与标准 softmax
**数学上等价**（不是近似）。

| 版本                   | 要点                                                                                                                         |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| FlashAttention-1     | 分块与在线 softmax，HBM 访问量从 $O(N^2)$ 降为 $O(N^2 d / M)$（$M$ 为 SRAM 大小）                                                           |
| **FlashAttention-2** | 重新划分并行（序列长度维度并行）、减少非矩阵乘的运算、改善 warp 间分工                                                                                     |
| **FlashAttention-3** | 面向 Hopper：利用 **TMA 与 WGMMA 异步**、warp 专业化（生产者消费者）、FP8 支持                                                                    |
| 变体                   | FlashDecoding（解码阶段沿 KV 长度并行）、PagedAttention（见《[KV Cache 管理](/0764_Hardware_AI_Inference_Serving)》）、Ring Attention（跨设备序列并行） |

表中两列：「版本」「要点」。**通用启示（硬件亲和算法的设计方法）**：先用 Roofline 判断是否访存受限（《[Roofline
模型](/0406_Hardware_Perf_Roofline)》）；**融合算子**减少中间结果落到
HBM；**分块**使数据复用在更快的存储层；以**重计算**换访存；让数据搬运与计算**异步重叠**。

## Triton 与 CUTLASS 入门

| 工具                                 | 层次                       | 特点                                                                                                                                        |
| ---------------------------------- | ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **CUDA C++**                       | 线程级                      | 完全控制，开发成本高                                                                                                                                |
| **Triton**（OpenAI）                 | **块（tile）级**的 Python DSL | 程序员写**每个程序实例处理一块数据**的逻辑，**编译器**负责线程映射、共享内存、合并访存、软件流水与 Tensor Core 使用；开发效率高，常能接近手写性能；PyTorch 2 的 `torch.compile` 的后端（Inductor）生成 Triton 代码 |
| **CUTLASS**（NVIDIA）                | **模板库**（CUDA C++ / CuTe） | 提供 GEMM 的**可组合构件**（线程块级、warp 级、指令级的 tile 迭代器），暴露所有调优参数，适合需要定制融合（epilogue）、新数据类型或接近 cuBLAS 性能的场景；**CuTe** 用布局代数描述张量与线程的映射                  |
| **cuBLAS / cuDNN / cuBLASLt**      | 库                        | 现成的、厂商调优的内核，首选                                                                                                                            |
| **ThunderKittens、TileLang、cuTile** | 其他 tile 级 DSL            | 同类思路                                                                                                                                      |

表中三列：「工具」「层次」「特点」。**Triton 的最小示例**（向量加）：

``` python
import triton, triton.language as tl
@triton.jit
def add_kernel(x_ptr, y_ptr, out_ptr, n, BLOCK: tl.constexpr):
    pid = tl.program_id(0)
    offs = pid * BLOCK + tl.arange(0, BLOCK)
    mask = offs < n
    x = tl.load(x_ptr + offs, mask=mask)
    y = tl.load(y_ptr + offs, mask=mask)
    tl.store(out_ptr + offs, x + y, mask=mask)
```

每个**程序实例**处理 `BLOCK` 个元素，掩码处理边界；用 `triton.autotune` 搜索
`BLOCK`、`num_warps`、`num_stages` 等参数。**选择建议**：能用库就用库；融合算子与自定义算子用
Triton；追求极限与新硬件特性（如 Hopper 的 TMA）用 CUTLASS 或 CuTe；Triton 对非 NVIDIA
后端（AMD、Intel）也有支持。调优流程：用 Nsight Compute 看是否达到带宽或算力峰值，见《[Nsight 与
ROCm 剖析工具](/0743_Hardware_GPU_DebugTools)》。

## 相关文章

  - GPU 微架构见《[GPU 微架构](/0740_Hardware_GPU_Microarch)》；GPU 数学库见《[GPU
    计算库](/0446_Hardware_Lib_GPU)》。

## Reference

  - Dao et al., *FlashAttention: Fast and Memory-Efficient Exact
    Attention with IO-Awareness*, NeurIPS 2022
  - [Triton](https://triton-lang.org/)
  - [CUTLASS](https://github.com/NVIDIA/cutlass)
  - [CUDA Graphs - CUDA Programming
    Guide](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#cuda-graphs)

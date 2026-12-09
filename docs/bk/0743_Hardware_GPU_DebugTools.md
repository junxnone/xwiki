-----

| Title     | Hardware GPU DebugTools                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:49:56Z`                               |
| Updated @ | `2026-12-09T10:57:30Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/743) |

-----

# GPU 开发工具：Metal WebGPU Nsight ROCm 剖析与调试

除了 CUDA，GPU 编程还有苹果的 **Metal**、浏览器里的 **WebGPU**；性能剖析要掌握 **Nsight** 与
**ROCm** 的工具；出错时要会**调试与排查**。本文讲这三类。基础见《[GPU
工具概览](/0153_Hardware_GPU_iGPU_Tools)》《[nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)》《[Vulkan
Compute](/0396_Hardware_GPU_Vulkan)》。

## Metal 与 WebGPU

| 接口                        | 平台                        | 特点                                                                                                                                                                                                                                                  |
| ------------------------- | ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Metal**                 | Apple（macOS、iOS、visionOS） | 低开销的图形与计算 API；**MSL**（Metal Shading Language，基于 C++14）；**命令队列 → 命令缓冲 → 编码器**（compute、render、blit）；统一内存下 CPU 与 GPU 共享缓冲区（`MTLStorageModeShared`）；\*\*Metal Performance Shaders（MPS）\*\*与 **MPS Graph** 提供优化的 CNN、矩阵与图计算；PyTorch 的 `mps` 设备、MLX 框架使用它 |
| **WebGPU**                | 浏览器与原生（Dawn、wgpu）         | W3C 标准，**现代 GPU API 的跨平台抽象**（映射到 Vulkan、Metal、D3D12）；着色语言 **WGSL**；**计算着色器**与存储缓冲，可在浏览器里做通用计算与机器学习（ONNX Runtime Web、WebLLM、Transformers.js）                                                                                                         |
| **Vulkan Compute**        | 跨平台                       | 见《[Vulkan Compute](/0396_Hardware_GPU_Vulkan)》，显式、冗长，控制度高                                                                                                                                                                                           |
| **DirectX 12 / DirectML** | Windows                   | DirectML 是机器学习算子库，可在各厂商 GPU 与 NPU 上运行                                                                                                                                                                                                               |
| **OpenCL、SYCL**           | 跨厂商                       | 见 [OpenCL](https://junxnone.github.io/opt/#/0033_PARA_OpenCL)、[SYCL](https://junxnone.github.io/opt/#/0031_PARA_SYCL)                                                                                                                               |

表中三列：「接口」「平台」「特点」。**WebGPU 与 WebGL 的差别**：WebGL 基于 OpenGL
ES，没有通用计算；WebGPU 有计算管线、显式资源与同步、多线程友好。**计算流程**（WebGPU）：获取
`adapter` 与 `device` → 创建 `GPUBuffer` 与着色器模块 → 建立 `bind group` 与
`compute pipeline` → 在命令编码器里 `dispatchWorkgroups` → 提交并 `mapAsync`
读回结果。限制：浏览器对**工作组大小、缓冲大小、内存**有限制，没有 FP64 与 Tensor Core
级别的直接访问（有 `subgroups` 与 FP16 扩展在推进），数据**读回延迟高**。**选型**：Apple
平台用 Metal；要在浏览器里跑 GPU 计算用 WebGPU；跨平台 C++ 项目可用 wgpu/Dawn 或 Vulkan。

## Nsight 与 ROCm 剖析工具

**NVIDIA**：

| 工具                         | 作用                                                                                                                       |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **Nsight Systems**（`nsys`） | **系统级时间线**：CPU 线程、CUDA API 调用、kernel、拷贝、NCCL、NVTX 标注，看**流水线空泡、CPU 启动瓶颈、拷贝与计算重叠**；`nsys profile -o report ./app`          |
| **Nsight Compute**（`ncu`）  | **单个 kernel 深度分析**：吞吐占峰值比例（SM、内存）、**Roofline**、warp 停顿原因、占用率、内存访问的合并与 bank 冲突、指令混合；`ncu --set full -k kernel_name ./app` |
| **Nsight Graphics**        | 图形帧分析                                                                                                                    |
| `nvidia-smi dmon`、`nvtop`  | 运行时监控，见《[nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)》                                                                     |
| **CUPTI**                  | 底层的剖析接口，框架（PyTorch Profiler）与 DCGM 使用                                                                                    |
| **NVTX**                   | 在代码里标注区间（`nvtx.range_push`），使时间线可读                                                                                       |
| **PyTorch Profiler**       | 把 CPU 算子与 CUDA kernel 关联，导出 Chrome trace 或 TensorBoard                                                                   |

表中两列：「工具」「作用」。**典型工作流**：先 `nsys` 找**哪个阶段慢、有没有空泡**，再用 `ncu` 深入**最耗时的
kernel**，判断它是**算力受限**（接近 SM
峰值）、**访存受限**（接近显存带宽峰值）、还是**延迟受限**（占用率低、停顿多）；对照
Roofline 见《[Roofline 模型](/0406_Hardware_Perf_Roofline)》。

**AMD ROCm**：

| 工具                                     | 作用                                           |
| -------------------------------------- | -------------------------------------------- |
| `rocm-smi` / `amd-smi`                 | 设备监控与管理                                      |
| **rocprof / rocprofv3**                | 收集 kernel 时间、硬件计数器、API trace；生成 Perfetto 可视化 |
| **ROCm Compute Profiler（原 Omniperf）**  | 类似 Nsight Compute 的 kernel 级分析与 Roofline     |
| **ROCm Systems Profiler（原 Omnitrace）** | 系统级时间线                                       |
| HIP 的 `hipcc`、`hipify`                 | 编程与 CUDA 代码迁移                                |

表中两列：「工具」「作用」。**Intel**：`VTune` 的 GPU Offload 与 GPU Compute/Media
Hotspots、`unitrace`、`onetrace`，见《[VTune](https://junxnone.github.io/opt/#/0006_Tools_Vtune)》《[GPU
工具概览](/0153_Hardware_GPU_iGPU_Tools)》。**Apple**：Xcode 的 Metal Debugger 与
Instruments 的 Metal System Trace。**通用方法**：先确认**瓶颈在 CPU、传输还是
kernel**；一次只改一个变量；每次修改后重新剖析。

## GPU 调试与错误排查

| 工具或手段                                              | 用途                                                                                                 |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| **`compute-sanitizer`**（旧称 cuda-memcheck）          | 检测越界访问（`memcheck`）、数据竞争（`racecheck`）、未初始化（`initcheck`）、同步错误（`synccheck`）                           |
| **`cuda-gdb`**                                     | 在 GPU kernel 里设断点、查看线程与 warp 状态、寄存器与共享内存                                                           |
| `CUDA_LAUNCH_BLOCKING=1`                           | 使 kernel 启动同步，错误定位到具体调用，而不是异步地在后面报告                                                                |
| 错误码检查                                              | 每个 CUDA 调用检查返回值（宏包装 `cudaGetLastError`、`cudaPeekAtLastError`）                                      |
| `printf` in kernel                                 | 简单有效，注意缓冲与顺序                                                                                       |
| `-lineinfo`、`-G`                                   | 保留行号信息用于剖析，`-G` 生成调试版（关闭优化，很慢）                                                                     |
| `nvidia-smi` / `dmesg`                             | 查 **Xid 错误**（如 Xid 13 图形引擎异常、Xid 31 内存页错误、Xid 48 双位 ECC、Xid 79 掉卡）                                 |
| `dcgmi diag`                                       | 硬件诊断，见《[DCGM 与 GPU 集群监控](/0747_Hardware_Tools_Observability)》                                      |
| `NCCL_DEBUG=INFO`、`TORCH_DISTRIBUTED_DEBUG=DETAIL` | 多卡通信问题                                                                                             |
| **PyTorch**                                        | `torch.autograd.set_detect_anomaly(True)`、`CUDA_LAUNCH_BLOCKING`，`torch.cuda.memory_summary()` 看显存 |

表中两列：「工具或手段」「用途」。**常见错误与排查**：

| 现象                                         | 常见原因                       | 办法                                                                                                                            |
| ------------------------------------------ | -------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `CUDA out of memory`                       | 显存不足、碎片、其他进程占用             | `nvidia-smi` 看占用；减小批量；`PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True`；梯度检查点，见《[训练显存构成](/0762_Hardware_AI_Training_Memory)》 |
| `an illegal memory access was encountered` | 越界访问、已释放的指针                | `compute-sanitizer`，`CUDA_LAUNCH_BLOCKING=1`                                                                                  |
| `device-side assert triggered`             | kernel 内断言（如索引越界、类别标签越界）   | 设 `CUDA_LAUNCH_BLOCKING=1` 找出具体算子；先在 CPU 上复现                                                                                  |
| `unspecified launch failure`、Xid 错误        | 硬件、驱动、电源、过热                | 查 `dmesg` 的 Xid，更新驱动，检查散热与供电，见《[硬件问题排查](/0423_Hardware_Practice_Troubleshooting)》                                             |
| 结果不对（NaN、Inf）                              | 数值溢出、混合精度、未初始化内存           | 检测 NaN，用 FP32 对照，见《[混合精度训练与硬件支持](/0762_Hardware_AI_Training_Memory)》                                                          |
| 性能异常慢                                      | 降频（功耗/温度）、PCIe 链路降速、CPU 瓶颈 | `nvidia-smi -q -d PERFORMANCE`、`clocks_throttle_reasons`，见《[GPU 功耗 DVFS 与降频原因](/0746_Hardware_GPU_LLM_Platform)》              |
| 多卡挂起                                       | 某卡掉线、死锁、网络问题               | NCCL 超时与日志，检查拓扑与 IB                                                                                                           |

表中三列：「现象」「常见原因」「办法」。

## 相关文章

  - GPU 软件优化见《[GPU 软件优化](/0742_Hardware_GPU_Software)》；GPU 监控见《[GPU
    工具概览](/0153_Hardware_GPU_iGPU_Tools)》。

## Reference

  - [Nsight
    Systems](https://developer.nvidia.com/nsight-systems)；[Nsight
    Compute](https://developer.nvidia.com/nsight-compute)
  - [Compute
    Sanitizer](https://docs.nvidia.com/compute-sanitizer/ComputeSanitizer/index.html)
  - [ROCm Documentation](https://rocm.docs.amd.com/)
  - [WebGPU
    Specification](https://www.w3.org/TR/webgpu/)；[Metal](https://developer.apple.com/metal/)

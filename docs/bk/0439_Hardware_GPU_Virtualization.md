-----

| Title     | Hardware GPU Virtualization                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T13:47:52Z`                               |
| Updated @ | `2026-11-29T13:47:52Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/439) |

-----

# GPU 虚拟化

GPU 价格高、算力大，**一块 GPU 常常被一个任务独占却用不满**（推理小模型、开发调试、图形桌面）。**GPU 虚拟化 /
共享**要解决的是：**怎么让多个用户、多个虚拟机或容器安全、高效地共用一块（或一组）GPU**，并提供隔离和服务质量保证。方案有很多，从**软件时间片**到**硬件分区**，隔离强度和性能各不相同。虚拟化的
CPU 与 I/O 基础见《[虚拟化硬件支持](/0417_Hardware_CPU_Virtualization)》，GPU
基础见《[NVIDIA GPU](/0006_Hardware_GPU_NVIDIA)》。

## 要解决的问题与取舍

| 目标            | 说明                        |
| ------------- | ------------------------- |
| **提高利用率**     | 小任务不要独占整块 GPU             |
| **隔离**        | 一个租户的任务不能读取或拖垮另一个租户的数据与性能 |
| **服务质量（QoS）** | 能保证每个租户拿到一定的算力和显存         |
| **灵活分配**      | 按需切分、动态调整                 |
| **性能**        | 虚拟化开销尽量小                  |

表中两列：「目标」是需求，「说明」是含义。**这些目标彼此冲突**：共享越灵活、利用率越高，隔离和 QoS 往往越弱。

## 方案总览

``` mermaid
flowchart TB
    A["GPU 共享 / 虚拟化方案"] --> B["不共享：设备直通 Passthrough<br/>整块 GPU 给一个 VM / 容器"]
    A --> C["软件共享：时间片 / MPS / API 转发<br/>多个进程共用，隔离弱"]
    A --> D["半硬件：vGPU（驱动层调度）<br/>虚拟机各得一个虚拟 GPU，时间片 + 显存划分"]
    A --> E["硬件分区：MIG / SR-IOV<br/>GPU 被物理切分，隔离最强，QoS 好"]
```

图中：

  - 从上到下，**隔离与 QoS 逐步增强，灵活性逐步降低**。
  - **设备直通**最简单、性能最好，但**不共享**；**MIG / SR-IOV
    硬件分区**隔离最强，但**切分粒度固定、需要硬件支持**。

| 方案                             | 隔离性                         | 利用率         | 性能               | 典型使用                                 |
| ------------------------------ | --------------------------- | ----------- | ---------------- | ------------------------------------ |
| **设备直通（VFIO）**                 | 强（独占）                       | 低（一个租户用一整块） | **接近原生**         | 虚拟机 / 容器独占 GPU                       |
| **时间片共享（Time-slicing）**        | 弱：共享显存与算力，**无 QoS**         | 提高          | 有上下文切换开销         | Kubernetes 上多个 Pod 共享                |
| **MPS（Multi-Process Service）** | 弱：共享 GPU 上下文，一个进程出错可能影响其他   | 高（**并发执行**） | 好                | 同一用户的多个小任务并发                         |
| **vGPU（NVIDIA vGPU 等）**        | 中：虚拟机隔离，显存按配置划分，**算力时间片调度** | 提高          | 好                | VDI 桌面、多租户虚拟机                        |
| **MIG（Multi-Instance GPU）**    | **强（硬件隔离）**                 | 高           | **接近原生，QoS 可预测** | 云上推理、多租户                             |
| **SR-IOV GPU**                 | 强（硬件虚拟功能）                   | 高           | 接近原生             | Intel Flex / Max、AMD MxGPU，部分 NVIDIA |
| **API 转发（如 rCUDA）**            | 视实现                         | 高           | **开销大**（跨网络调用）   | 远程 GPU，研究性质                          |

表中五列：「方案」是名称，「隔离性」「利用率」「性能」是对比，「典型使用」是场景。

## 设备直通（Passthrough）

**把整块物理 GPU 通过 VFIO 交给一个虚拟机**（需要 IOMMU，即 Intel VT-d /
AMD-Vi），虚拟机里直接使用原生驱动，**性能接近裸机**：

``` bash
# 把 GPU 绑定给 vfio-pci（示意）
lspci -nn | grep -i nvidia                       # 找到设备 ID，如 10de:2684 与其音频函数
echo "options vfio-pci ids=10de:2684,10de:22ba" | sudo tee /etc/modprobe.d/vfio.conf
# 内核参数：intel_iommu=on iommu=pt
# 虚拟机配置里把该设备分配给客户机
```

| 优点                | 限制                                                                                                                                                                                      |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 性能接近原生；兼容完整的驱动与功能 | **一块 GPU 同一时刻只能给一个 VM**；GPU 要在宿主机上被"隔离"出来；**大 BAR / Above 4G Decoding** 需要开启，见《[Resizable BAR](/0313_Hardware_GPU_iGPU_ResizableBAR)》《[BIOS 常用设置](/0344_X_BIOS_Settings)》；重置 / 热插拔有时不稳定 |

表中两列：「优点」「限制」。IOMMU 分组与 PCIe ACS
的细节见《[虚拟化硬件支持](/0417_Hardware_CPU_Virtualization)》。

## NVIDIA MIG：硬件分区

**MIG（Multi-Instance GPU）** 从 **A100** 起支持，可以把**一块物理 GPU 切成最多 7 个独立的 GPU
实例**，**每个实例有独占的 SM、L2 缓存、显存和显存带宽**，实例间**硬件级隔离**：

``` mermaid
flowchart TB
    GPU["A100 40 GB"] --> I1["实例 1g.5gb<br/>1/7 SM · 5 GB"]
    GPU --> I2["实例 1g.5gb"]
    GPU --> I3["实例 2g.10gb<br/>2/7 SM · 10 GB"]
    GPU --> I4["实例 3g.20gb<br/>3/7 SM · 20 GB"]
    I1 --> P1["Pod / VM A"]
    I2 --> P2["Pod / VM B"]
    I3 --> P3["Pod / VM C"]
    I4 --> P4["Pod / VM D"]
```

图中：

  - 一块 GPU 被切成大小不同的**独立实例**；每个实例名称形如 **`Ng.Mgb`**：`N` 是占用的 **GPC
    切片数**（最多 7），`M` 是显存大小（GB）。
  - 每个实例**拥有固定的算力、显存和带宽**，**一个实例上的任务不会影响另一个实例的性能或读取其数据**，所以**延迟和吞吐可预测**，适合云上多租户。
  - 不同实例的组合要遵守**预定义的切分规则**（不是任意组合）。

| A100 40 GB 的实例规格（示例） | SM 比例 | 显存    | 最多个数  |
| -------------------- | ----- | ----- | ----- |
| `1g.5gb`             | 1/7   | 5 GB  | 7     |
| `2g.10gb`            | 2/7   | 10 GB | 3     |
| `3g.20gb`            | 3/7   | 20 GB | 2     |
| `4g.20gb`            | 4/7   | 20 GB | 1     |
| `7g.40gb`            | 7/7   | 40 GB | 1（整卡） |

表中四列：「实例规格」是名称，「SM 比例」是算力占比，「显存」是显存大小，「最多个数」是同类实例在一块卡上最多能有几个。H100 / H200
/ B200 等有对应的规格（显存更大）。

``` bash
# 启用 MIG 模式（需要 root，且 GPU 上没有运行进程；可能需要重置 GPU）
sudo nvidia-smi -i 0 -mig 1

nvidia-smi mig -lgip                          # 列出可创建的 GPU 实例配置
sudo nvidia-smi mig -cgi 9,9,19 -C            # 创建实例（按配置 ID）并创建计算实例（-C）
nvidia-smi -L                                 # 列出 MIG 设备及其 UUID
nvidia-smi mig -lgi                           # 列出已创建的 GPU 实例

# 使用某个 MIG 实例运行程序（通过 UUID）
CUDA_VISIBLE_DEVICES=MIG-xxxx-xxxx python infer.py
```

**限制**：

| 限制     | 说明                                                                                          |
| ------ | ------------------------------------------------------------------------------------------- |
| 硬件范围   | 仅 A100 / A30 / H100 / H200 / B 系列等数据中心 GPU，**消费级不支持**                                       |
| 切分粒度固定 | 只能按预定义规格切，**可能出现碎片**（剩余资源凑不出需要的规格）                                                          |
| 单实例性能  | 实例只有一部分 SM 和显存，**不能超过其份额**                                                                  |
| 通信     | MIG 实例**不支持 NVLink 互联**用于跨实例通信，不适合大模型多卡训练，见《[多 GPU 互联与通信](/0421_Hardware_GPU_Interconnect)》 |
| 配置变更   | 重新切分需要**排空该 GPU 上的任务**                                                                      |

表中两列：「限制」是项目，「说明」是内容。

## vGPU：面向虚拟机

**NVIDIA vGPU**（需要许可证）让**多个虚拟机共享同一块物理 GPU**，每个虚拟机得到一个**带固定显存的虚拟
GPU**，**算力通过时间片调度**（可以配置均分、固定份额或"尽力而为"）：

| 项目   | 说明                                                  |
| ---- | --------------------------------------------------- |
| 典型使用 | **VDI（虚拟桌面）**、云上 GPU 工作站、云游戏、AI 开发环境                |
| 显存   | 按 vGPU 配置**静态划分**（如 `A100-8C` 表示 8 GB 计算型配置）        |
| 算力   | 通过**时间片**调度，算力可共享也可固定分配，**不如 MIG 的硬隔离**             |
| 驱动   | 宿主机上安装 vGPU 管理驱动，虚拟机里安装 vGPU 客户机驱动，**需要 NVIDIA 授权** |
| 新版实现 | 较新的 GPU 使用**基于 SR-IOV** 的 vGPU（每个虚拟机对应一个 VF），见下     |

表中两列：「项目」「说明」。

## SR-IOV 与其他厂商

**SR-IOV** 让 PCIe 设备**自己虚拟出多个 VF**，每个 VF
直通给一个虚拟机，见《[虚拟化硬件支持](/0417_Hardware_CPU_Virtualization)》：

| 厂商     | 技术                                                                          | 说明                                                                        |
| ------ | --------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Intel  | **Intel Data Center GPU Flex / Max 的 SR-IOV**；集成显卡的 **GVT-g（旧）/ SR-IOV（新）** | 将 GPU 虚拟成多个 VF，用于云游戏、媒体转码、虚拟桌面，见《[Xe 核与 XMX](/0394_Hardware_GPU_iGPU_Xe)》 |
| AMD    | **MxGPU**（基于 SR-IOV）、Instinct 的分区（SPX / DPX / QPX / CPX 模式）                 | 把一块 GPU 分成多个计算分区，见《[AMD GPU](/0437_Hardware_GPU_AMD)》                     |
| NVIDIA | 较新代的 vGPU 使用 SR-IOV                                                         | 与 MIG 结合                                                                  |

表中三列：「厂商」「技术」「说明」。

## 时间片与 MPS（软件共享）

### 时间片（Time-slicing）

  - GPU 在**多个进程的上下文之间轮流切换**，每个进程独占一段时间；
  - **没有显存隔离**：所有进程共享显存，**一个进程用满显存会让别的进程 OOM**；
  - 没有算力保证，**延迟抖动大**；
  - 优点：**不要硬件支持、几乎所有 GPU 都能用**，Kubernetes 上的 **NVIDIA Device Plugin** 提供
    `time-slicing` 配置，让一块 GPU 在 Pod 中表现为多个"副本"。

### MPS（Multi-Process Service）

  - 多个进程**共用一个 GPU 上下文，内核可以真正并发执行**（时间片是串行的，MPS 是并发的）；
  - 提高小内核的利用率，减少上下文切换开销；
  - 可以通过 `CUDA_MPS_ACTIVE_THREAD_PERCENTAGE` **限制每个客户端使用的 SM
    比例**，**也可限制显存**（较新版本）；
  - **隔离弱**：进程共享一个地址空间管理与错误域，**一个客户端的致命错误可能让所有客户端失败**。

<!-- end list -->

``` bash
nvidia-cuda-mps-control -d                    # 启动 MPS 守护进程
export CUDA_MPS_ACTIVE_THREAD_PERCENTAGE=25   # 本进程最多用 25% 的 SM
python job.py
echo quit | nvidia-cuda-mps-control           # 停止
```

## 容器与 Kubernetes 中使用 GPU

| 组件                                   | 作用                                                                   |
| ------------------------------------ | -------------------------------------------------------------------- |
| **NVIDIA Container Toolkit**         | 让容器访问 GPU：`docker run --gpus all`、`--gpus "device=0"`，自动挂载驱动库与设备文件   |
| **NVIDIA Device Plugin（K8s）**        | 把 GPU 作为可调度资源 `nvidia.com/gpu` 暴露给 Kubernetes；支持 MIG、时间片             |
| **NVIDIA GPU Operator**              | 一键部署驱动、工具包、Device Plugin、DCGM Exporter 等                             |
| **DCGM Exporter**                    | 导出 GPU 指标到 Prometheus，见《[nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)》 |
| **DRA（Dynamic Resource Allocation）** | Kubernetes 较新的资源分配机制，灵活描述 GPU / MIG / 分区需求                           |
| 其他厂商                                 | Intel GPU Device Plugin、AMD GPU Device Plugin（ROCm）                  |

表中两列：「组件」「作用」。

``` yaml
# Kubernetes 中请求 GPU（整卡）与 MIG 实例
resources:
  limits:
    nvidia.com/gpu: 1                    # 整块 GPU
    # nvidia.com/mig-1g.5gb: 1           # 或者一个 MIG 1g.5gb 实例
```

## 选择建议

| 场景                        | 建议                                                                       |
| ------------------------- | ------------------------------------------------------------------------ |
| 单个任务用满一块 GPU（大模型训练、大规模推理） | **直通 / 整卡**，需要多卡时保证拓扑，见《[多 GPU 互联与通信](/0421_Hardware_GPU_Interconnect)》  |
| 云上多租户推理、要求隔离和稳定延迟         | **MIG**（支持的 GPU）或 SR-IOV 分区                                              |
| 虚拟桌面 / 云工作站               | **vGPU**                                                                 |
| 同一团队内的多个小任务、开发调试          | **时间片**或 **MPS**，接受弱隔离                                                   |
| 没有 MIG 的消费级 GPU           | 时间片 / MPS，或直通给单个 VM                                                      |
| 需要强安全隔离（不同信任域）            | **MIG 或整卡直通**，避免只靠时间片 / MPS，见《[CPU 安全与侧信道](/0418_Hardware_CPU_Security)》 |
| 性能最敏感                     | 整卡直通，避免共享                                                                |

表中两列：「场景」是需求，「建议」是方案。

## 性能与监控注意

  - **共享带来的噪声**：时间片 / MPS 下，同一 GPU
    上其他任务的负载会影响延迟，**基准测试要在隔离环境或独占模式下做**，见《[性能分析与基准](/0405_Hardware_Perf)》。
  - **监控粒度**：`nvidia-smi` 默认显示整卡，MIG 实例需要用 `nvidia-smi -L` 与 DCGM
    指标按实例统计，见《[nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)》。
  - **显存碎片与上限**：容器里的程序看到的显存是实例（或虚拟 GPU）的，**OOM
    要对照该实例的上限排查**，见《[性能问题排查清单](/0423_Hardware_Practice_Troubleshooting)》。

## Reference

  - [NVIDIA Multi-Instance GPU User
    Guide](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/)
  - [NVIDIA vGPU Software Documentation](https://docs.nvidia.com/vgpu/)
  - [NVIDIA GPU
    Operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/index.html)
  - [CUDA Multi-Process
    Service](https://docs.nvidia.com/deploy/mps/index.html)
  - [VFIO - Linux Kernel
    Documentation](https://docs.kernel.org/driver-api/vfio.html)

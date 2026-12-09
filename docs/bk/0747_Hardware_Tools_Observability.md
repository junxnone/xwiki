-----

| Title     | Hardware Tools Observability                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:50:26Z`                               |
| Updated @ | `2026-12-09T10:57:55Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/747) |

-----

# 观测进阶：pcm eBPF DCGM 与 Prometheus

基础的硬件观测工具（`perf`、`turbostat`、`nvidia-smi`）见《[perf
实战](/0410_Hardware_PMUs_Perf)》《[turbostat](/0399_Hardware_PMUs_Turbostat)》。本文讲进阶的四类：**Intel
PCM** 看平台级指标，**eBPF** 观测内核与硬件事件，**DCGM** 监控 GPU 集群，**Prometheus**
把指标集中采集。

## pcm 与 Intel VTune 平台视图

\*\*Intel PCM（Performance Counter Monitor）\*\*是开源工具集，直接读取 CPU **核心与
uncore** 的计数器（包括 IMC 内存控制器、UPI、PCIe、CHA），提供平台级视图。

| 工具                        | 作用                                                 |
| ------------------------- | -------------------------------------------------- |
| `pcm`                     | 每核 IPC、缓存命中率、频率、功耗                                 |
| **`pcm-memory`**          | **每通道、每插槽的内存读写带宽**，判断是否带宽饱和                        |
| `pcm-numa`                | 本地与远端内存访问比例                                        |
| `pcm-pcie`、`pcm-iio`      | PCIe 设备的带宽，定位 I/O 瓶颈                               |
| `pcm-power`、`pcm-latency` | 功耗与延迟统计                                            |
| `pcm-sensor-server`       | 以 HTTP 暴露指标，可被 Prometheus 采集（JSON 与 Prometheus 格式） |
| `pcm-raw`                 | 自定义事件                                              |

表中两列：「工具」「作用」。用法：`sudo pcm 1`、`sudo pcm-memory 1`（需要 root 与 MSR/内核模块或
perf 后端）。**VTune 的平台视图**：**Platform Profiler** 采集整机长时间的
CPU、内存、PCIe、网络利用率，生成时间线与热图，适合找**整机级**的瓶颈；**Microarchitecture
Exploration** 做
TMA，见《[TMA](https://junxnone.github.io/opt/#/0047_OPT_TMA)》与《[VTune](https://junxnone.github.io/opt/#/0006_Tools_Vtune)》。**判读**：内存带宽接近理论值的七八成就算饱和，见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》；远端访问比例高需要
NUMA 绑定，见《[NUMA](/0158_Hardware_NUMA)》。

## eBPF 与 bpftrace 观测硬件事件

**eBPF** 让用户在内核里安全地运行小程序，挂在**跟踪点、kprobe/uprobe、perf 事件**上，低开销地聚合数据。

| 工具                 | 说明                                                                                                         |
| ------------------ | ---------------------------------------------------------------------------------------------------------- |
| **bpftrace**       | 高层脚本语言：`bpftrace -e 'tracepoint:sched:sched_switch { @[comm] = count(); }'`                                |
| **BCC 工具集**        | 现成工具：`runqlat`（调度延迟）、`cpudist`、`biolatency`（块设备延迟）、`tcpretrans`、`cachestat`、`offcputime`、`profile`（CPU 采样） |
| **perf 事件挂载**      | bpftrace 的 `hardware:cache-misses:100000`、`hardware:instructions` 等按硬件事件采样                                 |
| **perf 与 eBPF 结合** | `perf trace`、`perf record` 的 BPF 过滤                                                                        |
| **libbpf / CO-RE** | 编写可移植的 eBPF 程序                                                                                             |

表中两列：「工具」「说明」。**观测硬件相关问题的例子**：调度延迟（`runqlat`）看 CPU 是否过载；`biolatency`
看磁盘延迟分布并核对 SSD 状态，见《[SMART 与 nvme-cli
健康监测](/0735_Hardware_Storage_Operations)》；对 `LLC-load-misses`
采样定位缓存缺失热点函数；统计每个进程的**页错误**与 **NUMA
迁移**，见《[内存管理进阶](/0736_Hardware_Memory_Management)》。**注意**：开销与探针位置有关，高频事件（每次内存访问）不要直接挂；需要
root（或 `CAP_BPF`/`CAP_PERFMON`）；内核版本要求与 BTF 支持；输出聚合在内核态以减少数据量。

## DCGM 与 GPU 集群监控

\*\*DCGM（Data Center GPU Manager）\*\*是 NVIDIA 的 GPU 监控与管理套件。

| 组件                | 作用                                                                                                                                                                                                                                           |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `dcgmi`           | 命令行：`dcgmi discovery -l`、`dcgmi dmon -e 1004,1005`（流水线与 Tensor 活动度）、`dcgmi diag -r 3`（**硬件诊断**，不同级别）                                                                                                                                         |
| **dcgm-exporter** | 以 **Prometheus 格式**暴露指标，Kubernetes 中常以 DaemonSet 部署                                                                                                                                                                                          |
| 字段                | `DCGM_FI_DEV_GPU_UTIL`、`DCGM_FI_PROF_PIPE_TENSOR_ACTIVE`（Tensor Core 活动度）、`DCGM_FI_DEV_FB_USED`（显存）、`DCGM_FI_DEV_POWER_USAGE`、`DCGM_FI_DEV_GPU_TEMP`、`DCGM_FI_DEV_XID_ERRORS`、`DCGM_FI_DEV_CLOCK_THROTTLE_REASONS`、NVLink 与 PCIe 吞吐、ECC 错误计数 |
| 健康检查与策略           | 监视 Xid 与 ECC 错误，**自动告警或隔离**                                                                                                                                                                                                                  |
| MIG 支持            | 按 MIG 实例报告，见《[多 GPU](/0741_Hardware_GPU_MultiGPU)》                                                                                                                                                                                           |

表中两列：「组件」「作用」。**要点**：`GPU_UTIL` 只表示**有 kernel 在运行的时间比例**，不代表算力用满，**要看
`TENSOR_ACTIVE`、SM 活动度与显存带宽活动度**；集群层面监控**每卡温度、功耗、降频原因、Xid**，见《[GPU 功耗
DVFS 与降频原因](/0746_Hardware_GPU_LLM_Platform)》。**AMD** 有 `amd-smi`、ROCm
的指标导出，**Intel** 有 `xpumanager`（见《[XPU
Manager](/0397_Hardware_GPU_iGPU_Tools_XPUManager)》）。

## Prometheus 采集硬件指标

Prometheus 以**拉取**方式定期抓取各目标 `/metrics`，存为时间序列，用 PromQL 查询、Alertmanager
告警，Grafana 展示。硬件相关的 exporter：

| exporter                                   | 指标                                                                                                                                                       |
| ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **node\_exporter**                         | CPU 时间、频率（`node_cpu_scaling_frequency_hertz`）、内存、磁盘与网络、`hwmon` 温度与风扇、`thermal_zone`、**EDAC 内存错误**（`node_edac_*`）、`textfile` 收集器可导入自定义指标（如 smartctl 脚本输出） |
| **smartctl\_exporter**                     | 磁盘 SMART 与 NVMe 健康                                                                                                                                       |
| **dcgm-exporter**                          | GPU 指标                                                                                                                                                   |
| **ipmi\_exporter / redfish\_exporter**     | 经 BMC 采集温度、电压、风扇、功耗（带外），见《[BMC 与带外管理](/0445_Hardware_Management_BMC)》                                                                                    |
| **pcm-sensor-server**、`intel-gpu-exporter` | CPU 平台指标与 Intel GPU                                                                                                                                      |
| **process-exporter、cadvisor**              | 进程与容器资源                                                                                                                                                  |

表中两列：「exporter」「指标」。**实践**：

1.  **告警规则**示例：GPU
    温度持续高于阈值、`rate(node_edac_correctable_errors_total[1h])
    > 阈值`、磁盘 `percentage_used` 超过 80、`GPU_UTIL` 低而节点在跑任务（资源浪费）；
2.  **标签设计**：带上主机、机架、GPU 序号、任务 ID，便于聚合与定位；
3.  **采样间隔与存储**：15 秒到 1 分钟；高基数（每核每事件）指标会撑爆存储，需要控制；
4.  **与日志联动**：MCE/rasdaemon 日志（见《[rasdaemon 与 MCE
    日志](/0748_Hardware_Tools_Measurement)》）与指标对照；
5.  **长期趋势**：可用于预测性维护，见《[预测性维护](/0760_Hardware_Datacenter_Reliability)》。

## 相关文章

  - 测量方法与工具见《[观测与测量](/0748_Hardware_Tools_Measurement)》；GPU 工具见《[GPU
    开发工具](/0743_Hardware_GPU_DebugTools)》。

## Reference

  - [Intel PCM](https://github.com/intel/pcm)
  - [bpftrace Reference
    Guide](https://github.com/bpftrace/bpftrace/blob/master/docs/reference_guide.md)
  - [NVIDIA DCGM](https://developer.nvidia.com/dcgm)
  - [Prometheus
    node\_exporter](https://github.com/prometheus/node_exporter)

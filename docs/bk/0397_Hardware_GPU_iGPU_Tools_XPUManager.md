-----

| Title     | Hardware GPU iGPU Tools XPUManager                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T12:10:04Z`                               |
| Updated @ | `2026-11-29T12:10:04Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/397) |

-----

# XPU Manager

**Intel XPU Manager（`xpumanager`）** 是 Intel 为**数据中心
GPU**提供的管理与监控工具，可以在服务器上统一**发现设备、读取遥测数据、做健康检查、运行诊断、更新固件**，并提供命令行（`xpumcli`）、REST
接口和 Prometheus 指标导出，便于接入集群监控。它的定位类似 NVIDIA 的 `nvidia-smi` /
DCGM，见《[nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)》。Intel GPU
的其他工具见《[GPU
工具概览](/0153_Hardware_GPU_iGPU_Tools)》《[intel-gpu-tools](/0169_Hardware_GPU_iGPU_Tools_intelgputools)》《[intel-telemetry-tool](/0171_Hardware_GPU_iGPU_Tools_telemetry)》。

## 适用范围

| 项目      | 说明                                                                                                                   |
| ------- | -------------------------------------------------------------------------------------------------------------------- |
| 主要支持的硬件 | Intel 数据中心 GPU（如 Data Center GPU Max、Flex 系列）；对客户端 Arc 的支持程度随版本而异                                                    |
| 操作系统    | 以 Linux 服务器发行版为主                                                                                                     |
| 依赖      | Intel GPU 驱动与 **Level Zero** 运行时，其硬件信息通过 Level Zero 的 Sysman 接口获取，见《[Level Zero](/0395_Hardware_GPU_iGPU_LevelZero)》 |
| 同类工具    | 客户端、桌面调试更常用 `intel_gpu_top`（见《[intel-gpu-tools](/0169_Hardware_GPU_iGPU_Tools_intelgputools)》）                       |

表中两列：「项目」是方面，「说明」是内容。具体支持矩阵以 Intel 官方发布说明为准，**使用前先确认自己的 GPU
型号和驱动版本是否在支持列表中**。

## 架构与组件

``` mermaid
flowchart TB
    GPU["Intel GPU 硬件"] --> L0["Level Zero Sysman<br/>zes* API"]
    L0 --> D["xpumd<br/>常驻守护进程<br/>采集、存储遥测数据"]
    D --> CLI["xpumcli<br/>命令行客户端"]
    D --> REST["REST API<br/>xpum_rest 服务"]
    D --> PROM["Prometheus 导出<br/>/metrics"]
    PROM --> G["Prometheus + Grafana<br/>集群监控与告警"]
```

图中：

  - **Level Zero Sysman** 提供底层的温度、频率、功耗、显存等读取接口。
  - **`xpumd`** 是守护进程，持续采集遥测数据并缓存，供多个客户端查询。
  - **`xpumcli`** 是命令行工具，**REST API** 和 **Prometheus
    导出**提供给脚本和监控系统，最终可以用 Grafana
    绘制面板、设置告警。

## 主要功能

| 功能    | 说明                                       |
| ----- | ---------------------------------------- |
| 设备发现  | 列出系统中的 GPU、型号、驱动与固件版本                    |
| 遥测与指标 | GPU 利用率、频率、功耗、温度、显存使用和带宽、PCIe 吞吐、ECC 错误等 |
| 健康监测  | 对核心温度、功耗、显存、错误计数设置阈值，给出健康状态              |
| 诊断    | 运行不同级别的诊断测试，检查硬件和软件环境是否正常                |
| 固件管理  | 查看和更新 GPU 固件（需要谨慎，见下文）                   |
| 策略与配置 | 在支持的设备上设置功耗上限、频率范围、调度参数等                 |
| 进程统计  | 查看使用 GPU 的进程及其占用                         |

表中两列：「功能」是类别，「说明」是内容。具体可用的指标随 GPU 型号和驱动版本而不同。

## 常用命令

``` bash
xpumcli discovery                         # 列出所有设备，得到设备 ID
xpumcli discovery -d 0 -j                 # 查看设备 0 的详细信息（JSON 输出）

xpumcli dump -h                           # 查看可采集的指标 ID 与用法
xpumcli dump -d 0 -m 0,1,2 -n 5           # 采集设备 0 的指标 0、1、2，共 5 次
xpumcli stats -d 0                        # 查看设备 0 的统计摘要（最值、平均值）

xpumcli health -d 0                       # 健康状态
xpumcli diag -d 0 -l 1                    # 运行 1 级诊断（级别越高，耗时越长、检查越全）
xpumcli ps                                # 正在使用 GPU 的进程

xpumcli topology -d 0                     # 查看拓扑（与 CPU、其他 GPU 的连接）
```

  - 具体的指标编号和子命令随版本变化，**用 `xpumcli -h` 与 `xpumcli dump -h` 查看当前版本的帮助**。
  - 在脚本里使用 `-j`（JSON）输出便于解析。

## 与监控系统集成

``` bash
# 启动 Prometheus 指标导出（示例，具体包名与参数见官方文档）
xpumd &                       # 守护进程
# 然后由随包提供的 Prometheus exporter 暴露 /metrics，如 http://host:<端口>/metrics，端口以随包文档为准
```

典型的数据流：**GPU → xpumd → Prometheus exporter → Prometheus 抓取 → Grafana
展示和告警**。常见监控项：

| 监控项          | 告警思路                                                               |
| ------------ | ------------------------------------------------------------------ |
| 核心 / 显存温度    | 超过阈值（如 90 ℃ 附近）告警，可能散热异常或即将降频                                      |
| 功耗           | 持续接近功耗上限，说明受功耗墙限制，见《[主频 睿频与功耗](/0358_Hardware_CPU_Frequency)》的类似概念 |
| GPU 利用率与显存使用 | 长期过低说明资源浪费，过高可能需要扩容，参考《[显存与带宽](/0391_Hardware_GPU_Memory)》         |
| PCIe 吞吐与链路   | 吞吐异常低、链路降速，见《[PCIe 基础](/0342_Hardware_PCIe)》                       |
| ECC 错误计数     | 持续增长表示显存硬件问题，需要更换                                                  |

表中两列：「监控项」是指标，「告警思路」是判断方法。

## 固件更新的注意事项

固件更新**风险较高**：

  - 更新过程**不能断电或中断**，否则可能使设备无法使用。
  - 要使用**与设备型号完全匹配**的固件，并先在测试环境验证。
  - 建议在维护窗口内进行，更新后重启并用 `xpumcli discovery` 检查固件版本，用 `xpumcli diag`
    做一次诊断。

## 与其他监控工具的对比

| 工具                     | 定位                                                                                         |
| ---------------------- | ------------------------------------------------------------------------------------------ |
| `intel_gpu_top`        | 单机交互式观察 GPU 引擎利用率，适合开发调试，见《[intel-gpu-tools](/0169_Hardware_GPU_iGPU_Tools_intelgputools)》 |
| `intel-telemetry-tool` | 评估 CPU/GPU 计算能力的工具包，见《[intel-telemetry-tool](/0171_Hardware_GPU_iGPU_Tools_telemetry)》     |
| **XPU Manager**        | **服务器级**：多卡管理、健康、诊断、固件、与监控平台集成                                                             |
| `nvidia-smi` / DCGM    | NVIDIA GPU 的对应工具                                                                           |

表中两列：「工具」是名称，「定位」是适用场景。

## 安装与排查

| 问题                       | 排查方向                                                                                                  |
| ------------------------ | ----------------------------------------------------------------------------------------------------- |
| `xpumcli discovery` 没有设备 | 驱动与 Level Zero 是否正常（`sycl-ls`、`ls /dev/dri`），设备节点权限，见《[Intel GPU 问题](/0154_Hardware_GPU_iGPU_Issues)》 |
| 守护进程没启动                  | 查看 `systemctl status xpumd`、日志                                                                        |
| 某些指标显示 N/A               | 该型号不支持这个指标，或驱动版本较旧                                                                                    |
| 无法更新固件                   | 权限、固件文件与设备型号不匹配                                                                                       |

表中两列：「问题」是现象，「排查方向」是检查项。

## Reference

  - [Intel XPU Manager - GitHub](https://github.com/intel/xpumanager)
  - [Level Zero Sysman
    API](https://oneapi-src.github.io/level-zero-spec/level-zero/latest/sysman/PROG.html)
  - [Intel Data Center GPU Max Series -
    Intel](https://www.intel.com/content/www/us/en/products/details/discrete-gpus/data-center-gpu/max-series.html)
  - [Prometheus](https://prometheus.io/)

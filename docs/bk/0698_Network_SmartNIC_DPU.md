-----

| Title     | Network SmartNIC DPU                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T15:06:03Z`                               |
| Updated @ | `2026-12-01T15:06:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/698) |

-----

# SmartNIC 与 DPU

随着网络速率跨入 100G / 200G / 400G，CPU
不仅要运行业务，还要处理**虚拟交换、加密、防火墙、存储协议、压缩**等基础设施任务，开销占到总算力的
20–30%。\*\*SmartNIC（智能网卡）\*\*与 **DPU**（Data Processing
Unit，数据处理单元）把这些基础设施工作从主机 CPU
**卸载**到网卡上的专用硬件，使 CPU 专注于业务。前置知识见 [SR-IOV
与虚拟网卡](https://junxnone.github.io/xwiki/#/0695_Network_SRIOV)、[TSO
GSO GRO](https://junxnone.github.io/xwiki/#/0694_Network_TSO_GSO_GRO)。

## 从普通网卡到 DPU 的演进

``` mermaid
flowchart LR
    A["普通 NIC<br/>基本收发 + 校验和 / TSO / RSS"] --> B["卸载型 SmartNIC<br/>固定功能硬件：流表匹配、隧道、IPsec、TLS"]
    B --> C["可编程 SmartNIC<br/>FPGA / P4 / eBPF 可编程数据面"]
    C --> D["DPU / IPU<br/>多核 ARM + 硬件加速 + 独立 OS，网卡上跑完整的基础设施软件"]
```

图中：功能从固定到可编程再到独立的"网卡上的计算机"逐级增强。DPU 自带 CPU 核（常为 ARM）、内存、加速引擎，能运行 Linux
与完整的网络 / 存储 / 安全服务，并与主机隔离。

| 类型                                      | 特点                                                              | 代表                                                                                                                                      |
| --------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| **普通 NIC**                              | 校验和、TSO / LRO、RSS、VLAN 卸载、SR-IOV                                | Intel X710、Mellanox ConnectX 基础功能                                                                                                       |
| **卸载型 SmartNIC（fixed-function / ASIC）** | 内置硬件流表（eSwitch）、VXLAN / Geneve / NVGRE 封装卸载、IPsec / TLS 卸载、RDMA | NVIDIA ConnectX-6/7、Intel E810                                                                                                          |
| **FPGA SmartNIC**                       | 可重构逻辑，低延迟、可定制协议（金融、交易、安全）                                       | Xilinx / AMD Alveo、Intel FPGA PAC                                                                                                       |
| **可编程 NIC（P4 / NPU）**                   | 用 P4 或微码编程包处理管线                                                 | Netronome Agilio、AMD Pensando                                                                                                           |
| **DPU / IPU**                           | SoC：多核 ARM + 加速器 + 网卡，运行完整 OS，做**基础设施隔离**                       | **NVIDIA BlueField**（2 / 3）、**Intel IPU（Mount Evans / E2000）**、**AMD Pensando DSC**、Marvell OCTEON、**阿里 CIPU / 神龙**、**AWS Nitro**（早期代表） |

表中三列：类型、特点、代表。

## DPU 的组成与定位

典型 DPU（以 BlueField 为例）包含：

  - 高速网络接口（2×100G–2×400G）与**硬件交换 / 流表引擎（eSwitch）**；
  - **ARM 多核 CPU**（8–16 核）+ DDR 内存，运行独立的 Linux；
  - **加速引擎**：加密（AES-GCM、IPsec、TLS）、压缩、正则匹配（DPI）、存储（NVMe-oF、erasure
    coding）、RDMA；
  - **PCIe 接口**到主机，同时对主机呈现成 NIC（SR-IOV VF）、NVMe 设备（NVMe 仿真）、virtio 设备；
  - **独立管理平面**（带外 BMC 与 OOB 网络）。

关键思想：**把基础设施（网络、存储、安全、管理）从主机移到 DPU**：

  - **隔离**：租户应用与云基础设施软件分离，租户即使拿到主机 root 也无法篡改网络策略与安全服务（"零信任主机"）；
  - **卸载**：主机 CPU 释放出来全部卖给租户 / 运行业务；
  - **统一**：裸金属服务器也能获得与虚拟机一样的虚拟网络、云盘、安全组；
  - 典型案例：**AWS Nitro** 把虚拟交换、EBS 存储、加密、监控都放到 Nitro 卡，主机 hypervisor 极薄。

## 卸载什么

| 领域           | 可卸载的功能                                                                                                    |
| ------------ | --------------------------------------------------------------------------------------------------------- |
| **虚拟网络**     | OVS / vSwitch 数据面（流表）、VXLAN / Geneve 封装、安全组 / ACL、有状态防火墙与连接跟踪、负载均衡、NAT、QoS 限速                             |
| **加密**       | IPsec / MACsec / TLS（kTLS 卸载）、存储数据加密                                                                      |
| **存储**       | **NVMe-oF**（RDMA / TCP）发起端 / 目标端卸载、NVMe 设备仿真、压缩、去重、EC 纠删码                                                 |
| **RDMA**     | RoCE v2、GPUDirect RDMA（GPU 与网卡直接 DMA）                                                                     |
| **可观测**      | 流量镜像、INT / telemetry、sFlow / IPFIX 采样，见 [网络遥测](https://junxnone.github.io/xwiki/#/0707_Network_Telemetry) |
| **安全**       | DDoS 缓解、深度包检测、微分段                                                                                         |
| **时间同步**     | 硬件时间戳、PTP、见 [PTP 与精确时钟](https://junxnone.github.io/xwiki/#/0706_Network_PTP)                              |
| **容器 / K8s** | CNI 数据面卸载（Cilium eBPF offload）、service 负载均衡卸载                                                             |

表中两列：领域、可卸载的功能。

## OVS 硬件卸载示例（switchdev + TC flower）

``` bash
# 1. 网卡进入 switchdev 模式（每个 VF 在宿主机上出现一个"代表端口"representor）
sudo devlink dev eswitch set pci/0000:03:00.0 mode switchdev
ip link show | grep -E "enp3s0f0_[0-9]+"                 # VF representor
# 2. 开启 TC 硬件卸载
sudo ethtool -K enp3s0f0 hw-tc-offload on
# 3. OVS 启用硬件卸载
sudo ovs-vsctl set Open_vSwitch . other_config:hw-offload=true && sudo systemctl restart openvswitch-switch
# 4. 查看哪些流量已被卸载到硬件（首包走软件慢速路径建流，后续包全部在网卡硬件转发）
sudo ovs-appctl dpctl/dump-flows type=offloaded
sudo tc -s filter show dev enp3s0f0_0 ingress | grep -E "in_hw|not_in_hw"
```

原理：**首包（miss）**上送软件（OVS /
内核）做策略决策并建立流表项，后续同一流的包由**网卡硬件流表**直接匹配并执行动作（修改头、封装、转发），**不再经过主机
CPU**。

## 编程模型

| 框架 / 语言                                                  | 说明                                                                                                            |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| **DOCA**（NVIDIA）                                         | BlueField 的 SDK：流（DOCA Flow）、DPI、加密、压缩、RDMA、Telemetry 等库                                                      |
| **P4**（P4Runtime）                                        | 可编程数据面语言，用于 NPU / 可编程交换机 / SmartNIC（Pensando、Netronome、Intel IPU 的 P4 管线）                                     |
| **eBPF / XDP offload**                                   | 把 XDP 程序卸载到网卡执行（Netronome nfp 支持），见 [eBPF 与 XDP 网络](https://junxnone.github.io/xwiki/#/0674_Network_eBPF_XDP) |
| **DPDK**（运行在 DPU 的 ARM 上，或用 `rte_flow` 下发卸载规则）           | 见 [DPDK](https://junxnone.github.io/xwiki/#/0696_Network_DPDK)                                                |
| **OPI（Open Programmable Infrastructure）**、**SONiC-DASH** | 开放的 DPU API / 北向接口标准化工作                                                                                       |
| **FPGA HLS / Verilog / Vitis**                           | 自定义逻辑，开发门槛高                                                                                                   |

表中两列：框架 / 语言、说明。

## 选型与考虑

  - **是否真的需要**：先榨干主机优化（RSS、offload、XDP、OVS-DPDK）；DPU
    对**大规模云、裸金属、存储密集（NVMe-oF）、AI
    集群（RDMA）、高安全隔离**场景价值最大；
  - **成本与复杂度**：硬件昂贵，需要额外的软件栈（DPU OS、驱动、DOCA）、运维体系、固件升级、监控；
  - **生态锁定**：不同厂商的 SDK 与卸载接口不统一，向开放标准（OPI、DPDK rte\_flow、switchdev /
    TC）靠拢可降低锁定；
  - **功能覆盖**：硬件流表容量有限（几十万–几百万条）、不支持的动作会**回退到软件**，性能陡降，需要容量与规则规划；
  - **可观测与调试**：数据面在网卡里，传统的 `tcpdump`、`conntrack` 看不到卸载后的流量，需要厂商工具与
    representor 端口镜像；
  - **故障域**：DPU 也会故障 / 需要升级，要设计冗余与热升级；
  - **功耗与散热**：DPU 功耗 75–150 W。

## 与相关技术的关系

| 技术               | 关系                                                                                                                |
| ---------------- | ----------------------------------------------------------------------------------------------------------------- |
| SR-IOV           | DPU 通过 VF / SF（Sub-Function，更轻量）把虚拟设备呈现给主机                                                                        |
| virtio / vDPA    | DPU 可硬件实现 virtio 设备，兼得性能与可迁移，见 [SR-IOV 与虚拟网卡](https://junxnone.github.io/xwiki/#/0695_Network_SRIOV)              |
| RDMA / RoCE      | 用于存储与 AI 训练的低延迟高吞吐传输，DPU 提供拥塞控制与卸载                                                                                |
| NVMe-oF          | DPU 卸载存储协议，使远端盘像本地 NVMe                                                                                           |
| 数据中心网络           | 与 Clos 拓扑、ECMP、PFC / ECN 配合，见 [Fat-Tree 与 Clos 拓扑](https://junxnone.github.io/xwiki/#/0699_Network_Fat_Tree_Clos) |
| 可编程交换机（Tofino 等） | 网络内计算；DPU 在端侧，交换机在网络核心                                                                                            |

## 在 Linux 上查看

``` bash
lspci | grep -i -E "mellanox|nvidia|bluefield|pensando|intel.*e810"
ethtool -i enp3s0f0                         # 驱动：mlx5_core、ice、ionic 等，固件版本
ethtool -k enp3s0f0 | grep -E "hw-tc-offload|tls|esp|rx-udp_tunnel"
devlink dev info; devlink dev eswitch show pci/0000:03:00.0
mlxconfig -d /dev/mst/mt41692_pciconf0 q    # NVIDIA 固件配置工具（MFT）
# 访问 BlueField 上的 ARM Linux：通过 rshim 虚拟串口 / 网口：ssh ubuntu@192.168.100.2
sudo systemctl status rshim
```

## 常见问题

1.  **流量没被卸载**：规则含不支持的匹配 / 动作、表容量满、驱动 / 固件版本不匹配；`in_hw` / `not_in_hw`
    标志排查；
2.  **卸载后抓不到包**：数据面在网卡里，需在 representor 上镜像（`tc mirred`）或使用网卡自带的抓包工具；
3.  **连接跟踪卸载**（CT offload）延迟：长流才划算，短连接首包仍走软件；
4.  **固件升级**：需要重启 / 重置，规划维护窗口；
5.  **主机与 DPU 之间的信任**：DPU 管理接口要与租户网络隔离。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「11
高性能与数据中心网络」章节。

## 相关文章

  - [SR-IOV
    与虚拟网卡](https://junxnone.github.io/xwiki/#/0695_Network_SRIOV)
  - [DPDK](https://junxnone.github.io/xwiki/#/0696_Network_DPDK)
  - [云网络 VPC 与
    SDN](https://junxnone.github.io/xwiki/#/0703_Network_Cloud_VPC_SDN)

## Reference

  - [NVIDIA BlueField
    DPU](https://www.nvidia.com/en-us/networking/products/data-processing-unit/)
  - [AWS Nitro System](https://aws.amazon.com/ec2/nitro/)
  - [Open Programmable Infrastructure (OPI)](https://opiproject.org/)
  - [Linux switchdev
    documentation](https://www.kernel.org/doc/html/latest/networking/switchdev.html)
  - [P4.org](https://p4.org/)

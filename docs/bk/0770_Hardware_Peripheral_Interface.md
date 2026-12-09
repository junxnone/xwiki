-----

| Title     | Hardware Peripheral Interface                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:53:10Z`                               |
| Updated @ | `2026-12-09T11:00:29Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/770) |

-----

# 外设接口：USB SATA SAS 显示接口与无线

CPU 与内存之外，系统通过各类**外设接口**连接存储、显示和无线设备。本文讲 USB 与 Thunderbolt、SATA 与
SAS、HDMI 与 DisplayPort、WiFi
与蓝牙的要点。总线基础见《[系统分层](/0717_Hardware_System_Layers)》，存储介质见《[存储高级](/0734_Hardware_Storage_Advanced)》。

## USB 与 Thunderbolt

| 标准                           | 名义速率                        | 备注                                           |
| ---------------------------- | --------------------------- | -------------------------------------------- |
| USB 2.0                      | 480 Mbps                    | 半双工，键鼠与低速设备                                  |
| USB 3.2 Gen1 / Gen2 / Gen2x2 | 5 / 10 / 20 Gbps            | 命名混乱，Gen1 即原 USB 3.0                         |
| USB4                         | 20 / 40 Gbps（v2 到 80 Gbps）  | 基于 Thunderbolt 3 协议，隧道化 PCIe、DisplayPort、USB |
| Thunderbolt 3/4/5            | 40 Gbps（TB5 到 80，Boost 120） | 通过 Type-C 接口，PCIe 隧道，Thunderbolt 4 规定最低能力    |

表中三列：「标准」「名义速率」「备注」。**要点**：Type-C 只是**接口形态**，速率与功能由协议决定；**USB PD** 供电最高
240 W（EPR）；**实际吞吐低于名义值**（编码与协议开销，如 USB 3.2 Gen2 约 1.0 GB/s 量级）；外置显卡盒与
NVMe 盒走 PCIe 隧道，延迟与带宽低于直连；**DMA 攻击**风险（Thunderbolt 的 PCIe 访问）靠 **IOMMU**
与 Kernel DMA Protection 缓解。

## SATA 与 SAS

| 项    | SATA               | SAS                        |
| ---- | ------------------ | -------------------------- |
| 速率   | 6 Gbps（约 550 MB/s） | 12 Gbps，SAS-4 为 22.5 Gbps  |
| 拓扑   | 点对点，端口倍增器          | **Expander** 扩展，多路径，可连数百设备 |
| 双端口  | 否                  | **是**（企业盘），支持多路径冗余         |
| 队列   | NCQ 32             | 更深，企业级 QoS                 |
| 主要场景 | 桌面、低成本存储           | 企业存储阵列与 JBOD               |

表中三列：「项」「SATA」「SAS」。**HBA 与 RAID 卡**：HBA 做直通（IT 模式），RAID 卡做硬件 RAID；SAS
控制器兼容 SATA 盘，反过来不行。**趋势**：NVMe 在性能上全面超过 SATA/SAS，**SATA
保留在大容量低成本场景**，大容量 HDD 阵列仍用
SAS。见《[存储运维](/0735_Hardware_Storage_Operations)》。

## 显示接口 HDMI 与 DisplayPort

| 接口                    | 版本与带宽                                     | 典型能力                                   |
| --------------------- | ----------------------------------------- | -------------------------------------- |
| **HDMI**              | 2.0 为 18 Gbps，**2.1 为 48 Gbps**           | 4K120、8K60（含压缩 DSC），电视生态，带 ARC/eARC 音频 |
| **DisplayPort**       | 1.4 为 32.4 Gbps，**2.1 为 80 Gbps（UHBR20）** | 高刷新率、多显示器（MST 菊花链）、自适应同步               |
| **USB-C DP Alt Mode** | 借用 Type-C 通道                              | 笔记本一线通                                 |

表中三列：「接口」「版本与带宽」「典型能力」。**带宽估算**：未压缩视频需要 $W \\times H \\times f \\times
b$（宽、高、刷新率、每像素位数）加消隐开销；\*\*DSC（显示流压缩）\*\*用约 3:1
的视觉无损压缩让高分辨率通过较低带宽。**可变刷新**：G-Sync、FreeSync/Adaptive-Sync
减少撕裂。**HDR 与色深**也占带宽；**HDCP** 版权保护可能引起兼容问题；线缆质量决定能否跑满。

## 无线 WiFi 与蓝牙

| 技术                   | 频段与速率                      | 说明                                      |
| -------------------- | -------------------------- | --------------------------------------- |
| **WiFi 5（802.11ac）** | 5 GHz，数百 Mbps 到 Gbps       | MU-MIMO 下行                              |
| **WiFi 6/6E（ax）**    | 2.4/5/6 GHz，OFDMA          | 密集场景效率提升，6E 增加 6 GHz                    |
| **WiFi 7（be）**       | 最高 320 MHz 信道，4096-QAM，MLO | 多链路并用，降低延迟                              |
| **蓝牙 Classic / LE**  | 2.4 GHz                    | **LE** 低功耗、Auracast 广播音频；Classic 用于传统音频 |

表中三列：「技术」「频段与速率」「说明」。**要点**：理论速率远高于实测（共享介质、距离、干扰）；2.4 GHz 拥挤，蓝牙与 WiFi
**共存**需要调度；功耗与 **省电模式**（TWT）；无线网卡多为 **M.2 或 CNVi（集成）** 模块；安全用
**WPA3**。网络栈见《[网络栈](/0752_Hardware_Network_Stack)》。

## 相关文章

  - 笔记本与移动形态见《[移动平台](/0771_Hardware_Mobile_Platform)》；驱动模型见《[操作系统驱动](/0772_Hardware_OS_Driver)》。

## Reference

  - [USB-IF](https://www.usb.org/)
  - [VESA DisplayPort](https://vesa.org/)；[HDMI
    Forum](https://www.hdmi.org/)
  - IEEE 802.11 标准系列

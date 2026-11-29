-----

| Title     | Hardware Board Chipset                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:15:19Z`                               |
| Updated @ | `2026-11-29T11:15:19Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/341) |

-----

# 主板 芯片组与总线

主板是把 CPU、内存、显卡、存储和各类外设连在一起的"交通枢纽"，**芯片组（Chipset）负责把 CPU
的有限接口扩展成大量外设接口，总线（Bus）则是它们之间传输数据的通道**。

## 芯片组的演进：从北桥南桥到 PCH

早期主板有两颗芯片：**北桥**连接高速设备（CPU、内存、显卡），**南桥**连接低速设备（硬盘、USB、声卡、网卡）。随着内存控制器、PCIe
控制器被集成进 CPU，北桥被取消，只剩下一颗被称为 **PCH（Platform Controller Hub，平台控制器中枢）**
的芯片，Intel 平台沿用至今。

``` mermaid
flowchart TB
    subgraph 早期["早期：北桥 + 南桥"]
        C1[CPU] <-->|FSB 前端总线| NB[北桥]
        NB <--> M1[(内存)]
        NB <--> G1[显卡 AGP/PCIe]
        NB <-->|内部互联| SB[南桥]
        SB <--> S1[SATA / USB / 声卡 / 网卡]
    end
    subgraph 现代["现代：CPU 集成 + PCH"]
        C2[CPU<br/>内存控制器 + PCIe 控制器] <--> M2[(内存 DDR)]
        C2 <-->|PCIe x16| G2[显卡]
        C2 <-->|PCIe x4| N2[NVMe SSD]
        C2 <-->|DMI| P[PCH 芯片组]
        P <--> S2[SATA / USB / 网卡 / 声卡 / 更多 PCIe 通道]
    end
```

图中：

  - 上半部分是**早期结构**：CPU 通过前端总线（FSB）只连接北桥，内存和显卡都挂在北桥上，南桥通过北桥与 CPU 通信。
  - 下半部分是**现代结构**：内存控制器和一部分 PCIe 通道直接集成在 CPU 内，显卡和主 NVMe SSD 直接连
    CPU，延迟更低。
  - **DMI**（Direct Media Interface）是 CPU 与 PCH 之间的专用链路，本质上是一组 PCIe
    通道；PCH 下游所有设备共享这条链路的带宽。
  - 阅读重点：越靠近 CPU 的设备带宽越高、延迟越低；挂在 PCH 下的设备共享 DMI 带宽。

## 常见总线与接口

| 总线 / 接口     | 作用                  | 连接位置            | 特点                                                |
| ----------- | ------------------- | --------------- | ------------------------------------------------- |
| DDR 内存总线    | CPU 访问内存            | CPU 直连          | 带宽最高，通道数决定内存带宽                                    |
| PCIe        | 显卡、NVMe、网卡、加速卡      | CPU 直连或 PCH     | 点对点串行，按 lane 扩展，见《[PCIe 基础](/0342_Hardware_PCIe)》 |
| DMI         | CPU ↔ PCH           | CPU 与 PCH 之间    | 本质是 PCIe，所有 PCH 设备共享                              |
| SATA        | 机械硬盘、SATA SSD       | PCH             | 速率上限约 600 MB/s（SATA III）                          |
| USB         | 外设、存储、供电            | PCH（部分由 CPU 提供） | 热插拔，多代速率                                          |
| SPI         | 连接 BIOS 闪存          | PCH             | 低速，存放固件                                           |
| LPC / eSPI  | 连接 EC、Super I/O、TPM | PCH             | 低速管理类设备                                           |
| I²C / SMBus | 传感器、内存 SPD、电源管理     | PCH / EC        | 低速，用于读取硬件信息                                       |

表中各列：「总线/接口」是名称；「作用」说明传输对象；「连接位置」指它在 CPU 还是 PCH
一侧；「特点」概括速率和用途。可以看出**高速、对延迟敏感的设备靠近
CPU，低速管理类设备挂在 PCH 或 EC 上**。

## DMI 带宽与 PCH 下游设备

PCH 下游的 SATA、USB、网卡、额外的 NVMe 插槽共用 CPU 与 PCH 之间的 DMI 链路，因此其总吞吐受 DMI
限制。DMI 本质上是 PCIe，带宽可以按 PCIe 的方式估算：

$$ B\_{\\text{DMI}} = N\_{\\text{lane}} \\times R \\times \\eta \\div 8
$$

其中：

  - $B\_{\\text{DMI}}$：单方向理论带宽，单位 GB/s
  - $N\_{\\text{lane}}$：链路的 lane 数（DMI 3.0 为 4 条，DMI 4.0 常见为 8 条）
  - $R$：每条 lane 的传输速率，单位 GT/s（DMI 3.0 为 8 GT/s，DMI 4.0 为 16 GT/s）
  - $\\eta$：编码效率，PCIe 3.0/4.0 采用 128b/130b 编码，$\\eta = 128/130 \\approx
    0.985$
  - 除以 8：把 bit 换算成 byte

代入得到：DMI 3.0 x4 约为 $4 \\times 8 \\times 0.985 \\div 8 \\approx 3.94$
GB/s，DMI 4.0 x8 约为 $8 \\times 16 \\times 0.985 \\div 8 \\approx 15.8$
GB/s（单方向理论值）。因此在 PCH 上同时跑多块 NVMe SSD 和高速 USB 设备时，总带宽会被 DMI 限制。

## 芯片组决定了什么

选择芯片组主要影响这些能力：

  - **PCIe 通道数量与代际**：PCH 提供的额外 PCIe 通道数、支持 Gen3/Gen4/Gen5。
  - **存储接口**：SATA 口数量、是否支持 RAID、NVMe RAID（如 Intel VMD /
    RST，见《[VMD](/0319_X_BIOS_VMD)》）。
  - **USB 与网络**：USB 3.x/4 接口数量，内置以太网或 Wi-Fi 的 MAC。
  - **超频能力**：例如 Intel 的 Z 系列支持 CPU/内存超频，B/H 系列受限。
  - **CPU 兼容性**：芯片组决定主板插座与可用的 CPU 代际。

## 在系统中查看

Linux
下可以用下面的命令查看主板、芯片组和总线拓扑（命令介绍见《[硬件信息](https://junxnone.github.io/linux/#/0068_Tools_OS_HardwareInfo)》）：

``` bash
sudo dmidecode -t baseboard   # 主板厂商、型号
lspci -tv                      # PCI/PCIe 设备的树形拓扑
lspci -vv -s <BDF>            # 某个设备的详细信息和链路速率
```

其中 `lspci -tv` 的树形输出可以直观看出哪些设备挂在 CPU 的根端口下，哪些挂在 PCH 下。

## Reference

  - [Platform Controller Hub -
    Wikipedia](https://en.wikipedia.org/wiki/Platform_Controller_Hub)
  - [Direct Media Interface -
    Wikipedia](https://en.wikipedia.org/wiki/Direct_Media_Interface)
  - [Northbridge (computing) -
    Wikipedia](https://en.wikipedia.org/wiki/Northbridge_\(computing\))

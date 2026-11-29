-----

| Title     | Hardware Board Interconnect                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T15:32:44Z`                               |
| Updated @ | `2026-11-29T15:41:57Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/444) |

-----

# 板级互连

一块主板（或一个 SoC）上的 CPU、内存、GPU、存储、网卡和各类传感器芯片，靠**多层次的总线与互连**连接起来：**高速的
PCIe/UPI/Infinity Fabric 承载数据，低速的 I2C/SMBus/SPI/UART
承载管理与配置**。理解这些互连能帮助判断带宽瓶颈、排查设备不识别或降速问题。本文覆盖
PCIe（拓扑、代际、带宽计算）、CPU
间互连，以及低速管理总线。供电与温度见《[板级供电](/0425_Hardware_Board_Power)》和《[板级散热](/0426_Hardware_Board_Thermal)》，网络见《[网卡
NIC](/0442_Hardware_Network_NIC)》。

## 整体拓扑

``` mermaid
flowchart TB
    CPU["CPU (Root Complex)"] -->|DDR| MEM["内存"]
    CPU -->|PCIe x16| GPU["GPU"]
    CPU -->|PCIe x4| NVME["NVMe SSD"]
    CPU -->|PCIe x16| NIC["网卡"]
    CPU -->|DMI / 芯片组链路| PCH["芯片组 PCH"]
    PCH -->|SATA| SATA["SATA 设备"]
    PCH -->|USB| USB["USB 设备"]
    PCH -->|eSPI / SPI| BIOS["EC / SPI Flash (BIOS)"]
    PCH -->|SMBus / I2C| SENS["传感器 / SPD / VRM"]
    CPU <-->|UPI / Infinity Fabric| CPU2["CPU 2（多路）"]
```

图中：

  - CPU 内集成 **PCIe 根复合体（Root Complex）**，直连 GPU、NVMe、网卡等高带宽设备（直连 CPU
    的通道延迟最低）；
  - **芯片组（PCH）** 通过 DMI（本质是 PCIe 链路）连接 CPU，下挂 SATA、USB
    和低速接口，**这条链路是共享的，是潜在瓶颈**；
  - 多路服务器中 CPU 之间用 **UPI（Intel）/ Infinity Fabric（AMD）** 互连，访问对端内存会带来
    NUMA 效应，见《[NUMA](/0158_Hardware_NUMA)》；
  - 低速总线（SMBus/I2C/SPI）用于读取传感器、内存 SPD、固件存储。

## PCIe

PCIe
的基础介绍见《[PCIe](/0342_Hardware_PCIe)》，芯片组与平台见《[芯片组](/0341_Hardware_Board_Chipset)》，本节侧重带宽计算与排查。

### 基本概念

  - **点对点串行链路**，由 **Lane（通道）** 组成，一个 Lane 含一对发送和一对接收差分信号，**全双工**；
  - 链路宽度 **x1/x4/x8/x16** 表示 Lane 数；
  - 设备通过 **BAR（基地址寄存器）** 把寄存器/显存映射到 CPU 地址空间，见《[Resizable
    BAR](/0313_Hardware_GPU_iGPU_ResizableBAR)》；
  - 链路会在训练时**协商**成双方都支持的最高代际和宽度（可能降速）。

### 代际与带宽

| 代际       | 每 Lane 速率 | 编码          | x16 单向带宽（约） |
| -------- | --------- | ----------- | ----------- |
| PCIe 3.0 | 8 GT/s    | 128b/130b   | 15.8 GB/s   |
| PCIe 4.0 | 16 GT/s   | 128b/130b   | 31.5 GB/s   |
| PCIe 5.0 | 32 GT/s   | 128b/130b   | 63 GB/s     |
| PCIe 6.0 | 64 GT/s   | PAM4 + FLIT | 约 121 GB/s  |

表中四列：「每 Lane 速率」单位 GT/s（每秒传输次数）；「编码」是线路编码，决定有效比例；「x16
单向带宽」是理论值，实际受协议开销影响，通常只能达到 80–90%。

带宽可按下式估算（3.0–5.0 代）：

$$ B = \\frac{T \\cdot \\eta \\cdot n}{8} $$

其中：

  - $B$：单向有效带宽，单位 GB/s；
  - $T$：每 Lane 传输速率，单位 GT/s（如 Gen4 为 16）；
  - $\\eta$：编码效率，128b/130b 时为 $128/130\\approx 0.985$；
  - $n$：Lane 数（如 16）；
  - 除以 8：把 bit 换算成字节。

例：Gen4 x16：$16\\times 0.985\\times 16/8\\approx 31.5$ GB/s。

### 常见问题：降速与降宽

设备实际协商结果可以用下面命令确认：

``` bash
lspci -tv                        # PCIe 树形拓扑
sudo lspci -vv -s <BDF> | grep -E "LnkCap|LnkSta"
```

  - `LnkCap` 是设备能力，`LnkSta` 是**当前实际**速率与宽度；
  - 若 `LnkSta` 低于 `LnkCap`（如 Gen4 x16 变成 Gen3 x8）：常见原因有**插槽/CPU
    通道分配（与其他设备共享 Lane）**、**转接线或转接卡信号质量**、BIOS
    设置、**空闲时的省电降速（ASPM，属正常）**；
  - 一块板上的 PCIe 通道总数有限（取决于 CPU），多块 x16 设备可能被自动分成 x8/x8；
  - **AER 错误**（Advanced Error Reporting）可在 `dmesg`
    中看到，往往指向线缆/插槽/信号问题，见《[硬件问题排查](/0423_Hardware_Practice_Troubleshooting)》。

### 拓扑对多设备通信的影响

多 GPU、GPU + 网卡的点对点（P2P）通信是否经过 CPU 根复合体、是否跨 CPU 插槽，会显著影响带宽。可用 `nvidia-smi
topo -m` 查看关系（`PIX` 同一 PCIe 交换机、`PHB` 经过主机桥、`SYS` 跨
NUMA/插槽）；**距离越远带宽越低、延迟越高**。数据中心 GPU
间更高速的互连见《[GPU 互连](/0421_Hardware_GPU_Interconnect)》。

## CPU 间与片内互连

| 互连                               | 厂商    | 作用                                                             |
| -------------------------------- | ----- | -------------------------------------------------------------- |
| **UPI（Ultra Path Interconnect）** | Intel | 多路 CPU 间的缓存一致性互连                                               |
| **Infinity Fabric**              | AMD   | CPU 内 CCD 之间、CPU 与 CPU 之间的互连                                   |
| **CXL**                          | 行业联盟  | 基于 PCIe 物理层，提供缓存一致的设备与内存扩展，见《[CXL](/0422_Hardware_Memory_CXL)》 |
| **环形 / 网格（Ring/Mesh）总线**         | Intel | 核心、LLC、内存控制器在片内的互连，影响 LLC 延迟                                   |

表中三列：「互连」名称，「厂商」，「作用」。

## 低速管理总线

| 总线        | 特点                                 | 典型用途                       |
| --------- | ---------------------------------- | -------------------------- |
| **I2C**   | 2 线（SDA/SCL），多主多从，100 kHz–1 MHz 量级 | 传感器、EEPROM、风扇控制器           |
| **SMBus** | I2C 的子集，规定了超时与协议                   | **内存 SPD**、电池、温度传感器、BMC 通信 |
| **I3C**   | I2C 的改进版，更快，支持带内中断                 | 新一代传感器、内存模组管理              |
| **SPI**   | 4 线，全双工，速度较高                       | **BIOS/固件 Flash**、小型显示屏    |
| **eSPI**  | SPI 的增强版，取代 LPC                    | CPU/芯片组与 EC/BMC 通信         |
| **UART**  | 异步串口                               | 调试串口控制台、BMC 串口             |
| **JTAG**  | 调试与边界扫描                            | 芯片调试与固件烧写                  |

表中三列：「总线」，「特点」，「典型用途」。

Linux 下可以用下面工具查看：

``` bash
sudo i2cdetect -l              # 列出 I2C 总线
sudo i2cdetect -y 1            # 扫描总线 1 上的设备地址
sudo decode-dimms              # 读取内存 SPD 信息（需 i2c-tools、eeprom 模块）
sensors                        # 通过 hwmon 读传感器（见监测章节）
```

**写入 I2C 寄存器要极度谨慎**，错误的写入可能让 VRM、风扇控制器或内存 SPD 失效。

## 小结

  - **高速数据走 PCIe/UPI/IF，低速管理走 I2C/SMBus/SPI**；
  - PCIe 带宽 = 速率 × 编码效率 × Lane 数 ÷ 8，**降速降宽**是常见的性能问题，对比 `LnkCap` 与
    `LnkSta`；
  - 设备**距离 CPU/互相之间的拓扑**决定 P2P 与网络通信效率；
  - 固件与启动相关的 SPI/eSPI 见《[启动流程](/0424_Hardware_Boot)》。

## Reference

  - [PCI-SIG 规范](https://pcisig.com/specifications)
  - [Linux kernel: I2C
    文档](https://www.kernel.org/doc/html/latest/i2c/index.html)

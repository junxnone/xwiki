-----

| Title     | Network SRIOV                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T15:05:53Z`                               |
| Updated @ | `2026-12-01T15:05:53Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/695) |

-----

# SR-IOV 与虚拟网卡

虚拟化环境里，虚拟机的网络性能直接取决于**虚拟网卡**的实现方式。纯软件模拟的网卡（如 e1000）CPU 开销极大；半虚拟化
**virtio** 好很多；而 **SR-IOV**
让物理网卡直接"切分"给虚拟机，几乎达到裸机性能。本文梳理虚拟网卡的几种方式及取舍。容器侧的虚拟设备见
[网桥 bridge 与
veth](https://junxnone.github.io/xwiki/#/0653_Network_Bridge_Veth)。

## 虚拟化网络的几种方式

``` mermaid
flowchart TB
    subgraph E[1 全模拟 e1000 / rtl8139]
      V1[客户机驱动] --> H1[QEMU 模拟设备] --> S1[宿主机网络栈]
    end
    subgraph P[2 半虚拟化 virtio-net + vhost]
      V2[客户机 virtio 驱动] --> R2[共享 vring 队列] --> VH[vhost-net 内核线程 / vhost-user] --> S2[宿主机 bridge / OVS]
    end
    subgraph D[3 硬件直通 / SR-IOV]
      V3[客户机 VF 驱动] --> VF[网卡虚拟功能 VF] --> HW[物理网卡硬件交换]
    end
```

图中：全模拟由 QEMU
软件模拟真实网卡，每次寄存器访问都陷入虚拟机监视器，最慢；半虚拟化的客户机知道自己运行在虚拟化中，通过共享内存环（vring）与宿主机高效交换数据；SR-IOV
把物理网卡划分成多个虚拟功能，客户机的驱动直接操作硬件，**绕过宿主机软件栈**。

## virtio-net（半虚拟化）

**virtio** 是虚拟化设备的标准接口（OASIS 规范）：客户机装 virtio 驱动，通过
**vring**（环形队列）与宿主机共享缓冲。特点：

  - 性能好、兼容性强（Linux / Windows 均有驱动），几乎是**默认选择**；
  - **vhost-net**：把数据面从 QEMU 用户态移到**宿主机内核线程**，减少上下文切换；
  - **vhost-user**（配合 DPDK / OVS-DPDK）：数据面在**用户态**（DPDK 轮询），延迟更低；
  - 支持**多队列**（`queues=N`），客户机内用 `ethtool -L eth0 combined N` 启用，配合 RSS，见
    [网卡中断合并与
    RSS](https://junxnone.github.io/xwiki/#/0693_Network_NIC_Coalescing_RSS)；
  - 支持 TSO / GSO / 校验和卸载、`mrg_rxbuf`（合并接收缓冲）；
  - 缺点：仍经过宿主机软交换（bridge / OVS），宿主机 CPU 参与；小包 pps 受限。

<!-- end list -->

``` bash
# QEMU / KVM 示例
qemu-system-x86_64 ... -netdev tap,id=n0,ifname=tap0,script=no,vhost=on,queues=4 \
                       -device virtio-net-pci,netdev=n0,mq=on,vectors=10
# libvirt
#   <interface type='bridge'><source bridge='br0'/><model type='virtio'/><driver name='vhost' queues='4'/></interface>
# 客户机内
ethtool -i eth0                         # driver: virtio_net
sudo ethtool -L eth0 combined 4
```

## SR-IOV：硬件级虚拟化

**SR-IOV**（Single Root I/O Virtualization，PCI-SIG 标准）让一个 PCIe
设备对外呈现为多个独立的"虚拟设备"：

  - **PF**（Physical Function）：完整的物理功能，由宿主机驱动管理，能配置 SR-IOV 与 VF；
  - **VF**（Virtual Function）：轻量级的 PCIe
    功能，**有自己的队列、中断、MAC、VLAN**，可直接**分配给虚拟机**（PCI
    passthrough，借助 IOMMU / VT-d）；
  - 网卡**内部有硬件交换**（eSwitch），VF 之间、VF 与外部之间的转发由网卡完成，不经宿主机 CPU。

<!-- end list -->

``` mermaid
flowchart LR
    VM1["虚拟机 1<br/>VF 驱动"] --> VF1[VF 0]
    VM2["虚拟机 2<br/>VF 驱动"] --> VF2[VF 1]
    VM3["虚拟机 3"] --> VF3[VF 2]
    H["宿主机 PF 驱动"] --> PF[PF]
    VF1 --> SW["网卡内置 eSwitch / 硬件队列"]
    VF2 --> SW
    VF3 --> SW
    PF --> SW
    SW --> P[物理端口 → 交换机]
```

图中：每个虚拟机的 VF 驱动直接读写网卡硬件队列；PF 负责管理；包在网卡内的 eSwitch 中完成分发。**数据路径不经过宿主机内核**。

### 启用 SR-IOV

``` bash
# 1. BIOS：开启 VT-d / IOMMU 与 SR-IOV；内核参数：intel_iommu=on iommu=pt（AMD：amd_iommu=on）
cat /proc/cmdline; dmesg | grep -i -E "DMAR|IOMMU"
# 2. 查看网卡是否支持
lspci -nn | grep -i ethernet
cat /sys/class/net/enp3s0f0/device/sriov_totalvfs            # 最多支持多少个 VF
# 3. 创建 VF
echo 8 | sudo tee /sys/class/net/enp3s0f0/device/sriov_numvfs
lspci | grep -i "virtual function"
ip link show enp3s0f0                                         # 出现 vf 0 ... vf 7，每个有 MAC / VLAN / 限速配置
# 4. 配置 VF 属性（由 PF 管理）
sudo ip link set enp3s0f0 vf 0 mac 52:54:00:00:00:01 vlan 100 spoofchk on trust off
sudo ip link set enp3s0f0 vf 0 max_tx_rate 5000 min_tx_rate 1000      # Mbit/s 限速与保证
sudo ip link set enp3s0f0 vf 0 state auto
# 5. 绑定到 vfio-pci，分配给 VM
sudo modprobe vfio-pci
echo "8086 154c" | sudo tee /sys/bus/pci/drivers/vfio-pci/new_id    # 厂商:设备 ID
# libvirt: <hostdev mode='subsystem' type='pci' managed='yes'><source><address domain='0x0000' bus='0x03' slot='0x10' function='0x1'/></source></hostdev>
```

### 优缺点

| 维度                | virtio-net（+ vhost）         | **SR-IOV VF 直通**                        |
| ----------------- | --------------------------- | --------------------------------------- |
| 吞吐 / pps          | 高（几 Gbit/s – 十几 Gbit/s / 核） | **接近线速**，pps 极高                         |
| 延迟                | 较低（经宿主机软交换）                 | **最低**                                  |
| 宿主机 CPU 占用        | 有（vhost 线程 + 软交换）           | **几乎为零**                                |
| 功能（过滤、NAT、安全组、监控） | 灵活：iptables、OVS、tc、eBPF 都可用 | 受限：数据绕过宿主机，策略需在网卡 eSwitch 实现            |
| **热迁移**           | **支持**                      | 困难（设备状态在硬件里；需要 failover bond 配合或厂商方案）   |
| 密度                | 不限                          | 受 VF 数量限制（几十–上百）                        |
| 硬件依赖              | 无                           | 需要支持 SR-IOV 的网卡 + IOMMU                 |
| 适用                | 通用云主机、需要灵活网络功能              | NFV（vRouter、vFirewall）、高性能计算、低延迟交易、存储网络 |

表中三列：维度、virtio-net、SR-IOV。

**常见折中**：

  - **VF + virtio 的 failover**（`virtio-net failover`，`net_failover`）：VF
    为主路径，virtio 为备份，热迁移时临时切到 virtio；
  - **vDPA**（virtio Data Path Acceleration）：数据面用硬件（网卡实现 virtio 兼容的
    vring），控制面仍是标准 virtio，**兼得 SR-IOV 的性能与 virtio 的通用性 /
    迁移能力**，是云厂商的方向；
  - **OVS 硬件卸载**（`switchdev` 模式 + TC flower）：把 OVS 流表下发到网卡
    eSwitch，灵活性与性能兼顾：

<!-- end list -->

``` bash
sudo devlink dev eswitch set pci/0000:03:00.0 mode switchdev
sudo ethtool -K enp3s0f0 hw-tc-offload on
sudo ovs-vsctl set Open_vSwitch . other_config:hw-offload=true
sudo tc filter show dev enp3s0f0_0 ingress
```

## 其他虚拟网卡与设备模型

| 类型                                                               | 说明                                                                                                                               |
| ---------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **e1000 / e1000e / rtl8139**                                     | 全模拟；兼容性最好（无驱动时用），性能最差                                                                                                            |
| **vmxnet3**（VMware）                                              | VMware 的半虚拟化网卡                                                                                                                   |
| **Hyper-V 合成网卡 / netvsc**                                        | Hyper-V 半虚拟化，加速网络可用 SR-IOV                                                                                                       |
| **ENA（AWS）、gVNIC（GCP）、Azure Accelerated Networking（MANA / mlx）** | 云厂商的网卡接口，本质是 SR-IOV / vDPA 形态                                                                                                    |
| **macvtap / macvlan**                                            | 在物理网卡上创建多个带独立 MAC 的子接口，VM 直接桥接到物理网络（无需 bridge），见 [网桥 bridge 与 veth](https://junxnone.github.io/xwiki/#/0653_Network_Bridge_Veth) |
| **PCI passthrough（整卡直通）**                                        | 把整块物理网卡交给一个 VM，最高性能但独占                                                                                                           |
| **Scalable IOV / SIOV、ADI（Intel）**                               | 更细粒度的虚拟化（可达上千个虚拟接口）                                                                                                              |
| **DPU / SmartNIC 上的虚拟设备**                                        | 见 [SmartNIC 与 DPU](https://junxnone.github.io/xwiki/#/0698_Network_SmartNIC_DPU)                                                 |

表中两列：类型、说明。

## 性能与调优检查清单

  - 使用 virtio + vhost、多队列，队列数 = vCPU 数（上限 8 左右）；
  - 客户机启用 TSO / GSO / GRO，见 [TSO GSO
    GRO](https://junxnone.github.io/xwiki/#/0694_Network_TSO_GSO_GRO)；
  - vCPU 与 vhost 线程、中断**绑核**到同一 NUMA 节点；
  - 宿主机 bridge / OVS：启用 `OVS-DPDK` 或硬件卸载；关闭不需要的
    netfilter（`bridge-nf-call-iptables`）；
  - 大页（HugePages）、IOMMU 直通模式 `iommu=pt`；
  - SR-IOV：VF 绑定正确的 NUMA 节点，开启 `spoofchk` 与 VLAN 过滤保证租户隔离；
  - 监控：`ethtool -S`、`ip -s link show <PF>`（含各 VF 计数）、`virsh
    domiflist`、`ovs-appctl dpif/show`。

## 常见问题

1.  **VF 无法创建 / `sriov_numvfs` 写入失败**：未开启 IOMMU / SR-IOV、先将旧值写 0 再写新值、超过
    `sriov_totalvfs`；
2.  **VM 内网卡没有流量**：VLAN / MAC 过滤（`spoofchk`）、PF 未 up、交换机端口不允许；
3.  **热迁移失败**：有直通设备，需 failover / vDPA；
4.  **宿主机看不到 VF 流量**：流量不经过宿主机内核，需在网卡、交换机或 VM 内监控；
5.  **安全组 / iptables 对 VF 不生效**：数据面绕过了宿主机，需在 eSwitch 或上游交换机做策略；
6.  **性能没有预期高**：NUMA 跨节点、中断集中、MTU、小包 pps 瓶颈、客户机驱动旧。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「11
高性能与数据中心网络」章节。

## 相关文章

  - [网桥 bridge 与
    veth](https://junxnone.github.io/xwiki/#/0653_Network_Bridge_Veth)
  - [SmartNIC 与
    DPU](https://junxnone.github.io/xwiki/#/0698_Network_SmartNIC_DPU)
  - [云网络 VPC 与
    SDN](https://junxnone.github.io/xwiki/#/0703_Network_Cloud_VPC_SDN)

## Reference

  - [PCI-SIG SR-IOV
    Specification](https://pcisig.com/specifications/iov)
  - [Linux kernel -
    SR-IOV](https://www.kernel.org/doc/html/latest/PCI/pci-iov-howto.html)
  - [virtio specification
    (OASIS)](https://docs.oasis-open.org/virtio/virtio/v1.2/virtio-v1.2.html)
  - [vDPA - Red Hat blog
    series](https://www.redhat.com/en/blog/introduction-vdpa-kernel-framework)

-----

| Title     | Network STP                                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:10:39Z`                               |
| Updated @ | `2026-12-01T14:10:39Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/611) |

-----

# 生成树 STP

为了可靠性，交换网络常有**冗余链路**，但二层网络没有 TTL，环路会造成**广播风暴**、MAC
表漂移，网络瞬间瘫痪。**生成树协议（Spanning Tree
Protocol，IEEE
802.1D）**自动在有环的物理拓扑中计算出一棵**无环的树**，把多余的链路逻辑上**阻塞**；一旦主链路故障，再启用备用链路。

## 基本思路

``` mermaid
flowchart TB
    R["根桥 SW1<br/>优先级最低"] -- "指定端口" --- A["SW2"]
    R -- "指定端口" --- B["SW3"]
    A -. "SW2–SW3：一端被阻塞" .- B
```

图中：三台交换机互联成环。STP 选出 SW1 为根桥，SW2、SW3 各用最短路径到根桥；SW2 与 SW3
之间的链路有一个端口被**阻塞**（虚线），不转发数据帧，消除环路。

## 选举过程

1.  **选根桥（Root Bridge）**：每台交换机有**桥 ID** = 优先级（默认 32768，步长 4096）+ MAC
    地址，**最小者当选**。根桥应是性能好、位置核心的设备，要手工设置低优先级，避免随便一台边缘交换机成为根；
2.  **选根端口（Root Port）**：非根桥上，到根桥**路径开销最小**的端口；
3.  **选指定端口（Designated Port）**：每个网段上，到根桥路径最短的那一端；
4.  **其余端口阻塞（Blocking/Discarding）**。

路径开销与链路速率有关：

| 链路速率       | 802.1D 开销 | 802.1w（RSTP）开销 |
| ---------- | --------- | -------------- |
| 10 Mbit/s  | 100       | 2000000        |
| 100 Mbit/s | 19        | 200000         |
| 1 Gbit/s   | 4         | 20000          |
| 10 Gbit/s  | 2         | 2000           |

表中三列：链路速率、旧标准开销、新标准开销。到根桥的总开销是沿途各链路开销之和。

交换机之间交换 **BPDU**（Bridge Protocol Data Unit，组播 `01:80:c2:00:00:00`），携带根桥
ID、到根桥的开销、本桥 ID、端口 ID，默认每 2 秒发送一次。

## 端口状态与收敛

经典 STP（802.1D）端口状态：

| 状态         | 能否转发数据 | 学习 MAC | 停留时间                |
| ---------- | ------ | ------ | ------------------- |
| Blocking   | 否      | 否      | 最长 20 秒（Max Age）    |
| Listening  | 否      | 否      | 15 秒（Forward Delay） |
| Learning   | 否      | 是      | 15 秒                |
| Forwarding | 是      | 是      | —                   |
| Disabled   | 否      | 否      | 管理关闭                |

表中四列：状态、能否转发数据、是否学习 MAC、停留时间。拓扑变化后收敛需要 **30–50 秒**，对现代网络太慢。

## RSTP 与 MSTP

  - **RSTP（快速生成树，802.1w）**：改进为 Discarding / Learning / Forwarding
    三种状态，端口角色增加**替代端口（Alternate）**和**备份端口（Backup）**，通过
    Proposal/Agreement 握手，收敛在**秒级甚至亚秒级**。现已是默认；
  - **PVST+ / Rapid-PVST+**（Cisco）：每个 VLAN 一棵生成树，可做负载均衡（不同 VLAN 选不同根桥）；
  - **MSTP（多生成树，802.1s）**：把多个 VLAN 映射到少数几个生成树实例，兼顾负载均衡与资源占用。

## 边缘端口与防护

连接终端的端口不应参与生成树计算：

  - **PortFast / Edge Port**：端口 UP 后直接进入转发，不等收敛；
  - **BPDU Guard**：边缘端口收到 BPDU 就立刻关闭，防止有人私接交换机造成环路或抢占根桥；
  - **Root Guard**：禁止某端口成为根端口，避免外来交换机成为根桥；
  - **Loop Guard / UDLD**：防止单向链路造成的环路。

典型配置（Cisco 风格）：

``` text
spanning-tree mode rapid-pvst
spanning-tree vlan 1-100 priority 4096          # 核心设为根
interface GigabitEthernet0/5
 spanning-tree portfast
 spanning-tree bpduguard enable
```

## 在 Linux 上

Linux bridge 支持 STP / RSTP（通过 `mstpd`）：

``` bash
sudo ip link add br0 type bridge stp_state 1
sudo ip link set br0 type bridge priority 4096
ip -d link show br0 | grep -E "stp_state|priority"
bridge link show                     # 各端口状态：forwarding / blocking
brctl showstp br0                    # 旧工具，显示根桥、端口开销
cat /sys/class/net/br0/bridge/stp_state
```

## 现代网络中的替代方案

STP 阻塞冗余链路，浪费带宽。数据中心和新网络常用：

  - **链路聚合（LACP / MLAG）**：多条物理链路逻辑上成为一条，见 [链路聚合
    LACP](https://junxnone.github.io/xwiki/#/0612_Network_LACP)；
  - **三层互联（路由到接入层）**：用 ECMP 替代二层环路，见 [Fat-Tree 与 Clos
    拓扑](https://junxnone.github.io/xwiki/#/0699_Network_Fat_Tree_Clos)；
  - **TRILL / SPB / VXLAN-EVPN**：在二层中引入路由思想，避免 STP。

## 常见问题

1.  **广播风暴**：CPU 100%、链路灯狂闪、MAC 表漂移；先拔掉可疑的冗余线缆，再检查 STP；
2.  **根桥位置不对**：新交换机优先级比核心还低，抢走根桥，导致流量绕行；统一设定优先级并开启 Root Guard；
3.  **拓扑变化频繁（TCN）**：边缘端口没开 PortFast，设备开关机造成 MAC 表清空与泛洪；
4.  **STP 与 VLAN 不匹配**：PVST+ 与 MSTP 互联需注意互操作。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「2
链路层与局域网」章节。

## 相关文章

  - [交换机与 MAC
    地址表](https://junxnone.github.io/xwiki/#/0609_Network_Switch_MAC_Table)
  - [VLAN](https://junxnone.github.io/xwiki/#/0610_Network_VLAN)
  - [链路聚合 LACP](https://junxnone.github.io/xwiki/#/0612_Network_LACP)

## Reference

  - [IEEE 802.1D / 802.1w](https://standards.ieee.org/ieee/802.1D/3391/)
  - [IEEE 802.1s MSTP](https://standards.ieee.org/ieee/802.1s/3396/)
  - [mstpd - Linux MSTP daemon](https://github.com/mstpd/mstpd)

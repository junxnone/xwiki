-----

| Title     | Network VLAN                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:10:36Z`                               |
| Updated @ | `2026-12-01T14:10:36Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/610) |

-----

# VLAN

**VLAN**（Virtual LAN，虚拟局域网，IEEE 802.1Q）把一台物理交换机逻辑上划分为多个互相隔离的**广播域**。不同
VLAN 的主机即使插在同一台交换机上，也不能直接二层通信，必须经过路由器 / 三层设备。

## 为什么需要 VLAN

  - **缩小广播域**：广播风暴只影响本 VLAN；
  - **安全隔离**：财务、访客、监控、服务器分开，互访由防火墙控制；
  - **灵活管理**：按部门/业务而不是物理位置划分，无需重新布线；
  - **QoS**：为语音 VLAN 设置高优先级。

## 802.1Q 标签

在以太网帧中插入 4 字节标签（见
[以太网帧格式](https://junxnone.github.io/xwiki/#/0608_Network_Ethernet_Frame)）：

| 字段      | 长度   | 含义                               |
| ------- | ---- | -------------------------------- |
| TPID    | 16 位 | 固定 0x8100，标识这是带标签帧               |
| PCP     | 3 位  | 优先级（0–7）                         |
| DEI     | 1 位  | 丢弃优先                             |
| VLAN ID | 12 位 | 1–4094（0 和 4095 保留）；原生 VLAN 默认 1 |

表中三列：字段、长度、含义。VLAN ID 12 位，所以单个二层域最多 4094 个 VLAN，大型数据中心用 VXLAN（24 位
VNI，约 1600 万）突破限制。

## 端口类型

  - **Access 端口**：属于**单个** VLAN，连接终端（PC、打印机）。进来的**无标签**帧被打上该 VLAN
    标签，出去时剥掉标签；
  - **Trunk 端口**：承载**多个** VLAN，用于交换机之间、交换机与路由器 / 服务器之间。出入帧带标签，仅\*\*原生
    VLAN（Native VLAN）\*\*的帧不带标签；
  - **Hybrid 端口**（华为等）：可指定哪些 VLAN 带标签、哪些不带。

<!-- end list -->

``` mermaid
flowchart LR
    PC1["PC1<br/>VLAN 10"] -- access --> SW1["交换机 1"]
    PC2["PC2<br/>VLAN 20"] -- access --> SW1
    SW1 -- "trunk: VLAN 10,20" --> SW2["交换机 2"]
    SW2 -- access --> PC3["PC3<br/>VLAN 10"]
    SW2 -- access --> PC4["PC4<br/>VLAN 20"]
```

图中：PC1 与 PC3 同属 VLAN 10，PC2 与 PC4 同属 VLAN 20；两台交换机之间一条 trunk 链路同时承载两个
VLAN 的帧（带标签区分）。PC1 能直接与 PC3 通信，但不能与 PC2、PC4 通信。

## VLAN 间路由

不同 VLAN 是不同的 IP 子网，互访需要三层设备：

  - **单臂路由（Router on a stick）**：路由器一个物理口接 trunk，创建多个子接口（每个 VLAN 一个，做该
    VLAN 的网关）；
  - **三层交换机 SVI**：在交换机上为每个 VLAN 创建虚拟接口（`interface vlan 10`）并配 IP，硬件转发；
  - 服务器或防火墙上用 VLAN 子接口。

## 在 Linux 上配置

``` bash
# 创建 VLAN 子接口（需要内核 8021q）
sudo modprobe 8021q
sudo ip link add link eth0 name eth0.10 type vlan id 10
sudo ip addr add 192.168.10.2/24 dev eth0.10
sudo ip link set eth0.10 up
ip -d link show eth0.10                  # vlan protocol 802.1Q id 10
cat /proc/net/vlan/config

# 在 Linux bridge 上启用 VLAN 过滤（把 Linux 当带 VLAN 的交换机）
sudo ip link add br0 type bridge vlan_filtering 1
sudo ip link set eth1 master br0
sudo bridge vlan add dev eth1 vid 10 pvid untagged     # access 端口：VLAN 10
sudo bridge vlan add dev eth2 vid 10                   # trunk 端口承载 VLAN 10、20
sudo bridge vlan add dev eth2 vid 20
bridge vlan show

# 抓带标签的帧
sudo tcpdump -nei eth0 vlan
sudo tcpdump -nei eth0 'vlan 10'
```

Netplan 写法：

``` yaml
network:
  version: 2
  ethernets: { eth0: {} }
  vlans:
    eth0.10: { id: 10, link: eth0, addresses: [192.168.10.2/24] }
```

## 交换机配置示例（通用思路）

``` text
vlan 10
 name Office
interface GigabitEthernet0/1
 switchport mode access
 switchport access vlan 10
interface GigabitEthernet0/24
 switchport mode trunk
 switchport trunk allowed vlan 10,20
interface Vlan10
 ip address 192.168.10.1 255.255.255.0
```

## 安全注意

  - **VLAN 跳跃攻击**：利用 DTP 自动协商把端口变成 trunk，或双层标签（双 tag）绕过隔离。对策：access
    端口显式关闭 trunk 协商，Native VLAN 改成不使用的 VLAN，未用端口关闭；
  - 默认 VLAN 1 不要承载业务；
  - VLAN 只是**二层隔离**，不能替代防火墙；VLAN 间的访问控制由三层 ACL 或防火墙实现。

## 常见问题

1.  **VLAN 不通**：两端 trunk 的 allowed vlan 不一致；Native VLAN 不匹配；端口 VLAN 配错；
2.  **服务器网卡收不到带标签帧**：网卡把 VLAN 标签剥离（硬件 VLAN 卸载），`ethtool -K eth0 rxvlan
    off` 再抓包；
3.  **虚拟化环境**：虚拟交换机（vSwitch）端口组的 VLAN ID 与物理 trunk 要对应；
4.  **MTU**：带标签后帧多 4 字节，需保证链路 MTU 足够，见 [MTU 与 Jumbo
    Frame](https://junxnone.github.io/xwiki/#/0613_Network_MTU_Jumbo)。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「2
链路层与局域网」章节。

## 相关文章

  - [交换机与 MAC
    地址表](https://junxnone.github.io/xwiki/#/0609_Network_Switch_MAC_Table)
  - [生成树 STP](https://junxnone.github.io/xwiki/#/0611_Network_STP)
  - [ip](https://junxnone.github.io/linux/#/0190_Tools_Networks_ip)

## Reference

  - [IEEE 802.1Q](https://standards.ieee.org/ieee/802.1Q/10323/)
  - [Linux VLAN
    documentation](https://www.kernel.org/doc/html/latest/networking/vlan.html)
  - [RFC 7348 - VXLAN](https://www.rfc-editor.org/rfc/rfc7348)

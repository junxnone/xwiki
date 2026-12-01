-----

| Title     | Network LACP                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:10:42Z`                               |
| Updated @ | `2026-12-01T14:10:42Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/612) |

-----

# 链路聚合 LACP

**链路聚合**把多条物理链路捆绑成一条逻辑链路，目的是**增加带宽**和**提供冗余**。IEEE 802.3ad（现 802.1AX）定义的
**LACP**（Link Aggregation Control Protocol）让两端设备自动协商哪些端口加入聚合组。Linux 里称为
**bonding**（或 team），交换机里称 Port-Channel / Eth-Trunk / LAG。

## 为什么不直接接两根线

两根线接在同一个交换机的两个端口，二层会形成环路（见
[STP](https://junxnone.github.io/xwiki/#/0611_Network_STP)）：要么 STP
阻塞其中一条（浪费），要么产生风暴。聚合后，两条线在逻辑上是**一个接口**，一条故障流量自动切到另一条。

## 流量如何分配

聚合不会把**单个流**拆开到多条链路（避免乱序），而是对每个流计算哈希，选定一条链路：

$$ \\text{link} = H(\\text{字段组合}) \\bmod N $$

其中：

  - $H$：哈希函数；
  - 字段组合：可选 MAC、IP、端口（`layer2`、`layer2+3`、`layer3+4`）；
  - $N$：聚合组里的活动链路数。

推论：**单条 TCP 连接最多只能用到一条成员链路的带宽**，4 × 1 Gbit/s 的聚合对单个 `iperf3` 单流仍是 1
Gbit/s；要用满，需要多个流（`iperf3 -P 4`）和合适的哈希策略。流量大多集中在少数几个 IP 或 MAC
时，会出现**哈希极化**，部分成员链路过载。

## 聚合模式

| 模式                                             | 说明                        | 对交换机要求  |
| ---------------------------------------------- | ------------------------- | ------- |
| 静态聚合（mode on）                                  | 手工指定，不协商，配置错误无法发现         | 两端都配置   |
| **LACP（802.3ad，动态）**                           | 通过 LACPDU 协商，自动检测故障与配置不一致 | 两端 LACP |
| active-backup（Linux）                           | 只有一条工作，故障切换               | 无需交换机配置 |
| balance-xor / balance-alb / balance-tlb（Linux） | 无需交换机支持的负载均衡变体            | 视模式而定   |

表中三列：模式、说明、对交换机要求。生产环境首选 LACP。

LACP 两端通过**LACPDU**（组播 `01:80:c2:00:00:02`，默认每 1 秒或 30
秒一次）交换系统优先级、端口号、密钥等，只有参数一致的端口才会加入同一聚合组。**active**
一端主动发 LACPDU，**passive** 一端只响应（两端都是 passive 则无法建立）。

## 在 Linux 上配置 bonding（LACP）

``` bash
# 一次性命令
sudo ip link add bond0 type bond mode 802.3ad miimon 100 lacp_rate fast xmit_hash_policy layer3+4
sudo ip link set eth1 down; sudo ip link set eth1 master bond0
sudo ip link set eth2 down; sudo ip link set eth2 master bond0
sudo ip link set bond0 up
sudo ip addr add 192.168.1.10/24 dev bond0
cat /proc/net/bonding/bond0              # 模式、成员状态、聚合 ID、LACP 对端信息
ip -d link show bond0
```

``` text
# /proc/net/bonding/bond0 关键行
Bonding Mode: IEEE 802.3ad Dynamic link aggregation
Transmit Hash Policy: layer3+4 (1)
MII Status: up
Slave Interface: eth1  MII Status: up  Speed: 1000 Mbps  Aggregator ID: 1
Slave Interface: eth2  MII Status: up  Speed: 1000 Mbps  Aggregator ID: 1
```

两个成员的 `Aggregator ID` 相同才说明在同一个聚合里；不同则可能对端没配好 LACP。

Netplan：

``` yaml
network:
  version: 2
  ethernets: { eth1: {}, eth2: {} }
  bonds:
    bond0:
      interfaces: [eth1, eth2]
      addresses: [192.168.1.10/24]
      parameters: { mode: 802.3ad, lacp-rate: fast, mii-monitor-interval: 100, transmit-hash-policy: layer3+4 }
```

## 交换机侧（Cisco 风格）

``` text
interface range GigabitEthernet0/1-2
 channel-group 1 mode active          # LACP active
interface Port-channel1
 switchport mode trunk
```

## 跨设备聚合（MLAG / vPC / M-LAG）

标准 LACP 要求所有成员链路接到**同一台**交换机，该交换机成为单点故障。数据中心用 **MLAG**（Multi-Chassis
LAG，也叫 vPC、M-LAG）：服务器两条链路分别接两台交换机，两台交换机之间用 peer-link
同步状态，对服务器表现为同一台设备，实现**设备级冗余**。

## 检测与排错

``` bash
cat /proc/net/bonding/bond0 | grep -E "Slave Interface|MII Status|Aggregator ID|Partner Mac"
sudo tcpdump -nei eth1 ether proto 0x8809     # 抓 LACPDU（慢协议）
ethtool eth1 | grep -E "Speed|Duplex|Link"
ip -s link show bond0
```

常见问题：

1.  **聚合没起来**：速率或双工不一致、对端未配 LACP、一边 active 一边静态；
2.  **带宽没翻倍**：哈希策略导致流集中，或只有单个流；
3.  **切换慢**：`miimon`（链路检测间隔）太大；`lacp_rate fast` 缩短检测；
4.  **跨 VLAN / MTU 不一致**：成员口配置要完全相同；
5.  **交换机重启后 bond 不稳**：`updelay` / `downdelay` 防抖。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「2
链路层与局域网」章节。

## 相关文章

  - [生成树 STP](https://junxnone.github.io/xwiki/#/0611_Network_STP)
  - [ECMP
    与负载均衡](https://junxnone.github.io/xwiki/#/0700_Network_ECMP_LB)
  - [ip](https://junxnone.github.io/linux/#/0190_Tools_Networks_ip)

## Reference

  - [IEEE 802.1AX Link
    Aggregation](https://standards.ieee.org/ieee/802.1AX/6762/)
  - [Linux Ethernet Bonding Driver
    HOWTO](https://www.kernel.org/doc/html/latest/networking/bonding.html)

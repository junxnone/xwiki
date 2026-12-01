-----

| Title     | Network MAC IP Address                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:04:29Z`                               |
| Updated @ | `2026-12-01T14:04:29Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/603) |

-----

# MAC 地址与 IP 地址

一次通信要用到两种地址：**MAC 地址**标识"网卡"，只在同一个局域网内有意义；**IP
地址**标识"网络中的位置"，用于跨网络路由。两者各司其职，通过
ARP 联系起来。

## MAC 地址

  - 48 位（6 字节），常写作 `aa:bb:cc:dd:ee:ff`；
  - 前 24 位是 **OUI**（厂商标识，IEEE 分配），后 24 位由厂商分配；
  - 出厂时烧录在网卡里，但**可以被软件修改**，虚拟机和容器的网卡 MAC 往往是随机生成的；
  - 作用范围：**一个二层网络（广播域）内**。每经过一个路由器，帧的源/目的 MAC 都会被改写。

特殊位（第一个字节的最低两位）：

| 位        | 0          | 1                                    |
| -------- | ---------- | ------------------------------------ |
| 最低位（I/G） | 单播         | **组播 / 广播**（`ff:ff:ff:ff:ff:ff` 为广播） |
| 次低位（U/L） | 全局唯一（厂商分配） | 本地管理（软件设置，如虚拟机）                      |

表中三列：位、取值 0 的含义、取值 1 的含义。例：`01:00:5e:...` 是 IPv4 组播，`02:...` 是本地管理的单播地址。

``` bash
ip link show eth0                      # link/ether aa:bb:cc:dd:ee:ff
cat /sys/class/net/eth0/address
sudo ip link set eth0 address 02:11:22:33:44:55    # 临时修改（需先 down 接口，视驱动而定）
ip neigh                               # 邻居（对端）的 IP→MAC 映射
```

## IP 地址

  - IPv4：32 位，点分十进制 `192.168.1.10`；IPv6：128 位，见 [IPv4 与
    IPv6](https://junxnone.github.io/xwiki/#/0605_Network_IPv4_IPv6)；
  - 分为**网络部分**和**主机部分**，由子网掩码划分，见 [子网掩码与
    CIDR](https://junxnone.github.io/xwiki/#/0604_Network_Subnet_CIDR)；
  - 地址与**位置**相关：同一网段的主机前缀相同，换到别的网络就要换地址；
  - 可以由 DHCP 动态分配，或静态配置。

## 两者对比

| 维度      | MAC 地址     | IP 地址               |
| ------- | ---------- | ------------------- |
| 所属层     | 链路层（第 2 层） | 网络层（第 3 层）          |
| 长度      | 48 位       | 32 位（v4）/ 128 位（v6） |
| 分配      | 厂商出厂（可改）   | 管理员或 DHCP           |
| 作用范围    | 同一局域网内     | 全网（可路由）             |
| 是否分层    | 平坦（无层次）    | 层次化（网络号 + 主机号）      |
| 端到端是否变化 | **每跳都变**   | 基本不变（NAT 除外）        |

表中三列：维度、MAC、IP。

## 一次跨网段通信中的地址变化

主机 A（192.168.1.10）访问服务器 S（203.0.113.5），中间经过路由器 R：

``` mermaid
flowchart LR
    A["A<br/>IP 192.168.1.10<br/>MAC A"] -- "帧1: 源MAC=A 目的MAC=R1<br/>IP: 192.168.1.10 → 203.0.113.5" --> R["路由器 R<br/>MAC R1 / R2"]
    R -- "帧2: 源MAC=R2 目的MAC=S<br/>IP 不变" --> S["S<br/>IP 203.0.113.5<br/>MAC S"]
```

图中：A 判断目的不在本网段，把帧发给默认网关 R 的 MAC（R1），IP 头仍是 A→S；R 查路由表后用自己的另一个接口 R2 作为源
MAC、以 S 的 MAC 为目的重新封装发出。**IP 地址端到端不变，MAC 地址逐跳改写**。

## ARP：从 IP 找 MAC

主机知道对方 IP 却不知道 MAC，就在本网段广播 ARP 请求"谁是 192.168.1.1？"，对方单播回复自己的
MAC。结果缓存在邻居表里，详见 [ARP
协议](https://junxnone.github.io/xwiki/#/0614_Network_ARP)；IPv6 用 NDP
实现同样功能，见 [NDP](https://junxnone.github.io/xwiki/#/0615_Network_NDP)。

## 常见问题

1.  **MAC 冲突**：克隆虚拟机后 MAC 相同，导致网络断断续续；重新生成 MAC；
2.  **改 MAC 有用吗**：可以绕过基于 MAC 的简单认证，但不应用于规避合法的网络管理；
3.  **随机化 MAC**：手机、新系统连 Wi-Fi 时使用随机 MAC 保护隐私；
4.  **MAC 地址表**：交换机根据源 MAC 学习端口，见 [交换机与 MAC
    地址表](https://junxnone.github.io/xwiki/#/0609_Network_Switch_MAC_Table)。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「1
基础与分层」章节。

## 相关文章

  - [以太网帧格式](https://junxnone.github.io/xwiki/#/0608_Network_Ethernet_Frame)
  - [路由表与最长前缀匹配](https://junxnone.github.io/xwiki/#/0590_Network_Routing_Table)
  - [ip](https://junxnone.github.io/linux/#/0190_Tools_Networks_ip)

## Reference

  - [IEEE OUI 注册表](https://standards-oui.ieee.org/)
  - [RFC 826 - ARP](https://www.rfc-editor.org/rfc/rfc826)

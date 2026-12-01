-----

| Title     | Network Cast Types                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:11:09Z`                               |
| Updated @ | `2026-12-01T14:11:09Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/616) |

-----

# 广播 组播 单播

按**接收者的范围**，数据传输有三种基本方式：**单播**（一对一）、**广播**（一对所有）、**组播**（一对一组）。链路层和网络层各有对应的地址形式。

## 三者对比

| 方式           | 通信模式    | 以太网目的 MAC                       | IPv4 目的地址                              | IPv6        |
| ------------ | ------- | ------------------------------- | -------------------------------------- | ----------- |
| 单播 Unicast   | 一对一     | 对方网卡 MAC                        | 某一主机 IP                                | 单播地址        |
| 广播 Broadcast | 一对本网段所有 | `ff:ff:ff:ff:ff:ff`             | 子网广播（如 192.168.1.255）/ 255.255.255.255 | **无**，用组播代替 |
| 组播 Multicast | 一对一组    | `01:00:5e:…`（v4）/ `33:33:…`（v6） | 224.0.0.0/4                            | ff00::/8    |
| 任播 Anycast   | 一对最近的一个 | 单播 MAC                          | 单播地址（多处配置）                             | 单播地址（多处配置）  |

表中五列：方式、通信模式、以太网目的 MAC、IPv4 目的地址、IPv6。

``` mermaid
flowchart LR
    subgraph U[单播]
      U1[A] --> U2[B]
    end
    subgraph B[广播]
      B1[A] --> B2[所有主机]
    end
    subgraph M[组播]
      M1[A] --> M2[组内主机]
    end
```

图中：单播只送给一个接收者；广播送给同一广播域的所有主机；组播只送给加入了该组的主机。

## 广播

  - **受限广播** 255.255.255.255：不会被路由器转发，永远只在本网段；
  - **定向广播** 如 192.168.1.255：针对某网段的广播，多数路由器默认不转发（可被利用做 Smurf 攻击，应关闭）；
  - 链路层广播帧会被广播域内**每个网卡**接收并交给 CPU 处理；
  - 典型使用：ARP 请求、DHCP Discover、NetBIOS 名称解析、部分服务发现（mDNS 用组播）、Wake-on-LAN。

广播的问题：**不相关主机也要处理**，规模大时形成"广播风暴"，所以用 VLAN 限制广播域，见
[VLAN](https://junxnone.github.io/xwiki/#/0610_Network_VLAN)。

``` bash
ping -b 192.168.1.255                    # 向广播地址 ping（部分系统默认不响应）
sysctl net.ipv4.icmp_echo_ignore_broadcasts   # 默认 1：忽略广播 ping
sudo tcpdump -nei eth0 ether broadcast   # 抓广播帧
# 例：Wake-on-LAN 广播魔术包
wakeonlan aa:bb:cc:dd:ee:ff
```

## 组播

只有**主动加入**某个组的主机才会接收，减少对其他主机的影响；发送方发一份，网络在分叉处复制。

  - IPv4 组播地址 224.0.0.0/4；链路本地的 224.0.0.0/24 不会被路由；
  - 通过 **IGMP**（IPv6 为 MLD）加入/离开；
  - 交换机用 IGMP Snooping 避免组播泛洪；
  - 路由器用 PIM 协议构建分发树。

详见 [组播与
IGMP](https://junxnone.github.io/xwiki/#/0585_Network_Multicast_IGMP)。IPv6
里大量功能依赖组播，如邻居发现，见
[NDP](https://junxnone.github.io/xwiki/#/0615_Network_NDP)。

## 任播（Anycast）

同一个 IP 地址配置在**多个位置**的节点上，路由协议（BGP）把用户的包引向**最近**（路由意义上）的一个。典型应用：

  - DNS 根服务器、公共 DNS（1.1.1.1、8.8.8.8）；
  - CDN 的入口、DDoS 清洗；
  - 优点：就近访问，天然冗余和分摊；缺点：路径变化时会话可能被切换到另一个节点，所以适合无状态或短会话（UDP DNS）。

## 如何选择

| 场景                  | 推荐方式                            |
| ------------------- | ------------------------------- |
| 普通客户端-服务器通信         | 单播                              |
| 同网段发现服务 / 地址解析      | 广播（IPv4）/ 组播（IPv6）              |
| 一对多的流（IPTV、行情、集群心跳） | 组播                              |
| 全球就近接入              | 任播                              |
| 跨公网的一对多             | 通常用应用层多播（CDN、SFU），因为公网不支持 IP 组播 |

表中两列：场景、推荐方式。

## 抓包看三种流量

``` bash
sudo tcpdump -nei eth0 'ether broadcast'                 # 广播帧
sudo tcpdump -nei eth0 'ether multicast and not ether broadcast'   # 组播帧
sudo tcpdump -nei eth0 'not ether multicast'             # 单播帧
ip maddr show                                            # 本机加入的组播组
cat /proc/net/dev_mcast
```

## 常见问题

1.  **广播风暴**：CPU 高、网速骤降；找环路或有故障的网卡（`tcpdump ether broadcast` 看来源）；
2.  **Wi-Fi 下广播 / 组播很慢**：用最低速率发送且不重传，AP 常提供"组播转单播"功能；
3.  **容器 / 云环境不支持组播或广播**：服务发现改用 DNS 或服务注册；
4.  **mDNS / SSDP 泄露内网设备信息**：企业网络中常需限制。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「2
链路层与局域网」章节。

## 相关文章

  - [组播与
    IGMP](https://junxnone.github.io/xwiki/#/0585_Network_Multicast_IGMP)
  - [以太网帧格式](https://junxnone.github.io/xwiki/#/0608_Network_Ethernet_Frame)
  - [ARP 协议](https://junxnone.github.io/xwiki/#/0614_Network_ARP)

## Reference

  - [RFC 919 - Broadcasting Internet
    Datagrams](https://www.rfc-editor.org/rfc/rfc919)
  - [RFC 1112 - Host Extensions for IP
    Multicasting](https://www.rfc-editor.org/rfc/rfc1112)
  - [RFC 4786 - Operation of Anycast
    Services](https://www.rfc-editor.org/rfc/rfc4786)

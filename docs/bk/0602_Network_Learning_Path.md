-----

| Title     | Network Learning Path                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:04:26Z`                               |
| Updated @ | `2026-12-01T14:04:26Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/602) |

-----

# 网络学习路径与工具清单

网络知识庞杂。这篇给出一条**由浅入深的学习顺序**，以及每个阶段该掌握的工具。全部内容的目录见 [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap)。

## 学习路径

``` mermaid
flowchart LR
    A[1 基础与分层] --> B[2 链路层与局域网]
    B --> C[3 网络层]
    C --> D[4 传输层]
    D --> E[5 应用层协议]
    E --> F[6 安全与加密]
    D --> G[7 Linux 网络工具]
    G --> H[8 内核网络栈]
    E --> I[10 Socket 编程]
    H --> J[11 高性能与数据中心]
    E --> K[12 实时与流媒体]
    F --> L[9 代理与隧道]
```

图中：1–4 章是主线（自下而上理解协议栈）；5、6 章在其上学习应用与安全；7 章工具贯穿全程，宜尽早动手；8、10、11
章面向开发与性能；9、12 章是专题。

### 阶段一：建立框架（1–2 周）

目标：能说清一次访问网页时发生了什么。

  - 分层模型、封装：[OSI 与
    TCP/IP](https://junxnone.github.io/xwiki/#/0598_Network_OSI_TCPIP_Model)、[封装](https://junxnone.github.io/xwiki/#/0599_Network_Encapsulation)
  - 地址：[MAC 与
    IP](https://junxnone.github.io/xwiki/#/0603_Network_MAC_IP_Address)、[子网与
    CIDR](https://junxnone.github.io/xwiki/#/0604_Network_Subnet_CIDR)
  - 基本命令：`ip addr`、`ping`、`ss`、`curl`、`dig`

### 阶段二：吃透 IP 与 TCP（2–4 周）

  - 网络层：[IPv4
    报头](https://junxnone.github.io/xwiki/#/0586_Network_IPv4_Header)、[路由表](https://junxnone.github.io/xwiki/#/0590_Network_Routing_Table)、[ICMP](https://junxnone.github.io/xwiki/#/0589_Network_ICMP)
  - 传输层：[TCP
    握手](https://junxnone.github.io/xwiki/#/0571_Network_TCP_Handshake)、[状态机](https://junxnone.github.io/xwiki/#/0572_Network_TCP_State)、[窗口与拥塞控制](https://junxnone.github.io/xwiki/#/0575_Network_TCP_Congestion)
  - 实践：用
    [tcpdump](https://junxnone.github.io/linux/#/0273_Tools_Networks_tcpdump)
    抓包对照协议，会读握手与重传

### 阶段三：应用与安全（2–4 周）

  - HTTP、DNS、TLS：[HTTP/1.1](https://junxnone.github.io/xwiki/#/0621_Network_HTTP1)、[DNS](https://junxnone.github.io/xwiki/#/0634_Network_DNS_Resolution)、[TLS
    握手](https://junxnone.github.io/xwiki/#/0643_Network_TLS_Handshake)
  - 防火墙与
    NAT：[防火墙](https://junxnone.github.io/linux/#/0271_Tools_Networks_Firewall)、[NAT](https://junxnone.github.io/linux/#/0272_Tools_Networks_NAT)

### 阶段四：按方向深入

  - 运维 / SRE：第 7、8 章工具与内核参数，第 11 章负载均衡；
  - 后端开发：第 10 章 Socket 与并发模型；
  - 安全：第 6 章；
  - 音视频：第 12 章；
  - 网络工程：第 2、3 章深入 VLAN、STP、OSPF、BGP。

## 工具清单

| 目的         | 工具                                           |
| ---------- | -------------------------------------------- |
| 看接口、地址、路由  | `ip addr`、`ip route`、`ip neigh`、`ip -s link` |
| 连通性与路径     | `ping`、`traceroute`、`mtr`、`tracepath`        |
| 连接与端口      | `ss`、`lsof -i`、`nc`、`nmap`                   |
| DNS        | `dig`、`nslookup`、`resolvectl`、`host`         |
| HTTP / API | `curl`、`wget`、`httpie`                       |
| 抓包与分析      | `tcpdump`、`tshark`、Wireshark                 |
| 性能测试       | `iperf3`、`speedtest-cli`、`netperf`、`wrk`     |
| 流量监控       | `iftop`、`nethogs`、`nload`、`vnstat`、`sar -n`  |
| 防火墙与 NAT   | `iptables`、`nft`、`ufw`、`conntrack`           |
| 链路与网卡      | `ethtool`、`mii-tool`、`lldpctl`               |
| 模拟网络条件     | `tc netem`、`ip netns`、`veth`                 |
| 无线         | `iw`、`nmcli`、`airodump-ng`（授权环境）             |

表中两列：目的、工具。

## 实验环境建议

  - **本机虚拟网络**：用 `ip netns` + `veth` 搭多节点拓扑（见
    [ip](https://junxnone.github.io/linux/#/0190_Tools_Networks_ip)
    中的实验）；
  - **容器**：Docker / containerlab 搭路由器、交换机拓扑，运行 FRR 练习 OSPF/BGP；
  - **模拟弱网**：`tc qdisc add dev eth0 root netem delay 50ms loss 1%`；
  - **图形化**：Wireshark、GNS3、EVE-NG；
  - **公开测试点**：`example.com`、`1.1.1.1`、`8.8.8.8`、`speed.cloudflare.com`。

## 学习方法

1.  **抓包印证**：每学一个协议，抓一次包，把头部字段和文档一一对应；
2.  **从现象到原理**：遇到故障，先写下现象，逐层验证，再回读协议；
3.  **动手破坏**：故意制造丢包、断网、MTU 错配，观察系统怎么反应；
4.  **读 RFC**：先读摘要和图，再查细节；常用 RFC 已在各篇文章 Reference 里给出；
5.  **输出总结**：把踩过的坑写成笔记。

## 推荐资料

  - 《计算机网络：自顶向下方法》（Kurose & Ross）
  - 《TCP/IP 详解 卷 1》（Stevens）
  - 《图解 TCP/IP》
  - [High Performance Browser Networking](https://hpbn.co/)
  - [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「1
基础与分层」章节。

## 相关文章

  - [网络分层模型 OSI 与
    TCP/IP](https://junxnone.github.io/xwiki/#/0598_Network_OSI_TCPIP_Model)
  - [网络工具总览](https://junxnone.github.io/linux/#/0060_Tools_Networks)

## Reference

  - [High Performance Browser Networking](https://hpbn.co/)
  - [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)
  - [Linux Foundation -
    Networking](https://www.kernel.org/doc/html/latest/networking/index.html)

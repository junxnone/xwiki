-----

| Title     | Network OSI TCPIP Model                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:04:14Z`                               |
| Updated @ | `2026-12-01T14:04:14Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/598) |

-----

# 网络分层模型 OSI 与 TCP/IP

网络协议太多，不可能一次讲清。**分层模型**把通信过程拆成若干层，每层只关心自己的职责，只依赖下一层提供的服务。这是理解所有网络知识的骨架。

## 为什么要分层

  - **各层独立**：换掉物理链路（网线→Wi-Fi）不影响上层的 TCP 和 HTTP；
  - **便于标准化与互操作**：不同厂商只要遵守层间接口就能互通；
  - **便于排错**：先判断问题在哪一层，再往下深入。

## OSI 七层模型

| 层 | 名称    | 职责            | 典型协议 / 设备         |
| - | ----- | ------------- | ----------------- |
| 7 | 应用层   | 为应用提供网络服务     | HTTP、DNS、SSH、SMTP |
| 6 | 表示层   | 数据格式、加密、压缩    | TLS（常被归入此层）、JPEG  |
| 5 | 会话层   | 建立、维护、结束会话    | RPC、NetBIOS       |
| 4 | 传输层   | 端到端的传输，可靠性、端口 | TCP、UDP、QUIC      |
| 3 | 网络层   | 寻址与路由，跨网络转发   | IP、ICMP、OSPF；路由器  |
| 2 | 数据链路层 | 相邻节点之间的帧传输    | 以太网、Wi-Fi、ARP；交换机 |
| 1 | 物理层   | 比特在介质上的传输     | 网线、光纤、无线电；网卡、集线器  |

表中五列：层号、名称、职责、典型协议与设备。记忆口诀："**应表会传网数物**"。

## TCP/IP 四层（五层）模型

实际互联网使用的是更简单的 TCP/IP 模型。教学上常用五层：

``` mermaid
flowchart LR
    subgraph OSI[OSI 七层]
      A7[应用层] --- A6[表示层] --- A5[会话层] --- A4[传输层] --- A3[网络层] --- A2[数据链路层] --- A1[物理层]
    end
    subgraph TCPIP[TCP/IP 五层]
      T5[应用层] --- T4[传输层] --- T3[网络层] --- T2[链路层] --- T1[物理层]
    end
```

图中：左边是 OSI 七层，右边是 TCP/IP 五层；OSI 的应用、表示、会话三层在 TCP/IP
里合并为"应用层"，由应用自行处理格式、加密与会话。

| TCP/IP 层   | 对应 OSI | 说明                                                                                    |
| ---------- | ------ | ------------------------------------------------------------------------------------- |
| 应用层        | 5–7    | HTTP、DNS、SSH 等                                                                        |
| 传输层        | 4      | TCP、UDP、QUIC，见 [TCP 报文格式](https://junxnone.github.io/xwiki/#/0570_Network_TCP_Header) |
| 网络层（互联网层）  | 3      | IP、ICMP，见 [IPv4 报头](https://junxnone.github.io/xwiki/#/0586_Network_IPv4_Header)      |
| 链路层（网络接口层） | 1–2    | 以太网、Wi-Fi                                                                             |

表中三列：TCP/IP 层、对应 OSI 层、说明。

## 数据在各层之间怎么流动

发送方从上到下，每层加上自己的头部（**封装**）；接收方从下到上，逐层剥掉头部（**解封装**），详见
[数据封装与解封装](https://junxnone.github.io/xwiki/#/0599_Network_Encapsulation)。

同层之间"看上去"在直接对话（对等通信），实际上是通过下层完成：

  - 两端的 HTTP 在逻辑上直接对话，实际由 TCP 传输；
  - 两端的 TCP 逻辑上直接对话，实际由 IP 转发；
  - 路由器只处理到网络层，交换机只处理到链路层。

## 用层的思想排错

从下往上逐层确认：

``` bash
ip link show eth0                  # 物理/链路层：接口 UP？有 carrier？
ethtool eth0 | grep -i "link detected\|speed"
ip addr show eth0                  # 网络层：有 IP 吗？
ping -c2 192.168.1.1               # 网络层：能到网关吗？
ping -c2 8.8.8.8                   # 网络层：能出本网吗？
nc -zv 10.0.0.5 22                 # 传输层：端口通吗？
dig example.com                    # 应用层（DNS）：能解析吗？
curl -v https://example.com        # 应用层（HTTP/TLS）：服务正常吗？
```

结论示例：`ping 8.8.8.8` 通但 `ping example.com` 不通 → 网络层正常，问题在应用层 DNS。

## 各层的"地址"

| 层   | 地址     | 作用范围     |
| --- | ------ | -------- |
| 链路层 | MAC 地址 | 同一局域网内   |
| 网络层 | IP 地址  | 跨网络、全局路由 |
| 传输层 | 端口号    | 同一主机内的应用 |
| 应用层 | 域名、URL | 人类可读的名字  |

表中三列：层、地址、作用范围。一次通信要同时用到这四种地址，见 [MAC 地址与 IP
地址](https://junxnone.github.io/xwiki/#/0603_Network_MAC_IP_Address)。

## 模型的局限

  - OSI 是理论参考模型，真实协议并不严格对应（如 TLS 跨 5/6 层，MPLS 在 2.5 层，QUIC 同时做传输与安全）；
  - 现实协议常**跨层**优化（如 TCP 校验和包含 IP 伪头部，NAT 修改传输层端口）；
  - 把它当作**思考框架**，而不是严格规范。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「1
基础与分层」章节。

## 相关文章

  - [数据封装与解封装](https://junxnone.github.io/xwiki/#/0599_Network_Encapsulation)
  - [网络学习路径与工具清单](https://junxnone.github.io/xwiki/#/0602_Network_Learning_Path)

## Reference

  - [RFC 1122 - Requirements for Internet
    Hosts](https://www.rfc-editor.org/rfc/rfc1122)
  - [ISO/IEC 7498-1 OSI Basic Reference
    Model](https://www.iso.org/standard/20269.html)

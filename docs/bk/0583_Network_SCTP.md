-----

| Title     | Network SCTP                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T12:37:41Z`                               |
| Updated @ | `2026-12-01T12:37:41Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/583) |

-----

# SCTP

SCTP（Stream Control Transmission Protocol）是与 TCP、UDP 并列的传输层协议（IP 协议号
132），结合了两者的特点：**面向连接、可靠，同时保留消息边界，并支持多流与多宿主**。它主要用于电信信令（SS7 over
IP、4G/5G 核心网的 S1AP、NGAP、Diameter）和 WebRTC 的数据通道（封装在 DTLS 里）。

## 与 TCP、UDP 的对比

| 特性          | TCP          | UDP | SCTP                   |
| ----------- | ------------ | --- | ---------------------- |
| 连接          | 有            | 无   | 有（称为"关联" association）  |
| 可靠          | 是            | 否   | 是（可按消息选择）              |
| 消息边界        | 无（字节流）       | 有   | 有                      |
| 多流          | 否            | —   | **是**：一个关联内多个独立流       |
| 多宿主         | 否            | —   | **是**：一端可有多个 IP，故障自动切换 |
| 有序交付        | 强制           | 无   | 每个流内有序，可选无序            |
| 防 SYN Flood | 靠 SYN Cookie | —   | 四次握手内置 cookie          |

表中四列：特性与三种协议。

## 关键特性

### 四次握手与 cookie

``` mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务端
    C->>S: INIT
    S->>C: INIT-ACK（带签名的 State Cookie）
    C->>S: COOKIE-ECHO
    S->>C: COOKIE-ACK
    Note over S: 到第三步才分配资源，抵御 SYN Flood
```

图中：服务端收到 INIT 后**不保存状态**，只把状态编码进 cookie 回给客户端；客户端原样回送 cookie
后才建立关联，因此半开连接攻击无从下手。

### 多流：避免队头阻塞

TCP 只有一个字节流，一个段丢失会卡住后面的所有数据；SCTP 在一个关联里划分多个**流**，各流独立排序，某条流的丢包只阻塞自己，类似
[QUIC](https://junxnone.github.io/xwiki/#/0582_Network_QUIC) 的思想（SCTP
更早提出）。

### 多宿主：链路冗余

一个端点可绑定多个 IP（如两块网卡）。关联建立时交换地址列表，选一条路径为**主路径**，其余作为备份；通过 HEARTBEAT
持续检测各路径的可达性，主路径故障后自动切换，应用无感知。

### 消息导向

`sendmsg` 的一条消息会作为整体交付，接收方不需要像 TCP 那样自己定义分隔。

## 在 Linux 上使用

``` bash
sudo modprobe sctp                       # 加载内核模块
lsmod | grep sctp
sudo apt install lksctp-tools            # 提供 sctp_darn、sctp_test 与头文件
sctp_darn -H 127.0.0.1 -P 9000 -l        # 服务端监听
sctp_darn -H 127.0.0.1 -P 9001 -h 127.0.0.1 -p 9000 -s   # 客户端发送
ss -anS                                   # 查看 SCTP 套接字（-S 即 SCTP）
cat /proc/net/sctp/assocs
nc --sctp -l 9000                         # 部分 ncat 版本支持 --sctp
sudo tcpdump -ni any sctp
```

``` c
// 创建一对多风格的 SCTP 套接字
int fd = socket(AF_INET, SOCK_SEQPACKET, IPPROTO_SCTP);
```

## 为什么没有普及

  - **NAT 与防火墙支持差**：很多设备不识别协议号 132，直接丢弃；
  - 应用生态和浏览器支持缺失，互联网上主流是 TCP + HTTP；
  - 取而代之的是在 UDP 上实现这些特性的 QUIC。

在运营商核心网等**可控的专用网络**中，SCTP 因多宿主和消息语义仍是标准选择；WebRTC 把 SCTP 封装在 DTLS/UDP
之内来绕过 NAT 问题。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「4
传输层」章节。

## 相关文章

  - 上一篇：[QUIC 协议](https://junxnone.github.io/xwiki/#/0582_Network_QUIC)
  - 下一篇：[可靠 UDP 与
    KCP](https://junxnone.github.io/xwiki/#/0584_Network_ReliableUDP_KCP)
  - [TCP
    报文格式](https://junxnone.github.io/xwiki/#/0570_Network_TCP_Header)

## Reference

  - [RFC 9260 - Stream Control Transmission
    Protocol](https://www.rfc-editor.org/rfc/rfc9260)
  - [Linux Kernel
    SCTP](https://www.kernel.org/doc/html/latest/networking/sctp.html)

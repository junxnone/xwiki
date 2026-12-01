-----

| Title     | Network NAT Traversal                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T13:02:55Z`                               |
| Updated @ | `2026-12-01T13:02:55Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/597) |

-----

# NAT 穿透 STUN TURN ICE

NAT 让内网主机共用公网地址，但也带来一个麻烦：**公网上的对端无法主动连到 NAT 后面的主机**。视频通话、P2P
下载、联机游戏、远程桌面要在两个都处于 NAT 后的终端之间直接通信，就需要 **NAT
穿透**。基本的 NAT 概念和 conntrack 见
[NAT](https://junxnone.github.io/linux/#/0272_Tools_Networks_NAT)。

## 问题所在

``` mermaid
flowchart LR
    A["主机 A<br/>192.168.1.10"] --- NA["NAT A<br/>公网 203.0.113.1"]
    B["主机 B<br/>10.0.0.20"] --- NB["NAT B<br/>公网 198.51.100.7"]
    NA --- Internet((互联网))
    NB --- Internet
```

图中：A 和 B 都在各自 NAT 后面。A 向 B 的公网地址发包，NAT B 没有对应的映射，会直接丢弃；两个 NAT
都只允许"内部先发起的连接"的回包进入。要通信，必须让**双方的 NAT 都先建立映射**。

## NAT 的映射类型（回顾）

| 类型    | 行为                              | 穿透难度        |
| ----- | ------------------------------- | ----------- |
| 全锥    | 内部地址端口固定映射到同一外部端口，任何外部主机都可通过它访问 | 容易          |
| 受限锥   | 只有内部主机曾发过包的外部 IP 才能回包           | 需要先向对方发包    |
| 端口受限锥 | 外部 **IP 与端口**都要匹配               | 打洞可行        |
| 对称    | 对不同目的地使用**不同**外部端口              | 无法直接打洞，需要中继 |

表中三列：类型、行为、穿透难度。判断自己的 NAT 类型是第一步，对称 NAT（公司网络、运营商级 CGNAT 常见）基本只能走中继。

## STUN：发现自己的公网地址

**STUN**（Session Traversal Utilities for NAT）让客户端向公网上的 STUN
服务器发一个请求，服务器把"我看到你的源地址是
IP:端口"回给客户端，这叫**服务器反射地址**。客户端就知道了自己在
NAT 外面的映射（UDP 默认端口 3478）。

``` bash
# 用 stunclient 或 Python 查询自己的公网地址和 NAT 类型
sudo apt install stun-client
stunclient stun.l.google.com 19302
```

``` text
Binding test: success
Local address: 192.168.1.10:54321
Mapped address: 203.0.113.1:62000
```

STUN 只做"发现"，不转发数据。若 NAT 是非对称类型，客户端知道映射后，双方交换各自的映射地址（通过信令服务器），就可以尝试互相发包。

## UDP 打洞

两个都在 NAT 后的主机 A 和 B，通过一个公共服务器 S 协调：

``` mermaid
sequenceDiagram
    participant A as 主机 A
    participant NA as NAT A
    participant S as 信令/STUN 服务器
    participant NB as NAT B
    participant B as 主机 B
    A->>S: 注册，得知 A 映射 203.0.113.1:62000
    B->>S: 注册，得知 B 映射 198.51.100.7:51000
    S-->>A: B 的地址是 198.51.100.7:51000
    S-->>B: A 的地址是 203.0.113.1:62000
    A->>NB: 向 B 发 UDP 包（NAT B 此时丢弃，但 NAT A 已建好映射）
    B->>NA: 向 A 发 UDP 包（命中 NAT A 的映射，放行）
    A->>B: 双向直连建立
```

图中：服务器让双方知道对端的外部地址后，A、B **同时**向对方发包。第一个包可能被对方 NAT 丢弃，但已在自己的 NAT
上"打出了洞"（建立了映射并记录对端
IP:端口）；对方的包随后就能通过该映射进入。适用于全锥、受限锥、端口受限锥；对称
NAT 因为端口每次都变，通常失败。

## TURN：中继兜底

当直连失败（对称 NAT、严格防火墙），只能由公网上的 **TURN 服务器中继**：客户端向 TURN
申请一个"中继地址"，所有数据发给中继，由它转发给对端。优点：几乎总能通；缺点：消耗服务器带宽、增加延迟，成本高。

| 方式               | 数据路径       | 成本     | 成功率     |
| ---------------- | ---------- | ------ | ------- |
| 直连（host / srflx） | 端到端        | 低      | 取决于 NAT |
| STUN 打洞          | 端到端        | 低（仅发现） | 中等      |
| TURN 中继          | 经 TURN 服务器 | 高      | 接近 100% |

表中四列：方式、数据路径、成本、成功率。典型部署里 80% 左右的会话可以直连，剩余走 TURN。

## ICE：综合方案

**ICE**（Interactive Connectivity Establishment，RFC 8445）把上面的方法整合起来：

1.  **收集候选地址**：
      - **host**：本机网卡地址；
      - **srflx**（server reflexive）：通过 STUN 得到的公网映射地址；
      - **relay**：TURN 分配的中继地址；
2.  通过信令通道（SDP）交换候选；
3.  **连通性检查**：双方对所有候选对（本地候选 × 对端候选）依次发 STUN 绑定请求，测试哪些能通；
4.  按优先级（host \> srflx \> relay）选最佳可用候选对，开始传输媒体；
5.  网络变化时可 **ICE 重启**。

WebRTC 就是使用 ICE 的典型：浏览器内置了整套流程。

``` javascript
const pc = new RTCPeerConnection({
  iceServers: [
    { urls: "stun:stun.l.google.com:19302" },
    { urls: "turn:turn.example.com:3478", username: "user", credential: "pass" }
  ]
});
pc.onicecandidate = e => e.candidate && console.log(e.candidate.candidate);
// 打印如：candidate:... 1 udp 2122260223 192.168.1.10 54321 typ host
//        candidate:... 1 udp 1686052607 203.0.113.1 62000 typ srflx
//        candidate:... 1 udp 41885439 198.51.100.50 49152 typ relay
```

排查时 Chrome 的 `chrome://webrtc-internals` 可看到每个候选对的检查状态。

## 搭建 STUN/TURN：coturn

``` bash
sudo apt install coturn
# /etc/turnserver.conf（示例）
#   listening-port=3478
#   realm=example.com
#   fingerprint
#   lt-cred-mech
#   user=demo:demo-pass
#   min-port=49152
#   max-port=65535
sudo systemctl enable --now coturn
# 防火墙需放行 3478/udp,tcp 与中继端口范围
turnutils_uclient -u demo -w demo-pass <server-ip>
```

生产环境应使用 TLS（5349 端口）、短期动态凭证（REST API）与带宽/配额限制，避免被滥用为开放中继。

## 其他相关技术

  - **端口映射协议**：UPnP IGD、NAT-PMP、PCP，让内网主机请求路由器自动创建端口映射；
  - **反向连接 / 中继穿透**：frp、ngrok、Tailscale DERP、WireGuard + 中继；
  - **IPv6**：无需 NAT，但仍要防火墙放行（主机防火墙默认入站拒绝，也需要类似"打洞"的出站触发或显式放行）；
  - **CGNAT**：运营商级 NAT（100.64.0.0/10），多数为对称或端口受限，直连成功率较低。

## 常见问题

1.  **视频通话没有画面**：ICE 未成功，缺少可用 TURN 或 UDP 被封，需要 TCP/TLS 443 的 TURN；
2.  **同一个公网下两个设备互相连不上**：NAT 不支持**发夹**（hairpin）回环，应优先使用 host 候选（内网地址）；
3.  **映射过期**：NAT 的 UDP 映射空闲后消失（常 30 秒），需周期性保活包；
4.  **对称 NAT 检测**：用多个 STUN 服务器查询，若映射端口不同则为对称。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「3
网络层」章节。

## 相关文章

  - 上一篇：[DHCP](https://junxnone.github.io/xwiki/#/0596_Network_DHCP)
  - [UDP 协议](https://junxnone.github.io/xwiki/#/0581_Network_UDP)
  - [NAT](https://junxnone.github.io/linux/#/0272_Tools_Networks_NAT)

## Reference

  - [RFC 8445 - ICE](https://www.rfc-editor.org/rfc/rfc8445)
  - [RFC 8489 - STUN](https://www.rfc-editor.org/rfc/rfc8489)
  - [RFC 8656 - TURN](https://www.rfc-editor.org/rfc/rfc8656)
  - [RFC 4787 - NAT Behavioral Requirements for
    UDP](https://www.rfc-editor.org/rfc/rfc4787)
  - [coturn](https://github.com/coturn/coturn)

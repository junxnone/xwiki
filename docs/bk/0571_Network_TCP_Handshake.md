-----

| Title     | Network TCP Handshake                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T12:24:53Z`                               |
| Updated @ | `2026-12-01T12:24:53Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/571) |

-----

# TCP 三次握手与四次挥手

TCP 是面向连接的：数据传输前要**建立连接**，传完后要**关闭连接**。建立用三次握手，关闭用四次挥手。

## 三次握手：建立连接

``` mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务端
    Note over S: LISTEN
    C->>S: SYN, seq=x
    Note over C: SYN_SENT
    S->>C: SYN+ACK, seq=y, ack=x+1
    Note over S: SYN_RCVD
    C->>S: ACK, seq=x+1, ack=y+1
    Note over C,S: ESTABLISHED
```

图中：纵轴是时间。客户端发 SYN 并携带自己的初始序号 $x$；服务端回 SYN+ACK，确认 $x+1$ 并携带自己的初始序号
$y$；客户端再发 ACK 确认 $y+1$。此后双方都进入 `ESTABLISHED`，可以收发数据。

其中：

  - $x$、$y$：客户端和服务端各自**随机**选择的初始序号（ISN），随机是为了避免旧连接的残留包被误认为新连接的数据，也增加被伪造的难度；
  - SYN 虽然不带数据，但**消耗一个序号**，所以确认号是 $x+1$、$y+1$。

### 为什么是三次，而不是两次？

  - 要确认**双方都具备收发能力**：客户端发 → 服务端收到（服务端知道客户端能发、自己能收）；服务端发 →
    客户端收到（客户端知道两端都通）；客户端再发 ACK →
    服务端才知道**客户端也收到了**自己的 SYN；
  - 防止**历史重复连接**：网络里延迟的旧 SYN
    到达服务端时，若只有两次握手，服务端会直接建立一个没人用的连接；三次握手时客户端能识别序号不对，回
    RST 终止；
  - 同步**双方的初始序号**，两个方向各需要一次"发起 + 确认"，其中服务端的 SYN 与 ACK 合并成一个包，所以总共三次。

### 握手时协商的内容

SYN 和 SYN+ACK 里带有 MSS、窗口缩放、SACK、时间戳等选项（见 [TCP
报文格式](https://junxnone.github.io/xwiki/#/0570_Network_TCP_Header)）。握手耗时约为
**1 个 RTT**，所以每次新建连接都会增加一次往返延迟；**TCP Fast Open** 允许在 SYN 里携带数据，复用 cookie
省掉这一次往返。

### 半连接队列与全连接队列

服务端内核为握手维护两个队列：

| 队列               | 存放什么                                        | 溢出后果                       |
| ---------------- | ------------------------------------------- | -------------------------- |
| 半连接队列（SYN 队列）    | 收到 SYN、已回 SYN+ACK、等待客户端 ACK 的连接（`SYN_RCVD`） | SYN 被丢弃；SYN Flood 攻击就是填满它  |
| 全连接队列（accept 队列） | 握手完成、等待应用 `accept()` 取走的连接                  | 默认丢弃最后一个 ACK，客户端以为已连接，之后重传 |

表中三列：队列、内容、溢出后果。相关参数：`net.ipv4.tcp_max_syn_backlog`、`net.core.somaxconn`
和应用 `listen(fd, backlog)` 的 backlog，实际全连接队列上限取两者较小值。

``` bash
ss -ltn                                   # 监听套接字：Recv-Q = 当前全连接队列长度，Send-Q = 队列上限
nstat -az TcpExtListenOverflows TcpExtListenDrops    # 全连接队列溢出次数
sysctl net.ipv4.tcp_syncookies            # 1 = 半连接队列满时启用 SYN Cookie，无需保存状态也能抵御 SYN Flood
sysctl net.ipv4.tcp_synack_retries        # SYN+ACK 重传次数（默认 5）
sysctl net.ipv4.tcp_syn_retries           # 客户端 SYN 重传次数（默认 6，总等待约 127 秒）
```

SYN 重传的间隔是 1、2、4、8… 秒指数退避，这就是"连接一个不通的地址要等一两分钟才报超时"的原因。

## 四次挥手：关闭连接

``` mermaid
sequenceDiagram
    participant A as 主动关闭方
    participant B as 被动关闭方
    A->>B: FIN, seq=u
    Note over A: FIN_WAIT_1
    B->>A: ACK, ack=u+1
    Note over A: FIN_WAIT_2
    Note over B: CLOSE_WAIT（应用还可继续发数据）
    B->>A: FIN, seq=v
    Note over B: LAST_ACK
    A->>B: ACK, ack=v+1
    Note over A: TIME_WAIT（等待 2MSL）
    Note over B: CLOSED
```

图中：主动关闭方先发 FIN 表示"我没有数据要发了"；对方先回 ACK，此时对方**可能还有数据要发**，所以不能立即一起发
FIN；等对方应用也调用 `close()` 后再发自己的 FIN；主动方回 ACK 后进入
`TIME_WAIT`，等待一段时间才真正关闭。

### 为什么是四次？

TCP 是**全双工**的，每个方向的关闭是独立的：一方发 FIN
只表示"我这个方向发完了"（**半关闭**），另一方可能还要继续发送。所以两个方向各需要"FIN
+ ACK"，共四个报文。当被动方没有数据要发时，它的 ACK 和 FIN 可能合并，看起来像三次挥手。

### 其他关闭方式

  - **同时关闭**：双方同时发 FIN，都进入 `CLOSING` 状态，各自收到对方的 ACK 后进入 `TIME_WAIT`；
  - **RST 强制关闭**：直接丢弃连接，不经过挥手，对端会收到 `Connection reset by
    peer`。出现于：向未监听端口发 SYN、应用在有未读数据时
    `close()`、`SO_LINGER` 设为 0、防火墙/中间设备注入、对已关闭连接继续发数据；
  - **半关闭**：`shutdown(fd, SHUT_WR)` 只关闭发送方向，仍可接收，用于"我发完了，等你把结果发完"的协议（如
    `nc` 的 `-N`）。

## 用命令观察

``` bash
# 抓握手与挥手（只看带 SYN / FIN / RST 标志的包）
sudo tcpdump -ni eth0 'tcp port 8080 and (tcp[tcpflags] & (tcp-syn|tcp-fin|tcp-rst) != 0)'
# 模拟：起一个服务并连接
nc -l 8080 &            # 服务端（某些 nc 需要 -p）
nc 127.0.0.1 8080       # 客户端；Ctrl-D 触发 FIN
ss -tan 'sport = :8080 or dport = :8080'     # 观察状态变化：ESTAB → FIN-WAIT-2 / CLOSE-WAIT → TIME-WAIT
```

## 常见问题

1.  **`connect` 超时**：SYN 发出但没有 SYN+ACK——目标不可达、防火墙丢弃、服务未启动不会超时（会立刻
    RST，表现为 `Connection refused`）。
2.  **`Connection refused`**：收到 RST，端口没有进程监听或被防火墙 reject。
3.  **握手成功但随后读不到数据**：可能是应用阻塞、全连接队列里没被 accept，或中间设备（NAT、负载均衡）不转发数据。
4.  **大量 `SYN_RECV`**：可能遭遇 SYN Flood，或后端处理慢；见上文队列和 SYN Cookie。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「4
传输层」章节。

## 相关文章

  - 上一篇：[TCP
    报文格式](https://junxnone.github.io/xwiki/#/0570_Network_TCP_Header)
  - 下一篇：[TCP 状态机与
    TIME\_WAIT](https://junxnone.github.io/xwiki/#/0572_Network_TCP_State)
  - [ss](https://junxnone.github.io/linux/#/0266_Tools_Networks_ss)

## Reference

  - [RFC 9293 - Transmission Control Protocol
    (TCP)](https://www.rfc-editor.org/rfc/rfc9293)
  - [RFC 7413 - TCP Fast Open](https://www.rfc-editor.org/rfc/rfc7413)
  - [RFC 4987 - TCP SYN Flooding Attacks and Common
    Mitigations](https://www.rfc-editor.org/rfc/rfc4987)

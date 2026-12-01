-----

| Title     | Network TCP Keepalive                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T12:25:26Z`                               |
| Updated @ | `2026-12-01T12:25:26Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/578) |

-----

# TCP Keepalive

TCP
连接建立后，如果双方都不发数据，**协议本身不会产生任何流量**。一端宕机、断电、被拔网线，另一端不会知道，连接会"半开"地一直保留。**Keepalive**
是 TCP 的保活机制：连接空闲一段时间后，主动发探测包确认对端是否还活着。

## 为什么需要

  - 检测**对端异常消失**（宕机、断网），及时释放服务端资源；
  - 防止 **NAT / 防火墙** 因连接长时间空闲而删除映射（它们通常只保留几分钟到几小时），导致连接"悄悄失效"；
  - 服务端发现客户端早已不在，避免连接数和内存泄漏。

## 工作原理

``` mermaid
sequenceDiagram
    participant A as 本端（开启 keepalive）
    participant B as 对端
    Note over A,B: 连接空闲 tcp_keepalive_time 秒（默认 7200）
    A->>B: keepalive 探测（seq = 已发送最大序号 - 1，0 字节数据）
    B-->>A: ACK（对端正常）
    Note over A,B: 重新开始计时
    Note over A,B: 若对端无响应
    A->>B: 探测，等待 tcp_keepalive_intvl 秒（默认 75）
    A->>B: 重复探测 tcp_keepalive_probes 次（默认 9）
    Note over A: 仍无响应 → 认为连接已死，关闭并通知应用
```

图中：连接空闲超过 $T\_{\\text{idle}}$ 才开始探测；对端回 ACK 则一切正常并重新计时；若没有响应则每隔
$T\_{\\text{intvl}}$ 重试，连续 $N$ 次都失败才判定连接死亡。

判定一个静默死亡的连接所需的总时间：

$$ T\_{\\text{detect}} = T\_{\\text{idle}} + N \\times
T\_{\\text{intvl}} $$

其中：

  - $T\_{\\text{detect}}$：从最后一次通信到判定连接已死的总时间；
  - $T\_{\\text{idle}}$：空闲多久后开始探测（`tcp_keepalive_time`，默认 7200 秒）；
  - $N$：探测次数（`tcp_keepalive_probes`，默认 9）；
  - $T\_{\\text{intvl}}$：探测间隔（`tcp_keepalive_intvl`，默认 75 秒）。

默认值下 $7200+9\\times75=7875$ 秒，约 **2 小时 11 分**——对多数业务太长。

对端对探测的几种响应：

| 响应     | 含义            | 本端的处理                       |
| ------ | ------------- | --------------------------- |
| 正常 ACK | 对端存活          | 重新计时                        |
| RST    | 对端重启过，已没有这个连接 | 关闭连接，应用收到 `ECONNRESET`      |
| 没有任何响应 | 对端宕机或网络不通     | 按间隔重试，最终关闭，应用收到 `ETIMEDOUT` |

表中三列：响应、含义、本端的处理。

## Linux 参数

``` bash
sysctl net.ipv4.tcp_keepalive_time      # 空闲多久开始探测（秒），默认 7200
sysctl net.ipv4.tcp_keepalive_intvl     # 探测间隔，默认 75
sysctl net.ipv4.tcp_keepalive_probes    # 探测次数，默认 9
# 缩短为：空闲 60 秒后开始，每 10 秒一次，3 次失败即断开 → 约 90 秒检测到死连接
sudo sysctl -w net.ipv4.tcp_keepalive_time=60 net.ipv4.tcp_keepalive_intvl=10 net.ipv4.tcp_keepalive_probes=3
```

**这些 sysctl 只对"开启了 `SO_KEEPALIVE` 的套接字"生效**，并且是系统默认值；应用可以逐个套接字覆盖：

``` c
int on = 1, idle = 60, intvl = 10, cnt = 3;
setsockopt(fd, SOL_SOCKET,  SO_KEEPALIVE,  &on,    sizeof(on));
setsockopt(fd, IPPROTO_TCP, TCP_KEEPIDLE,  &idle,  sizeof(idle));
setsockopt(fd, IPPROTO_TCP, TCP_KEEPINTVL, &intvl, sizeof(intvl));
setsockopt(fd, IPPROTO_TCP, TCP_KEEPCNT,   &cnt,   sizeof(cnt));
```

``` python
sock.setsockopt(socket.SOL_SOCKET, socket.SO_KEEPALIVE, 1)
sock.setsockopt(socket.IPPROTO_TCP, socket.TCP_KEEPIDLE, 60)
sock.setsockopt(socket.IPPROTO_TCP, socket.TCP_KEEPINTVL, 10)
sock.setsockopt(socket.IPPROTO_TCP, socket.TCP_KEEPCNT, 3)
```

很多软件也有自己的开关：SSH 的 `ServerAliveInterval` /
`ClientAliveInterval`（应用层心跳）、Nginx 的
`so_keepalive`、MySQL/Redis 的 `tcp-keepalive` 等。

## 查看哪些连接开启了 keepalive

``` bash
ss -tno state established              # -o 显示定时器：timer:(keepalive,6min3sec,0)
ss -tnoe state established | head      # 还能看到 uid、inode
```

`timer:(keepalive,57sec,0)` 表示该连接启用了 keepalive，距下次探测还有 57 秒，已发出 0
个未响应探测。没有该字段说明应用没有开启 `SO_KEEPALIVE`。

## TCP Keepalive 与应用层心跳

| TCP keepalive                 | 应用层心跳                                                    |
| ----------------------------- | -------------------------------------------------------- |
| 只能证明**对端 TCP 栈**还在，不能证明应用还正常  | 能证明**应用进程**可以处理请求                                        |
| 默认间隔很长，粒度粗                    | 间隔、超时可自由控制                                               |
| 对 NAT 保活有效，但探测包是 0 字节，有些设备会忽略 | 带真实数据，更可靠地刷新 NAT 映射                                      |
| 无需改应用协议（只要开 socket 选项）        | 需要协议支持（如 WebSocket ping/pong、HTTP/2 PING、gRPC keepalive） |

表中两列：TCP Keepalive 与应用层心跳，逐行对比。实际系统常**两者并用**：TCP keepalive
兜底回收资源，应用心跳快速检测业务失效并触发重连。

## 常见问题

1.  **连接在空闲几分钟后被"悄悄断开"**：中间 NAT / 负载均衡的空闲超时（云厂商 LB 常为 60 秒到 350
    秒）；`tcp_keepalive_time` 要**小于**这个值。
2.  **设置了 sysctl 却没效果**：应用没有 `SO_KEEPALIVE`；已建立的连接也不会应用新值（要重建连接）。
3.  **keepalive 会增加流量吗**：每次探测约 60 字节，间隔很长，开销可以忽略；但海量连接的服务端要注意探测的总数。
4.  **`ETIMEDOUT` 与 keepalive 的区别**：数据发送阶段的重传超时由 `tcp_retries2` 控制（见
    [重传](https://junxnone.github.io/xwiki/#/0576_Network_TCP_Retransmission)），而空闲阶段才轮到
    keepalive；也可以用 `TCP_USER_TIMEOUT` 控制"发送数据后多久未确认就断开"。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「4
传输层」章节。

## 相关文章

  - 上一篇：[TCP Nagle
    与延迟确认](https://junxnone.github.io/xwiki/#/0577_Network_TCP_Nagle)
  - 下一篇：[TCP
    参数调优](https://junxnone.github.io/xwiki/#/0579_Network_TCP_Tuning)
  - [ss](https://junxnone.github.io/linux/#/0266_Tools_Networks_ss)
  - [SSH](https://junxnone.github.io/linux/#/0011_Tools_Remote_ssh)

## Reference

  - [RFC 1122 - Requirements for Internet Hosts (TCP
    Keep-Alives)](https://www.rfc-editor.org/rfc/rfc1122#section-4.2.3.6)
  - [TCP Keepalive HOWTO](https://tldp.org/HOWTO/TCP-Keepalive-HOWTO/)
  - [tcp(7) - Linux manual
    page](https://man7.org/linux/man-pages/man7/tcp.7.html)

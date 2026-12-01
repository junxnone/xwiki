-----

| Title     | Network TCP State                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T12:24:56Z`                               |
| Updated @ | `2026-12-01T12:24:56Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/572) |

-----

# TCP 状态机与 TIME\_WAIT

TCP 连接在生命周期里会经历一系列**状态**。`ss`、`netstat` 看到的
`ESTAB`、`TIME-WAIT`、`CLOSE-WAIT`
就是这些状态。读懂状态机，是排查"连接数暴涨""端口耗尽""连接关不掉"的基础。

## 11 种状态

``` mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> LISTEN: 被动打开 listen()
    CLOSED --> SYN_SENT: 主动打开 connect() / 发 SYN
    LISTEN --> SYN_RCVD: 收到 SYN / 发 SYN+ACK
    SYN_SENT --> ESTABLISHED: 收到 SYN+ACK / 发 ACK
    SYN_RCVD --> ESTABLISHED: 收到 ACK
    ESTABLISHED --> FIN_WAIT_1: close() / 发 FIN
    ESTABLISHED --> CLOSE_WAIT: 收到 FIN / 发 ACK
    FIN_WAIT_1 --> FIN_WAIT_2: 收到 ACK
    FIN_WAIT_2 --> TIME_WAIT: 收到 FIN / 发 ACK
    CLOSE_WAIT --> LAST_ACK: close() / 发 FIN
    LAST_ACK --> CLOSED: 收到 ACK
    TIME_WAIT --> CLOSED: 等待 2MSL
```

图中：箭头上是"触发事件 / 动作"。左侧是主动打开（客户端）路径，右侧是被动打开（服务端）路径；下半部分是关闭过程：主动关闭方经过
`FIN_WAIT_1 → FIN_WAIT_2 → TIME_WAIT`，被动关闭方经过 `CLOSE_WAIT →
LAST_ACK`。为保持图简洁，省略了同时关闭用到的 `CLOSING` 状态。

| 状态           | 含义                   | 说明                                    |
| ------------ | -------------------- | ------------------------------------- |
| LISTEN       | 服务端等待连接              | `ss -ltn` 能看到                         |
| SYN\_SENT    | 已发 SYN，等待对方回应        | 长时间停留 = 对端无响应                         |
| SYN\_RCVD    | 已收 SYN 并回 SYN+ACK    | 大量出现需警惕 SYN Flood                     |
| ESTABLISHED  | 连接已建立                | 正常收发数据                                |
| FIN\_WAIT\_1 | 已发 FIN，等对方 ACK       | 一般很短                                  |
| FIN\_WAIT\_2 | 己方 FIN 已被确认，等对方 FIN  | 对方不发 FIN 会一直停留，受 `tcp_fin_timeout` 限制 |
| CLOSE\_WAIT  | 收到对方 FIN，等**本地应用**关闭 | 堆积 = 应用没调用 `close()`                  |
| LAST\_ACK    | 已发 FIN，等最后的 ACK      | 一般很短                                  |
| CLOSING      | 双方同时发 FIN            | 罕见                                    |
| TIME\_WAIT   | 主动关闭方等待 2MSL         | 短连接多时数量庞大                             |
| CLOSED       | 无连接                  | 看不到                                   |

表中三列：状态、含义、说明。

## TIME\_WAIT：为什么要等

主动关闭方发出最后一个 ACK 后，不会立刻释放连接，而是停留 `TIME_WAIT` 约 **2MSL**（Linux 固定为 60 秒）：

  - **MSL**（Maximum Segment Lifetime）：一个报文在网络中最长存活时间；
  - 原因一：**保证最后一个 ACK 能到达**。如果 ACK 丢了，对方会重发 FIN，此时主动方仍保留状态才能再次回
    ACK，否则对方会收到 RST、以为异常关闭；
  - 原因二：**让旧连接的残留报文在网络里消失**。否则同一四元组的新连接可能收到旧连接延迟到达的数据，造成混乱。

$$ T\_{\\text{TIME\_WAIT}} = 2 \\times \\text{MSL} $$

其中：

  - $T\_{\\text{TIME\_WAIT}}$：连接在 TIME\_WAIT 中停留的时间，Linux 固定为 60
    秒（`TCP_TIMEWAIT_LEN`，不能通过 sysctl 修改）；
  - $\\text{MSL}$：报文最长生存时间，RFC 建议 2 分钟，Linux 实现取 30 秒。

## TIME\_WAIT 太多怎么办

``` bash
ss -tan state time-wait | wc -l              # TIME_WAIT 数量
ss -s                                        # 汇总，其中 timewait 一项
sysctl net.ipv4.ip_local_port_range          # 临时端口范围
```

TIME\_WAIT 本身**正常**，占用资源很小（每个约几百字节，内核有 `tcp_max_tw_buckets`
上限）。问题出现在：**客户端短连接极多，同一个目标 `IP:端口` 的四元组被耗尽**：

$$ R\_{\\max} \\approx
\\frac{P\_{\\text{range}}}{T\_{\\text{TIME\_WAIT}}} $$

其中：

  - $R\_{\\max}$：对同一目标每秒能新建的最大连接数；
  - $P\_{\\text{range}}$：可用临时端口数，默认约 28000（32768–60999）；
  - $T\_{\\text{TIME\_WAIT}}$：TIME\_WAIT 时长 60 秒。

按默认值，对同一个目标每秒最多约 $28000/60\\approx 470$ 个新连接。超过就会出现 `Cannot assign
requested address`。对策（按推荐顺序）：

1.  **使用长连接 / 连接池 / HTTP keep-alive**，从根本上减少新建连接；
2.  扩大端口范围：`sysctl -w net.ipv4.ip_local_port_range="1024 65000"`；
3.  增加客户端源 IP 或目标 IP / 端口数量，使四元组空间变大；
4.  `net.ipv4.tcp_tw_reuse=1`：允许客户端在 TIME\_WAIT 超过 1
    秒、且时间戳更大时复用该四元组做**出站**新连接（需要开启
    `tcp_timestamps`，对服务端入站无效）；
5.  让**服务端**先关闭连接，把 TIME\_WAIT 转移到服务端（服务端只受内存影响，不受端口影响）——但这会增加服务端的
    TIME\_WAIT 数量。

**不要**使用 `net.ipv4.tcp_tw_recycle`（在 NAT 环境下会造成连接随机失败，Linux 4.12
起已移除）；也不要用 `SO_LINGER` 设 0 强制 RST 来"回避"
TIME\_WAIT，它会丢弃未发送的数据。

## CLOSE\_WAIT 堆积

`CLOSE_WAIT` 表示：**对方已关闭，本地应用还没有 `close()`**。内核不会自己清理，几乎总是**应用
bug**（忘记关闭套接字、连接池泄漏、线程卡住）：

``` bash
ss -tanp state close-wait                   # 找到是哪个进程持有这些连接
ss -tanp state close-wait | awk 'NR>1{print $NF}' | sort | uniq -c | sort -rn | head
lsof -p <PID> | grep -c CLOSE_WAIT
```

处理：定位进程并修复代码（确保异常路径也关闭连接），临时可重启进程释放。

## FIN\_WAIT\_2 与孤儿连接

应用已 `close()` 但对方一直不发 FIN，连接停留 `FIN_WAIT_2`；这类脱离应用的**孤儿连接**受
`net.ipv4.tcp_fin_timeout`（默认 60 秒）和 `tcp_max_orphans` 限制。大量
`FIN_WAIT_2` 说明对端异常或中间设备吞掉了 FIN。

## 常用观察命令

``` bash
ss -tan | awk 'NR>1{c[$1]++} END{for(s in c) print s, c[s]}'      # 各状态计数
watch -n1 'ss -s'
cat /proc/net/sockstat                                            # 内核的套接字统计（TCP: inuse, orphan, tw, alloc）
nstat -az TcpExtTW TcpExtTWRecycled TcpExtTCPTimeWaitOverflow     # TIME_WAIT 相关累计计数
```

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「4
传输层」章节。

## 相关文章

  - 上一篇：[TCP
    三次握手与四次挥手](https://junxnone.github.io/xwiki/#/0571_Network_TCP_Handshake)
  - 下一篇：[TCP
    可靠传输](https://junxnone.github.io/xwiki/#/0573_Network_TCP_Reliable)
  - [ss](https://junxnone.github.io/linux/#/0266_Tools_Networks_ss)
  - [sysctl
    参数](https://junxnone.github.io/linux/#/0357_Linux_Kernel_sysctl)

## Reference

  - [RFC 9293 - Transmission Control Protocol
    (TCP)](https://www.rfc-editor.org/rfc/rfc9293)
  - [RFC 6191 - Reducing the TIME-WAIT State Using TCP
    Timestamps](https://www.rfc-editor.org/rfc/rfc6191)
  - [Linux ip-sysctl -
    tcp](https://www.kernel.org/doc/html/latest/networking/ip-sysctl.html)

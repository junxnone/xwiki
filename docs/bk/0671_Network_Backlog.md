-----

| Title     | Network Backlog                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:43:29Z`                               |
| Updated @ | `2026-12-01T14:43:29Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/671) |

-----

# 连接队列 backlog

服务端 `listen()`
之后，内核替它维护**两个队列**来缓冲还没被应用处理的新连接。这两个队列满了，新连接会被丢弃，表现为"偶发连接超时
/ 重试""高峰期连不上"，是高并发服务器**最常见的隐形瓶颈之一**。握手本身见 [TCP
三次握手](https://junxnone.github.io/xwiki/#/0571_Network_TCP_Handshake)。

## 两个队列

``` mermaid
sequenceDiagram
    participant C as 客户端
    participant K as 内核
    participant A as 应用（accept）
    C->>K: SYN
    Note over K: 创建半连接，放入【SYN 队列】
    K-->>C: SYN+ACK
    C->>K: ACK（三次握手完成）
    Note over K: 移入【accept 队列（全连接队列）】
    A->>K: accept()
    K-->>A: 取出一个已建立的连接
```

图中：收到 SYN 后连接进入**半连接队列（SYN 队列）**；客户端 ACK 到达、握手完成后，连接转入**全连接队列（accept
队列）**；应用调用 `accept()` 时才从中取走。

| 队列                 | 存放                                     | 长度由什么决定                                                  |
| ------------------ | -------------------------------------- | -------------------------------------------------------- |
| **SYN 队列**（半连接）    | 收到 SYN、已回 SYN+ACK、等待最后 ACK（`SYN_RECV`） | `net.ipv4.tcp_max_syn_backlog`，并受 `somaxconn`、backlog 约束 |
| **accept 队列**（全连接） | 握手完成（`ESTABLISHED`）、等待应用 `accept()`    | $\\min(\\text{backlog},\\ \\text{net.core.somaxconn})$   |

表中三列：队列、存放、长度由什么决定。

$$ Q\_{\\text{accept}} = \\min\\big(\\text{listen 的 backlog},\\
\\text{somaxconn}\\big) $$

其中：`backlog` 是应用调用 `listen(fd, backlog)` 时传入的值；`somaxconn`
是系统上限（`net.core.somaxconn`，Linux 5.4 起默认 4096，旧内核
128）。**必须两个都调大**才有用：很多程序默认 backlog 很小（如 Python
`socket.listen()` 默认约 128；Nginx 默认 511；Redis 511；Go `net.Listen` 读取系统
`somaxconn`）。

## 队列满了会怎样

  - **SYN 队列满**：新 SYN 被丢弃（或启用 `tcp_syncookies` 后用 Cookie 继续握手，不占队列）；客户端
    SYN 重传（1、2、4 秒…），表现为连接**变慢**；
  - **accept 队列满**：
      - 默认（`tcp_abort_on_overflow=0`）：服务端**丢弃客户端的最终 ACK**（或丢弃新
        SYN），客户端以为已建立连接（因它已收到
        SYN+ACK），发送数据后收不到响应，服务端在一段时间后重发
        SYN+ACK，客户端再回 ACK——看起来像**偶发的几秒延迟、超时**；
      - `tcp_abort_on_overflow=1`：直接回 **RST**，客户端立刻看到 `Connection
        reset`（更明确，但更激进）。

## 如何观察

``` bash
ss -ltn                                  # 对 LISTEN 状态：Recv-Q = 当前 accept 队列中等待的连接数；Send-Q = 队列上限（有效 backlog）
# State  Recv-Q Send-Q  Local Address:Port
# LISTEN 0      511     0.0.0.0:80          ← 空闲；队列上限 511
# LISTEN 512    511     0.0.0.0:8080        ← Recv-Q 已超上限：队列溢出中
nstat -az TcpExtListenOverflows TcpExtListenDrops       # 全连接队列溢出 / 丢弃的累计次数（两次差值）
nstat -az TcpExtTCPReqQFullDrop TcpExtTCPReqQFullDoCookies  # SYN 队列相关
ss -s                                    # synrecv 数量
ss -tn state syn-recv | wc -l            # 半连接数量
netstat -s | grep -i -E "listen|overflow|SYN"
dmesg -T | grep -i "SYN flooding"        # "Possible SYN flooding on port N. Sending cookies."
```

判断：

  - `ss -ltn` 中 **Recv-Q 经常接近或超过 Send-Q**：accept 队列堆积，应用 `accept()` 太慢；
  - `ListenOverflows` 持续增长：丢了连接；
  - 大量 `SYN-RECV`：SYN Flood 攻击或后端慢，见 [常见网络攻击 DDoS
    中间人](https://junxnone.github.io/xwiki/#/0647_Network_Attacks_DDoS_MITM)。

## 根因与对策

| 原因                                           | 对策                                                                                                                               |
| -------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **应用 `accept()` 太慢**（线程忙、事件循环被阻塞、单线程 accept） | 优化应用：独立 accept 线程、多进程 / 多 Reactor、`SO_REUSEPORT`，见 [Reactor 模型](https://junxnone.github.io/xwiki/#/0685_Network_Reactor_Pattern) |
| backlog 太小                                   | 调大应用的 `listen` backlog（Nginx `listen ... backlog=4096`、Redis `tcp-backlog`、Java `ServerSocket(port, backlog)`）                   |
| `somaxconn` 太小                               | `sysctl -w net.core.somaxconn=8192`（已运行的进程需**重启或重新 listen** 才生效）                                                                 |
| 突发流量（秒杀、重启后惊群）                               | 增大队列 + 限流 + 水平扩容                                                                                                                 |
| CPU 被占满                                      | 扩容、降低其他负载                                                                                                                        |
| SYN Flood                                    | 保持 `tcp_syncookies=1`、`tcp_max_syn_backlog` 调大、防火墙限速、上游清洗                                                                        |

表中两列：原因、对策。

### 具体配置

``` bash
sudo sysctl -w net.core.somaxconn=8192 net.ipv4.tcp_max_syn_backlog=8192
# Nginx
#   listen 80 backlog=8192 reuseport;
# Redis
#   tcp-backlog 8192
# Go：net.Listen 使用系统 somaxconn，无需设置
# Java（Tomcat）：<Connector acceptCount="8192" ...>
# Python
#   s.listen(8192)
# systemd 服务重启后生效；验证
ss -ltn 'sport = :80'
```

## 实验：人为制造溢出

``` bash
# 一个不 accept 的服务端：backlog=1，监听后睡眠
python3 - <<'EOF' &
import socket, time
s = socket.socket(); s.bind(("127.0.0.1", 9100)); s.listen(1); time.sleep(120)
EOF
sleep 1
# 并发发起多个连接，不发送数据
for i in $(seq 1 6); do (nc -w 1 127.0.0.1 9100 </dev/null; echo "client $i exit=$?") & done; wait
ss -ltn 'sport = :9100'                      # Recv-Q 已达上限（backlog+1）
nstat -az TcpExtListenOverflows TcpExtListenDrops
ss -tn 'dport = :9100' | awk '{print $1}' | sort | uniq -c        # 部分连接停留在 SYN-SENT（服务端丢 ACK / SYN）
```

实际队列容量 = backlog + 1（语义细节），超出的连接在客户端表现为卡在 `SYN-SENT` 或 `ESTAB` 但没响应。

## 与应用其他参数的关系

  - **文件描述符上限**：`accept()` 失败返回 `EMFILE`（Too many open
    files）时，队列也会堆积——同时检查 `ulimit
    -n`、`LimitNOFILE`；
  - **`SO_REUSEPORT`**：多个进程各有独立的 accept 队列，由内核哈希分配，队列压力被分散；
  - **反向代理 / 负载均衡**也有自己的队列与最大连接数（Nginx `worker_connections`、HAProxy
    `maxconn`）；
  - **云负载均衡**可能有独立的连接限制。

## 常见问题

1.  **调大 `somaxconn` 无效**：应用的 `listen` backlog 没改；进程没重启；
2.  **容器内修改**：`net.core.somaxconn` 是命名空间化参数，Kubernetes 需通过
    `securityContext.sysctls` 或 initContainer；
3.  **`Recv-Q` 非 0 一直不降**：应用卡住（死锁 / 线程池耗尽）；
4.  **压测时前几秒一堆超时**：瞬时并发超过队列，预热、增大队列、分批发压；
5.  **监控**：把 `ListenOverflows` 的增量加进告警。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「8
内核网络栈」章节。

## 相关文章

  - [TCP
    三次握手与四次挥手](https://junxnone.github.io/xwiki/#/0571_Network_TCP_Handshake)
  - [sysctl
    网络参数](https://junxnone.github.io/xwiki/#/0670_Network_Sysctl)
  - [ss](https://junxnone.github.io/linux/#/0266_Tools_Networks_ss)

## Reference

  - [listen(2) - Linux manual
    page](https://man7.org/linux/man-pages/man2/listen.2.html)
  - [How TCP backlog works in
    Linux](http://veithen.io/2014/01/01/how-tcp-backlog-works-in-linux.html)
  - [Linux ip-sysctl - tcp\_max\_syn\_backlog /
    somaxconn](https://www.kernel.org/doc/html/latest/networking/ip-sysctl.html)

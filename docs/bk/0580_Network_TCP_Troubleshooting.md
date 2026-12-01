-----

| Title     | Network TCP Troubleshooting                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T12:25:33Z`                               |
| Updated @ | `2026-12-01T12:25:33Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/580) |

-----

# TCP 常见故障排查

遇到"网络慢""连不上""连接老断"，按**分层、由近及远**的思路排查：先确认是不是 TCP 层的问题，再用状态、计数和抓包定位。本文把前面的
TCP 知识串成一套排查流程。

## 排查思路

``` mermaid
flowchart TD
    A[现象] --> B{能建立连接吗?}
    B -- 不能 --> C[看 connect 的报错: refused / timeout / unreachable]
    B -- 能 --> D{传输过程中有问题?}
    D -- 慢 --> E[看重传 窗口 RTT 带宽]
    D -- 断 --> F[看 RST FIN keepalive 空闲超时]
    D -- 卡住不动 --> G[看 零窗口 队列 应用阻塞]
    C --> H[抓包确认 SYN 是否发出 SYN+ACK 是否返回]
    E --> H
    F --> H
    G --> H
```

图中：先按现象分成"连不上、慢、断、卡住"四类，各自检查对应指标，仍无法确定时都回到**抓包**这一步，用实际的报文来证实或排除猜测。

## 一、连不上

| 报错                                            | 含义                                    | 排查                                                                        |
| --------------------------------------------- | ------------------------------------- | ------------------------------------------------------------------------- |
| `Connection refused`                          | 目标主机回了 **RST**：端口没有监听，或防火墙用 reject 拒绝 | `ss -ltn` 看服务是否监听、监听地址是不是 `127.0.0.1`；防火墙规则                               |
| `Connection timed out`                        | SYN 发出后**无响应**：丢包、防火墙 DROP、路由不通、对端宕机  | `ping`、`traceroute`、`tcpdump` 看是否有 SYN+ACK                                |
| `No route to host` / `Network is unreachable` | 本机或路由器没有到目标的路由，或收到 ICMP 不可达           | `ip route get <目标>`，看网关和路由                                                |
| `Cannot assign requested address`             | 本地临时端口 / 四元组耗尽                        | 见 [TIME\_WAIT](https://junxnone.github.io/xwiki/#/0572_Network_TCP_State) |
| `Too many open files`                         | 进程文件描述符上限                             | `ulimit -n`，对比 `/proc/<pid>/fd` 下的条目数                                     |

表中三列：报错、含义、排查。

``` bash
# 一条命令判断是 refused 还是 timeout，且不依赖应用
nc -zv -w 3 10.0.0.5 8080
curl -v --connect-timeout 3 http://10.0.0.5:8080/
# 抓包：只有 SYN 反复出现 = 无响应；SYN 后立刻 RST = 被拒绝
sudo tcpdump -ni any 'host 10.0.0.5 and tcp port 8080 and tcp[tcpflags] & (tcp-syn|tcp-rst) != 0'
```

服务"在监听却连不上"的常见原因：只监听了 `127.0.0.1`（应监听 `0.0.0.0`）；防火墙 / 安全组；全连接队列溢出（`ss
-ltn` 的 Recv-Q 接近 Send-Q，`nstat -az TcpExtListenOverflows`）；容器端口没有发布。

## 二、连得上但很慢

分段排查：**延迟是在哪一段产生的？**

``` bash
curl -o /dev/null -s -w 'dns:%{time_namelookup} connect:%{time_connect} tls:%{time_appconnect} ttfb:%{time_starttransfer} total:%{time_total}\n' https://example.com
```

  - `dns` 大：DNS 解析慢，见
    [DNS](https://junxnone.github.io/linux/#/0269_Tools_Networks_DNS)；
  - `connect` 大：网络往返慢或 SYN 重传（握手阶段丢包）；
  - `tls` 大：证书校验、握手往返；
  - `ttfb` 大：服务端处理慢；
  - 之后下载慢：带宽、丢包或窗口受限。

<!-- end list -->

``` bash
ss -ti dst <对端>        # 看 rtt、retrans、cwnd、send、rwnd_limited、sndbuf_limited
nstat -az TcpRetransSegs TcpOutSegs
mtr -rwzbc 100 <目标>     # 逐跳丢包与延迟
iperf3 -c <server>       # 测裸 TCP 带宽，区分是网络还是应用的问题
```

判断：

  - **重传率高**：链路丢包，见
    [重传](https://junxnone.github.io/xwiki/#/0576_Network_TCP_Retransmission)；
  - **cwnd 很小**：丢包导致窗口缩小，或初始阶段慢启动；
  - **`rwnd_limited` / 零窗口**：接收端应用慢，见
    [窗口](https://junxnone.github.io/xwiki/#/0574_Network_TCP_Window)；
  - **`sndbuf_limited`**：发送缓冲不足，见
    [调优](https://junxnone.github.io/xwiki/#/0579_Network_TCP_Tuning)；
  - **每次请求固定多 40 ms**：Nagle + 延迟确认，见
    [Nagle](https://junxnone.github.io/xwiki/#/0577_Network_TCP_Nagle)；
  - **小包可以、大包卡住**：MTU / MSS 问题（见下）。

## 三、MTU 与 PMTU 黑洞

现象：**握手成功、小请求正常，但传输大数据时卡住**（例如能登录 SSH 却一 `ls` 大目录就卡死；HTTPS 握手时 Server
Hello 之后卡住）。原因：路径上有更小的 MTU（隧道、VPN、PPPoE），而 ICMP
"需要分片"消息被防火墙丢弃，导致发送方不知道要缩小包，大包被静默丢弃。

``` bash
ping -M do -s 1472 10.0.0.5                # 禁止分片，1472 + 28 = 1500；逐步减小定位路径 MTU
tracepath 10.0.0.5                          # 显示路径 MTU（pmtu）
ip route get 10.0.0.5                       # 看路由上的 mtu
# 临时方案：钳制 MSS（在网关/隧道出口）
sudo iptables -t mangle -A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu
sudo sysctl -w net.ipv4.tcp_mtu_probing=1   # 让 TCP 在检测到黑洞时自行探测更小的 MSS
```

## 四、连接被意外断开

| 现象                         | 可能原因                           | 排查                                                                                               |
| -------------------------- | ------------------------------ | ------------------------------------------------------------------------------------------------ |
| 空闲几分钟后断开                   | NAT / LB / 防火墙空闲超时             | 启用 keepalive 或应用层心跳，见 [Keepalive](https://junxnone.github.io/xwiki/#/0578_Network_TCP_Keepalive) |
| `Connection reset by peer` | 对端发 RST：服务重启、崩溃、异常关闭、队列满、防火墙注入 | 抓包看**谁先发的 RST**；注意 TTL / IP id 不一致常表示中间设备注入                                                      |
| `Broken pipe`              | 向已被对端关闭的连接写数据                  | 应用应处理 `EPIPE` / `SIGPIPE`，并重连                                                                    |
| 定时断开（如每隔 60 秒）             | 中间设备策略、代理超时                    | 对比 Nginx `proxy_read_timeout` 等各层超时                                                              |

表中三列：现象、可能原因、排查。

``` bash
# 抓所有 RST，看来源
sudo tcpdump -ni any 'tcp[tcpflags] & tcp-rst != 0' -c 20
# 内核统计里与异常关闭相关的计数
nstat -az TcpExtTCPAbortOnData TcpExtTCPAbortOnClose TcpExtTCPAbortOnTimeout TcpExtTCPAbortFailed
```

## 五、连接数异常

``` bash
ss -s                                          # 汇总
ss -tan | awk 'NR>1{c[$1]++} END{for(s in c) print s, c[s]}'    # 各状态计数
ss -tanp state close-wait | head               # CLOSE_WAIT 堆积：应用没关连接
ss -tn state syn-recv | wc -l                   # SYN_RECV 堆积：SYN Flood 或后端慢
```

  - 大量 **CLOSE\_WAIT**：应用未关闭连接，修代码；
  - 大量 **TIME\_WAIT**：短连接多，使用连接池 / keep-alive；
  - 大量 **SYN\_RECV**：半连接攻击，开启 `tcp_syncookies`，必要时在防火墙限速；
  - 大量 **ESTABLISHED** 但流量很小：客户端泄漏或没有心跳回收；
  - **FIN\_WAIT\_2** 堆积：对端不发 FIN。

## 六、速查表

| 目的            | 命令                                                              |
| ------------- | --------------------------------------------------------------- |
| 本机监听了什么       | `ss -ltnp`                                                      |
| 某端口有多少连接、什么状态 | `ss -tan 'sport = :8080'`，再按第一列统计状态数                            |
| 单连接质量         | `ss -ti dst <IP>`                                               |
| 累计异常计数        | `nstat -az`，关注 Retrans、Overflow、Abort、Timeout 相关项               |
| 路径与丢包         | `mtr -rwzbc 100 <IP>`                                           |
| 路径 MTU        | `tracepath <IP>`                                                |
| 抓 RST         | `tcpdump -ni any 'tcp[tcpflags] & tcp-rst != 0'`（握手和挥手的组合过滤见上文） |
| TCP 吞吐测试      | `iperf3 -c <server>`                                            |
| 分段耗时          | `curl -w '%{time_connect} %{time_starttransfer}\n'`             |

表中两列：目的、对应命令。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「4
传输层」章节。

## 相关文章

  - 上一篇：[TCP
    参数调优](https://junxnone.github.io/xwiki/#/0579_Network_TCP_Tuning)
  - [ss](https://junxnone.github.io/linux/#/0266_Tools_Networks_ss)
  - [tcpdump](https://junxnone.github.io/linux/#/0273_Tools_Networks_tcpdump)
  - [Wireshark](https://junxnone.github.io/linux/#/0274_Tools_Networks_Wireshark)

## Reference

  - [RFC 9293 - Transmission Control Protocol
    (TCP)](https://www.rfc-editor.org/rfc/rfc9293)
  - [RFC 4821 - Packetization Layer Path MTU
    Discovery](https://www.rfc-editor.org/rfc/rfc4821)
  - [tcp(7) - Linux manual
    page](https://man7.org/linux/man-pages/man7/tcp.7.html)

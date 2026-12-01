-----

| Title     | Network Sysctl                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:43:25Z`                               |
| Updated @ | `2026-12-01T14:43:25Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/670) |

-----

# sysctl 网络参数

`sysctl` 是 Linux 在**运行时**查看和修改内核参数的接口，网络相关参数主要在 `net.*`
命名空间（`/proc/sys/net/`）。调优不是"把网上一堆参数全抄一遍"，而是**先测量瓶颈、再改一个参数、验证效果**。本文整理最常用的网络参数、含义与使用场景。TCP
专项调优见 [TCP
参数调优](https://junxnone.github.io/xwiki/#/0579_Network_TCP_Tuning)，内核参数总体见
[sysctl
参数](https://junxnone.github.io/linux/#/0357_Linux_Kernel_sysctl)。

## 基本操作

``` bash
sysctl net.ipv4.ip_forward                        # 查看单个
sysctl -a 2>/dev/null | grep '^net\.ipv4\.tcp'      # 列出一类
sudo sysctl -w net.ipv4.ip_forward=1                # 临时修改（重启失效）
echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward     # 等价写法
sudo tee /etc/sysctl.d/99-network.conf <<'EOF'      # 持久化：写入配置文件
net.ipv4.ip_forward = 1
EOF
sudo sysctl --system                                # 重新加载 /etc/sysctl.d/*.conf、/etc/sysctl.conf 等
sudo sysctl -p /etc/sysctl.d/99-network.conf        # 加载指定文件
```

按接口的参数：`net.ipv4.conf.<接口>.xxx`，另有 `all`（对所有接口）和
`default`（新建接口的默认值）。**实际生效值通常是 `all`
与接口值的组合**（有的取较大，有的取或）。网络命名空间里的 sysctl
彼此独立，容器通常只能改自己命名空间中的部分参数。

## 转发与路由

| 参数                                              | 默认  | 作用                                      |
| ----------------------------------------------- | --- | --------------------------------------- |
| `net.ipv4.ip_forward`                           | 0   | 允许在接口间转发包（路由器 / NAT 网关 / 容器宿主必须为 1）     |
| `net.ipv6.conf.all.forwarding`                  | 0   | IPv6 转发                                 |
| `net.ipv4.conf.all.rp_filter`                   | 1/2 | 反向路径过滤：1 严格，2 宽松，0 关闭；非对称路由、多宿主时设 2 或 0 |
| `net.ipv4.conf.all.accept_redirects`            | 视系统 | 是否接受 ICMP 重定向（安全起见关闭）                   |
| `net.ipv4.conf.all.send_redirects`              | 1   | 是否发送重定向（路由器场景关闭）                        |
| `net.ipv4.conf.all.accept_source_route`         | 0   | 源路由（应保持 0）                              |
| `net.ipv4.conf.all.arp_ignore` / `arp_announce` | 0   | 多网卡 / LVS DR 模式调整 ARP 行为                |
| `net.ipv4.ip_nonlocal_bind`                     | 0   | 允许绑定本机不存在的 IP（keepalived、HAProxy 浮动 IP） |
| `net.ipv4.ip_default_ttl`                       | 64  | 本机发出包的默认 TTL                            |

表中三列：参数、默认、作用。

## TCP 连接与队列

| 参数                                                | 默认（常见）            | 作用                                                                                                          |
| ------------------------------------------------- | ----------------- | ----------------------------------------------------------------------------------------------------------- |
| `net.core.somaxconn`                              | 4096（新内核）/ 128（旧） | `listen()` backlog 的**上限**（全连接队列），见 [连接队列 backlog](https://junxnone.github.io/xwiki/#/0671_Network_Backlog) |
| `net.ipv4.tcp_max_syn_backlog`                    | 128–4096          | 半连接（SYN）队列长度                                                                                                |
| `net.ipv4.tcp_syncookies`                         | 1                 | 半连接满时启用 SYN Cookie 抵御 SYN Flood                                                                             |
| `net.ipv4.tcp_synack_retries` / `tcp_syn_retries` | 5 / 6             | SYN+ACK / SYN 重传次数；影响连不上时多久报错                                                                               |
| `net.ipv4.tcp_fin_timeout`                        | 60                | 孤儿连接在 FIN\_WAIT\_2 的超时                                                                                      |
| `net.ipv4.tcp_tw_reuse`                           | 2（仅回环）/ 1         | 允许复用 TIME\_WAIT 连接做**出站**新连接                                                                                |
| `net.ipv4.tcp_max_tw_buckets`                     | 数万–数十万            | TIME\_WAIT 数量上限，超出直接清理                                                                                      |
| `net.ipv4.ip_local_port_range`                    | 32768 60999       | 临时端口范围                                                                                                      |
| `net.ipv4.tcp_abort_on_overflow`                  | 0                 | 全连接队列满时是否直接 RST（默认丢弃 ACK 让对端重试）                                                                             |
| `net.ipv4.tcp_keepalive_time/intvl/probes`        | 7200 / 75 / 9     | 保活，见 [Keepalive](https://junxnone.github.io/xwiki/#/0578_Network_TCP_Keepalive)                             |
| `net.ipv4.tcp_retries2`                           | 15                | 已建立连接上数据重传的次数，决定死连接发现时间                                                                                     |

表中三列：参数、默认（常见）、作用。

## 缓冲区与拥塞控制

| 参数                                                            | 作用                                           |
| ------------------------------------------------------------- | -------------------------------------------- |
| `net.core.rmem_max` / `wmem_max`                              | `setsockopt(SO_RCVBUF/SO_SNDBUF)` 能设置的**上限** |
| `net.core.rmem_default` / `wmem_default`                      | UDP 等 socket 的默认缓冲                           |
| `net.ipv4.tcp_rmem` / `tcp_wmem`                              | TCP **最小 / 默认 / 最大**缓冲（字节），启用自动调节后在范围内伸缩     |
| `net.ipv4.tcp_mem`                                            | 整机 TCP 内存的低 / 压力 / 上限阈值（**单位是页**）            |
| `net.ipv4.tcp_window_scaling` / `tcp_sack` / `tcp_timestamps` | 窗口缩放 / 选择确认 / 时间戳，通常保持 1                     |
| `net.ipv4.tcp_congestion_control`                             | 拥塞控制算法：`cubic`、`bbr`                         |
| `net.core.default_qdisc`                                      | 默认队列规则：`fq_codel`、`fq`（BBR 推荐）               |
| `net.ipv4.tcp_slow_start_after_idle`                          | 空闲后重新慢启动，长连接批量传输可设为 0                        |
| `net.ipv4.tcp_notsent_lowat`                                  | 限制已写入但未发送的数据量，降低发送端排队延迟                      |
| `net.ipv4.tcp_mtu_probing`                                    | PMTU 黑洞时自动探测较小 MSS                           |
| `net.ipv4.tcp_fastopen`                                       | TCP Fast Open（1 客户端 / 2 服务端 / 3 两者）          |

表中两列：参数、作用。详见
[缓冲区与窗口大小](https://junxnone.github.io/xwiki/#/0672_Network_Buffers)。

## 软中断、backlog 与高 PPS

| 参数                                               | 默认         | 作用                                         |
| ------------------------------------------------ | ---------- | ------------------------------------------ |
| `net.core.netdev_max_backlog`                    | 1000       | 网卡收包进入协议栈前每 CPU 的队列，PPS 高时调大（如 5000–30000） |
| `net.core.netdev_budget` / `netdev_budget_usecs` | 300 / 2000 | 一次软中断轮询最多处理的包数 / 时间                        |
| `net.core.rps_sock_flow_entries`                 | 0          | RFS 流表大小                                   |
| `net.core.busy_poll` / `busy_read`               | 0          | 忙轮询（微秒），降低延迟，耗 CPU                         |
| `net.core.dev_weight`                            | 64         | NAPI 每轮处理的包数                               |

表中三列：参数、默认、作用。对应
[网卡中断与软中断](https://junxnone.github.io/xwiki/#/0666_Network_IRQ_SoftIRQ)
与 `/proc/net/softnet_stat` 的 `dropped` / `time_squeeze`。

## conntrack 与 netfilter

| 参数                                                    | 作用                                   |
| ----------------------------------------------------- | ------------------------------------ |
| `net.netfilter.nf_conntrack_max`                      | 连接跟踪表最大条目，满则丢包                       |
| `net.netfilter.nf_conntrack_buckets`（模块参数 `hashsize`） | 哈希桶数，通常取 max/4                       |
| `net.netfilter.nf_conntrack_tcp_timeout_established`  | 已建立 TCP 的保留时间（默认 5 天，常需缩短）           |
| `net.netfilter.nf_conntrack_tcp_timeout_time_wait`    | TIME\_WAIT 条目保留                      |
| `net.netfilter.nf_conntrack_udp_timeout(_stream)`     | UDP 条目保留                             |
| `net.bridge.bridge-nf-call-iptables`                  | 网桥二层流量是否经过 iptables（Docker/K8s 需要 1） |

详见 [conntrack
连接跟踪](https://junxnone.github.io/xwiki/#/0673_Network_Conntrack)。

## ARP / 邻居表

| 参数                                      | 作用                                                                        |
| --------------------------------------- | ------------------------------------------------------------------------- |
| `net.ipv4.neigh.default.gc_thresh1/2/3` | 邻居表软 / 硬上限（默认 128/512/1024），**节点或容器很多时需调大**，否则 `neighbour table overflow` |
| `net.ipv4.neigh.default.gc_stale_time`  | 邻居条目变旧的时间                                                                 |
| `net.ipv4.conf.all.proxy_arp`           | ARP 代理（通常 0）                                                              |

## ICMP、安全与其他

| 参数                                                              | 作用                                    |
| --------------------------------------------------------------- | ------------------------------------- |
| `net.ipv4.icmp_echo_ignore_all` / `icmp_echo_ignore_broadcasts` | 忽略 ping / 广播 ping（后者默认 1，防 Smurf）     |
| `net.ipv4.icmp_ratelimit`                                       | ICMP 错误报文限速                           |
| `net.ipv4.conf.all.log_martians`                                | 记录伪造源地址包                              |
| `net.ipv4.tcp_rfc1337`                                          | 防 TIME\_WAIT 暗杀（RFC 1337）             |
| `net.ipv4.ipfrag_time` / `ipfrag_high_thresh`                   | IP 分片重组超时 / 内存上限                      |
| `net.ipv6.conf.all.disable_ipv6`                                | 禁用 IPv6                               |
| `net.ipv6.conf.all.accept_ra`                                   | 是否接受路由器通告                             |
| `net.ipv4.ping_group_range`                                     | 允许非特权用户使用 ICMP socket（无需 root 的 ping） |
| `net.ipv4.ip_unprivileged_port_start`                           | 非特权可绑定的最小端口（设为 80 可免 root 监听 80）      |
| `fs.file-max`、`fs.nr_open`                                      | 系统与单进程最大文件描述符（高并发必调）                  |

## 常用调优配置示例

``` bash
sudo tee /etc/sysctl.d/90-net-server.conf <<'EOF'
# 高并发 Web / 代理服务器的起点（上线前基于测量调整）
net.core.somaxconn = 8192
net.core.netdev_max_backlog = 16384
net.ipv4.tcp_max_syn_backlog = 8192
net.ipv4.tcp_syncookies = 1
net.ipv4.ip_local_port_range = 10240 65000
net.ipv4.tcp_tw_reuse = 1
net.ipv4.tcp_fin_timeout = 30
net.ipv4.tcp_keepalive_time = 300
net.ipv4.tcp_keepalive_intvl = 30
net.ipv4.tcp_keepalive_probes = 3
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
net.ipv4.tcp_rmem = 4096 131072 16777216
net.ipv4.tcp_wmem = 4096 65536 16777216
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
net.netfilter.nf_conntrack_max = 1048576
fs.file-max = 2097152
EOF
sudo sysctl --system
```

## 调优方法

1.  **先测量**：`ss -s`、`nstat -az`、`/proc/net/softnet_stat`、`dmesg`、`ss
    -ltn`，找到**计数器在增长的环节**；
2.  **一次只改一类**，记录改前值（`sysctl -a > before.txt`）；
3.  **压测验证**：`iperf3`、`wrk`、业务压测；效果不明显就回滚；
4.  **理解含义**：很多"优化参数"在新内核已默认合理，盲目抄写可能有害（如已移除的 `tcp_tw_recycle`，在 NAT
    下导致连接失败）；
5.  **按场景区分**：客户端、Web 服务器、数据库、路由器、容器宿主的需求不同；
6.  **持久化与版本管理**：配置放 `/etc/sysctl.d/`，纳入配置管理（Ansible）；
7.  **容器**：命名空间内可改的参数有限，Kubernetes 用 `securityContext.sysctls`（安全 / 不安全
    sysctl 区分）。

<!-- end list -->

``` bash
sysctl -a 2>/dev/null | grep -E "^net\.(core|ipv4)\." | sort > current.txt      # 保存当前值
diff before.txt after.txt                                                        # 对比差异
cat /proc/sys/net/ipv4/tcp_congestion_control; cat /proc/sys/net/ipv4/tcp_available_congestion_control
```

## 常见问题

1.  **`sysctl -w` 报 `No such file`**：内核模块未加载（如
    `nf_conntrack`、`br_netfilter`），先 `modprobe`；
2.  **重启后失效**：没写入 `/etc/sysctl.d/`；或模块在 sysctl 加载之后才加载（可在
    `/etc/modules-load.d/` 中提前加载）；
3.  **改了没效果**：参数是上限而非默认值（如 `rmem_max`）；应用没有使用；容器命名空间独立；
4.  **云平台限制**：某些参数被镜像或平台覆盖。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「8
内核网络栈」章节。

## 相关文章

  - [TCP
    参数调优](https://junxnone.github.io/xwiki/#/0579_Network_TCP_Tuning)
  - [连接队列
    backlog](https://junxnone.github.io/xwiki/#/0671_Network_Backlog)
  - [sysctl
    参数](https://junxnone.github.io/linux/#/0357_Linux_Kernel_sysctl)

## Reference

  - [Linux
    ip-sysctl](https://www.kernel.org/doc/html/latest/networking/ip-sysctl.html)
  - [Linux Kernel -
    sysctl/net](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/net.html)
  - [sysctl(8) - Linux manual
    page](https://man7.org/linux/man-pages/man8/sysctl.8.html)

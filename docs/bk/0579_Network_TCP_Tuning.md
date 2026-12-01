-----

| Title     | Network TCP Tuning                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T12:25:30Z`                               |
| Updated @ | `2026-12-01T12:25:30Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/579) |

-----

# TCP 参数调优

TCP
的默认参数是为通用场景设计的。当出现**高带宽高延迟链路跑不满**、**大量短连接**、**连接数很高**等情况时，才需要调优。原则：**先测量、找到瓶颈，再改一个参数、验证效果**，不要照抄网上一大串
sysctl。

## 调优前先定位瓶颈

``` bash
ss -ti dst <对端>                       # cwnd、rtt、retrans、send、rwnd_limited / sndbuf_limited
nstat -az | grep -E "Retrans|Overflow|Drop|Timeout"       # 累计异常计数
sar -n TCP,ETCP 1                       # 每秒新建连接、重传等
cat /proc/net/sockstat; ss -s           # 套接字总量
dmesg | grep -i -E "tcp|conntrack"      # 内核告警（如 SYN flooding、table full）
```

根据现象选方向：

| 现象                                | 可能原因                 | 调整方向                                                                                      |
| --------------------------------- | -------------------- | ----------------------------------------------------------------------------------------- |
| 单连接吞吐上不去，RTT 较大                   | 缓冲区 / 窗口小于带宽时延积（BDP） | 调大缓冲区（见下）                                                                                 |
| `ss -ti` 中 `sndbuf_limited` 占比高   | 发送缓冲太小               | 调大 `tcp_wmem` 上限                                                                          |
| `ss -ti` 中 `rwnd_limited` 占比高     | 对端接收窗口小或应用读得慢        | 检查对端缓冲与应用                                                                                 |
| 丢包后吞吐恢复很慢                         | 拥塞控制算法               | 换 BBR / 开启 SACK                                                                           |
| 新建连接失败、`ListenOverflows` 增长       | 全连接队列不够              | 调大 `somaxconn`、应用 backlog                                                                 |
| `Cannot assign requested address` | 临时端口或 TIME\_WAIT 耗尽  | 见 [TIME\_WAIT](https://junxnone.github.io/xwiki/#/0572_Network_TCP_State)                 |
| `nf_conntrack: table full`        | 连接跟踪表满               | 调大 `nf_conntrack_max`，见 [NAT](https://junxnone.github.io/linux/#/0272_Tools_Networks_NAT) |

表中三列：现象、可能原因、调整方向。

## 1\. 缓冲区与窗口（跑满长肥管道）

目标：让窗口大于 BDP：

$$ \\text{BDP} = \\text{Bandwidth} \\times \\text{RTT} $$

其中：

  - $\\text{BDP}$：带宽时延积（字节），管道里"在途"数据的容量；
  - $\\text{Bandwidth}$：瓶颈带宽，单位字节每秒（Gbit/s ÷ 8）；
  - $\\text{RTT}$：往返时延（秒）。

例：10 Gbit/s、RTT 20 ms，$\\text{BDP}=10^{10}/8\\times0.02=25$
MB。缓冲区上限应不低于它的 1–2 倍。

``` bash
# 查看当前设置：最小 默认 最大（字节）
sysctl net.ipv4.tcp_rmem net.ipv4.tcp_wmem
sysctl net.core.rmem_max net.core.wmem_max
# 例：把自动调节的上限提高到 64 MiB
sudo sysctl -w net.ipv4.tcp_rmem="4096 131072 67108864"
sudo sysctl -w net.ipv4.tcp_wmem="4096 65536 67108864"
sudo sysctl -w net.core.rmem_max=67108864 net.core.wmem_max=67108864     # 只影响 setsockopt 手动设置的上限
sysctl net.ipv4.tcp_window_scaling      # 必须为 1，才能超过 64 KB
sysctl net.ipv4.tcp_moderate_rcvbuf     # 1：接收缓冲自动调节
```

注意：缓冲区越大，每条连接**可能占用的内存越多**；连接数很多的服务不要盲目调大，只对少量高吞吐连接的机器调大。可用
`net.ipv4.tcp_mem`（单位是页）限制整机 TCP 内存。

## 2\. 拥塞控制与队列

``` bash
sudo sysctl -w net.core.default_qdisc=fq
sudo sysctl -w net.ipv4.tcp_congestion_control=bbr      # 有丢包的广域网常有明显提升
sysctl net.ipv4.tcp_slow_start_after_idle               # 默认 1：连接空闲后重新慢启动；长连接的突发传输可设为 0
sysctl net.ipv4.tcp_notsent_lowat                        # 限制"已写入但未发送"的数据量，降低发送端排队延迟（如 131072）
```

详见
[拥塞控制](https://junxnone.github.io/xwiki/#/0575_Network_TCP_Congestion)。初始窗口可按路由调整：`ip
route change default via ... initcwnd 20`，对短连接、小文件页面有帮助。

## 3\. 连接建立与队列

``` bash
sysctl net.core.somaxconn                     # accept 队列上限（应用 listen 的 backlog 也要同步调大）
sysctl net.ipv4.tcp_max_syn_backlog           # 半连接队列
sysctl net.ipv4.tcp_syncookies                # 建议保持 1
sysctl net.core.netdev_max_backlog            # 网卡收包到协议栈之间的队列（高 pps 时调大，如 5000）
sudo sysctl -w net.ipv4.tcp_fastopen=3        # 客户端和服务端都启用 TCP Fast Open
```

## 4\. 短连接与端口

``` bash
sudo sysctl -w net.ipv4.ip_local_port_range="1024 65000"   # 扩大临时端口范围（避开你的服务监听端口）
sudo sysctl -w net.ipv4.tcp_tw_reuse=1                     # 允许出站连接复用 TIME_WAIT 四元组
sysctl net.ipv4.tcp_max_tw_buckets                         # TIME_WAIT 数量上限，超过会直接清除并告警
sysctl net.ipv4.tcp_fin_timeout                            # FIN_WAIT_2 孤儿连接的超时（默认 60）
```

**根本方案是复用连接**（keep-alive、连接池）。不要启用 `tcp_tw_recycle`（已移除，NAT 下会出问题）。

## 5\. 保活与超时

``` bash
sudo sysctl -w net.ipv4.tcp_keepalive_time=300 net.ipv4.tcp_keepalive_intvl=30 net.ipv4.tcp_keepalive_probes=3
sysctl net.ipv4.tcp_retries2                  # 数据重传次数（默认 15），影响死连接发现时间
sysctl net.ipv4.tcp_syn_retries               # SYN 重传（默认 6，约 127 秒才报超时）
```

对需要快速失败的内部服务，可把 `tcp_syn_retries` 调到 3（约 15 秒）。更精细的做法是应用层设置连接超时与
`TCP_USER_TIMEOUT`，见
[Keepalive](https://junxnone.github.io/xwiki/#/0578_Network_TCP_Keepalive)。

## 6\. 网卡层面

``` bash
ethtool -k eth0 | grep -E "tso|gso|gro|rx-checksumming"       # 卸载功能是否开启
sudo ethtool -K eth0 gro on tso on gso on                      # 一般保持开启
ethtool -g eth0                                                 # 网卡环形缓冲区；丢包时 sudo ethtool -G eth0 rx 4096
ethtool -l eth0                                                 # 多队列数量，配合 RSS / irqbalance
```

卸载功能会让 tcpdump 看到大于 MTU 的"巨型包"，排查时属正常；需要精确看线上包大小时可临时关闭 `gro`/`tso`。

## 持久化与回滚

``` bash
# 写入配置文件，而不是只用 sysctl -w
sudo tee /etc/sysctl.d/99-tcp-tuning.conf <<'EOF'
net.ipv4.tcp_congestion_control = bbr
net.core.default_qdisc = fq
net.ipv4.tcp_rmem = 4096 131072 67108864
net.ipv4.tcp_wmem = 4096 65536 67108864
EOF
sudo sysctl --system                      # 加载所有配置
sysctl -a 2>/dev/null | grep tcp_rmem     # 验证
```

调整前记录原值（`sysctl -a > /tmp/sysctl.before`），每次只改一类参数并用 `iperf3`
或业务压测对比结果，效果不明显就还原。

## 验证效果

``` bash
iperf3 -c <server> -t 30 -P 4              # 4 路并发，看总吞吐
iperf3 -c <server> -t 30 -R                # 反向测试（服务端发送）
ss -ti dst <server>                        # 测试期间看 cwnd、retrans
```

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「4
传输层」章节。

## 相关文章

  - 上一篇：[TCP
    Keepalive](https://junxnone.github.io/xwiki/#/0578_Network_TCP_Keepalive)
  - 下一篇：[TCP
    常见故障排查](https://junxnone.github.io/xwiki/#/0580_Network_TCP_Troubleshooting)
  - [sysctl
    参数](https://junxnone.github.io/linux/#/0357_Linux_Kernel_sysctl)
  - [ss](https://junxnone.github.io/linux/#/0266_Tools_Networks_ss)

## Reference

  - [Linux ip-sysctl -
    tcp](https://www.kernel.org/doc/html/latest/networking/ip-sysctl.html)
  - [tcp(7) - Linux manual
    page](https://man7.org/linux/man-pages/man7/tcp.7.html)
  - [Red Hat - Network performance
    tuning](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/monitoring_and_managing_system_status_and_performance/tuning-the-network-performance_monitoring-and-managing-system-status-and-performance)

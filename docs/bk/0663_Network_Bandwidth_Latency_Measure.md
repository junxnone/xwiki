-----

| Title     | Network Bandwidth Latency Measure                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:36:58Z`                               |
| Updated @ | `2026-12-01T14:36:58Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/663) |

-----

# 带宽与时延测量方法

"网络慢"首先要**量化**：到底是**带宽**不够、**延迟**太高，还是**丢包 /
抖动**？不同指标要用不同方法测，且要注意**测量本身会影响结果**。指标定义见
[带宽 延迟 丢包
抖动](https://junxnone.github.io/xwiki/#/0601_Network_Performance_Metrics)。

## 测量原则

1.  **明确端点**：测哪两点之间？本机到网关、到服务器、到公网，要分别测以隔离问题；
2.  **区分方向**：上行和下行可能不同，且路径可能非对称；
3.  **多次测量，看分布**：取最小、中位、P95、P99，不要只看平均；
4.  **控制变量**：测试期间关闭其他大流量；避开高峰；
5.  **有线优先**：排除 Wi-Fi 干扰；
6.  **测量工具本身也有瓶颈**：单线程、CPU、磁盘 IO、虚拟机网卡都会成为瓶颈；
7.  **长时间观察**：间歇性问题需要持续监测，而不是一次测试。

## 时延与丢包：ping、mtr

``` bash
ping -c 50 -i 0.2 10.0.0.5                     # 50 个包，间隔 0.2 秒
# rtt min/avg/max/mdev = 0.78/0.85/1.93/0.12 ms   ← mdev 反映抖动
ping -c 100 -s 1400 10.0.0.5                   # 大包，对比小包的时延与丢包
ping -c 100 -D 10.0.0.5 | tail -20             # -D 打印时间戳
mtr -rwzbc 200 10.0.0.5                        # 逐跳时延与丢包，见 [traceroute 与 mtr]
fping -c 100 -p 100 -q host1 host2 host3       # 并发多目标
hping3 -S -p 443 -c 20 example.com             # 用 TCP SYN 测，穿过屏蔽 ICMP 的防火墙
```

**ICMP 的局限**：被限速、低优先级处理、屏蔽，且不反映 TCP/应用的真实体验。应补充 TCP 层测量：

``` bash
curl -o /dev/null -s -w 'connect:%{time_connect} tls:%{time_appconnect} ttfb:%{time_starttransfer} total:%{time_total}\n' https://example.com
# TCP 握手时间 = 一个 RTT：time_connect - time_namelookup
ss -ti dst 10.0.0.5 | grep -o "rtt:[^ ]*"        # 内核实测的平滑 RTT / 偏差
```

单向延迟需要两端时钟同步（PTP / GPS，见 [PTP
与精确时钟](https://junxnone.github.io/xwiki/#/0706_Network_PTP)），普通场景用
RTT 的一半近似（假定对称）。**TWAMP / OWAMP** 是标准化的主动测量协议。

## 带宽：iperf3

`iperf3` 是最通用的**吞吐量测试**工具，需要在两端各运行一端。

``` bash
# 服务端
iperf3 -s
# 客户端：TCP 下行/上行
iperf3 -c 10.0.0.5 -t 30                        # 客户端 → 服务端（上行）
iperf3 -c 10.0.0.5 -t 30 -R                     # 反向：服务端 → 客户端（下行）
iperf3 -c 10.0.0.5 -P 4 -t 30                   # 4 条并行流（单流受限于窗口 / 单核时必须多流）
iperf3 -c 10.0.0.5 --bidir                      # 双向同时
iperf3 -c 10.0.0.5 -w 4M                        # 指定窗口 / 缓冲
iperf3 -c 10.0.0.5 -C bbr                       # 指定拥塞控制算法
iperf3 -c 10.0.0.5 -J > result.json             # JSON 输出
# UDP：测丢包与抖动
iperf3 -c 10.0.0.5 -u -b 100M -t 30             # 以 100 Mbit/s 发 UDP，报告丢包率和 Jitter
iperf3 -c 10.0.0.5 -u -b 0                      # 不限速，找最大值
```

``` text
[ ID] Interval           Transfer     Bitrate         Retr  Cwnd
[  5]   0.00-1.00   sec   112 MBytes   941 Mbits/sec    0    1.01 MBytes
...
[  5]   0.00-30.00  sec  3.28 GBytes   939 Mbits/sec    2             sender
[  5]   0.00-30.00  sec  3.27 GBytes   937 Mbits/sec                  receiver
```

解读：`Bitrate` 是吞吐；`Retr` 是 TCP 重传数（越多说明丢包）；`Cwnd` 是拥塞窗口。对 1 Gbit/s
以太网，TCP 吞吐上限约 **941 Mbit/s**（扣除 38+... 字节开销）：

$$ \\text{goodput} =
\\text{linerate}\\times\\frac{\\text{MSS}}{\\text{MSS}+ 40 + 38
}\\approx 10^9\\times\\frac{1448}{1538}\\approx 941\\ \\text{Mbit/s} $$

其中：$\\text{linerate}$ 是链路速率；$\\text{MSS}$ 是 TCP 有效载荷（启用时间戳时 1448
字节）；分母里的 $40$ 是 IP + TCP 头，$38$ 是以太网头、FCS、前导码与帧间隙；因此 TCP
层吞吐不可能达到线速的 100%。

### 测不准的常见原因

1.  **单流不够**：长肥管道需要窗口 ≥ BDP，见
    [滑动窗口](https://junxnone.github.io/xwiki/#/0574_Network_TCP_Window)；用
    `-P` 多流或调大缓冲；
2.  **CPU 瓶颈**：iperf3 单线程（3.16+ 支持多线程），万兆 / 虚拟机需多进程多端口；`top` 观察单核是否跑满；
3.  **虚拟机 / 容器**：虚拟网卡、网桥、NAT 限制；
4.  **MTU / 分片**：见 [MTU 与 Jumbo
    Frame](https://junxnone.github.io/xwiki/#/0613_Network_MTU_Jumbo)；
5.  **中间设备限速**：QoS、防火墙；
6.  **UDP 测试发送速率过高**：把网卡驱动的缓冲打满造成"假丢包"。

## 公网测速与应用层测量

``` bash
speedtest-cli                                   # Ookla
speedtest --server-id=12345                     # 官方 CLI
curl -o /dev/null -w '%{speed_download}\n' https://speed.cloudflare.com/__down?bytes=100000000    # 从 CDN 下载 100MB 得到字节/秒
wget -O /dev/null http://ftp.example.com/1GB.bin
```

公网测速结果受测速服务器位置、ISP 互联、HTTP/TLS 开销影响，与 iperf3 的裸 TCP
测试不能直接比较。**要区分"到测速点"与"到你业务的服务器"**。

## 持续测量与监控

``` bash
# 简易脚本：每分钟记录一次
while true; do echo "$(date -Is) $(ping -c 5 -q 10.0.0.5 | tail -1)"; sleep 60; done >> rtt.log
# 专业：Smokeping（延迟/丢包长期图）、Prometheus blackbox_exporter、Zabbix、Grafana、RIPE Atlas
# 流量：vnstat、nload、sar -n DEV 1、bmon
sar -n DEV 1 5                                  # 每秒接口收发字节、包数
```

## 其他专项

| 测量内容       | 工具                                                         |
| ---------- | ---------------------------------------------------------- |
| 链路速率 / 双工  | `ethtool eth0`                                             |
| 接口错误与丢包    | `ip -s link`、`ethtool -S eth0`                             |
| TCP 内核指标   | `ss -ti`、`nstat -az`                                       |
| 路径 MTU     | `tracepath`、`ping -M do -s`                                |
| DNS 解析时延   | `dig` 的 Query time、`dnsperf`                               |
| HTTP 并发性能  | `wrk`、`ab`、`hey`、`k6`、`h2load`                             |
| 包速率（PPS）能力 | `pktgen`（内核）、`TRex`、`MoonGen`                              |
| 无线信号 / 速率  | `iw dev wlan0 link`、`iw ... station dump`                  |
| 弱网模拟       | `tc qdisc add dev eth0 root netem delay 80ms 20ms loss 1%` |

表中两列：测量内容、工具。

## 测量报告应包含

  - 测试时间、端点（IP、位置）、网络类型（有线 / Wi-Fi）、工具与参数；
  - 延迟（min / avg / P95 / max）、丢包率、抖动、吞吐（上行 / 下行）、重传数；
  - 路径（traceroute）与 MTU；
  - 观察期间的负载与异常事件。

这些数据也是向运营商 / 云厂商提交工单时最有说服力的证据。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「7
Linux 网络工具」章节。

## 相关文章

  - [带宽 延迟 丢包
    抖动](https://junxnone.github.io/xwiki/#/0601_Network_Performance_Metrics)
  - [traceroute 与
    mtr](https://junxnone.github.io/xwiki/#/0655_Network_Traceroute_MTR)
  - [丢包与重传分析](https://junxnone.github.io/xwiki/#/0664_Network_Loss_Retransmission_Analysis)

## Reference

  - [iperf3 Documentation](https://iperf.fr/iperf-doc.php)
  - [RFC 2544 - Benchmarking
    Methodology](https://www.rfc-editor.org/rfc/rfc2544)
  - [RFC 5357 - TWAMP](https://www.rfc-editor.org/rfc/rfc5357)
  - [Smokeping](https://oss.oetiker.ch/smokeping/)

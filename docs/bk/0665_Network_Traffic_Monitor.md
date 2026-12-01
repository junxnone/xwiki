-----

| Title     | Network Traffic Monitor                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:37:05Z`                               |
| Updated @ | `2026-12-01T14:37:05Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/665) |

-----

# 网络流量监控 iftop nethogs

"带宽被谁占了？""哪个进程在疯狂上传？""这台服务器的流量曲线怎样？"——Linux
有一组工具可以**实时**回答这些问题。它们的视角不同：按**接口**、按**连接
/ 主机**、按**进程**、按**长期趋势**。

## 选择合适的视角

| 问题                   | 视角  | 工具                                                  |
| -------------------- | --- | --------------------------------------------------- |
| 接口总速率是多少             | 接口  | `nload`、`bmon`、`ip -s link`、`sar -n DEV`            |
| **哪些主机 / 连接**占带宽     | 连接对 | **`iftop`**、`iptraf-ng`、`nethogs` 之外的 `bandwhich`   |
| **哪个进程**占带宽          | 进程  | **`nethogs`**、`bandwhich`、`ss -tnp`                 |
| 按协议 / 端口统计           | 协议  | `iptraf-ng`、`tcpdump + 统计`、`nftables counters`      |
| 长期趋势与历史              | 趋势  | `vnstat`、Prometheus + node\_exporter、Grafana、Zabbix |
| 包级 / 深度分析            | 报文  | `tcpdump`、Wireshark、`ntopng`                        |
| 流记录（NetFlow / sFlow） | 流   | `nfdump`、`ntopng`、`pmacct`                          |

表中三列：问题、视角、工具。

## iftop：按连接看实时带宽

像 `top`，但显示的是**主机对之间的流量**。

``` bash
sudo apt install iftop
sudo iftop -i eth0                          # 指定网卡
sudo iftop -nNP -i eth0                     # -n 不解析主机名，-N 不解析端口名，-P 显示端口
sudo iftop -f 'port 443' -i eth0            # 带 BPF 过滤器，见 [BPF 过滤表达式]
sudo iftop -F 10.0.0.0/24 -i eth0           # 仅统计与某网段相关
sudo iftop -B                               # 以字节（而非比特）显示
```

``` text
                     12.5Mb       25.0Mb       37.5Mb       50.0Mb  62.5Mb
└────────────────────┴────────────┴────────────┴────────────┴───────────
10.0.0.2:51000      => 203.0.113.9:443         4.20Mb  3.80Mb  3.10Mb
                    <=                          120kb    98kb    85kb
10.0.0.2:51002      => 198.51.100.4:80         512kb   480kb   450kb
                    <=                         3.2Mb   3.0Mb   2.8Mb
TX:  cum: 8.5MB   peak: 5.2Mb       rates: 4.7Mb  4.3Mb  3.6Mb
RX:       4.1MB         3.9Mb              3.3Mb  3.1Mb  2.9Mb
```

读法：`=>` 是发出、`<=` 是接收；右侧三列是最近 **2 秒 / 10 秒 / 40 秒**的平均速率。交互按键：`n`
切换主机名解析、`s`/`d` 隐藏源/目的、`p` 切换端口显示、`t` 改变显示模式（双行 /
单行）、`b` 隐藏底部条形、`P` 暂停、`j/k` 滚动、`q` 退出。

## nethogs：按进程看带宽

``` bash
sudo apt install nethogs
sudo nethogs                                # 默认第一个接口
sudo nethogs eth0 wlan0                     # 多个接口
sudo nethogs -d 2 -t -c 5                   # 刷新间隔 2 秒；-t trace 模式输出文本；-c 次数
sudo nethogs -v 3                           # 以 MB 为单位显示（0=KB/s 1=KB 2=MB 3=B）
```

``` text
  PID USER   PROGRAM                       DEV     SENT     RECEIVED
 2310 alice  /usr/bin/firefox              eth0    0.512    45.230 KB/sec
 1822 root   /usr/bin/rsync                eth0   980.300    0.200 KB/sec
    ? root   unknown TCP                          0.000     0.000 KB/sec
```

`nethogs` 通过解析 `/proc/net/tcp` 和 `/proc` 下的 socket
与进程对应关系，按**进程**聚合；短命连接可能显示为
`unknown`。按键：`m` 切换单位，`r` 按接收排序，`s` 按发送排序，`q` 退出。

## 其他实用工具

``` bash
sudo bandwhich                              # 同时显示进程、连接、远端主机（Rust 实现）
nload eth0                                  # 简单的实时曲线：Incoming / Outgoing，当前、平均、最小、最大
bmon                                        # 多接口、图形化文本界面
sudo iptraf-ng                              # 终端 UI：连接、统计、协议
vnstat -i eth0 -l                           # -l 实时；vnstat -d 日统计；vnstat -m 月统计；vnstat -h 小时
sar -n DEV 1 5                              # 每秒各接口 rxkB/s txkB/s rxpck/s txpck/s
sar -n TCP,ETCP 1                           # TCP 新建、重传
ip -s -s link show eth0                     # 内核计数
cat /proc/net/dev                           # 原始计数
watch -n1 "ss -s"
```

`sar`（sysstat 包）可以记录历史：`sar -n DEV -f /var/log/sysstat/saDD`
回看过去某一天，适合"昨晚三点发生了什么"。

## 用 conntrack / nftables 做统计

``` bash
sudo conntrack -L | awk '{print $5}' | cut -d= -f2 | sort | uniq -c | sort -rn | head     # 按源地址的连接数
sudo conntrack -L -o extended | head                                                      # 需要 net.netfilter.nf_conntrack_acct=1 才有流量字节计数
sudo sysctl -w net.netfilter.nf_conntrack_acct=1
# nftables 给特定流量加计数器
sudo nft add rule inet filter forward ip daddr 203.0.113.0/24 counter
sudo nft list ruleset | grep counter
```

## 长期监控：Prometheus + node\_exporter

``` text
# node_exporter 暴露的指标
node_network_receive_bytes_total{device="eth0"}
node_network_transmit_bytes_total{device="eth0"}
node_network_receive_errs_total / node_network_receive_drop_total
node_netstat_Tcp_RetransSegs / node_netstat_Tcp_OutSegs
node_sockstat_TCP_tw / node_nf_conntrack_entries
```

``` text
# PromQL 示例
rate(node_network_receive_bytes_total{device="eth0"}[1m]) * 8                         # 下行 bit/s
rate(node_netstat_Tcp_RetransSegs[5m]) / rate(node_netstat_Tcp_OutSegs[5m])            # TCP 重传率
node_nf_conntrack_entries / node_nf_conntrack_entries_limit                           # conntrack 使用率
```

配合 Grafana 绘制趋势并设置告警（接口利用率 \> 80%、重传率 \> 1%、conntrack \> 80%、错误计数增长）。

利用率计算：

$$ U = \\frac{8 \\times \\Delta\\text{bytes}}{\\Delta t \\times
\\text{Speed}} \\times 100% $$

其中：$\\Delta\\text{bytes}$ 是采样间隔内增加的字节数（乘 8 转成 bit）；$\\Delta t$
是间隔秒数；$\\text{Speed}$ 是接口速率（bit/s，如 $10^9$）。**持续**高于 70–80%
就应评估扩容，因为突发会被队列延迟和丢包放大。

## 流记录与深度分析

  - **NetFlow / IPFIX / sFlow**：交换机、路由器导出"流记录"（五元组 + 字节数 +
    时间），采集器（`nfdump`、`pmacct`、`ntopng`、`Elastiflow`）做长期统计，规模大时比抓包可行；
  - **ntopng**：带 Web 界面的流量分析，识别应用协议（nDPI）；
  - **Zeek**：生成连接日志，便于安全分析，见
    [抓包分析可疑流量](https://junxnone.github.io/xwiki/#/0651_Network_Suspicious_Traffic)。

## 实战：找出带宽大户

``` bash
# 1. 接口是否真的满了
sar -n DEV 1 3 | grep eth0
# 2. 哪些远端占用最多
sudo iftop -nNP -i eth0 -t -s 10 | head -30            # -t 文本模式，-s 10 采样 10 秒后退出
# 3. 属于哪个进程
sudo nethogs -t -c 3 eth0 | tail -10
ss -tnp | grep 203.0.113.9
# 4. 进程在做什么
sudo strace -p <PID> -e trace=network -c -f            # 统计系统调用（短时间）
lsof -p <PID> -i
# 5. 限速或处理：tc、cgroup、应用配置
sudo tc qdisc add dev eth0 root tbf rate 100mbit burst 32kbit latency 400ms
```

## 常见问题

1.  **`iftop` 看不到进程**：它只看连接对；要进程用 nethogs / bandwhich；
2.  **`nethogs` 一堆 `unknown`**：短连接、转发流量（路由器角色）、容器命名空间中的流量；
3.  **容器流量**：在宿主机 `iftop -i vethxxx` 或进入命名空间 `nsenter -t PID -n iftop`；
4.  **流量显示的是比特还是字节**：看单位 `b` 还是 `B`；
5.  **工具本身造成负载**：高速链路上 `iftop` / 抓包类工具会占 CPU，必要时用采样（sFlow）或内核计数；
6.  **看不到 TLS 内容**：监控按字节与连接，不依赖内容。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「7
Linux 网络工具」章节。

## 相关文章

  - [带宽与时延测量方法](https://junxnone.github.io/xwiki/#/0663_Network_Bandwidth_Latency_Measure)
  - [丢包与重传分析](https://junxnone.github.io/xwiki/#/0664_Network_Loss_Retransmission_Analysis)
  - [ss](https://junxnone.github.io/linux/#/0266_Tools_Networks_ss)

## Reference

  - [iftop](http://www.ex-parrot.com/pdw/iftop/)
  - [nethogs - GitHub](https://github.com/raboof/nethogs)
  - [vnStat](https://humdi.net/vnstat/)
  - [node\_exporter](https://github.com/prometheus/node_exporter)
  - [ntopng](https://www.ntop.org/products/traffic-analysis/ntop/)

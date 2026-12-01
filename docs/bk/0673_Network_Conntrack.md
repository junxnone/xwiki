-----

| Title     | Network Conntrack                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:43:41Z`                               |
| Updated @ | `2026-12-01T14:43:41Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/673) |

-----

# conntrack 连接跟踪

**conntrack**（connection tracking）是 Linux netfilter
的**连接跟踪**子系统：内核为经过的每个"连接 /
流"记录状态。**有状态防火墙**（`ct state
established`）、**NAT**（记住地址转换映射）、容器与 Kubernetes
Service、负载均衡（IPVS）都依赖它。conntrack 表满会导致**直接丢包**，是生产环境的经典故障点。防火墙与
NAT 的使用见
[防火墙](https://junxnone.github.io/linux/#/0271_Tools_Networks_Firewall)
与
[NAT](https://junxnone.github.io/linux/#/0272_Tools_Networks_NAT)，这里讲机制、观察和调优。

## 它记录什么

对每条"流"（TCP 连接、UDP / ICMP 的伪连接）记录\*\*元组（tuple）\*\*与状态：

``` bash
sudo conntrack -L | head -3
```

``` text
tcp  6 431999 ESTABLISHED src=10.0.0.2 dst=203.0.113.9 sport=51000 dport=443 src=203.0.113.9 dst=10.0.0.2 sport=443 dport=51000 [ASSURED] mark=0 use=1
udp  17 28 src=10.0.0.2 dst=8.8.8.8 sport=45678 dport=53 src=8.8.8.8 dst=10.0.0.2 sport=53 dport=45678 [UNREPLIED] use=1
```

字段：协议、协议号、**剩余超时秒数**、状态；**两个方向的元组**——第一组是发起方向（原始），第二组是**回复方向**；若经过
NAT，回复元组的地址会与原始元组不同，这就是 NAT
能把回包还原的依据。标记：`[UNREPLIED]`（还没收到回复）、`[ASSURED]`（已有双向流量，不会被提前回收）。

## 连接状态（用于规则匹配）

| 状态              | 含义                        | 常见用法                              |
| --------------- | ------------------------- | --------------------------------- |
| `NEW`           | 新连接的第一个包                  | `-m conntrack --ctstate NEW` 放行新建 |
| `ESTABLISHED`   | 已看到双向流量                   | 放行回包                              |
| `RELATED`       | 与已有连接相关（FTP 数据连接、ICMP 错误） | 配合辅助模块                            |
| `INVALID`       | 无法归类（序号异常等）               | 丢弃                                |
| `UNTRACKED`     | 被 `raw` 表 `NOTRACK` 标记    | 绕过 conntrack 的流量                  |
| `DNAT` / `SNAT` | 已做地址转换                    | 规则匹配                              |

表中三列：状态、含义、常见用法。TCP
有细分状态（`SYN_SENT`、`SYN_RECV`、`ESTABLISHED`、`FIN_WAIT`、`TIME_WAIT`、`CLOSE`
等），超时各不相同。

## 在包路径上的位置

conntrack 钩在 netfilter 的 `PREROUTING`（外来包）与 `OUTPUT`（本机发出的包）最早期创建 /
查找条目，在 `POSTROUTING` / `INPUT` 确认入表；`raw`
表（优先级更早）可让某些流量**跳过**跟踪。路径见
[一个包的接收与发送路径](https://junxnone.github.io/xwiki/#/0667_Network_Packet_Path)。

## 观察与统计

``` bash
sudo apt install conntrack
sudo conntrack -L                               # 列出全部条目
sudo conntrack -L -p tcp --state ESTABLISHED | head
sudo conntrack -L -s 10.0.0.2 -d 203.0.113.9    # 过滤
sudo conntrack -C                               # 当前条目数
sudo conntrack -S                               # 每 CPU 统计：found, invalid, insert, insert_failed, drop, early_drop, error
sudo conntrack -E                               # 实时事件：[NEW] [UPDATE] [DESTROY]
sudo conntrack -E -e NEW -p tcp --dport 443
sudo conntrack -D -s 10.0.0.2                   # 删除条目（让规则变更对已有连接生效）
sudo conntrack -F                               # 清空整张表（会中断所有跟踪的连接！慎用）
cat /proc/net/nf_conntrack | head               # 同样的信息
sysctl net.netfilter.nf_conntrack_count net.netfilter.nf_conntrack_max      # 当前数量 / 上限
```

`conntrack -S` 里最重要的计数：

| 计数               | 含义                      | 非零时                 |
| ---------------- | ----------------------- | ------------------- |
| `insert_failed`  | 插入新条目失败（常因 NAT 端口冲突竞争）  | 并发建连 / NAT 冲突，见端口耗尽 |
| `drop`           | 因表满（或内存不足）**丢包**        | **表满，需要立即处理**       |
| `early_drop`     | 为腾空间提前回收未 `ASSURED` 的条目 | 压力大                 |
| `invalid`        | 无法归类的包                  | 非对称路由、序号异常          |
| `search_restart` | 哈希表被调整 / 并发冲突           | 一般无害                |

表中三列：计数、含义、非零时。

内核日志里的典型报错：

``` text
nf_conntrack: nf_conntrack: table full, dropping packet
```

## 表容量、哈希与内存

``` bash
sysctl net.netfilter.nf_conntrack_max                   # 最大条目数
cat /sys/module/nf_conntrack/parameters/hashsize         # 哈希桶数
sysctl net.netfilter.nf_conntrack_buckets
sudo sysctl -w net.netfilter.nf_conntrack_max=1048576
echo 262144 | sudo tee /sys/module/nf_conntrack/parameters/hashsize
grep -E "nf_conntrack " /proc/slabinfo                  # 每条约 300 字节量级
```

规划容量：

$$ N\_{\\text{entries}} \\approx R\_{\\text{new}} \\times
T\_{\\text{hold}} $$

其中：$R\_{\\text{new}}$ 是每秒新建连接数；$T\_{\\text{hold}}$ 是条目平均保留时间（秒）。例：每秒
5000 个新建连接，主要停留在 TIME\_WAIT（默认 120 秒）→ 需约 $5000\\times120=60$ 万条，若每条约
300 B ≈ 180 MB。`nf_conntrack_max` 一般设为预估值的 1.3–2 倍；哈希桶设为 max 的
1/4–1/8，使平均链长较短，查找快。

## 超时调优

``` bash
sysctl -a | grep nf_conntrack | grep timeout
net.netfilter.nf_conntrack_tcp_timeout_established = 432000   # 5 天（默认）！
net.netfilter.nf_conntrack_tcp_timeout_time_wait = 120
net.netfilter.nf_conntrack_tcp_timeout_close_wait = 60
net.netfilter.nf_conntrack_tcp_timeout_fin_wait = 120
net.netfilter.nf_conntrack_udp_timeout = 30
net.netfilter.nf_conntrack_udp_timeout_stream = 120
net.netfilter.nf_conntrack_icmp_timeout = 30
```

`established` 默认 5 天过长：大量客户端异常消失时，条目长时间占位。可降到 1 天或几小时（但要大于应用 keepalive
间隔与中间设备空闲超时，否则会把仍有效的长连接提前清除，造成"空闲后连接失效"），配合 [TCP
Keepalive](https://junxnone.github.io/xwiki/#/0578_Network_TCP_Keepalive)。

## 绕过 conntrack

不需要状态跟踪、又流量巨大的路径（DNS 服务器、负载均衡器、纯路由）可以**跳过**，降低 CPU 与表压力：

``` bash
# iptables：raw 表 NOTRACK
sudo iptables -t raw -A PREROUTING -p udp --dport 53 -j NOTRACK
sudo iptables -t raw -A OUTPUT     -p udp --sport 53 -j NOTRACK
# nftables
sudo nft add table inet raw
sudo nft add chain inet raw prerouting '{ type filter hook prerouting priority -300; }'
sudo nft add rule inet raw prerouting udp dport 53 notrack
```

注意：被 NOTRACK 的流量无法用 `ct state` 规则匹配，也不能做 NAT，需用显式规则放行。

## 在容器、Kubernetes 与负载均衡中

  - Docker 的端口映射和 Kubernetes `kube-proxy`（iptables / IPVS 模式）大量使用 NAT 与
    conntrack，**节点上的 conntrack 压力很容易成为瓶颈**；
  - Kubernetes 的典型故障：**DNS 查询偶发 5 秒超时**——UDP 并发的两个查询（A 和 AAAA）使用相同源端口，在
    conntrack 插入时发生竞争（`insert_failed` 增长），其中一个被丢弃，导致 5 秒重试。缓解：NodeLocal
    DNSCache、`single-request-reopen` 选项、`conntrack` 无 NAT 的路径；
  - 监控 `node_nf_conntrack_entries / node_nf_conntrack_entries_limit`
    使用率，\> 80% 告警；
  - IPVS 有独立的连接表（`ipvsadm -Lnc`），也受 conntrack 影响。

## 源端口耗尽与 NAT

NAT 网关把大量内网连接映射到同一个公网 IP，用**源端口**区分。对同一目的 `IP:端口`，可用端口约 6
万个，不够时新连接建立失败（`insert_failed`、客户端超时）。对策：增加
SNAT 地址池、缩短保留时间、连接复用（keep-alive），详见
[NAT](https://junxnone.github.io/linux/#/0272_Tools_Networks_NAT)。

## 安全

  - conntrack 表本身可被**耗尽式攻击**利用（大量伪造 SYN / UDP 流）；配合 SYN
    Cookie、限速、早期丢弃（XDP），见 [eBPF 与 XDP
    网络](https://junxnone.github.io/xwiki/#/0674_Network_eBPF_XDP)；
  - `INVALID` 状态包应丢弃；
  - `nf_conntrack_helper`（FTP、SIP 等应用层辅助）默认关闭自动加载以防滥用，按需用 `ct helper`
    显式启用。

## 常见问题

1.  **丢包但没有任何防火墙规则**：看 `dmesg` 是否 `table full`；
2.  **规则改了对已有连接不生效**：已建立的连接按 `ESTABLISHED` 放行，需 `conntrack -D`
    删除条目才会重新评估；
3.  **高峰期连不上、低峰正常**：表接近上限，`conntrack -C` 与 `nf_conntrack_max` 对比；
4.  **哈希表过小**：`hashsize` 小则链长，CPU 软中断升高；
5.  **NAT 后只通一个方向**：回复元组不匹配（非对称路由），`conntrack -E` 观察。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「8
内核网络栈」章节。

## 相关文章

  - [NAT](https://junxnone.github.io/linux/#/0272_Tools_Networks_NAT)
  - [iptables 与
    nftables](https://junxnone.github.io/xwiki/#/0595_Network_iptables_nftables)
  - [sysctl
    网络参数](https://junxnone.github.io/xwiki/#/0670_Network_Sysctl)

## Reference

  - [Netfilter Connection Tracking
    System](https://conntrack-tools.netfilter.org/)
  - [nf\_conntrack sysctl - Linux kernel
    docs](https://www.kernel.org/doc/html/latest/networking/nf_conntrack-sysctl.html)
  - [Racy conntrack and 5-seconds DNS latency in
    Kubernetes](https://www.weave.works/blog/racy-conntrack-and-dns-lookup-timeouts)

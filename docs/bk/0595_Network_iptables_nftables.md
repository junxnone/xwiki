-----

| Title     | Network iptables nftables                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T13:02:48Z`                               |
| Updated @ | `2026-12-01T13:02:48Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/595) |

-----

# iptables 与 nftables

两者都是 Linux **netfilter** 框架的用户态前端，用来做包过滤、NAT 和包修改。**iptables**
是长期使用的传统工具；**nftables** 是它的继任者（内核 3.13
引入），语法统一、性能更好，现代发行版（Debian 10+、RHEL
8+、Ubuntu 20.10+）默认的后端已是 nftables。前端工具的总览见
[防火墙](https://junxnone.github.io/linux/#/0271_Tools_Networks_Firewall)，NAT
见
[NAT](https://junxnone.github.io/linux/#/0272_Tools_Networks_NAT)，这里聚焦两者的**模型与差异**。

## netfilter 钩子

内核协议栈在包经过的路径上设置了 5 个**钩子（hook）**，规则挂在这些钩子上：

``` mermaid
flowchart LR
    IN[网卡收包] --> PRE[PREROUTING]
    PRE --> RT{路由决策}
    RT -- 目的是本机 --> INP[INPUT] --> LOC[本地进程]
    RT -- 转发 --> FWD[FORWARD] --> POST[POSTROUTING]
    LOC --> OUT[OUTPUT] --> POST
    POST --> OUTIF[网卡发出]
```

图中：从网卡进来的包先经过 PREROUTING，再做路由决策；发给本机的走 INPUT，需转发的走 FORWARD；本机产生的包经
OUTPUT；最后所有出去的包都经 POSTROUTING。DNAT 在
PREROUTING（路由前改目的地址），SNAT/MASQUERADE 在
POSTROUTING（路由后改源地址）。

## iptables 模型：表 × 链

  - \*\*表（table）\*\*按功能分：`filter`（过滤，默认）、`nat`（地址转换）、`mangle`（修改包头/打标记）、`raw`（免连接跟踪）、`security`；
  - \*\*链（chain）\*\*对应钩子：PREROUTING、INPUT、FORWARD、OUTPUT、POSTROUTING，也可自定义链；
  - **规则**：匹配条件 +
    目标（ACCEPT、DROP、REJECT、LOG、DNAT、SNAT、MASQUERADE、MARK、跳转到自定义链）；
  - 遍历规则，**首条匹配的终结性目标生效**，没有匹配则走链的默认策略（policy）。

<!-- end list -->

``` bash
sudo iptables -L -n -v --line-numbers               # filter 表
sudo iptables -t nat -L -n -v                        # nat 表
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT   # 追加
sudo iptables -I INPUT 1 -s 10.0.0.0/8 -j ACCEPT     # 插入到第 1 条
sudo iptables -D INPUT 3                             # 按编号删除
sudo iptables -P INPUT DROP                          # 默认策略
sudo iptables-save > rules.v4; sudo iptables-restore < rules.v4
```

IPv6 要用独立的 `ip6tables`；ARP 用 `arptables`，网桥用
`ebtables`——**四套工具各自一套语法**，这是 iptables
的一个痛点。

## nftables 模型：表 / 链 / 规则 / 集合

nftables 把这些统一到一个命令 `nft` 和一个内核基础设施里：

  - **表（table）**属于某个**地址族**：`ip`、`ip6`、`inet`（同时
    IPv4+IPv6）、`arp`、`bridge`、`netdev`；表名**自定义**，不预置；
  - **链（chain）**：**基础链**（base chain）声明钩子与优先级，挂到 netfilter；**普通链**用于被跳转；
  - **规则**：由表达式组成，如 `tcp dport 22 ct state new accept`；
  - **集合（set）/ 映射（map）**：成批的地址、端口放在集合里，**哈希或区间树**查找，不会像 iptables 线性遍历；
  - 原子性：整个规则集可以**一次性原子加载**，不会出现"加载到一半"的空窗期。

<!-- end list -->

``` nft
#!/usr/sbin/nft -f
flush ruleset

table inet filter {
    set allowed_ssh { type ipv4_addr; flags interval; elements = { 10.0.0.0/8, 192.168.1.0/24 } }

    chain input {
        type filter hook input priority 0; policy drop;
        ct state established,related accept
        ct state invalid drop
        iif lo accept
        ip protocol icmp accept
        ip6 nexthdr icmpv6 accept
        tcp dport 22 ip saddr @allowed_ssh accept
        tcp dport { 80, 443 } accept
        counter drop
    }
    chain forward { type filter hook forward priority 0; policy drop; }
    chain output  { type filter hook output  priority 0; policy accept; }
}

table ip nat {
    chain postrouting {
        type nat hook postrouting priority 100;
        oifname "eth0" masquerade
    }
}
```

``` bash
sudo nft -f /etc/nftables.conf            # 加载
sudo nft -c -f /etc/nftables.conf         # 仅检查语法
sudo nft list ruleset                     # 查看全部
sudo nft list table inet filter
sudo nft add rule inet filter input tcp dport 8080 accept
sudo nft -a list chain inet filter input  # -a 显示规则句柄
sudo nft delete rule inet filter input handle 7
sudo nft add element inet filter allowed_ssh '{ 172.16.0.0/12 }'
sudo systemctl enable --now nftables
```

## 差异对比

| 维度       | iptables                                    | nftables                       |
| -------- | ------------------------------------------- | ------------------------------ |
| 前端工具     | iptables / ip6tables / arptables / ebtables | 统一的 `nft`                      |
| 地址族      | IPv4 / IPv6 分开                              | `inet` 表同时处理 v4/v6             |
| 预置表链     | 固定的表和链                                      | 全部自定义，不用的钩子不挂载，开销更小            |
| 匹配集合     | 需要 `ipset` 外部工具                             | 内置 set / map / 区间              |
| 规则加载     | 逐条增量，期间有中间状态                                | 整体原子替换                         |
| 一个规则多个动作 | 需要多条规则                                      | 单条规则可连续多个语句（如计数 + 日志 + 丢弃）     |
| 性能       | 线性遍历，规则多时慢                                  | set 查找接近 $O(1)$ 或 $O(\\log n)$ |
| 状态       | 逐步被取代，仍广泛使用                                 | 新特性只加在这里                       |

表中三列：维度、iptables、nftables。

## 兼容与迁移

  - 现在的 `iptables` 命令在许多发行版里实际是 **iptables-nft**：语法不变，但规则被翻译进 nftables
    后端。`iptables --version` 中出现 `(nf_tables)` 即是；`iptables-legacy`
    才是老的实现。**两种后端的规则互相看不见**，混用会造成排错困难；
  - 翻译工具：`iptables-save | iptables-restore-translate -f -`（输出 nft 规则），或
    `iptables-translate -A INPUT -p tcp --dport 22 -j ACCEPT`；
  - 迁移原则：先用翻译工具得到初稿 → 手工整理为 set 与 inet 表 → `nft -c` 检查 → 在可回滚的环境测试。

## 与 Docker / Kubernetes 的关系

Docker 和 kube-proxy 会生成 iptables（或 nft）规则；手工 `nft flush ruleset`
会把它们**一并清掉**导致容器网络失效。把自己的规则放在独立的表里（如 `table inet myfw`），不要使用
`flush ruleset`。

## 调试

``` bash
sudo nft monitor trace                              # 配合 meta nftrace set 1 逐条追踪规则命中
sudo nft add rule inet filter input ip saddr 10.0.0.5 meta nftrace set 1
sudo conntrack -L                                    # 连接跟踪表
sudo iptables -t raw -A PREROUTING -p tcp --dport 80 -j TRACE      # iptables 版本的追踪
dmesg | grep -i "IN=.*OUT="                          # LOG 目标的输出
```

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「3
网络层」章节。

## 相关文章

  - 上一篇：[策略路由](https://junxnone.github.io/xwiki/#/0594_Network_Policy_Routing)
  - 下一篇：[DHCP](https://junxnone.github.io/xwiki/#/0596_Network_DHCP)
  - [防火墙](https://junxnone.github.io/linux/#/0271_Tools_Networks_Firewall)
  - [NAT](https://junxnone.github.io/linux/#/0272_Tools_Networks_NAT)

## Reference

  - [nftables wiki](https://wiki.nftables.org/)
  - [Netfilter project](https://www.netfilter.org/)
  - [Moving from iptables to
    nftables](https://wiki.nftables.org/wiki-nftables/index.php/Moving_from_iptables_to_nftables)
  - [Packet flow in Netfilter and General
    Networking](https://upload.wikimedia.org/wikipedia/commons/3/37/Netfilter-packet-flow.svg)

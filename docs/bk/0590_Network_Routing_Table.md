-----

| Title     | Network Routing Table                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T13:02:30Z`                               |
| Updated @ | `2026-12-01T13:02:30Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/590) |

-----

# 路由表与最长前缀匹配

路由器（以及每台主机）转发 IP 包时，要回答一个问题：**这个目的地址应该从哪个接口、交给哪个下一跳？**
答案来自**路由表**，选择规则是**最长前缀匹配**。

## 路由表里有什么

每条路由大致包含：

  - **目的前缀**：如 `10.1.0.0/16`，`default` 即 `0.0.0.0/0`；
  - **下一跳（via）**：下一个路由器地址；直连网络没有下一跳；
  - **出接口（dev）**；
  - **度量（metric）**：同一前缀多条路由时的优先级，越小越优；
  - **来源（proto）**：kernel（直连）、static、dhcp、ospf、bgp 等；
  - **scope**：link（直连）、global（需要经过网关）。

<!-- end list -->

``` bash
ip route show
```

``` text
default via 192.168.1.1 dev eth0 proto dhcp metric 100
10.8.0.0/24 via 192.168.1.254 dev eth0
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.10 metric 100
```

读法：第一行是默认路由；第二行是静态路由，去 10.8.0.0/24 要交给
192.168.1.254；第三、四行是内核根据接口地址自动生成的**直连路由**。

## 最长前缀匹配

多条路由都匹配目的地址时，选**前缀最长**（最具体）的那条。

例：路由表有 `10.0.0.0/8`、`10.1.0.0/16`、`10.1.2.0/24`、`default`，目的地址
`10.1.2.7`：

| 路由                    | 是否匹配 | 匹配长度          |
| --------------------- | ---- | ------------- |
| `10.0.0.0/8`          | 是    | 8             |
| `10.1.0.0/16`         | 是    | 16            |
| `10.1.2.0/24`         | 是    | **24（最长，选中）** |
| `default` (0.0.0.0/0) | 是    | 0             |

表中三列：路由、是否匹配、匹配长度。若目的是 `10.9.9.9`，则只有 `/8` 和默认路由匹配，选 `/8`。

``` mermaid
flowchart TD
    A[目的 IP] --> B[与每条路由的掩码做与运算]
    B --> C{结果等于该路由的前缀?}
    C -- 是 --> D[加入候选]
    C -- 否 --> E[忽略]
    D --> F[选前缀最长的候选]
    F --> G{有多条同长度?}
    G -- 是 --> H[比较 metric 与优先级]
    G -- 否 --> I[用该路由转发]
    H --> I
```

图中：匹配判断是"目的地址与掩码相与后是否等于路由前缀"；候选里取前缀最长的；长度相同才用 metric 决胜。

$$ \\text{match}(d, p/\\ell) \\iff (d ,&, \\text{mask}(\\ell)) = p $$

其中：

  - $d$：目的 IP 地址；
  - $p/\\ell$：路由的前缀 $p$ 与前缀长度 $\\ell$；
  - $\\text{mask}(\\ell)$：前 $\\ell$ 位为 1、其余为 0 的掩码；
  - $&$：按位与。

## 查路由与调试

``` bash
ip route get 10.1.2.7                 # 内核实际会怎样转发这个目的地址（含源地址、出接口）
ip route get 10.1.2.7 from 192.168.1.10 iif eth1     # 模拟从某接口进入的转发决策
ip route show table all | head
ip -6 route
route -n                              # 旧命令
ip route show cache                   # 路由缓存（新内核已无）
```

`ip route get` 是最好用的排错命令：它直接给出 `via`、`dev`、`src`，还能发现策略路由和 `rp_filter`
的影响。

## 转发流程

主机发送：目的在直连网段 → 直接 ARP 解析后发给目的；否则查路由表交给网关。路由器转发：收到包 → TTL 减 1 → 最长前缀匹配 →
查下一跳 MAC（ARP/NDP）→ 重写二层头 → 从出接口发出。**二层地址每一跳都变，IP 地址（不考虑 NAT）端到端不变。**

开启 Linux 转发：

``` bash
sysctl net.ipv4.ip_forward                      # 默认 0：主机不转发
sudo sysctl -w net.ipv4.ip_forward=1
sysctl net.ipv4.conf.all.rp_filter              # 反向路径过滤：1 严格，2 宽松，0 关闭
```

`rp_filter=1`（严格）时，如果收到包的源地址从该接口回去不是最优路径，会被丢弃——多宿主、非对称路由场景常因此丢包，可设为 2。

## 路由聚合

把多个连续、前缀相同的路由合并成一条，减少路由表条目：`10.1.0.0/24` 与 `10.1.1.0/24` 可聚合为
`10.1.0.0/23`。聚合后表更小，但要注意只有地址连续且按边界对齐才能聚合，否则会"黑洞"。

## 特殊路由

``` bash
ip route add blackhole 192.0.2.0/24          # 丢弃
ip route add unreachable 198.51.100.0/24     # 丢弃并回 ICMP 不可达
ip route add prohibit 203.0.113.0/24         # 回 ICMP 管理性禁止
ip route add local 10.9.9.9/32 dev lo        # 视为本机地址
```

## 常见问题

1.  **配了地址但不通**：缺少到目的的路由，或网关不可达；`ip route get` 确认；
2.  **去程回程路径不一致**：回包走了别的接口，被 `rp_filter` 或有状态防火墙丢弃；
3.  **多网卡默认网关冲突**：两条 default 路由用 metric 区分，或用策略路由，见
    [策略路由](https://junxnone.github.io/xwiki/#/0594_Network_Policy_Routing)；
4.  **路由环路**：TTL 耗尽，`traceroute` 里看到两个地址交替出现。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「3
网络层」章节。

## 相关文章

  - 上一篇：[ICMP 与 ping
    traceroute](https://junxnone.github.io/xwiki/#/0589_Network_ICMP)
  - 下一篇：[静态路由与默认网关](https://junxnone.github.io/xwiki/#/0591_Network_Static_Route)
  - [ip](https://junxnone.github.io/linux/#/0190_Tools_Networks_ip)

## Reference

  - [RFC 1812 - Requirements for IP Version 4
    Routers](https://www.rfc-editor.org/rfc/rfc1812)
  - [ip-route(8) - Linux manual
    page](https://man7.org/linux/man-pages/man8/ip-route.8.html)

-----

| Title     | Network Static Route                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T13:02:34Z`                               |
| Updated @ | `2026-12-01T13:02:34Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/591) |

-----

# 静态路由与默认网关

**静态路由**由管理员手工配置，不随网络变化自动调整；**默认网关**是最常用的一条静态路由（`0.0.0.0/0`），主机发往非本网段的所有流量都交给它。小型网络、末端网络和有特殊需求的场景首选静态路由，简单、可预测、无协议开销。

## 默认网关

``` bash
ip route                                   # default via 192.168.1.1 dev eth0 ...
ip route add default via 192.168.1.1 dev eth0
ip route replace default via 192.168.1.254 dev eth0   # 替换（存在则改，不存在则加）
ip route del default
```

主机判断是否需要网关的逻辑：目的 IP
与本机地址和子网掩码相与，若落在直连网段就直接通信（ARP），否则发给默认网关。**网关必须与主机在同一个子网**，否则无法
ARP 到网关的 MAC。

## 添加静态路由

场景：主机 A（192.168.1.10）通过网关 192.168.1.254 到达另一个内网 10.8.0.0/24：

``` bash
sudo ip route add 10.8.0.0/24 via 192.168.1.254
sudo ip route add 10.9.0.0/16 dev wg0                  # 直连接口，无下一跳（如 VPN 隧道）
sudo ip route add 172.16.0.0/12 via 192.168.1.254 metric 200     # 指定度量
sudo ip route add 10.8.0.5/32 via 192.168.1.253        # 主机路由：覆盖上面更宽的网段（最长前缀匹配）
ip route get 10.8.0.5
```

``` mermaid
flowchart LR
    A["主机 A<br/>192.168.1.10"] -->|"默认网关 / 静态路由"| R["路由器 R<br/>192.168.1.254 / 10.8.0.1"]
    R --> N["内网 10.8.0.0/24"]
    R --> I["互联网"]
```

图中：A 访问 10.8.0.0/24 时按静态路由交给 R；R
同时连着内网和上游，其余流量走默认路由出互联网；反方向也要有路由，否则只有去程没有回程。

**别忘了回程**：目标网络里的主机也需要知道如何回到 192.168.1.0/24（通常是把网关设为 R），否则收不到应答。

## 持久化

`ip route add` 重启后丢失。不同发行版的持久化位置：

``` bash
# NetworkManager
nmcli connection modify eth0 +ipv4.routes "10.8.0.0/24 192.168.1.254"
nmcli connection up eth0
# Netplan（Ubuntu）/etc/netplan/*.yaml
#   routes:
#     - to: 10.8.0.0/24
#       via: 192.168.1.254
sudo netplan apply
# systemd-networkd：.network 文件里
#   [Route]
#   Destination=10.8.0.0/24
#   Gateway=192.168.1.254
# ifupdown：/etc/network/interfaces 里 post-up ip route add ...
```

## 多条路由、metric 与备份链路

同一前缀存在多条路由时：**metric 小的优先**；主路径故障后，若路由还在（接口 UP
但下一跳其实不通），流量仍会发往故障路径——静态路由本身**没有健康检查**。

``` bash
ip route add default via 10.0.0.1 dev eth0 metric 100       # 主
ip route add default via 10.0.1.1 dev eth1 metric 200       # 备（仅当主路由消失时生效）
# 等价多路径 ECMP：同时使用两条，按流哈希负载均衡
ip route add default nexthop via 10.0.0.1 dev eth0 weight 1 nexthop via 10.0.1.1 dev eth1 weight 1
```

要实现真正的故障切换，需要脚本探测（ping 网关后切换 metric）、VRRP/keepalived 浮动网关，或使用动态路由协议，见
[RIP 与 OSPF](https://junxnone.github.io/xwiki/#/0592_Network_RIP_OSPF)。

## 浮动静态路由（管理距离）

路由器上常给静态路由设置较大的**管理距离**（Administrative
Distance），让它在动态路由失效时才被启用，这叫浮动静态路由。常见默认管理距离：直连
0、静态 1、OSPF 110、RIP 120。Linux 里对应的概念是 metric 与路由协议守护进程（FRR /
Bird）设置的优先级。

## 静态路由 vs 动态路由

| 维度     | 静态路由          | 动态路由（RIP/OSPF/BGP） |
| ------ | ------------- | ------------------ |
| 配置     | 手工，网络大时工作量大   | 自动学习               |
| 适应拓扑变化 | 不会            | 自动收敛               |
| 开销     | 无             | 占用带宽、CPU           |
| 可预测性   | 高             | 取决于协议与参数           |
| 适用     | 小网络、末端网络、固定出口 | 大中型网络、多链路冗余        |

表中三列：维度、静态路由、动态路由。

## 常见问题

1.  **添加路由报错 `Nexthop has invalid gateway`**：网关不在任何直连网段内，先保证到网关可达；
2.  **路由添加后仍不通**：检查回程路由、`ip_forward`、防火墙 FORWARD 链、`rp_filter`；
3.  **VPN 连上后其他流量也走 VPN**：VPN 推了默认路由；改成只推内网段，或手动调整 metric；
4.  **多网卡机器访问内网走了错误网卡**：用 `ip route get` 检查，必要时用策略路由。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「3
网络层」章节。

## 相关文章

  - 上一篇：[路由表与最长前缀匹配](https://junxnone.github.io/xwiki/#/0590_Network_Routing_Table)
  - 下一篇：[RIP 与
    OSPF](https://junxnone.github.io/xwiki/#/0592_Network_RIP_OSPF)
  - [ip](https://junxnone.github.io/linux/#/0190_Tools_Networks_ip)

## Reference

  - [ip-route(8) - Linux manual
    page](https://man7.org/linux/man-pages/man8/ip-route.8.html)
  - [Netplan
    reference](https://netplan.readthedocs.io/en/stable/netplan-yaml/)

-----

| Title     | Network Policy Routing                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T13:02:45Z`                               |
| Updated @ | `2026-12-01T13:02:45Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/594) |

-----

# 策略路由

普通路由只看**目的地址**。**策略路由（Policy-Based
Routing，PBR）**可以根据**源地址、入接口、协议、端口、防火墙标记（fwmark）、TOS**
等条件选择不同的路由表，实现"不同来源走不同出口"。Linux 通过 `ip rule` + 多张路由表实现。

## 典型场景

  - **多出口**：一台机器有两条上网线路（电信 / 联通、办公网 / VPN），按来源或目的选择出口；
  - **回包原路返回**：多网卡主机，从哪块网卡收到的请求要从同一块网卡回包，避免非对称路由被 `rp_filter` 丢弃；
  - **按业务分流**：某些用户或应用走 VPN / 代理，其余直连；
  - **容器 / 虚拟机的特定出口**。

## Linux 的路由决策过程

内核按优先级顺序遍历 **规则（rule）**，每条规则指定匹配条件和要查询的**路由表**，找到命中且有路由的表就用它：

``` mermaid
flowchart TD
    A[收到/发出数据包] --> B[遍历 ip rule，按 priority 从小到大]
    B --> C{规则条件匹配?}
    C -- 否 --> B
    C -- 是 --> D[查询该规则指定的路由表]
    D --> E{表里有匹配路由?}
    E -- 否 --> B
    E -- 是 --> F[按该路由转发]
```

图中：规则数字（priority）越小越先执行；条件匹配后去指定路由表里做最长前缀匹配；没有匹配的路由就继续看下一条规则。

默认规则：

``` bash
ip rule
# 0:      from all lookup local          # 本机地址与广播（最高优先级）
# 32766:  from all lookup main           # 普通路由表
# 32767:  from all lookup default
```

路由表编号 1–252 可用，255 = local，254 = main，253 =
default。`/etc/iproute2/rt_tables` 可以给编号起名字。

## 实战：双线路按源地址选出口

``` bash
# 两条线路：eth0 (10.0.0.2/24, 网关 10.0.0.1)，eth1 (10.0.1.2/24, 网关 10.0.1.1)
echo "100 isp1" | sudo tee -a /etc/iproute2/rt_tables
echo "200 isp2" | sudo tee -a /etc/iproute2/rt_tables
# 每个表里放自己的默认路由（以及直连网段）
sudo ip route add 10.0.0.0/24 dev eth0 src 10.0.0.2 table isp1
sudo ip route add default via 10.0.0.1 dev eth0 table isp1
sudo ip route add 10.0.1.0/24 dev eth1 src 10.0.1.2 table isp2
sudo ip route add default via 10.0.1.1 dev eth1 table isp2
# 规则：来源地址是哪个，就用哪张表
sudo ip rule add from 10.0.0.2 lookup isp1 priority 1000
sudo ip rule add from 10.0.1.2 lookup isp2 priority 1001
ip rule; ip route show table isp1
ip route get 8.8.8.8 from 10.0.1.2        # 验证：应走 eth1
```

这样，由 `10.0.1.2` 发出（或回复到它）的流量一定从 eth1 出，解决了"从 eth1 进来、却从 eth0 回包"的问题。

## 按目的地、协议、标记分流

``` bash
# 去往某网段走特定表（如 VPN）
sudo ip rule add to 192.168.100.0/24 lookup 100 priority 900
# 某个用户 / 网段的所有流量走表 200
sudo ip rule add from 192.168.10.0/24 lookup 200 priority 1000
# 基于 fwmark：先用 iptables 打标记，再按标记选表（可匹配端口、协议、UID）
sudo iptables -t mangle -A PREROUTING -p tcp --dport 443 -j MARK --set-mark 0x1
sudo ip rule add fwmark 0x1 lookup 100 priority 1100
# 按本机进程的用户分流（OUTPUT 链）
sudo iptables -t mangle -A OUTPUT -m owner --uid-owner vpnuser -j MARK --set-mark 0x2
sudo ip rule add fwmark 0x2 lookup 200
# 删除
sudo ip rule del fwmark 0x1 lookup 100
```

``` bash
sudo iptables -t mangle -L -n -v
ip route show table 100
ip route get 1.1.1.1 mark 0x1             # 带标记模拟
```

fwmark 方案很灵活，因为 iptables/nftables
能匹配几乎任何条件，再统一用标记驱动路由。注意：修改标记后需要重新做路由决策——在
`PREROUTING` 的 mangle 链打标记会自动触发。

## 与 rp\_filter 的关系

多宿主主机上，`rp_filter=1`（严格）会丢掉"从接口 A 进入、但回程路由指向接口
B"的包。用策略路由让回包走进入的接口后，可保留严格模式；否则用
`rp_filter=2`（宽松）。

``` bash
sysctl net.ipv4.conf.all.rp_filter net.ipv4.conf.eth0.rp_filter     # 实际生效的是 all 与接口值中较大者
```

## 持久化

`ip rule` / `ip route add table` 重启丢失。NetworkManager 可用 `ipv4.routes` 的
`table=` 参数和 `routing-rules`；Netplan 支持 `routing-policy`：

``` yaml
# /etc/netplan/60-pbr.yaml
network:
  version: 2
  ethernets:
    eth1:
      addresses: [10.0.1.2/24]
      routes:
        - to: default
          via: 10.0.1.1
          table: 200
      routing-policy:
        - from: 10.0.1.2
          table: 200
          priority: 1001
```

## 常见问题

1.  **规则存在但不生效**：看 priority，被更小编号的规则先匹配；表里没有对应的直连路由，导致"下一跳不可达"；
2.  **回包仍从错误接口发出**：源地址是否正确（应用要绑定源地址，或靠规则 `from`）；连接跟踪下可用 `CONNMARK`
    保存并恢复标记；
3.  **本机发起的连接选不了出口**：本地进程选源地址发生在路由决策**之后或之中**，要么绑定源地址，要么用 OUTPUT 链的
    fwmark；
4.  **规则太多影响性能**：规则线性遍历，保持精简。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「3
网络层」章节。

## 相关文章

  - 上一篇：[BGP 基础](https://junxnone.github.io/xwiki/#/0593_Network_BGP)
  - 下一篇：[iptables 与
    nftables](https://junxnone.github.io/xwiki/#/0595_Network_iptables_nftables)
  - [路由表与最长前缀匹配](https://junxnone.github.io/xwiki/#/0590_Network_Routing_Table)
  - [ip](https://junxnone.github.io/linux/#/0190_Tools_Networks_ip)

## Reference

  - [ip-rule(8) - Linux manual
    page](https://man7.org/linux/man-pages/man8/ip-rule.8.html)
  - [Linux Advanced Routing & Traffic Control
    HOWTO](https://lartc.org/howto/)
  - [Policy routing with
    Linux](https://www.kernel.org/doc/html/latest/networking/policy-routing.html)

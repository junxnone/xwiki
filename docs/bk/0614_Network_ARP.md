-----

| Title     | Network ARP                                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:11:03Z`                               |
| Updated @ | `2026-12-01T14:11:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/614) |

-----

# ARP 协议

主机要把 IP 包发给同一网段的另一台主机，必须知道对方的 **MAC 地址**。**ARP**（Address Resolution
Protocol，RFC 826）就是在本网段内由 IP 地址解析 MAC 地址的协议。IPv6 用
[NDP](https://junxnone.github.io/xwiki/#/0615_Network_NDP) 取代它。

## 工作流程

``` mermaid
sequenceDiagram
    participant A as 主机 A 192.168.1.10
    participant L as 本网段所有主机
    participant B as 主机 B 192.168.1.20
    A->>L: ARP 请求（广播）：谁是 192.168.1.20？告诉 192.168.1.10
    L-->>B: （B 收到并匹配）
    B->>A: ARP 应答（单播）：192.168.1.20 的 MAC 是 bb:bb:bb:00:00:20
    Note over A: 写入 ARP 缓存，之后直接发帧
```

图中：A 不知道 B 的 MAC，用广播询问；只有 B 认出自己的 IP 并单播回复；A 把结果缓存一段时间，之后无需再询问。

若目的在**其他网段**，A 解析的是**默认网关**的 MAC，而不是最终目的主机的 MAC，见 [MAC 地址与 IP
地址](https://junxnone.github.io/xwiki/#/0603_Network_MAC_IP_Address)。

## 报文格式（28 字节，以太网 + IPv4）

| 字段           | 长度    | 含义                     |
| ------------ | ----- | ---------------------- |
| 硬件类型         | 2     | 1 = 以太网                |
| 协议类型         | 2     | 0x0800 = IPv4          |
| 硬件/协议地址长度    | 1 + 1 | 6 与 4                  |
| 操作码          | 2     | 1 = 请求，2 = 应答          |
| 发送方 MAC / IP | 6 + 4 | 发送者的地址                 |
| 目标 MAC / IP  | 6 + 4 | 请求时 MAC 全 0；IP 是要查询的地址 |

表中三列：字段、长度、含义。ARP 直接封装在以太网帧里（EtherType 0x0806），不经过 IP 层，因此**不能跨路由器**。

## ARP 缓存（邻居表）

``` bash
ip neigh                               # 邻居表：IP、dev、MAC、状态
ip neigh show 192.168.1.1
arp -n                                 # 旧命令
```

``` text
192.168.1.1 dev eth0 lladdr aa:bb:cc:00:00:01 REACHABLE
192.168.1.20 dev eth0 lladdr bb:bb:bb:00:00:20 STALE
192.168.1.99 dev eth0  FAILED
```

| 状态            | 含义                                    |
| ------------- | ------------------------------------- |
| INCOMPLETE    | 已发 ARP 请求，等待应答                        |
| REACHABLE     | 最近确认过可达（默认约 30 秒内，随机化）                |
| STALE         | 超时但尚未被使用，下次使用时会重新验证                   |
| DELAY / PROBE | 正在用单播探测确认                             |
| FAILED        | 多次请求无应答，目标不可达（`No route to host` 的来源） |
| PERMANENT     | 手工添加的静态项                              |

表中两列：状态、含义。

``` bash
sudo ip neigh add 192.168.1.50 lladdr aa:bb:cc:dd:ee:ff dev eth0 nud permanent     # 静态绑定
sudo ip neigh del 192.168.1.50 dev eth0
sudo ip neigh flush dev eth0                      # 清空缓存
sysctl net.ipv4.neigh.default.gc_thresh1 net.ipv4.neigh.default.gc_thresh3   # 邻居表容量阈值
```

大型二层网络或容器主机上邻居数很多时，若超过 `gc_thresh3`（默认 1024）会出现 `neighbour table
overflow`，需要调大。

## 免费 ARP（Gratuitous ARP）

主机**主动**发送"我是 X.X.X.X，MAC 是 …"的 ARP（目标 IP 就是自己的 IP），用途：

  - **检测 IP 冲突**：发出后若有人应答，说明地址已被占用；
  - **更新其他主机的缓存**：IP 迁移、主备切换（VRRP/keepalived 漂移
    IP）、虚拟机热迁移后，让邻居和交换机刷新对应关系。

<!-- end list -->

``` bash
sudo arping -c 3 -I eth0 192.168.1.20         # 探测某 IP 的 MAC（也能发现冲突）
sudo arping -U -c 3 -I eth0 192.168.1.10      # 发送免费 ARP 更新别人缓存
sudo arping -D -c 2 -I eth0 192.168.1.10      # DAD：重复地址检测
```

## ARP 代理（Proxy ARP）

路由器代替后面的主机回应 ARP
请求，让主机"以为"远端主机在同一网段。曾用于未配置网关的老设备，现在多数场景应关闭（`net.ipv4.conf.all.proxy_arp=0`），以免掩盖配置错误。

## 安全问题：ARP 欺骗

ARP 没有认证：任何主机都可发送伪造应答，让别人把"网关的 IP"对应到攻击者的 MAC，实现**中间人**或断网（ARP 欺骗 /
投毒）。防护：

  - 交换机 **DAI**（动态 ARP 检测，结合 DHCP Snooping 绑定表）；
  - 关键主机静态绑定网关 MAC；
  - 端口安全、802.1X；
  - 监控：`arpwatch`、观察 `ip neigh` 里网关 MAC 是否变化；
  - 使用加密协议（HTTPS、SSH）使中间人无法读取内容。

## 排错

``` bash
sudo tcpdump -nei eth0 arp                    # 观察请求/应答
# 某主机一直发 ARP 请求没有应答：目标不在线、VLAN 不通、防火墙（ebtables/arptables）拦截
ip neigh | grep -E "FAILED|INCOMPLETE"
sysctl net.ipv4.conf.all.arp_ignore net.ipv4.conf.all.arp_announce   # 多网卡主机 ARP 行为（LVS DR 模式常调）
```

常见问题：

1.  **同一 IP 两个 MAC**：IP 冲突，在 `arping` 或抓包中会看到两个不同 MAC 应答；
2.  **时通时不通**：邻居缓存里 MAC 老是变，可能有冲突或 ARP 欺骗；
3.  **多网卡 ARP flux**：Linux 默认回应任一接口上的 ARP，需设置
    `arp_ignore=1`、`arp_announce=2`；
4.  **交换机 MAC 表过期**：见 [交换机与 MAC
    地址表](https://junxnone.github.io/xwiki/#/0609_Network_Switch_MAC_Table)。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「2
链路层与局域网」章节。

## 相关文章

  - [NDP 与邻居发现](https://junxnone.github.io/xwiki/#/0615_Network_NDP)
  - [以太网帧格式](https://junxnone.github.io/xwiki/#/0608_Network_Ethernet_Frame)
  - [ip](https://junxnone.github.io/linux/#/0190_Tools_Networks_ip)

## Reference

  - [RFC 826 - An Ethernet Address Resolution
    Protocol](https://www.rfc-editor.org/rfc/rfc826)
  - [RFC 5227 - IPv4 Address Conflict
    Detection](https://www.rfc-editor.org/rfc/rfc5227)
  - [arping(8) - Linux manual
    page](https://man7.org/linux/man-pages/man8/arping.8.html)

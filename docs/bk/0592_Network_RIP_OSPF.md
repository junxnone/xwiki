-----

| Title     | Network RIP OSPF                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T13:02:37Z`                               |
| Updated @ | `2026-12-01T13:02:37Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/592) |

-----

# RIP 与 OSPF

动态路由协议让路由器**自动交换路由信息、发现拓扑变化并重新计算路径**。按作用范围分为：**内部网关协议
IGP**（自治系统内部：RIP、OSPF、IS-IS）和**外部网关协议
EGP**（自治系统之间：BGP，见 [BGP
基础](https://junxnone.github.io/xwiki/#/0593_Network_BGP)）。按算法分为**距离向量**（RIP）和**链路状态**（OSPF）。

## RIP：距离向量

**距离向量**：每个路由器只知道"到各目的地的距离（跳数）和下一跳"，并周期性把自己的整张路由表告诉邻居。

  - 度量：**跳数**，最大 15，16 表示不可达，所以只适合小型网络；
  - 更新：每 30 秒向邻居广播（RIPv1）或组播 224.0.0.9（RIPv2）整张路由表；
  - RIPv2 支持 CIDR（携带子网掩码）和认证，RIPv1 不支持；
  - 运行在 UDP 520 端口。

更新规则（Bellman-Ford）：

$$ d(x, y) = \\min\_{v \\in N(x)} \\big( c(x, v) + d(v, y) \\big) $$

其中：

  - $d(x,y)$：路由器 $x$ 到目的地 $y$ 的距离；
  - $N(x)$：$x$ 的邻居集合；
  - $c(x,v)$：$x$ 到邻居 $v$ 的链路代价（RIP 中恒为 1）；
  - $d(v,y)$：邻居 $v$ 通告的它到 $y$ 的距离。取所有邻居中总距离最小者。

### RIP 的问题

  - **收敛慢**：靠周期更新，拓扑变化要几分钟才能传遍；
  - **计数到无穷**：某链路故障后，两个邻居互相"以为对方有路"，距离不断递增直到
    16；对策：**水平分割**（不把从某接口学到的路由再从该接口通告回去）、**毒性逆转**（回告该路由为
    16）、触发更新、抑制计时；
  - 只看跳数，不考虑带宽；最大 15 跳的限制。

## OSPF：链路状态

**链路状态**：每个路由器把自己的**链路状态（接口、邻居、代价）**洪泛给区域内所有路由器，大家得到相同的**链路状态数据库（LSDB）**，各自用
**Dijkstra 最短路径优先（SPF）** 算法算出以自己为根的最短路径树。

特点：

  - 度量：**代价（cost）**，通常与带宽成反比，默认参考带宽 100 Mbit/s：

$$ \\text{cost} =
\\frac{\\text{ReferenceBandwidth}}{\\text{InterfaceBandwidth}} $$

其中：ReferenceBandwidth 是参考带宽（默认 100 Mbit/s，现代网络常调到 10 Gbit/s
以上以区分高速链路）；InterfaceBandwidth 是接口带宽。1 Gbit/s
接口在默认参考带宽下 cost 会取整成 1，与 100 Mbit/s 的相同，所以要调整。

  - **收敛快**：拓扑变化触发 LSA 洪泛并立即重算；
  - 支持 **VLSM/CIDR**、认证、等价多路径；
  - 直接运行在 IP 之上（协议号 89），使用组播 224.0.0.5（所有 OSPF 路由器）和 224.0.0.6（DR/BDR）；
  - 通过**区域（Area）** 分层：骨干区域 Area 0，其他区域必须与 Area 0 相连，限制洪泛范围、缩小 LSDB。

### 邻居与状态

``` mermaid
stateDiagram-v2
    [*] --> Down
    Down --> Init: 收到 Hello
    Init --> TwoWay: Hello 中看到自己
    TwoWay --> ExStart: 选出 DR/BDR，开始同步
    ExStart --> Exchange: 协商主从，交换 DBD
    Exchange --> Loading: 请求缺失的 LSA
    Loading --> Full: 数据库同步完成
```

图中：两台路由器通过 Hello 报文发现彼此（Init、TwoWay），然后交换数据库描述并请求缺失的链路状态通告，最终进入
Full，数据库一致后才会参与路径计算。

Hello 报文携带 Hello 间隔、死亡间隔、区域号、认证等，这些参数不一致邻居就建不起来，是 OSPF 排错的第一站。

### DR 与 BDR

在以太网等多路访问网络上，如果每个路由器都和其他所有路由器两两建立邻接，数量为
$n(n-1)/2$。于是选出一个**指定路由器（DR）**和一个**备份指定路由器（BDR）**，其余路由器只与
DR/BDR 建立完全邻接，由 DR 负责向外发布网络的链路状态。选举看接口优先级，再看 Router ID。

### 报文与通告

  - 5 类报文：Hello、DBD（数据库描述）、LSR（链路状态请求）、LSU（更新）、LSAck（确认）；
  - 主要 LSA：类型 1（路由器 LSA）、类型 2（网络 LSA）、类型 3（区域间汇总）、类型 5（外部路由）。

## 对比

| 维度   | RIP                | OSPF           |
| ---- | ------------------ | -------------- |
| 算法   | 距离向量（Bellman-Ford） | 链路状态（Dijkstra） |
| 度量   | 跳数（≤15）            | 代价（带宽）         |
| 收敛   | 慢                  | 快              |
| 规模   | 小型                 | 中大型，分区域        |
| 更新方式 | 周期性整表              | 变化时增量洪泛        |
| 资源消耗 | CPU 低、带宽占用高        | CPU/内存较高、带宽占用低 |
| 传输   | UDP 520            | IP 协议号 89      |

表中三列：维度、RIP、OSPF。

## 在 Linux 上实验

Linux 内核本身不运行路由协议，需要路由守护进程，常用 **FRRouting（FRR）** 和 **BIRD**：

``` bash
sudo apt install frr
sudo sed -i 's/ospfd=no/ospfd=yes/' /etc/frr/daemons && sudo systemctl restart frr
sudo vtysh                                    # 进入类 Cisco 的命令行
```

``` text
configure terminal
router ospf
 ospf router-id 1.1.1.1
 network 10.0.1.0/24 area 0
 network 10.0.2.0/24 area 0
end
show ip ospf neighbor          # 邻居是否 Full
show ip ospf database          # LSDB
show ip route ospf             # OSPF 学到的路由
```

练习环境：用 [ip](https://junxnone.github.io/linux/#/0190_Tools_Networks_ip)
中的 netns + veth 搭建三个路由器节点，每个 netns 里运行一个 FRR 实例（或用 containerlab /
GNS3）。

## 排错清单

1.  邻居起不来：检查接口是否 UP、IP 是否同网段、Hello/Dead 间隔、区域号、认证、MTU 是否一致（MTU 不一致会卡在
    ExStart）、防火墙是否放行协议 89；
2.  邻居 Full 但无路由：检查 `network` 语句是否覆盖接口、路由是否被更优路由（如静态）覆盖；
3.  路由抖动：接口 flap；使用 BFD 加快检测、LSA 限速；
4.  `tcpdump -ni eth0 ip proto 89` 可抓 OSPF 报文。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「3
网络层」章节。

## 相关文章

  - 上一篇：[静态路由与默认网关](https://junxnone.github.io/xwiki/#/0591_Network_Static_Route)
  - 下一篇：[BGP 基础](https://junxnone.github.io/xwiki/#/0593_Network_BGP)
  - [路由表与最长前缀匹配](https://junxnone.github.io/xwiki/#/0590_Network_Routing_Table)

## Reference

  - [RFC 2453 - RIP Version 2](https://www.rfc-editor.org/rfc/rfc2453)
  - [RFC 2328 - OSPF Version 2](https://www.rfc-editor.org/rfc/rfc2328)
  - [FRRouting Documentation](https://docs.frrouting.org/)

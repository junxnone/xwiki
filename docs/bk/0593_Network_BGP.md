-----

| Title     | Network BGP                                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T13:02:41Z`                               |
| Updated @ | `2026-12-01T13:02:41Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/593) |

-----

# BGP 基础

BGP（Border Gateway
Protocol，边界网关协议）是**互联网的路由协议**，用于在不同的\*\*自治系统（AS）\*\*之间交换可达性信息。OSPF
追求"最短路径"，BGP 追求的是"**按策略选路**"：谁愿意给谁转发流量，由商业关系和管理策略决定。

## 自治系统与 AS 号

**AS** 是由同一机构管理、使用统一路由策略的一组网络。每个 AS 有一个编号 ASN（16 位或 32 位，私有范围
64512–65534）。运营商、大型企业、云厂商、CDN 各自拥有 AS。BGP 把整个互联网看作由 AS 组成的图，路由信息按 AS
之间的关系传播。

## 基本概念

  - **BGP 对等体（peer）**：建立 TCP 连接（**端口 179**）的两个 BGP 路由器，TCP 保证可靠传输；
  - **eBGP**：不同 AS 之间的对等体，通常直连，路由通告时附加自己的 AS 号；
  - **iBGP**：同一 AS 内部的对等体，用来在 AS 内传播从外部学到的路由；
  - **前缀通告**：通告"我能到达 203.0.113.0/24"；
  - **AS\_PATH**：路由经过的 AS 号序列，既用于选路，又用于**环路检测**——收到的路由 AS\_PATH 里含有自己的
    AS 号就丢弃。

<!-- end list -->

``` mermaid
flowchart LR
    A["AS 65001<br/>203.0.113.0/24"] -- eBGP --> B["AS 65002"]
    B -- eBGP --> C["AS 65003"]
    B -. 通告 AS_PATH: 65002 65001 .-> C
    A -. 通告 AS_PATH: 65001 .-> B
```

图中：AS 65001 通告前缀给 AS 65002，AS\_PATH 为 65001；65002 转发给 65003 时在前面加上自己，成为
65002 65001。每经过一个 AS 路径加长一个号，这就是"路径向量"协议的含义。

## 会话建立与消息

BGP 状态：Idle → Connect → Active → OpenSent → OpenConfirm →
**Established**。消息有四种：

| 消息           | 作用                             |
| ------------ | ------------------------------ |
| OPEN         | 建立会话时交换 AS 号、保持时间、Router ID、能力 |
| UPDATE       | 通告或撤销路由（含路径属性）                 |
| KEEPALIVE    | 周期性保活（默认 60 秒，保持时间 180 秒）      |
| NOTIFICATION | 报告错误并关闭会话                      |

表中两列：消息、作用。BGP 只在变化时发 UPDATE（增量），不像 RIP 周期性发送整表。

## 路径属性与选路

一个前缀可能从多个邻居学到，BGP 按**一串规则**逐项比较，选出最佳路径（顺序大致如下，厂商实现略有差异）：

1.  最高 **Weight**（Cisco 私有，仅本机）；
2.  最高 **LOCAL\_PREF**（AS 内部的出口偏好，越大越优）；
3.  本地始发的路由优先；
4.  **最短 AS\_PATH**；
5.  最低 Origin 类型（IGP \< EGP \< incomplete）；
6.  最低 **MED**（影响邻居 AS 如何进入本 AS）；
7.  eBGP 优于 iBGP；
8.  到下一跳的 IGP 度量最小；
9.  最小 Router ID（兜底打破平局）。

常用属性：

| 属性                   | 作用                            | 影响范围  |
| -------------------- | ----------------------------- | ----- |
| AS\_PATH             | 路径与环路检测                       | 全局    |
| NEXT\_HOP            | 下一跳 IP                        | 逐跳    |
| LOCAL\_PREF          | 控制**出站**流量走哪条出口               | AS 内部 |
| MED                  | 建议邻居**入站**走哪条链路               | 相邻 AS |
| Community            | 给路由打标签，让对方按标签执行策略（如不向某对等体通告）  | 可传播   |
| AS\_PATH 预置（prepend） | 重复添加自己的 AS 号，让路径看起来更长以降低入站吸引力 | 全局    |

表中三列：属性、作用、影响范围。

## 商业关系与路由策略

AS 之间有商业关系，决定通告规则：

  - **客户 → 提供商**（付费）：客户通告自己和客户的路由给提供商；
  - **提供商 → 客户**：提供商通告**全部路由**给客户；
  - **对等（peer，互免结算）**：只互相通告自己和自己客户的路由，**不转发对等体的路由给其他对等体或提供商**。

这个"谷底无谷"（valley-free）规则避免了免费为他人转发流量。选路时通常偏好：**客户路由 \> 对等 \> 提供商**（通过
LOCAL\_PREF 实现），以赚钱优先、成本最低。

## BGP 的安全问题

BGP 基于**信任**，天然缺乏验证：

  - **前缀劫持**：错误或恶意地通告不属于自己的前缀，流量被引向它。著名事件：2008 年 Pakistan Telecom 劫持
    YouTube；
  - **路由泄露**：把不该传播的路由（比如从一个提供商学到的路由）传给另一个提供商，造成大范围绕行与中断；
  - 对策：**RPKI**（资源公钥基础设施，用 ROA 声明哪个 AS
    有权通告哪些前缀，路由器做起源验证）、前缀过滤、最大前缀限制、BGPsec、MANRS
    实践。

## 在 Linux 上练习

``` bash
sudo apt install frr
sudo sed -i 's/bgpd=no/bgpd=yes/' /etc/frr/daemons && sudo systemctl restart frr
sudo vtysh
```

``` text
configure terminal
router bgp 65001
 bgp router-id 1.1.1.1
 neighbor 10.0.0.2 remote-as 65002
 address-family ipv4 unicast
  network 203.0.113.0/24
 exit-address-family
end
show bgp summary               # 邻居状态与收到的前缀数（State/PfxRcd 为数字即 Established）
show ip bgp                    # BGP 表，> 表示最佳路径
show ip bgp neighbors 10.0.0.2 advertised-routes
```

可用 [ip](https://junxnone.github.io/linux/#/0190_Tools_Networks_ip) 中的
netns 实验搭建多个 AS；或使用 containerlab 复现拓扑。

## 公开工具与查询

  - 查询某 IP 属于哪个 AS：`whois -h whois.cymru.com " -v 8.8.8.8"`；
  - 公共路由视图：RIPE RIS、RouteViews、bgp.he.net、bgp.tools；
  - `mtr -z <目标>` 或 `traceroute -A` 显示每一跳所属 AS。

## 常见问题

1.  **邻居卡在 Active**：TCP 179 不通（防火墙、路由）、AS 号配置不一致、对端未配置；
2.  **收不到路由**：入站策略过滤、前缀数量超限、NEXT\_HOP 不可达（iBGP 常见，需要 `next-hop-self`）；
3.  **iBGP 路由不传播**：iBGP 水平分割规则——从 iBGP 学到的路由不再通告给其他 iBGP
    邻居，要求全互联、路由反射器或联邦；
4.  **非对称路径**：入站与出站独立选路，很正常，不要用"去程等于回程"来排错。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「3
网络层」章节。

## 相关文章

  - 上一篇：[RIP 与
    OSPF](https://junxnone.github.io/xwiki/#/0592_Network_RIP_OSPF)
  - 下一篇：[策略路由](https://junxnone.github.io/xwiki/#/0594_Network_Policy_Routing)
  - [路由表与最长前缀匹配](https://junxnone.github.io/xwiki/#/0590_Network_Routing_Table)

## Reference

  - [RFC 4271 - A Border Gateway Protocol 4
    (BGP-4)](https://www.rfc-editor.org/rfc/rfc4271)
  - [RFC 6811 - BGP Prefix Origin Validation
    (RPKI)](https://www.rfc-editor.org/rfc/rfc6811)
  - [MANRS - Mutually Agreed Norms for Routing
    Security](https://www.manrs.org/)
  - [FRRouting BGP
    Documentation](https://docs.frrouting.org/en/latest/bgp.html)

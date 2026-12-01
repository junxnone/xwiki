-----

| Title     | Network VPN Selection                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:47:04Z`                               |
| Updated @ | `2026-12-01T14:47:04Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/678) |

-----

# VPN 选型

选 VPN
方案前先问清三件事：**连接什么**（站点到站点、远程办公接入、设备互联、个人隐私）、**规模与运维能力**、**安全与合规要求**。协议基础见
[VPN 基础 IPsec
WireGuard](https://junxnone.github.io/xwiki/#/0649_Network_VPN_IPsec_WireGuard)，隧道与穿透见
[内网穿透](https://junxnone.github.io/xwiki/#/0677_Network_Intranet_Penetration)。

## 先分场景

| 场景                      | 描述                         | 关注点                                                                        |
| ----------------------- | -------------------------- | -------------------------------------------------------------------------- |
| **站点到站点**（Site-to-Site） | 分支机构 / 数据中心 / 云 VPC 之间长期互联 | 稳定性、路由协议、高可用、与硬件设备互通                                                       |
| **远程接入**（Remote Access） | 员工用笔记本 / 手机访问公司内网          | 身份认证（SSO / MFA）、设备合规、分流策略、客户端体验                                            |
| **设备 / 服务器互联**（Mesh）    | 多地服务器、家庭 NAS、IoT 设备互访      | NAT 穿透、自动组网、ACL                                                            |
| **云上互联**                | VPC 间、本地到云                 | 云厂商原生（VPN Gateway、Transit Gateway、专线）                                      |
| **个人隐私 / 访问限制**         | 商用 VPN 服务                  | 信任服务商、日志政策、合规                                                              |
| **零信任替代**               | 按应用而非整网授权                  | 见 [Zero Trust](https://junxnone.github.io/xwiki/#/0650_Network_Zero_Trust) |

表中三列：场景、描述、关注点。

## 主要方案对比

| 方案                                                    | 层 / 传输                 | 性能               | 易用性               | 穿透 NAT / 防火墙      | 适合                                                                            |
| ----------------------------------------------------- | ---------------------- | ---------------- | ----------------- | ----------------- | ----------------------------------------------------------------------------- |
| **IPsec / IKEv2**                                     | 网络层，UDP 500/4500 + ESP | 高（可硬件加速）         | 中–难（参数多、互操作性问题）   | 需 NAT-T           | 站点互联、与硬件网关（防火墙 / 路由器）互通；手机原生客户端                                               |
| **WireGuard**                                         | 网络层，UDP                | **很高**（内核态，现代加密） | **简单**（公钥 + 少量配置） | UDP 被封则不行         | 现代首选：站点 / 远程 / 服务器互联；小到中等规模                                                   |
| **OpenVPN**                                           | 传输层，UDP / TCP（TLS）     | 中（用户态）           | 中                 | **强**（可走 TCP 443） | 需穿越严格防火墙；历史存量多                                                                |
| **SSL VPN（厂商）**                                       | 应用层，TLS 443            | 中                | **好**（客户端 + 门户）   | 强                 | 企业远程接入（AnyConnect、GlobalProtect、FortiClient）                                  |
| **L2TP/IPsec**                                        | 二层 + IPsec             | 中                | 好（系统自带）           | 一般                | 兼容旧设备，逐步淘汰                                                                    |
| **PPTP**                                              | 二层                     | —                | —                 | —                 | **不安全，禁用**                                                                    |
| **Mesh VPN**（Tailscale / ZeroTier / Netbird / Nebula） | 叠加网络，基于 WireGuard / 自有 | 高（直连时）           | **最简单**（登录即组网）    | **自动打洞 + 中继**     | 设备互联、小团队远程接入、家庭                                                               |
| **SSH 隧道**                                            | 应用层                    | 一般               | 简单                | 好                 | 临时、单端口，见 [SSH 隧道](https://junxnone.github.io/xwiki/#/0675_Network_SSH_Tunnel) |
| **云厂商 VPN / 专线**                                      | IPsec / 物理专线           | 视服务              | 好                 | —                 | 本地到云、VPC 互联                                                                   |
| **SD-WAN**                                            | 多链路智能选路                | —                | 集中管理              | —                 | 多分支企业，混合链路（MPLS + 互联网）                                                        |

表中六列：方案、层 / 传输、性能、易用性、穿透 NAT / 防火墙、适合。

## 决策流程

``` mermaid
flowchart TD
    A[需求] --> B{站点到站点还是个人 / 设备接入?}
    B -- 站点到站点 --> C{对端是商用硬件 / 云网关?}
    C -- 是 --> D[IPsec IKEv2：互通性最好]
    C -- 否，Linux 到 Linux --> E[WireGuard：简单高效]
    B -- 远程接入 --> F{需要精细权限、SSO、设备合规?}
    F -- 是 --> G[商业 SSL VPN / ZTNA 方案 + MFA]
    F -- 否，团队小 --> H[WireGuard 或 Tailscale]
    B -- 设备互联 / NAT 后 --> I[Mesh VPN：Tailscale / Netbird / ZeroTier]
    B -- 网络严格封锁 UDP --> J[OpenVPN TCP 443 / SSL VPN]
```

图中：先按场景分支，站点互联看对端设备，远程接入看对权限与合规的要求，NAT 后互联优先 Mesh VPN，UDP 被封时回退到 TCP 443
的方案。

## 评估维度

1.  **安全性**：加密套件（AEAD、前向保密）、认证方式（证书 / 公钥 / SSO +
    MFA）、代码规模与审计情况（WireGuard
    代码量小易审计）、是否有已知漏洞与维护活跃度；
2.  **性能**：吞吐、延迟、CPU 占用；内核态实现（WireGuard、IPsec）通常优于用户态；有 AES-NI 时 AES-GCM
    很快，嵌入式设备上 ChaCha20 更快；
3.  **可运维性**：密钥与用户的**分发、吊销、轮换**；配置管理（Ansible / Terraform）；监控与日志；
4.  **规模与路由**：点对点配置数量 $N(N-1)/2$ 随节点增长，大规模 Mesh
    需要控制平面（Tailscale、Netbird）或动态路由（BGP over IPsec /
    WireGuard）；
5.  **高可用**：多网关、故障切换、健康检查；
6.  **兼容性**：客户端平台（Windows / macOS / Linux / iOS / Android）、与既有防火墙互通；
7.  **网络环境**：是否有 NAT、CGNAT、UDP 限制、双栈 IPv6；
8.  **合规与审计**：日志保留、访问审计、法规要求；个人使用要遵守所在地法律；
9.  **成本**：许可证、带宽、运维人力、中继服务器。

$$ N\_{\\text{tunnels}} = \\frac{N(N-1)}{2} $$

其中：$N$ 是需要互联的站点 / 节点数；全互联（Full Mesh）时两两之间要有一条隧道。10 个节点需要 45 条，100 个节点需要
4950 条，所以规模变大要用 Hub-and-Spoke（星型）、动态路由，或带控制平面的 Mesh 方案。

## 拓扑

  - **Hub-and-Spoke（星型）**：所有分支连到中心，配置简单，但分支间通信要绕行；
  - **Full Mesh（全互联）**：分支之间直连，延迟低，配置量大；
  - **Partial Mesh / Dynamic Mesh（DMVPN、Tailscale）**：按需建立直连通道；
  - **VPN + 路由协议**：在隧道上跑 OSPF / BGP，自动处理故障切换（见 [RIP 与
    OSPF](https://junxnone.github.io/xwiki/#/0592_Network_RIP_OSPF)、[BGP
    基础](https://junxnone.github.io/xwiki/#/0593_Network_BGP)）。

## 常见配置选择

  - **全隧道 vs 分隧道**：全隧道便于审计，但耗带宽；分隧道只发往内网网段，需防范终端同时连接两个网络的风险；
  - **DNS 处理**：推送内部 DNS 与域名后缀，避免 DNS 泄漏，见
    [DNS](https://junxnone.github.io/linux/#/0269_Tools_Networks_DNS)；
  - **MTU / MSS**：隧道 MTU 要调小，见 [MTU 与 Jumbo
    Frame](https://junxnone.github.io/xwiki/#/0613_Network_MTU_Jumbo)；
  - **会话保持与重连**：移动网络切换（Wi-Fi ↔ 4G）时，WireGuard 与 IKEv2（MOBIKE）可无缝漫游；
  - **身份集成**：LDAP / OIDC / SAML、证书（mTLS，见 [mTLS
    双向认证](https://junxnone.github.io/xwiki/#/0646_Network_mTLS)）。

## 推荐速查

| 需求                            | 推荐方案                                                     |
| ----------------------------- | -------------------------------------------------------- |
| 两台 Linux 服务器之间加密互联            | **WireGuard**                                            |
| 公司到云 VPC / 与硬件防火墙对接           | **IPsec (IKEv2)** 或云厂商 VPN                               |
| 小团队远程访问内网，想要最少运维              | **Tailscale / Netbird**（或自建 Headscale）                   |
| 需要穿越严格防火墙 / 酒店 Wi-Fi          | **OpenVPN TCP 443** / SSL VPN                            |
| 大型企业、需要 SSO / MFA / 设备合规 / 审计 | 商业 SSL VPN / ZTNA（Zscaler、Cloudflare Access、Palo Alto 等） |
| 手机原生、免装客户端                    | IKEv2（iOS / Android 内置）                                  |
| 家里访问 NAS                      | Tailscale / WireGuard + DDNS                             |

表中两列：需求、推荐方案。

## 常见陷阱

1.  **只选协议不管密钥管理**：没有吊销与轮换机制，离职员工 / 丢失设备的凭证仍可用；
2.  **全局预共享密钥**：一旦泄露需要全网更换，优先证书 / 每用户独立密钥；
3.  **忽略 UDP 被封**：准备 TCP 443 回退；
4.  **分隧道造成泄漏**：内网访问与公网访问并存，需要终端安全；
5.  **MTU 问题**：能连但网页打不开 / 大文件卡住；
6.  **单点网关**：没有高可用，故障影响全员；
7.  **把 VPN 当成唯一防线**：连入后应仍有分段、访问控制与审计，见
    [防火墙与访问控制设计](https://junxnone.github.io/xwiki/#/0648_Network_Access_Control_Design)；
8.  **选用来路不明的免费 VPN**：流量被记录或注入，个人隐私场景要选择可信的服务与协议。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「9
代理与隧道」章节。

## 相关文章

  - [VPN 基础 IPsec
    WireGuard](https://junxnone.github.io/xwiki/#/0649_Network_VPN_IPsec_WireGuard)
  - [Zero
    Trust](https://junxnone.github.io/xwiki/#/0650_Network_Zero_Trust)
  - [内网穿透](https://junxnone.github.io/xwiki/#/0677_Network_Intranet_Penetration)
  - [代理对比
    Comparison](https://junxnone.github.io/linux/#/0180_Tools_Networks_Proxy_Comparison)

## Reference

  - [WireGuard
    Whitepaper](https://www.wireguard.com/papers/wireguard.pdf)
  - [RFC 7296 - IKEv2](https://www.rfc-editor.org/rfc/rfc7296)
  - [Tailscale Docs](https://tailscale.com/kb/)
  - [NIST SP 800-77 Rev.1 - Guide to IPsec
    VPNs](https://csrc.nist.gov/pubs/sp/800/77/r1/final)

-----

| Title     | Network Zero Trust                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:28:25Z`                               |
| Updated @ | `2026-12-01T14:28:25Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/650) |

-----

# Zero Trust

传统的网络安全是**城堡与护城河**模型：边界之外不可信，**边界之内默认可信**。一旦攻击者进入内网（钓鱼、VPN
凭证泄露、被攻陷的主机），就能横向移动。\*\*零信任（Zero
Trust）\*\*的核心思想是：**不因为"在内网"就信任，始终验证，最小授权**——"Never trust, always
verify"。

## 为什么需要零信任

  - **边界消失**：云服务、SaaS、远程办公、移动设备、第三方合作，资源和用户不再都在一个内网里；
  - **VPN 的局限**：连上 VPN 就获得整个网段访问权，凭证被盗等于全网沦陷；
  - **内部威胁与横向移动**：现代入侵常常是先拿到一个落脚点，再逐步扩大；
  - **合规与审计要求**：需要细粒度、可追溯的访问记录。

## 核心原则（NIST SP 800-207）

1.  **所有数据源和计算服务都视为资源**，不论位置；
2.  **无论网络位置，所有通信都要加密保护**（内网也一样），见
    [mTLS](https://junxnone.github.io/xwiki/#/0646_Network_mTLS)；
3.  **按会话授予对单个资源的访问**，而不是对整个网络；
4.  **访问由动态策略决定**：用户身份、设备状态、请求行为、环境（时间、位置、风险评分）；
5.  **持续监控资产的完整性与安全态势**；
6.  **认证和授权在每次访问前严格执行**，并持续重新评估；
7.  收集尽可能多的信息，用来改进策略。

## 架构

``` mermaid
flowchart LR
    U["用户 + 设备<br/>(身份 IdP + MFA + 设备合规)"] --> PEP["策略执行点 PEP<br/>(身份感知代理 / 网关)"]
    PEP -->|允许后建立连接| R["应用 / 资源"]
    PEP <--> PDP["策略决策点 PDP<br/>策略引擎 + 策略管理"]
    PDP <--> S["信号：IdP、设备管理 MDM/EDR、威胁情报、日志 SIEM"]
```

图中：用户的每次访问都先到**策略执行点**；它向**策略决策点**查询是否允许，后者综合身份、设备、环境、风险等信号做出决定；批准后才建立到具体应用的连接，应用本身不直接暴露在网络上。

## 关键构件

| 构件          | 作用                                | 例子                                                                                             |
| ----------- | --------------------------------- | ---------------------------------------------------------------------------------------------- |
| **身份**（IdP） | 统一认证，SSO，MFA / 无密码（FIDO2/Passkey） | Entra ID、Okta、Keycloak                                                                         |
| **设备信任**    | 设备注册、合规检查（补丁、磁盘加密、EDR 在线）         | MDM、Intune、Jamf、证书 + TPM                                                                       |
| **访问代理**    | 按应用的身份感知代理，替代整网 VPN               | Cloudflare Access、Google IAP、Zscaler ZPA、Pomerium、Teleport                                     |
| **微分段**     | 工作负载间细粒度隔离，东西向流量默认拒绝              | NetworkPolicy、服务网格、云安全组、Illumio                                                                |
| **服务身份**    | 服务之间用证书 / 令牌互认                    | SPIFFE/SPIRE、Istio mTLS，见 [服务网格](https://junxnone.github.io/xwiki/#/0705_Network_Service_Mesh) |
| **策略引擎**    | 集中、代码化的授权决策                       | OPA、Cedar、OpenFGA                                                                              |
| **可观测**     | 全量日志、行为分析、异常检测                    | SIEM、UEBA、NDR                                                                                  |
| **数据保护**    | 分类、加密、DLP                         | KMS、密封、字段级加密                                                                                   |

表中三列：构件、作用、例子。

## 与传统 VPN 的对比

| 维度   | 传统 VPN / 边界模型        | 零信任                          |
| ---- | -------------------- | ---------------------------- |
| 信任依据 | 网络位置（是否在内网 / 已连 VPN） | 身份 + 设备 + 上下文                |
| 授权粒度 | 整个网段                 | **单个应用 / 资源 / 会话**           |
| 暴露面  | 网关暴露在公网，内网资源可被扫描     | 应用对外不可见（出站连接 / 隐形网关），只暴露访问代理 |
| 横向移动 | 容易                   | 受限                           |
| 评估时机 | 登录时一次                | **持续评估**                     |
| 用户体验 | 需要拨号                 | 通常透明（浏览器 / 客户端代理）            |

表中三列：维度、传统模型、零信任。

## 落地路线

零信任是**方向**而不是一个产品，应循序渐进：

1.  **盘点资产与数据流**：有哪些应用、用户、设备，谁访问什么；
2.  **强化身份**：全员 SSO + MFA，消除共享账号，服务账号最小权限与短期凭证；
3.  **设备管理**：证书 / 合规状态作为访问条件；
4.  **暴露面收敛**：应用放到访问代理后面，关闭直接的公网管理端口（SSH/RDP），见
    [防火墙与访问控制设计](https://junxnone.github.io/xwiki/#/0648_Network_Access_Control_Design)；
5.  **服务间 mTLS 与微分段**：先观察（记录模式）再强制；
6.  **集中日志与持续监控**，自动化响应；
7.  逐步替换 VPN 与基于 IP 白名单的规则。

## 动手示例

``` bash
# 1. 最简版：用 SSH 证书 + 堡垒机代替开放 22 端口
ssh -J bastion.example.com user@10.0.1.5
# 2. 用身份感知代理保护内部 Web：以 Pomerium / Cloudflare Tunnel 为例（出站隧道，源站不开放入站端口）
cloudflared tunnel run my-tunnel
# 3. 基于 WireGuard 的零配置 Mesh（Tailscale）：按 ACL 和身份而非 IP 授权
tailscale up --ssh && tailscale status
# 4. Kubernetes：默认拒绝，再逐步放行（见访问控制设计一文）
kubectl apply -f default-deny.yaml
```

## 常见误区

1.  **"买了零信任产品就实现了零信任"**：它是策略与架构的组合；
2.  **只做边界替换，不做设备与持续验证**；
3.  **一步到位全部改造**：成本高、阻力大，应从高价值资产和高风险入口开始；
4.  **忽视遗留系统**：无法支持现代认证的系统需要通过代理 / 网关包裹；
5.  **以为 mTLS 就够了**：还需要授权策略，而不只是认证；
6.  **忽视运维体验**：过严的策略会让员工绕过安全控制（影子 IT）。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「6
网络安全与加密」章节。

## 相关文章

  - [VPN 基础 IPsec
    WireGuard](https://junxnone.github.io/xwiki/#/0649_Network_VPN_IPsec_WireGuard)
  - [mTLS 双向认证](https://junxnone.github.io/xwiki/#/0646_Network_mTLS)
  - [防火墙与访问控制设计](https://junxnone.github.io/xwiki/#/0648_Network_Access_Control_Design)

## Reference

  - [NIST SP 800-207 - Zero Trust
    Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
  - [CISA Zero Trust Maturity
    Model](https://www.cisa.gov/zero-trust-maturity-model)
  - [Google BeyondCorp](https://cloud.google.com/beyondcorp)
  - [SPIFFE](https://spiffe.io/)

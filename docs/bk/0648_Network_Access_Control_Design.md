-----

| Title     | Network Access Control Design                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:28:18Z`                               |
| Updated @ | `2026-12-01T14:28:18Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/648) |

-----

# 防火墙与访问控制设计

[iptables 与
nftables](https://junxnone.github.io/xwiki/#/0595_Network_iptables_nftables)
讲的是**如何写规则**；本文讲**如何设计**：哪些流量该放行、网络怎样分区、规则怎样组织和长期维护。好的设计比好的命令更重要。

## 基本原则

1.  **默认拒绝（Default Deny）**：入站和转发默认 DROP，只显式放行需要的；
2.  **最小权限**：只开放必须的源、目的、协议、端口，范围越窄越好（避免 `any → any`）；
3.  **纵深防御**：边界防火墙 + 主机防火墙 + 应用层认证 + 加密，任何一层失守不致全盘皆输；
4.  **分区与隔离**：不同信任级别的资产放在不同网段，区间互访受控；
5.  **有状态检测**：放行"已建立连接"的回包，不单独开放高端口范围；
6.  **可审计、可回滚**：规则要有注释、变更记录、版本管理；
7.  **出站也要管**：限制服务器的出站访问，能阻断恶意软件回连和数据外泄。

## 网络分区模型

``` mermaid
flowchart TB
    I((互联网)) --> FW1[边界防火墙]
    FW1 --> DMZ["DMZ：Web / 反向代理 / 邮件网关"]
    FW1 --> FW2[内部防火墙]
    FW2 --> APP["应用区：应用服务器"]
    FW2 --> DB["数据区：数据库 / 存储"]
    FW2 --> OFF["办公区：员工终端"]
    FW2 --> MGMT["管理区：堡垒机 / 监控 / 运维"]
```

图中：互联网流量只能进入 **DMZ**（隔离区）中暴露的少数服务；DMZ
到内部、应用到数据库之间还有第二层控制；办公区、管理区与生产区分开。访问方向规则示例：互联网
→ DMZ（仅 443）；DMZ → 应用区（仅应用端口）；应用区 → 数据区（仅数据库端口）；数据区**不能**主动连互联网；管理区 →
所有区的管理端口（22/3389）经堡垒机。

## 规则矩阵

用"源区域 × 目的区域"的矩阵规划，再翻译成规则：

| 源 \\ 目的 | 互联网          | DMZ    | 应用区  | 数据区       | 管理区 |
| ------- | ------------ | ------ | ---- | --------- | --- |
| 互联网     | —            | 80/443 | ✗    | ✗         | ✗   |
| DMZ     | 受限出站         | —      | 应用端口 | ✗         | ✗   |
| 应用区     | 受限出站（更新、API） | ✗      | —    | 3306/5432 | ✗   |
| 数据区     | ✗            | ✗      | ✗    | —         | ✗   |
| 管理区     | 受限           | 22     | 22   | 22        | —   |

表中是各区之间的放行情况，`✗` 表示默认拒绝。规则写完要能回答：**这条规则为什么存在？谁申请的？何时过期？**

## 落地：主机防火墙示例

``` nft
table inet fw {
    set mgmt_nets { type ipv4_addr; flags interval; elements = { 10.0.99.0/24 } }
    set web_ports { type inet_service; elements = { 80, 443 } }

    chain input {
        type filter hook input priority 0; policy drop;
        ct state established,related accept
        ct state invalid drop
        iif lo accept
        meta l4proto { icmp, ipv6-icmp } limit rate 10/second accept          # 允许必要的 ICMP，并限速
        tcp dport 22 ip saddr @mgmt_nets accept                                # SSH 只允许管理网
        tcp dport @web_ports accept
        log prefix "fw-drop-in: " limit rate 5/minute counter drop
    }
    chain output {
        type filter hook output priority 0; policy drop;                       # 出站也默认拒绝，再逐项放行
        ct state established,related accept
        oif lo accept
        udp dport { 53, 123 } accept
        tcp dport { 80, 443 } accept
        counter log prefix "fw-drop-out: " limit rate 5/minute drop
    }
}
```

要点：**先放 `ct state established` 与回环**，避免把自己锁在门外；改远程机器的规则先设置自动回滚（见
[防火墙](https://junxnone.github.io/linux/#/0271_Tools_Networks_Firewall)）。

## 访问控制的层次

| 层次       | 手段                                      | 说明                                                             |
| -------- | --------------------------------------- | -------------------------------------------------------------- |
| 网络层      | 防火墙 ACL、安全组、网络策略                        | 基于 IP / 端口 / 协议                                                |
| 传输层 / 会话 | 有状态检测、TLS 终结、mTLS                       | 见 [mTLS](https://junxnone.github.io/xwiki/#/0646_Network_mTLS) |
| 应用层      | WAF、API 网关、身份认证与授权（OAuth / RBAC / ABAC） | 基于用户、角色、请求内容                                                   |
| 主机层      | 主机防火墙、SELinux/AppArmor、sudo             | 最后一道防线                                                         |
| 物理 / 接入层 | 802.1X、端口安全、DHCP Snooping               | 控制谁能接入网络                                                       |

表中三列：层次、手段、说明。

### 授权模型

  - **ACL**：为每个资源列出可访问主体，直观但难扩展；
  - **RBAC**（基于角色）：用户 → 角色 → 权限，最常用；
  - **ABAC**（基于属性）：按用户、资源、环境（时间、位置、设备状态）动态判定，更灵活；
  - 服务账号与人类账号分开，凭证定期轮换，尽量用短期凭证。

## 云与容器中的对应物

| 场景         | 机制                                                                                     |
| ---------- | -------------------------------------------------------------------------------------- |
| 云主机        | **安全组**（有状态、实例级）、**网络 ACL**（无状态、子网级）、VPC 路由                                            |
| Kubernetes | **NetworkPolicy**（Pod 间默认全通，应加"默认拒绝"策略）、服务网格授权策略                                       |
| 容器宿主       | Docker 会绕过 ufw 的 INPUT 规则，需在 `DOCKER-USER` 链限制                                         |
| 零信任        | 按身份而非网络位置授权，见 [Zero Trust](https://junxnone.github.io/xwiki/#/0650_Network_Zero_Trust) |

``` yaml
# Kubernetes：命名空间默认拒绝所有入站，再放行需要的
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: default-deny-ingress }
spec: { podSelector: {}, policyTypes: [Ingress] }
```

## 管理访问

  - 管理端口（SSH/RDP/数据库/管理控制台）**不暴露公网**，通过 **VPN + 堡垒机** 访问，并启用 MFA 与会话审计；
  - SSH 禁用口令、禁用 root 登录，使用密钥或证书；改端口只是"混淆"，不是防护；
  - 管理网络独立（带外管理 OOB / IPMI 单独 VLAN）。

## 规则管理与运维

  - **规则即代码**：Ansible / Terraform / nftables 配置文件放 Git，评审后部署；
  - 每条规则加**注释**（用途、工单号、负责人、过期时间）；
  - **定期审计**：清理无命中（counter 为 0）的规则、过宽的 `any`、已下线系统的遗留规则；
  - **规则顺序与性能**：命中率高的放前面；大量地址用集合（nft set / ipset）；
  - **变更窗口 + 回滚**：先在测试环境验证，生产变更设置自动回滚；
  - **日志与告警**：记录被拒绝的流量（限速以防日志爆炸），异常峰值告警；
  - **测试**：用 `nmap`（授权）从各区域验证"该通的通、该堵的堵"，写成自动化检查。

<!-- end list -->

``` bash
sudo nft list ruleset -a -n | less
sudo nft list ruleset -nn | grep -B1 "counter packets 0 "          # 没有命中过的规则
sudo conntrack -L | wc -l; sudo conntrack -S                        # 连接跟踪状态
nmap -Pn -p 1-1024 10.0.1.5                                          # 从外部验证开放端口（仅授权环境）
```

## 常见错误

1.  **规则太宽**：为了"先通再说"放 `any`，之后再没收紧；
2.  **只管入站不管出站**：恶意软件轻易回连；
3.  **忽略 IPv6**：IPv4 防火墙配好了，IPv6 完全敞开；
4.  **把防火墙当成唯一防线**：内部横向移动无人拦截；
5.  **规则越积越多**：无人敢删，性能下降且无法审计；
6.  **没有测试与回滚**：改规则把自己锁在外面；
7.  **容器 / 云组合**：Docker 发布端口绕过主机防火墙，云安全组与主机防火墙互相矛盾。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「6
网络安全与加密」章节。

## 相关文章

  - [iptables 与
    nftables](https://junxnone.github.io/xwiki/#/0595_Network_iptables_nftables)
  - [防火墙](https://junxnone.github.io/linux/#/0271_Tools_Networks_Firewall)
  - [常见网络攻击 DDoS
    中间人](https://junxnone.github.io/xwiki/#/0647_Network_Attacks_DDoS_MITM)

## Reference

  - [NIST SP 800-41 Rev.1 - Guidelines on Firewalls and Firewall
    Policy](https://csrc.nist.gov/pubs/sp/800/41/r1/final)
  - [Kubernetes - Network
    Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
  - [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)

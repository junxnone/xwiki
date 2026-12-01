-----

| Title     | Network Attacks DDoS MITM                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:28:14Z`                               |
| Updated @ | `2026-12-01T14:28:14Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/647) |

-----

# 常见网络攻击 DDoS 中间人

了解常见攻击的原理，是设计防护、解读告警的前提。本文**以防御为目的**，介绍典型的网络层 / 传输层 /
应用层攻击及对应的检测与缓解方式。所有测试请只在**自己拥有或获得授权的环境**中进行。

## 攻击分类概览

| 目标        | 攻击                                               | 层次      |
| --------- | ------------------------------------------------ | ------- |
| 可用性       | SYN Flood、UDP 洪泛、反射放大、HTTP Flood、慢速攻击（Slowloris） | 3–7 层   |
| 机密性 / 完整性 | 中间人（ARP 欺骗、DNS 劫持、SSL 剥离）、嗅探                     | 2–7 层   |
| 身份与授权     | 凭证填充、暴力破解、会话劫持、CSRF                              | 7 层     |
| 注入        | SQL 注入、XSS、命令注入、SSRF                             | 7 层     |
| 路由与基础设施   | BGP 劫持、DNS 缓存投毒                                  | 3 / 7 层 |

表中三列：目标、攻击、层次。

## DDoS：分布式拒绝服务

目标是**耗尽目标的带宽、连接数或计算资源**，让合法用户无法访问。

### 常见类型

| 类型                  | 原理                                                                              | 缓解                                              |
| ------------------- | ------------------------------------------------------------------------------- | ----------------------------------------------- |
| **容量型（volumetric）** | 海量流量堵塞出口带宽（UDP Flood、ICMP Flood）                                                | 上游清洗中心、CDN、任播扩散、运营商黑洞                           |
| **反射 / 放大**         | 向开放的 DNS / NTP / memcached / SSDP / CLDAP 服务发**伪造源地址**（受害者）的小请求，服务返回**大响应**到受害者 | 服务端限制递归与 `monlist`；网络边缘 **BCP38**（出口过滤伪造源地址）；清洗 |
| **协议型 / 状态耗尽**      | **SYN Flood**：发大量 SYN 不完成握手，填满半连接队列；ACK / RST Flood 消耗防火墙状态表                    | SYN Cookie、连接限速、无状态过滤                           |
| **应用层**             | HTTP Flood（大量看似合法的请求）、慢速攻击（Slowloris 保持连接不完成请求）、昂贵查询                            | WAF、速率限制、验证码 / Bot 管理、缓存、超时                     |
| **多向量**             | 以上组合，持续切换                                                                       | 综合防护                                            |

表中三列：类型、原理、缓解。

放大倍数：

$$ \\text{放大因子} = \\frac{\\text{响应字节数}}{\\text{请求字节数}} $$

其中：响应和请求分别是反射服务器返回的和攻击者发送的数据量。典型值：DNS 约 28–54 倍，NTP monlist 约 556
倍，memcached 可达上万倍（2018 年 GitHub 遭遇 1.35 Tbit/s 攻击）。

### SYN Flood 与防护

``` bash
ss -tn state syn-recv | wc -l                                # 半连接数量
nstat -az TcpExtTCPReqQFullDrop TcpExtListenOverflows TcpExtSyncookiesSent
sudo sysctl -w net.ipv4.tcp_syncookies=1 net.ipv4.tcp_max_syn_backlog=8192 net.ipv4.tcp_synack_retries=2
# 限制单 IP 新建连接速率（nftables）
sudo nft add rule inet filter input tcp dport 443 ct state new meter flood { ip saddr limit rate over 50/second } drop
```

详见 [TCP
三次握手](https://junxnone.github.io/xwiki/#/0571_Network_TCP_Handshake)。

### 防护架构

``` mermaid
flowchart LR
    U[用户 + 攻击流量] --> A[DNS / 任播入口]
    A --> B[CDN / 清洗中心：限速、特征过滤、挑战]
    B --> C[WAF / 负载均衡]
    C --> D[源站：隐藏真实 IP，只接受 CDN 来源]
```

图中：流量先进入分布式的任播 / CDN / 清洗层，攻击流量在边缘被吸收和过滤；只有干净流量到达源站，且源站防火墙只放行 CDN 的 IP
段，防止攻击者绕过防护直连源站。

应急步骤：确认是攻击（流量、连接、日志）→ 启用清洗 / CDN → 临时限速与封禁 → 扩容 → 保留证据 → 事后分析与演练。

## 中间人攻击（MITM）

攻击者**插入通信双方之间**，窃听或篡改。常见方式：

| 方式                   | 原理                                                                                           | 防护                              |
| -------------------- | -------------------------------------------------------------------------------------------- | ------------------------------- |
| **ARP 欺骗**           | 伪造 ARP 应答，使受害者把网关 MAC 解析为攻击者，见 [ARP 协议](https://junxnone.github.io/xwiki/#/0614_Network_ARP) | DAI、静态绑定、端口安全                   |
| **DNS 劫持 / 投毒**      | 篡改或伪造 DNS 应答，把域名指向恶意 IP                                                                      | DNSSEC、DoH/DoT、可信解析器            |
| **恶意热点 / Evil Twin** | 仿冒同名 Wi-Fi                                                                                   | 不连陌生 Wi-Fi，使用 WPA3 / 802.1X，VPN |
| **SSL 剥离**           | 把 HTTPS 链接降级为 HTTP                                                                           | **HSTS**、HSTS Preload           |
| **伪造证书 / 恶意根**       | 劫持信任链                                                                                        | 证书透明度监控、证书固定（App）、不安装来历不明的根证书   |
| **BGP 劫持**           | 错误通告他人前缀，见 [BGP 基础](https://junxnone.github.io/xwiki/#/0593_Network_BGP)                     | RPKI、前缀过滤                       |
| **DHCP 欺骗 / 伪造 RA**  | 下发恶意网关和 DNS                                                                                  | DHCP Snooping、RA Guard          |

表中三列：方式、原理、防护。

**根本的防护**是**端到端加密 + 身份认证**：TLS（并正确校验证书）、SSH
主机密钥确认、VPN。即使中间人能转发数据，也看不到明文、改不了内容。

## 其他常见攻击

  - **端口扫描 / 探测**：`nmap` 找出开放服务，见
    [nmap](https://junxnone.github.io/xwiki/#/0658_Network_Nmap)；对策：只暴露必要端口、防火墙默认拒绝、`fail2ban`；
  - **暴力破解 / 凭证填充**：SSH、RDP、Web 登录。对策：密钥登录、MFA、限速与锁定、禁用口令登录、`fail2ban`；
  - **嗅探**：在共享介质 / 镜像口 / 被攻陷主机上抓包，明文协议（HTTP、FTP、Telnet）全暴露；对策：加密；
  - **会话劫持 / CSRF / XSS**：见 [Cookie 与
    Session](https://junxnone.github.io/xwiki/#/0625_Network_Cookie_Session)；
  - **SQL 注入、命令注入、SSRF**：输入校验、参数化查询、最小权限、出站限制；
  - **漏洞利用与横向移动**：补丁管理、网络分段、最小权限、EDR；
  - **DNS 隧道 / 数据外泄**：监控异常的长 TXT 查询与高频 DNS；
  - **勒索软件**：常经 RDP / SMB 暴露面、钓鱼邮件进入；对策：不暴露 445/3389，备份离线、分段、补丁。

## 防御原则

1.  **纵深防御**：边界防火墙 / WAF / 主机防火墙 / 应用校验 / 数据加密多层叠加，见
    [防火墙与访问控制设计](https://junxnone.github.io/xwiki/#/0648_Network_Access_Control_Design)；
2.  **最小暴露面**：只开放必须的端口，管理接口只允许内网 / VPN；
3.  **最小权限与分段**：被攻破后限制横向移动；
4.  **及时更新**：系统、中间件、依赖；
5.  **加密一切**：传输加密 + 强认证 + MFA；
6.  **可观测与响应**：流量与日志集中，设置告警，演练应急；
7.  **容量与弹性**：自动扩缩容、限流、降级。

## 检测线索

``` bash
ss -s; ss -tn state syn-recv | wc -l                      # 连接异常
sudo tcpdump -ni eth0 -c 1000 -nn 'tcp[tcpflags] & tcp-syn != 0' | awk '{print $3}' | cut -d. -f1-4 | sort | uniq -c | sort -rn | head      # SYN 来源排行
sudo iftop -nNP; nethogs eth0                              # 谁在占带宽
grep "Failed password" /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -rn | head      # SSH 暴力破解来源
nstat -az | grep -i -E "drop|overflow|syncookies"
```

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「6
网络安全与加密」章节。

## 相关文章

  - [防火墙与访问控制设计](https://junxnone.github.io/xwiki/#/0648_Network_Access_Control_Design)
  - [抓包分析可疑流量](https://junxnone.github.io/xwiki/#/0651_Network_Suspicious_Traffic)
  - [ARP 协议](https://junxnone.github.io/xwiki/#/0614_Network_ARP)

## Reference

  - [OWASP Top 10](https://owasp.org/www-project-top-ten/)
  - [Cloudflare - DDoS Attack
    Types](https://www.cloudflare.com/learning/ddos/ddos-attack-tools/)
  - [RFC 2827 / BCP38 - Network Ingress
    Filtering](https://www.rfc-editor.org/rfc/rfc2827)
  - [MITRE ATT\&CK](https://attack.mitre.org/)

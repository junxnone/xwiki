-----

| Title     | Network DoH DoT                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:19:47Z`                               |
| Updated @ | `2026-12-01T14:19:47Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/635) |

-----

# DoH 与 DoT

传统 DNS 使用**明文** UDP/TCP 53：路径上的任何人都能看到你查询了哪些域名、也能篡改应答。**DoT**（DNS over
TLS）和 **DoH**（DNS over HTTPS）把 DNS
查询放进加密通道，保护**你到递归解析器**这一段的隐私与完整性。基础解析流程见
[DNS
解析流程与记录类型](https://junxnone.github.io/xwiki/#/0634_Network_DNS_Resolution)。

## 对比

| 协议       | 端口            | 传输                | 标准       | 特点                      |
| -------- | ------------- | ----------------- | -------- | ----------------------- |
| Do53（传统） | 53 / UDP, TCP | 明文                | RFC 1035 | 兼容好，可被窃听篡改              |
| **DoT**  | **853 / TCP** | TLS               | RFC 7858 | 独立端口，易被识别和统一管理 / 封锁     |
| **DoH**  | **443 / TCP** | HTTPS（HTTP/2 或 3） | RFC 8484 | 与普通 HTTPS 流量混在一起，难以单独封锁 |
| DoQ      | 853 / UDP     | QUIC              | RFC 9250 | 更低延迟，较新                 |
| DNSCrypt | 443           | 自有协议              | —        | 早期方案，较少使用               |

表中五列：协议、端口、传输、标准、特点。

## DoT 工作方式

客户端与解析器建立 **TCP + TLS** 连接，之后在加密通道里按 DNS 的 TCP 格式（2 字节长度前缀 + DNS
报文）交换查询和响应，可复用连接并流水线发送多个查询。

``` bash
# 用 kdig（knot-dnsutils）或较新的 dig
kdig -d @1.1.1.1 +tls-ca +tls-host=one.one.one.one example.com
dig +tls @1.1.1.1 example.com
openssl s_client -connect 1.1.1.1:853 -servername one.one.one.one </dev/null | head
```

## DoH 工作方式

DNS 报文作为 HTTP 请求的内容发送到一个 URL（如
`https://cloudflare-dns.com/dns-query`），有两种格式：

  - **`application/dns-message`**（RFC 8484）：二进制 DNS 报文，GET（base64url 参数
    `?dns=`）或 POST；
  - **JSON API**（非标准，Google / Cloudflare 提供）：`application/dns-json`。

<!-- end list -->

``` bash
# JSON 接口，最直观
curl -s -H 'accept: application/dns-json' 'https://cloudflare-dns.com/dns-query?name=example.com&type=A' | jq
# RFC 8484 二进制：用 doh 工具或 curl --doh-url
curl --doh-url https://cloudflare-dns.com/dns-query https://example.com -I
```

因为 DoH 就是 HTTPS，所以可以复用 HTTP/2 的多路复用和 HTTP/3，浏览器也能直接实现，不依赖操作系统。

## 它保护了什么，没保护什么

保护：

  - 本地网络（咖啡店 Wi-Fi、运营商）看不到你查询的域名；
  - 无法在路径上篡改或劫持应答（有 TLS 认证）。

**没有**保护：

  - **递归解析器本身**依然能看到全部查询——你只是把信任从 ISP 换给了公共 DNS 提供商；
  - 之后的连接目标仍可通过 **目的 IP** 和 TLS **SNI**（未启用 ECH 时）暴露访问了哪个站点；
  - **DNS 应答的真实性**：端到端防篡改要靠 **DNSSEC**，它与 DoT/DoH 是互补关系；
  - 不是匿名：配合 ODoH（Oblivious DoH）可让代理看不到查询内容、解析器看不到客户端 IP。

## 在系统与浏览器里启用

### Linux（systemd-resolved）

``` ini
# /etc/systemd/resolved.conf
[Resolve]
DNS=1.1.1.1#cloudflare-dns.com 9.9.9.9#dns.quad9.net
DNSOverTLS=yes          # yes：强制；opportunistic：尽量使用，失败回退明文
DNSSEC=allow-downgrade
```

``` bash
sudo systemctl restart systemd-resolved
resolvectl status | grep -i -E "DNS Server|DNSOverTLS"
sudo ss -tnp | grep ':853'                        # 查看到 853 的连接
```

### 浏览器与手机

  - Firefox：设置 → 隐私与安全 → DNS over HTTPS；Chrome：设置 → 隐私和安全 → 安全 → 使用安全
    DNS；
  - Android 9+："私人 DNS" 填主机名（DoT）；iOS/macOS 可用配置描述文件；
  - 本地部署：`cloudflared
    proxy-dns`、`dnscrypt-proxy`、`stubby`、`AdGuardHome`、`unbound`（`forward-tls-upstream:
    yes`）把本机/局域网的 DNS 转成 DoT/DoH 上游。

## 企业与运维的影响

  - **绕过内网 DNS**：浏览器内置 DoH
    直接连公共解析器，会绕过公司内部的域名、过滤和审计策略，导致内部域名解析失败。管理员可通过策略（Chrome
    `DnsOverHttpsMode`）、Firefox 的 canary 域名
    `use-application-dns.net`、封锁已知 DoH 端点等控制；
  - 排障时抓包无法再看到明文 DNS：只能看到 853 / 443 的加密流量，需要在客户端日志或解析器侧查看；
  - **监控与过滤**：把 DoH/DoT 引到企业自己的加密解析器上，统一做日志与威胁过滤；
  - 隐私法规：解析器日志包含用户访问行为，保存与使用需合规。

## 性能

  - 第一次查询要多一次 TCP + TLS 握手（1–2 RTT），之后**连接复用**，延迟与明文相近；
  - TLS 会话恢复、HTTP/2 多路复用、HTTP/3 0-RTT 进一步减少开销；
  - 用延迟小的就近解析器；DoH 的服务器 CPU 开销比 UDP 高。

<!-- end list -->

``` bash
for s in 1.1.1.1 8.8.8.8 9.9.9.9; do echo -n "$s  "; dig @$s example.com | grep "Query time"; done
```

## 常见问题

1.  **启用 DoT 后无法解析**：网络封锁 853；改 DoH 或使用 opportunistic 模式；
2.  **证书验证失败**：解析器主机名不匹配，或系统时间错误；
3.  **VPN 下的 DNS 泄漏**：DoH 绕过了 VPN 推送的 DNS，检查客户端的 DNS 配置；
4.  **内网域名解析失败**：浏览器 DoH 无法解析私有域，配置例外或使用企业 DoH 解析器；
5.  **与 DNSSEC 的关系**：两者独立，建议同时使用。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「5
应用层协议」章节。

## 相关文章

  - [DNS
    解析流程与记录类型](https://junxnone.github.io/xwiki/#/0634_Network_DNS_Resolution)
  - [DNS](https://junxnone.github.io/linux/#/0269_Tools_Networks_DNS)
  - [TLS
    握手过程](https://junxnone.github.io/xwiki/#/0643_Network_TLS_Handshake)

## Reference

  - [RFC 7858 - DNS over TLS](https://www.rfc-editor.org/rfc/rfc7858)
  - [RFC 8484 - DNS over HTTPS](https://www.rfc-editor.org/rfc/rfc8484)
  - [RFC 9250 - DNS over Dedicated
    QUIC](https://www.rfc-editor.org/rfc/rfc9250)
  - [RFC 9230 - Oblivious DNS over
    HTTPS](https://www.rfc-editor.org/rfc/rfc9230)

-----

| Title     | Network DNS Resolution                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:19:43Z`                               |
| Updated @ | `2026-12-01T14:19:43Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/634) |

-----

# DNS 解析流程与记录类型

**DNS**（Domain Name System）把人类可读的域名（`www.example.com`）翻译成 IP
地址等信息，是互联网的"电话簿"。它是一个**分层、分布式**的数据库。排查工具见
[DNS](https://junxnone.github.io/linux/#/0269_Tools_Networks_DNS)，加密方案见
[DoH 与 DoT](https://junxnone.github.io/xwiki/#/0635_Network_DoH_DoT)。

## 域名层级

``` text
www.example.com.
 │    │      └─ com   顶级域（TLD）
 │    └─ example      二级域（注册者）
 └─ www               主机 / 子域
 .                    根（末尾的点）
```

  - **根服务器**：全球 13 组（a–m.root-servers.net），通过任播部署上千个实例；
  - **TLD 服务器**：管理 `.com`、`.cn`、`.org` 等；
  - **权威服务器**：保存某个域名的实际记录（如 example.com 的 NS 指向的服务器）；
  - **递归解析器（Recursive Resolver）**：代客户端查询并缓存的服务器（ISP、公司、公共 DNS 如
    1.1.1.1）；
  - **存根解析器（Stub Resolver）**：操作系统里的简单客户端，向递归解析器发问。

## 完整解析流程

``` mermaid
sequenceDiagram
    participant C as 客户端（存根）
    participant R as 递归解析器
    participant Root as 根服务器
    participant TLD as .com 服务器
    participant Auth as example.com 权威服务器
    C->>R: www.example.com 的 A 记录？
    R->>Root: www.example.com ？
    Root-->>R: 不知道，去问 .com（NS 记录 + 胶水记录）
    R->>TLD: www.example.com ？
    TLD-->>R: 去问 example.com 的权威服务器
    R->>Auth: www.example.com ？
    Auth-->>R: A 93.184.216.34，TTL 300
    R-->>C: 93.184.216.34
    Note over R: 缓存结果 300 秒
```

图中：客户端只发一次**递归查询**，由递归解析器逐级做**迭代查询**——根、TLD、权威——最终取得答案并缓存。后续相同的查询在 TTL
内直接由缓存回答，不再往上查。

客户端自身还有多级缓存：浏览器缓存 → 操作系统缓存（`systemd-resolved`、`nscd`）→ `/etc/hosts` →
递归解析器缓存。

``` bash
dig +trace www.example.com            # 模拟递归过程，逐级显示
dig www.example.com +noall +answer +ttlunits
resolvectl query www.example.com      # systemd-resolved：走了哪个接口/服务器
```

## 常见记录类型

| 类型                  | 含义                        | 示例                                                                |
| ------------------- | ------------------------- | ----------------------------------------------------------------- |
| A                   | 域名 → IPv4 地址              | `www  A  93.184.216.34`                                           |
| AAAA                | 域名 → IPv6 地址              | `www  AAAA  2606:2800::1`                                         |
| CNAME               | 别名，指向另一个域名                | `blog  CNAME  example.github.io.`                                 |
| NS                  | 该域的权威服务器                  | `example.com  NS  ns1.dns.com.`                                   |
| MX                  | 邮件服务器及优先级                 | `example.com  MX  10 mail.example.com.`                           |
| TXT                 | 任意文本：SPF、DKIM、域名验证        | `example.com  TXT  "v=spf1 include:_spf.google.com ~all"`         |
| SOA                 | 区域起始授权：主 NS、序列号、刷新与否定缓存时间 |                                                                   |
| PTR                 | 反向解析 IP → 域名              | `34.216.184.93.in-addr.arpa  PTR  ...`                            |
| SRV                 | 服务位置：优先级、权重、端口、目标         | `_sip._tcp  SRV  10 60 5060 sip.example.com.`                     |
| CAA                 | 允许哪些 CA 为该域签发证书           | `example.com  CAA  0 issue "letsencrypt.org"`                     |
| HTTPS / SVCB        | 服务绑定，声明支持的协议（h3）、地址提示、ECH | 见 [HTTP/3](https://junxnone.github.io/xwiki/#/0623_Network_HTTP3) |
| DNSKEY / DS / RRSIG | DNSSEC 签名相关               |                                                                   |

表中三列：类型、含义、示例。

CNAME 的限制：**域名顶点（apex，如 example.com）不能是 CNAME**（因为同名下必须有 SOA 和 NS），云厂商用
ALIAS/ANAME/CNAME flattening 变通；一个名字有 CNAME 时不能再有其他记录。

## TTL 与缓存

每条记录带 **TTL**（秒），告诉缓存可保存多久。权衡：TTL 长→减少查询、变更生效慢；TTL 短→变更快、查询多。变更前先把 TTL
降到 60 秒并等旧 TTL 过去，再改记录；**否定缓存**（域名不存在）时长由 SOA 最后一个字段决定。

## 响应码与常见现象

| RCODE    | 含义                                          |
| -------- | ------------------------------------------- |
| NOERROR  | 成功（若 ANSWER 为空，表示"有这个名字，但没有该类型记录"，即 NODATA） |
| NXDOMAIN | 域名不存在                                       |
| SERVFAIL | 服务器失败（上游不可达、DNSSEC 校验失败等）                   |
| REFUSED  | 服务器拒绝回答（ACL、递归未开放）                          |

表中两列：RCODE、含义。

## 用 dig 看懂输出

``` bash
dig www.example.com A
```

``` text
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; ANSWER SECTION:
www.example.com.   300  IN  A  93.184.216.34
;; Query time: 23 msec
;; SERVER: 192.168.1.1#53
```

标志：`qr` 是响应，`rd` 期望递归，`ra` 服务器支持递归，`aa` 权威答案，`ad` DNSSEC 已验证。`Query
time` 就是解析耗时；`SERVER` 说明用了哪个解析器。

## 区域文件示例

``` text
$TTL 300
@   IN  SOA ns1.example.com. admin.example.com. ( 2026120101 3600 600 604800 300 )
@   IN  NS  ns1.example.com.
@   IN  MX  10 mail.example.com.
@   IN  A   203.0.113.10
www IN  CNAME @
mail IN A   203.0.113.20
@   IN  TXT "v=spf1 mx -all"
```

## 常见问题

1.  **改了记录不生效**：缓存未过期（看 TTL）、递归解析器缓存、本地 hosts 或浏览器缓存；`dig @权威服务器`
    验证记录本身，`dig @8.8.8.8` 对比；
2.  **解析慢**：第一个 DNS 服务器不通（超时 5 秒再试下一个）、`search` 域与 `ndots` 导致多次查询；
3.  **只有部分地区解析异常**：CDN / 智能解析（GeoDNS）、运营商劫持；
4.  **邮件被拒**：缺少 SPF / DKIM / DMARC 的 TXT 记录，PTR 与 HELO 不匹配，见
    [邮件协议](https://junxnone.github.io/xwiki/#/0638_Network_Mail_SMTP_IMAP)；
5.  **内网域名与公网域名冲突**：分离 DNS（split-horizon）。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「5
应用层协议」章节。

## 相关文章

  - [DNS](https://junxnone.github.io/linux/#/0269_Tools_Networks_DNS)
  - [DoH 与 DoT](https://junxnone.github.io/xwiki/#/0635_Network_DoH_DoT)
  - [dig 与
    nslookup](https://junxnone.github.io/xwiki/#/0659_Network_Dig_Nslookup)

## Reference

  - [RFC 1034 / RFC 1035 - Domain
    Names](https://www.rfc-editor.org/rfc/rfc1035)
  - [RFC 9499 - DNS Terminology](https://www.rfc-editor.org/rfc/rfc9499)
  - [IANA Root Servers](https://www.iana.org/domains/root/servers)

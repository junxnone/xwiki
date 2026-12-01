-----

| Title     | Network Dig Nslookup                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:36:45Z`                               |
| Updated @ | `2026-12-01T14:36:45Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/659) |

-----

# dig 与 nslookup

`dig` 和 `nslookup` 是查询 **DNS** 的命令行工具。`dig`（Domain Information
Groper，BIND 提供）输出详细、格式固定，是排查 DNS 的**首选**；`nslookup` 是老牌工具，Windows
自带，交互式友好但输出不如 dig 精确。DNS 原理见 [DNS
解析流程与记录类型](https://junxnone.github.io/xwiki/#/0634_Network_DNS_Resolution)。

## dig 基本用法

``` bash
dig example.com                          # 默认查 A 记录，使用 /etc/resolv.conf 的解析器
dig example.com AAAA                     # 指定记录类型：A AAAA MX NS TXT CNAME SOA PTR SRV CAA ANY
dig +short example.com                   # 只输出答案
dig @8.8.8.8 example.com                 # 指定解析器（测试公共 DNS 或对比结果）
dig @ns1.example.com example.com         # 直接问权威服务器（绕过缓存，验证记录是否生效）
dig -x 8.8.8.8                           # 反向解析（PTR）
dig example.com MX +short
dig example.com TXT +short               # SPF / 验证记录
dig -4 / -6 example.com                  # 使用 IPv4 / IPv6 与解析器通信
dig +tcp example.com                     # 强制使用 TCP（测试 TCP 53 是否通）
```

## 读懂完整输出

``` text
; <<>> DiG 9.18 <<>> example.com
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 31252
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; QUESTION SECTION:
;example.com.                IN      A

;; ANSWER SECTION:
example.com.         300     IN      A       93.184.216.34

;; Query time: 23 msec
;; SERVER: 192.168.1.1#53(192.168.1.1) (UDP)
;; WHEN: Mon Dec 01 10:00:00 CST 2026
;; MSG SIZE  rcvd: 56
```

| 部分           | 含义                                                                         |
| ------------ | -------------------------------------------------------------------------- |
| `status`     | 响应码：NOERROR、NXDOMAIN（不存在）、SERVFAIL（服务器失败）、REFUSED                          |
| `flags`      | `qr` 响应；`rd` 期望递归；`ra` 服务器可递归；`aa` 权威答案；`tc` 被截断；`ad` DNSSEC 已验证；`cd` 禁用校验 |
| `QUESTION`   | 你问了什么                                                                      |
| `ANSWER`     | 答案：名字、**TTL**（秒）、类、类型、数据                                                   |
| `AUTHORITY`  | 权威 NS（或 SOA，常见于否定应答）                                                       |
| `ADDITIONAL` | 附带记录（如 NS 的 IP，EDNS 信息）                                                    |
| `Query time` | 解析耗时                                                                       |
| `SERVER`     | **实际回答的解析器**与协议                                                            |

表中两列：部分、含义。多次查询同一名字，TTL 逐次减小说明命中了解析器缓存。

## 控制输出

``` bash
dig example.com +noall +answer               # 只显示答案段
dig example.com +noall +answer +ttlunits     # TTL 用人类可读单位
dig example.com +nocmd +noall +stats         # 只看统计
dig example.com +multiline                   # SOA 等记录分行显示
dig example.com +nssearch                    # 向所有权威服务器查询 SOA，比较序列号（同步状态）
dig +trace example.com                       # 从根开始迭代解析，逐级显示
dig +trace +all example.com                  # 更多细节
```

`+trace` 是排查"解析到底在哪一级出问题"的利器：看到根 → TLD → 权威的整个委派链，发现 NS 配错、胶水记录缺失、委派不一致。

## 排查场景

### 修改记录后是否生效

``` bash
dig +short example.com @ns1.example.com        # 权威服务器上的值
dig +short example.com @8.8.8.8                # 公共解析器（可能仍在缓存）
dig +short example.com @1.1.1.1
dig example.com +nssearch                      # 各权威 NS 的序列号是否一致
```

权威已更新而递归解析器没变：等待 TTL 过期，或在对方控制台刷新缓存（Cloudflare / Google 提供清除缓存页面）。

### 比较不同解析器的结果（劫持、智能解析、CDN）

``` bash
for s in 192.168.1.1 8.8.8.8 1.1.1.1 9.9.9.9; do echo "== $s"; dig +short @$s www.example.com; done
```

### 邮件相关记录

``` bash
dig example.com MX +short
dig example.com TXT +short | grep spf
dig _dmarc.example.com TXT +short
dig default._domainkey.example.com TXT +short
dig -x 203.0.113.20 +short                     # 发件 IP 的 PTR
```

### DNSSEC 与加密

``` bash
dig +dnssec example.com                        # 显示 RRSIG；flags 中有 ad 表示解析器已验证
dig +cd example.com                            # 关闭校验，对比判断是否因 DNSSEC 验证失败而 SERVFAIL
dig example.com DNSKEY +short; dig example.com DS +short
dig +tls @1.1.1.1 example.com                  # DoT（较新 dig）
dig +https @cloudflare-dns.com example.com     # DoH（较新 dig）
```

### EDNS 与大响应

``` bash
dig +bufsize=1232 example.com TXT              # 指定 EDNS 缓冲区
dig +noedns example.com                        # 不使用 EDNS，排查中间设备破坏 EDNS
dig +tcp example.com ANY                       # TCP 回退
```

### 区域传送（仅用于自己的 DNS）

``` bash
dig @ns1.example.com example.com AXFR          # 若配置不当，会泄露全部记录；正常应只允许从服务器
```

## nslookup

``` bash
nslookup example.com                           # 默认 A 记录
nslookup -type=MX example.com
nslookup example.com 8.8.8.8                   # 指定服务器
nslookup -debug example.com                    # 详细输出
nslookup                                       # 交互模式
> set type=TXT
> example.com
> server 1.1.1.1
> exit
```

Windows 排查 DNS 时常用 `nslookup`，并配合：

``` text
ipconfig /displaydns        显示本机 DNS 缓存
ipconfig /flushdns          清除缓存
Resolve-DnsName example.com -Type A -Server 8.8.8.8      （PowerShell，功能更强）
```

## 对比与其他工具

| 工具                  | 特点                                                       |
| ------------------- | -------------------------------------------------------- |
| `dig`               | 输出标准、可脚本化、选项丰富（`+trace`、`+dnssec`、`+tcp`），Linux/macOS 首选 |
| `nslookup`          | 交互友好、Windows 自带；输出格式随版本不同、已被官方标记为 deprecated 但仍广泛使用      |
| `host`              | 输出简洁：`host -t MX example.com`                            |
| `drill`（ldns）       | 类似 dig，可 `-T` 追踪、DNSSEC 链验证                              |
| `delv`（BIND）        | 带 DNSSEC 验证的查询                                           |
| `resolvectl query`  | 通过 systemd-resolved，显示使用的链路、协议与缓存状态                      |
| `getent hosts name` | 走 **NSS**（含 `/etc/hosts`），代表应用真实看到的解析结果                  |

表中两列：工具、特点。**注意**：`dig`/`nslookup` 直接向 DNS 服务器发包，**绕过**
`/etc/hosts`、nsswitch 与应用缓存；应用解析失败时，用 `getent hosts` 或 `ping`
才能复现应用的真实行为。

``` bash
getent hosts example.com            # 应用使用的 glibc 解析路径（/etc/hosts → DNS）
resolvectl query example.com        # systemd-resolved 视角
cat /etc/nsswitch.conf | grep hosts
```

## 常见问题

1.  **`dig` 正常但应用解析失败**：应用用了不同的解析器（容器 / `resolv.conf`）、`/etc/hosts`、搜索域
    `ndots` 或自带缓存；
2.  **`;; connection timed out; no servers could be reached`**：到解析器的 53
    端口不通；`dig @8.8.8.8` 对比；
3.  **`SERVFAIL`**：上游失败 / DNSSEC 校验失败（用 `+cd` 对比）/ 权威服务器无响应；
4.  **`NXDOMAIN` 但域名刚创建**：否定缓存，等待 SOA 最小 TTL；
5.  **看到 `TC` 标志**：响应被截断，应改用 TCP 或减小响应；
6.  **`+short` 丢失信息**：需要看 TTL、标志位时不要用。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「7
Linux 网络工具」章节。

## 相关文章

  - [DNS
    解析流程与记录类型](https://junxnone.github.io/xwiki/#/0634_Network_DNS_Resolution)
  - [DNS](https://junxnone.github.io/linux/#/0269_Tools_Networks_DNS)
  - [DoH 与 DoT](https://junxnone.github.io/xwiki/#/0635_Network_DoH_DoT)

## Reference

  - [dig(1) - Linux manual
    page](https://man7.org/linux/man-pages/man1/dig.1.html)
  - [BIND 9 Administrator Reference
    Manual](https://bind9.readthedocs.io/)
  - [nslookup - Microsoft
    Learn](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup)

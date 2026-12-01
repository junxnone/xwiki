-----

| Title     | Network TLS Handshake                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:28:00Z`                               |
| Updated @ | `2026-12-01T14:28:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/643) |

-----

# TLS 握手过程

**TLS**（Transport Layer Security）在 TCP 之上提供**加密、完整性、服务器身份认证**，HTTPS =
HTTP over TLS。握手的目标是：协商协议版本与密码套件、认证对方身份、安全地得到**共享会话密钥**。本文以 TLS 1.2
的完整握手为基础，TLS 1.3 的简化见
[TLS 1.3](https://junxnone.github.io/xwiki/#/0644_Network_TLS13)。

## TLS 提供的保证

  - **机密性**：对称加密应用数据（AES-GCM / ChaCha20-Poly1305），见
    [对称加密与非对称加密](https://junxnone.github.io/xwiki/#/0639_Network_Crypto_Basics)；
  - **完整性**：AEAD 认证标签，篡改会被发现；
  - **身份认证**：服务器出示证书并证明持有私钥（客户端认证可选，见
    [mTLS](https://junxnone.github.io/xwiki/#/0646_Network_mTLS)）；
  - **前向保密**：使用临时 DH 密钥。

## TLS 1.2 握手（ECDHE）

``` mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器
    C->>S: ClientHello（版本、随机数 Rc、密码套件列表、扩展：SNI、ALPN、支持的曲线）
    S-->>C: ServerHello（选定版本和套件、随机数 Rs）
    S-->>C: Certificate（证书链）
    S-->>C: ServerKeyExchange（临时 ECDH 公钥 + 用证书私钥签名）
    S-->>C: ServerHelloDone
    Note over C: 验证证书链、主机名、签名
    C->>S: ClientKeyExchange（客户端 ECDH 公钥）
    Note over C,S: 双方算出 预主密钥 → 主密钥 → 会话密钥
    C->>S: ChangeCipherSpec + Finished（已加密）
    S-->>C: ChangeCipherSpec + Finished（已加密）
    Note over C,S: 握手完成，开始传输应用数据（共 2 个 RTT）
```

图中：客户端先"打招呼"并列出能力；服务器选定参数，发来证书和**签名过的临时公钥**；客户端验证后回自己的公钥，双方各自算出同一个会话密钥；最后用
Finished 消息互相确认握手内容未被篡改。握手本身消耗 **2 个 RTT**，再加上 TCP 三次握手共 3 个 RTT 后才能发
HTTP 请求。

## 关键步骤

### 1\. ClientHello

| 字段                                        | 作用                                                     |
| ----------------------------------------- | ------------------------------------------------------ |
| `client_random`                           | 32 字节随机数，参与密钥派生                                        |
| Cipher Suites                             | 客户端支持的密码套件列表，如 `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` |
| **SNI**（Server Name Indication）扩展         | 告诉服务器要访问的域名，使同一 IP 能托管多张证书（TLS 1.2/1.3 明文发送；ECH 可加密）   |
| **ALPN** 扩展                               | 协商应用层协议：`h2`、`http/1.1`、`h3`                           |
| supported\_groups / signature\_algorithms | 支持的椭圆曲线、签名算法                                           |
| Session ID / Ticket                       | 会话恢复                                                   |

表中两列：字段、作用。

密码套件名称的含义：

``` text
TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
     │     │          │       │    └ PRF/HKDF 使用的哈希
     │     │          │       └ 对称加密与模式（AEAD）
     │     │          └ 加密算法
     │     └ 证书签名算法（认证）
     └ 密钥交换（ECDHE：临时椭圆曲线 DH，提供前向保密）
```

### 2\. 服务器认证

服务器发送证书链；客户端验证（链、有效期、主机名，见 [数字证书与
PKI](https://junxnone.github.io/xwiki/#/0641_Network_Certificate_PKI)）。**ServerKeyExchange**
里的临时公钥用服务器证书对应的**私钥签名**，证明握手对方真的持有该私钥（否则中间人拿到证书也无法冒充）。

### 3\. 密钥派生

双方用 ECDH 算出**预主密钥**，结合两个随机数导出**主密钥**，再由主密钥派生各个方向的加密密钥与 IV：

$$ \\text{master} = \\text{PRF}(\\text{premaster},\\ \\text{"master
secret"},\\ R\_c ,\\Vert, R\_s) $$

其中：$\\text{premaster}$ 是 ECDH 算出的共享秘密；$R\_c$、$R\_s$
是客户端和服务器的随机数，保证每次会话密钥都不同；PRF
是基于 HMAC 的伪随机函数；`master` 再展开为客户端写密钥、服务器写密钥等。

### 4\. Finished

用新会话密钥加密的一条消息，内容是**到目前为止全部握手消息的哈希**。双方都能验证握手期间没有被篡改（降级攻击防护）。

## 会话恢复：省掉握手

  - **Session ID**：服务器保存会话状态，客户端下次带 ID；
  - **Session
    Ticket**：服务器把会话状态加密成**票据**交给客户端保存，下次带上即可恢复，服务器无需存状态（便于多台服务器共享，需共享票据密钥）；
  - 恢复握手只需 **1 个 RTT**，无需再次传证书和做非对称运算，CPU 开销大幅降低。

## 常见版本

| 版本            | 状态                          |
| ------------- | --------------------------- |
| SSL 2.0 / 3.0 | **已废弃**，存在严重漏洞（POODLE）      |
| TLS 1.0 / 1.1 | **已废弃**（RFC 8996），主流浏览器已禁用  |
| **TLS 1.2**   | 仍广泛使用，需配合安全套件（ECDHE + AEAD） |
| **TLS 1.3**   | 推荐，1-RTT 握手、移除不安全算法         |

表中两列：版本、状态。

## 用命令观察

``` bash
openssl s_client -connect example.com:443 -servername example.com -tls1_2 </dev/null 2>&1 | head -40
openssl s_client -connect example.com:443 -servername example.com -msg </dev/null 2>&1 | grep -E "^(>>>|<<<)"      # 打印握手消息
curl -v --tlsv1.2 --tls-max 1.2 https://example.com/ 2>&1 | grep -E "TLS|SSL|cipher|ALPN"
nmap --script ssl-enum-ciphers -p 443 example.com                     # 服务器支持的套件（仅限授权）
sudo tcpdump -ni any 'tcp port 443' -w tls.pcap                       # Wireshark 过滤 tls.handshake
```

Wireshark 过滤器：`tls.handshake.type
== 1`（ClientHello）、`tls.handshake.extensions_server_name`、`tls.alert_message`。

握手耗时测量：

``` bash
curl -o /dev/null -s -w 'tcp:%{time_connect} tls_done:%{time_appconnect} → TLS 约 %{time_appconnect}-%{time_connect}\n' https://example.com
```

## 常见握手失败

| Alert / 错误                                               | 原因                                                                              |
| -------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `handshake_failure`                                      | 客户端与服务器没有共同的版本 / 密码套件                                                           |
| `protocol_version`                                       | 版本不支持（如客户端只支持 TLS 1.0）                                                          |
| `bad_certificate` / `certificate_unknown` / `unknown_ca` | 证书链验证失败，见 [证书链与根证书](https://junxnone.github.io/xwiki/#/0642_Network_Cert_Chain) |
| `certificate_expired`                                    | 证书或系统时间问题                                                                       |
| `unrecognized_name`                                      | SNI 与服务器配置不匹配                                                                   |
| `decrypt_error` / `bad_record_mac`                       | 数据损坏、中间设备篡改                                                                     |
| `no_application_protocol`                                | ALPN 不匹配                                                                        |

表中两列：Alert / 错误、原因。TCP 连接后被立即 RST 往往是 SNI 被拦截或中间设备干预。

## 安全注意

  - 禁用 TLS 1.0/1.1、RC4、3DES、CBC 套件、导出级套件、匿名套件；
  - 使用 HSTS 强制 HTTPS，防 SSL 剥离攻击；
  - 保护私钥；开启 OCSP Stapling；
  - 降级攻击：TLS 1.3 的随机数后缀提供降级保护；
  - 重协商、压缩（CRIME）、心脏出血（Heartbleed）等历史漏洞：保持 OpenSSL 更新。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「6
网络安全与加密」章节。

## 相关文章

  - [TLS 1.3](https://junxnone.github.io/xwiki/#/0644_Network_TLS13)
  - [HTTPS
    与证书部署](https://junxnone.github.io/xwiki/#/0645_Network_HTTPS_Deploy)
  - [TCP
    三次握手与四次挥手](https://junxnone.github.io/xwiki/#/0571_Network_TCP_Handshake)

## Reference

  - [RFC 5246 - TLS 1.2](https://www.rfc-editor.org/rfc/rfc5246)
  - [RFC 8446 - TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
  - [The Illustrated TLS 1.2 Connection](https://tls12.xargs.org/)
  - [RFC 8996 - Deprecating TLS 1.0 and
    TLS 1.1](https://www.rfc-editor.org/rfc/rfc8996)

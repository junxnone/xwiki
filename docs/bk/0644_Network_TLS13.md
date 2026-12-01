-----

| Title     | Network TLS13                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:28:04Z`                               |
| Updated @ | `2026-12-01T14:28:04Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/644) |

-----

# TLS 1.3

TLS 1.3（RFC 8446，2018）是 TLS 的一次重大重构：**更快**（握手 1-RTT，可
0-RTT）、**更安全**（删除所有不安全的算法与特性）、**更简单**。它是 [TLS 1.2
握手](https://junxnone.github.io/xwiki/#/0643_Network_TLS_Handshake)
的继任者，也是 [QUIC](https://junxnone.github.io/xwiki/#/0582_Network_QUIC)
内置的加密协议。

## 与 TLS 1.2 的主要差异

| 方面     | TLS 1.2             | TLS 1.3                                                                                           |
| ------ | ------------------- | ------------------------------------------------------------------------------------------------- |
| 握手往返   | 2 RTT               | **1 RTT**（恢复可 0-RTT）                                                                              |
| 密钥交换   | RSA 密钥传输 或 (EC)DHE  | **只有 (EC)DHE**（强制前向保密）                                                                            |
| 密码套件   | 几百种，含 CBC、RC4、3DES  | 仅 **5 种** AEAD：`TLS_AES_128_GCM_SHA256`、`TLS_AES_256_GCM_SHA384`、`TLS_CHACHA20_POLY1305_SHA256` 等 |
| 握手加密   | 证书等握手内容**明文**       | 服务器证书起的握手消息**全部加密**                                                                               |
| 签名     | RSA PKCS\#1 v1.5 等  | RSA-PSS、ECDSA、EdDSA                                                                               |
| 压缩与重协商 | 有（有漏洞）              | **删除**                                                                                            |
| 降级保护   | 弱                   | 随机数中嵌入降级哨兵                                                                                        |
| 会话恢复   | Session ID / Ticket | PSK（预共享密钥）+ 0-RTT                                                                                 |

表中三列：方面、TLS 1.2、TLS 1.3。

## 1-RTT 握手

``` mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器
    C->>S: ClientHello + key_share（客户端 ECDH 公钥，预先猜测曲线）+ supported_versions + SNI
    S-->>C: ServerHello + key_share（服务器 ECDH 公钥）
    Note over C,S: 此刻双方已能算出握手密钥，之后全部加密
    S-->>C: {EncryptedExtensions} {Certificate} {CertificateVerify} {Finished}
    C->>S: {Finished}
    C->>S: [应用数据]
    S-->>C: [应用数据]
```

图中：客户端在**第一个消息**里就附带了密钥交换公钥（猜测服务器支持的曲线，如
X25519），所以服务器首次回应就能完成密钥协商；证书、签名等从此起加密（花括号表示用握手密钥加密，方括号表示用应用密钥加密）。客户端收到
Finished 后即可发应用数据，**握手只需 1 个 RTT**。若猜错曲线，服务器回 `HelloRetryRequest`，多 1 个
RTT。

## 密钥派生

TLS 1.3 使用 **HKDF**（基于 HMAC 的密钥派生）形成一个密钥"阶梯"：

$$ \\text{Early} \\rightarrow \\text{Handshake Secret}\\ (\\text{ECDHE})
\\rightarrow \\text{Master Secret}\\ \\rightarrow \\text{应用流量密钥} $$

其中：Early Secret 来自 PSK（无 PSK 则为 0）；Handshake Secret 混入 ECDHE
共享秘密，用于加密握手；Master Secret 派生出客户端 /
服务器的应用流量密钥以及恢复主密钥。每个阶段的密钥绑定了**握手记录的哈希**，因此任何握手篡改都会导致密钥不一致。支持**密钥更新**（KeyUpdate）在长连接中轮换密钥。

## 0-RTT 与会话恢复

首次握手后，服务器发 **NewSessionTicket**（含 PSK）。下次连接客户端可在 ClientHello 里带上
PSK，并在**同一个飞行**中发送加密的早期数据（**0-RTT**，Early Data）：

  - 恢复握手省去证书交换，**CPU 开销低**；
  - 0-RTT 数据**可被重放**（攻击者录下第一个飞行并重发），且没有前向保密保证；
  - 因此**只能用于幂等请求**（GET），服务器要提供防重放（单次票据、时间窗口），非幂等 POST 不应放在 0-RTT 中；
  - Nginx：`ssl_early_data on;` 并通过 `$ssl_early_data` 传给后端判断；多数场景建议关闭。

## 被删除的内容（以及为什么）

  - **RSA 密钥传输**：服务器私钥泄露后可解密历史流量（无前向保密）；
  - **静态 DH、CBC 模式、RC4、3DES、SHA-1、MD5**：存在已知攻击（BEAST、Lucky13、POODLE 等）；
  - **重协商、压缩、自定义 DH 参数**；
  - **改密码规格协议（ChangeCipherSpec）**：保留仅为中间设备兼容。

## 加密 SNI：ECH

TLS 1.3 里 ClientHello 仍然明文，**SNI 泄露访问的域名**。**ECH**（Encrypted Client
Hello）用 DNS 的 HTTPS 记录公布公钥，把内层 ClientHello（含真实
SNI）加密，外层只显示通用的"公共域名"。浏览器与
Cloudflare 等逐步部署；与 DoH 结合（见 [DoH 与
DoT](https://junxnone.github.io/xwiki/#/0635_Network_DoH_DoT)）才能完整隐藏域名。

## 对运维的影响

  - **抓包看不到证书**：证书加密了，需要 SNI 或密钥日志；解密方法见 [TLS
    抓包与解密](https://junxnone.github.io/xwiki/#/0662_Network_TLS_Decrypt)；
  - **中间设备兼容性**：某些旧防火墙、IDS、DPI 假定 TLS 握手格式，TLS 1.3 的 ClientHello 为兼容伪装成
    TLS 1.2 + `supported_versions` 扩展；企业的 TLS 解密网关需升级；
  - **静态 RSA 解密不可用**：被动式的"服务器私钥解密流量"监控（如旧 Wireshark 方式、一些审计设备）不再可行；
  - **配置**：

<!-- end list -->

``` nginx
ssl_protocols TLSv1.2 TLSv1.3;
ssl_prefer_server_ciphers off;                 # 让客户端按硬件能力选择（TLS 1.3 下 AES 与 ChaCha 由客户端偏好）
ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305;   # 仅影响 TLS 1.2
ssl_session_tickets on;                        # 需定期轮换票据密钥
```

## 检测与测试

``` bash
openssl s_client -connect example.com:443 -servername example.com -tls1_3 </dev/null 2>&1 | grep -E "Protocol|Cipher|Server public key"
openssl s_client -connect example.com:443 -tls1_2 </dev/null 2>&1 | grep -c "alert"      # 服务器是否仍接受 1.2
curl -v --tlsv1.3 https://example.com/ 2>&1 | grep -E "TLSv1.3|SSL connection"
testssl.sh example.com                                  # 全面检测（仅限授权）
# SSL Labs：https://www.ssllabs.com/ssltest/
```

Wireshark 过滤：`tls.handshake.type == 1 &&
tls.handshake.extensions.supported_version == 0x0304`。

## 常见问题

1.  **客户端不支持 TLS 1.3**：老 OS / Java 8 旧版本，需要保留 TLS 1.2；
2.  **0-RTT 导致重复提交**：避免非幂等请求，或服务器拒绝早期数据；
3.  **HelloRetryRequest 增加延迟**：客户端默认发送 X25519，服务器支持即可避免；
4.  **后量子**：混合密钥交换 `X25519MLKEM768` 已在 Chrome、Cloudflare
    等部署，使握手包变大（ClientHello 可能超过 1 个 MTU
    导致分片，需注意某些中间设备）。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「6
网络安全与加密」章节。

## 相关文章

  - [TLS
    握手过程](https://junxnone.github.io/xwiki/#/0643_Network_TLS_Handshake)
  - [HTTPS
    与证书部署](https://junxnone.github.io/xwiki/#/0645_Network_HTTPS_Deploy)
  - [QUIC 协议](https://junxnone.github.io/xwiki/#/0582_Network_QUIC)

## Reference

  - [RFC 8446 - TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
  - [The Illustrated TLS 1.3 Connection](https://tls13.xargs.org/)
  - [RFC 8470 - Using Early Data in
    HTTP](https://www.rfc-editor.org/rfc/rfc8470)
  - [ECH -
    draft-ietf-tls-esni](https://datatracker.ietf.org/doc/draft-ietf-tls-esni/)

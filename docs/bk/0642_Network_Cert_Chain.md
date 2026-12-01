-----

| Title     | Network Cert Chain                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:27:57Z`                               |
| Updated @ | `2026-12-01T14:27:57Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/642) |

-----

# 证书链与根证书

浏览器信任的不是每一张网站证书，而是**少量根证书**。服务器证书通过一条**证书链**（chain of
trust）连接到根证书。理解证书链，就能解释大多数"证书不受信任""无法获取颁发者证书"之类的错误。

## 证书链的结构

``` text
根证书 Root CA        （自签名；预装在操作系统/浏览器的信任库中）
   └─ 中间证书 Intermediate CA   （由根签发）
        └─ 叶子证书 Leaf / 服务器证书   （由中间 CA 签发；域名在 SAN 中）
```

  - **根证书（Root）**：自己签自己（`Issuer == Subject`），私钥离线保管在安全设施里，有效期很长（20–25
    年）；
  - **中间证书（Intermediate）**：由根签发，用于日常签发叶子证书。万一中间 CA 的私钥泄露，只需吊销它而不必更换根；
  - **叶子证书（Leaf）**：网站使用的证书，不能再签发其他证书（`CA:FALSE`）。

## 验证过程

``` mermaid
flowchart LR
    L["叶子证书<br/>Issuer: Intermediate"] -- "用中间证书公钥验证签名" --> I["中间证书<br/>Issuer: Root"]
    I -- "用根证书公钥验证签名" --> R["根证书<br/>在信任库中？"]
    R -- 是 --> OK[链可信]
    R -- 否 --> FAIL[不受信任]
```

图中：客户端从叶子开始逐级往上，用上一级证书里的公钥验证下一级的签名；链的终点必须是本机信任库中预装的根证书。任何一环签名不匹配、已过期、名称或用途不符，整条链都失败。

## 服务器应该发送哪些证书

TLS 握手中服务器发送**叶子 + 中间证书**（`fullchain`），**不用发根**（客户端自己有）。若遗漏中间证书：

  - 浏览器有时能通过证书里的 **AIA（Authority Information Access）** 自动下载（所以在浏览器看似正常）；
  - 但 `curl`、Java、Python、移动应用等**不会**自动补全，报错 `unable to get local issuer
    certificate`——这是最常见的部署错误。

<!-- end list -->

``` bash
# 看服务器实际发了几张证书
openssl s_client -connect example.com:443 -servername example.com -showcerts </dev/null 2>/dev/null | grep -E "s:|i:|^ *[0-9] s:"
# 输出：
#  0 s:CN = example.com            i:C = US, O = Let's Encrypt, CN = R11
#  1 s:C = US, O = Let's Encrypt, CN = R11   i:C = US, O = Internet Security Research Group, CN = ISRG Root X1
openssl verify -CAfile /etc/ssl/certs/ca-certificates.crt -untrusted intermediate.pem leaf.pem
```

文件命名约定（Let's Encrypt / certbot）：

| 文件              | 内容                                           |
| --------------- | -------------------------------------------- |
| `cert.pem`      | 仅叶子证书                                        |
| `chain.pem`     | 中间证书                                         |
| `fullchain.pem` | 叶子 + 中间（**Nginx 的 `ssl_certificate` 应使用这个**） |
| `privkey.pem`   | 私钥                                           |

表中两列：文件、内容。

## 交叉签名

新 CA 的根证书刚发布时，老设备的信任库里没有它。为此新根被**已被广泛信任的老根交叉签名**，形成两条可选路径。Let's Encrypt
的 ISRG Root X1 曾由 IdenTrust 的 DST Root CA X3 交叉签名；2021 年 DST
根过期后，**没有更新信任库的旧设备（如 Android 7.1 以下、OpenSSL 1.0.x）**
无法验证，导致大量访问失败。教训：老设备的信任库需要更新，部署时留意链的选择。

## 信任库（Trust Store）

谁的根证书算数，由**信任库**决定：

  - **操作系统**：Windows 证书存储、macOS 钥匙串、Linux
    `/etc/ssl/certs`（`ca-certificates` 包）；
  - **浏览器**：Firefox 自带 NSS 信任库；Chrome 使用系统库（并有自己的 Root Store 项目）；
  - **运行时**：Java `cacerts`、Python `certifi`、Node.js 内置、Go 用系统库；
  - **容器**：镜像里的 CA 包可能过期，且精简镜像（scratch/distroless）可能没有，导致 HTTPS 失败。

<!-- end list -->

``` bash
ls /etc/ssl/certs | head
sudo update-ca-certificates                                  # Debian/Ubuntu 更新
trust list | head                                            # p11-kit
# 添加私有 CA 到系统信任
sudo cp my-root.crt /usr/local/share/ca-certificates/ && sudo update-ca-certificates
# RHEL 系：/etc/pki/ca-trust/source/anchors/ + update-ca-trust
# 指定单个程序的信任
curl --cacert my-root.crt https://internal.example.com
export SSL_CERT_FILE=/path/to/bundle.pem REQUESTS_CA_BUNDLE=/path/to/bundle.pem NODE_EXTRA_CA_CERTS=/path/to/my-root.crt
keytool -importcert -alias myroot -file my-root.crt -keystore $JAVA_HOME/lib/security/cacerts
```

## 企业中间人与自签根

企业网络有时用 **TLS 检查（SSL inspection）** 代理：代理用自己的私有 CA 为每个站点**现场签发假证书**，并要求把该
CA 的根证书安装到员工设备。这样代理能解密审计流量。表现：访问任何 HTTPS 站点，查看证书颁发者都是公司的
CA。容器、命令行工具、Java 等常因没有安装该根而报证书错误，需要把根加入对应信任库。

对用户来说：**只在你信任的设备管理方处安装根证书**——根证书一旦被信任，可以为任何网站签发有效证书。

## 证书固定与 CT

  - **证书/公钥固定（Pinning）**：应用只接受特定证书或公钥，即使有人拿到了某个 CA
    签发的假证书也无法通过；但轮换困难，易导致事故，已不推荐网页使用（HPKP
    已被废弃）；移动应用仍常用；
  - **证书透明度**：所有公开证书需记录到日志，错误签发可被发现（`crt.sh`）；
  - **CAA 记录**：DNS 中限定哪些 CA 可为域名签发证书。

## 排错清单

``` bash
echo | openssl s_client -connect example.com:443 -servername example.com 2>&1 | grep -E "Verify return code|verify error"
# Verify return code: 0 (ok) 才算通过；常见：
#   20 unable to get local issuer certificate   → 缺中间证书 / 根不在信任库
#   21 unable to verify the first certificate
#   10 certificate has expired
#   18 self-signed certificate / 19 self-signed certificate in certificate chain
curl -v https://example.com 2>&1 | grep -i -E "SSL|certificate|issuer|expire"
```

常见问题：

1.  **服务器缺中间证书**：用 `fullchain`；
2.  **根证书过期/被移除**：更新系统 CA 包，旧设备升级；
3.  **链顺序错误**：应为 叶子 → 中间（→ 上级中间）；
4.  **多个域名多张证书**：SNI 选错证书，检查 `-servername`；
5.  **Windows / Java 缓存**：中间证书更新后需重启服务。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「6
网络安全与加密」章节。

## 相关文章

  - [数字证书与
    PKI](https://junxnone.github.io/xwiki/#/0641_Network_Certificate_PKI)
  - [HTTPS
    与证书部署](https://junxnone.github.io/xwiki/#/0645_Network_HTTPS_Deploy)
  - [TLS
    抓包与解密](https://junxnone.github.io/xwiki/#/0662_Network_TLS_Decrypt)

## Reference

  - [RFC 5280 - X.509 Path
    Validation](https://www.rfc-editor.org/rfc/rfc5280#section-6)
  - [Let's Encrypt - Chains of
    Trust](https://letsencrypt.org/certificates/)
  - [Mozilla CA Certificate Program](https://wiki.mozilla.org/CA)
  - [Chrome Root
    Program](https://www.chromium.org/Home/chromium-security/root-ca-policy/)

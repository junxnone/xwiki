-----

| Title     | Network Certificate PKI                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:27:53Z`                               |
| Updated @ | `2026-12-01T14:27:53Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/641) |

-----

# 数字证书与 PKI

非对称加密有个核心问题：**我拿到一个公钥，怎么知道它确实属于 example.com，而不是中间人的？**
解决办法是**数字证书**：由受信任的第三方（**CA**，证书颁发机构）对"域名—公钥"的绑定关系签名。整套体系称为
**PKI**（Public Key Infrastructure，公钥基础设施）。

## 证书里有什么（X.509）

| 字段                                | 含义                                     |
| --------------------------------- | -------------------------------------- |
| Subject（主体）                       | 证书持有者，如 `CN=example.com`               |
| **Subject Alternative Name（SAN）** | 证书覆盖的域名 / IP 列表（现代浏览器**只看 SAN**，不看 CN） |
| Issuer（颁发者）                       | 签发该证书的 CA                              |
| 有效期（Not Before / Not After）       | 当前公开信任的 TLS 证书最长约 **398 天**，且持续缩短      |
| 公钥                                | 持有者的公钥（RSA / ECDSA）                    |
| 序列号                               | CA 内唯一                                 |
| 密钥用途（Key Usage / EKU）             | 允许的用途：服务器认证、客户端认证、代码签名                 |
| Basic Constraints                 | 是否为 CA（`CA:TRUE`）及最大路径长度               |
| 签名（Signature）                     | **CA 用私钥对以上内容的签名**                     |
| 扩展：AIA、CRL 分发点、OCSP、SCT           | 颁发者位置、吊销检查地址、证书透明度凭证                   |

表中两列：字段、含义。

``` bash
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null | openssl x509 -noout -text | less
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates -ext subjectAltName
```

``` text
subject=CN = www.example.org
issuer=C = US, O = DigiCert Inc, CN = DigiCert Global G2 TLS RSA SHA256 2020 CA1
notBefore=Jan 30 00:00:00 2026 GMT
notAfter=Mar  1 23:59:59 2027 GMT
X509v3 Subject Alternative Name: DNS:www.example.org, DNS:example.org
```

## 信任是怎么建立的

``` mermaid
flowchart TB
    R["根 CA（自签名，预装在操作系统 / 浏览器的信任库）"] -->|签发| I["中间 CA"]
    I -->|签发| L["服务器证书 example.com"]
    L --> S["服务器：持有对应私钥"]
```

图中：浏览器信任预装的**根证书**；根 CA 把私钥离线保存，只签发少量**中间 CA**；中间 CA
日常签发**终端证书**。验证时从服务器证书一路向上验证签名，直到某个受信任的根，见
[证书链与根证书](https://junxnone.github.io/xwiki/#/0642_Network_Cert_Chain)。

验证一张服务器证书时，客户端要检查：

1.  **签名链**：每一级都由上一级签名，最终到达信任库里的根；
2.  **有效期**：当前时间在有效范围内（所以系统时间必须准，见
    [NTP](https://junxnone.github.io/xwiki/#/0636_Network_NTP)）；
3.  **主机名**：访问的域名匹配 SAN（支持通配符 `*.example.com`，只匹配一层）；
4.  **用途**：EKU 含"服务器认证"；
5.  **吊销状态**：是否已被吊销（CRL / OCSP / OCSP Stapling）；
6.  （可选）证书透明度日志中有记录。

## 证书类型

按验证级别：

| 类型       | 验证内容     | 特点                               |
| -------- | -------- | -------------------------------- |
| DV（域名验证） | 仅证明控制域名  | 自动化、免费（Let's Encrypt），**绝大多数网站** |
| OV（组织验证） | 验证组织真实存在 | 证书中含组织名                          |
| EV（扩展验证） | 严格验证法律实体 | 浏览器已不再突出显示地址栏标识                  |

表中三列：类型、验证内容、特点。

按形态：单域名、**多域名（SAN）**、**通配符**（`*.example.com`）、自签名证书、内部私有 CA
签发的证书、客户端证书、代码签名证书。

## 获取证书：ACME 与 Let's Encrypt

**ACME** 协议自动化证书申请与续期，Let's Encrypt 免费签发 90 天证书：

``` bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d example.com -d www.example.com          # 自动配置并续期
sudo certbot certonly --standalone -d example.com                # HTTP-01：在 80 端口证明控制权
sudo certbot certonly --manual --preferred-challenges dns -d '*.example.com'   # 通配符需 DNS-01
certbot renew --dry-run
# 另有 acme.sh、Caddy（内置自动 HTTPS）、cert-manager（Kubernetes）
```

挑战方式：**HTTP-01**（在 `/.well-known/acme-challenge/` 放令牌）、**DNS-01**（添加 TXT
记录，支持通配符）、**TLS-ALPN-01**。

## 生成自己的证书

``` bash
# 自签名证书（测试用）
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -nodes -days 365 \
  -keyout server.key -out server.crt -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
# 生成 CSR（证书签名请求），交给 CA 签发
openssl req -new -newkey rsa:2048 -nodes -keyout example.key -out example.csr -subj "/CN=example.com" -addext "subjectAltName=DNS:example.com,DNS:www.example.com"
openssl req -in example.csr -noout -text | head -20
# 本地开发信任的证书：mkcert
mkcert -install && mkcert example.test "*.example.test" localhost 127.0.0.1
```

**私钥永远不要离开服务器**，CSR 里只含公钥和申请信息。

## 吊销

证书私钥泄露或误发时需要吊销：

  - **CRL**：CA 发布的吊销列表，体积大、更新慢；
  - **OCSP**：在线查询单个证书状态，会泄露访问隐私并增加延迟；
  - **OCSP Stapling**：服务器抓取并附带 OCSP 响应，客户端无需自己查；
  - 趋势：缩短有效期（自动续期）比吊销更实用，Let's Encrypt 已停止 OCSP，改用 CRL；
  - 浏览器各自维护**CRLSet / OneCRL** 推送严重吊销。

## 证书透明度（Certificate Transparency）

所有公开信任的证书都要记录到**公开、只能追加的日志**，域名所有者可以监控是否有人错误地为自己的域名签发了证书：

``` bash
curl -s 'https://crt.sh/?q=example.com&output=json' | jq -r '.[].name_value' | sort -u | head
```

## 内部 PKI

企业内部服务用**私有 CA**：自建根 CA（离线保管）→ 中间 CA →
签发服务和设备证书，把根证书分发到所有终端的信任库。工具：`step-ca`、HashiCorp
Vault PKI、AD CS、CFSSL、`openssl ca`。适用于 mTLS（见 [mTLS
双向认证](https://junxnone.github.io/xwiki/#/0646_Network_mTLS)）、内部
HTTPS、设备身份。

## 常见问题

1.  **`certificate has expired`**：证书过期或系统时间错误；
2.  **`unable to get local issuer certificate`**：服务器没发中间证书，或客户端缺少根证书；
3.  **`hostname mismatch`**：访问的域名不在 SAN 中；
4.  **自签名证书警告**：无信任链，只能手动信任或加入信任库；
5.  **私钥与证书不匹配**：`openssl x509 -noout -modulus -in a.crt | md5sum` 与
    `openssl rsa -noout -modulus -in a.key | md5sum` 比对（RSA）；
6.  **续期失败**：80 端口被占用、DNS 变更、速率限制。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「6
网络安全与加密」章节。

## 相关文章

  - [证书链与根证书](https://junxnone.github.io/xwiki/#/0642_Network_Cert_Chain)
  - [哈希与数字签名](https://junxnone.github.io/xwiki/#/0640_Network_Hash_Signature)
  - [HTTPS
    与证书部署](https://junxnone.github.io/xwiki/#/0645_Network_HTTPS_Deploy)

## Reference

  - [RFC 5280 - X.509 PKI Certificate and CRL
    Profile](https://www.rfc-editor.org/rfc/rfc5280)
  - [RFC 8555 - ACME](https://www.rfc-editor.org/rfc/rfc8555)
  - [Let's Encrypt Documentation](https://letsencrypt.org/docs/)
  - [RFC 6962 - Certificate
    Transparency](https://www.rfc-editor.org/rfc/rfc6962)

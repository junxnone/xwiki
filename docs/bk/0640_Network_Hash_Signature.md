-----

| Title     | Network Hash Signature                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:27:50Z`                               |
| Updated @ | `2026-12-01T14:27:50Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/640) |

-----

# 哈希与数字签名

**哈希**（散列）把任意长度的数据压缩成固定长度的"指纹"，**数字签名**用私钥对这个指纹加密，让任何人都能用公钥验证数据的**来源**和**完整性**。它们是证书、软件更新、Git、区块链和
TLS 身份认证的基础。

## 密码学哈希函数

性质：

  - **确定性**：相同输入总得到相同输出；
  - **定长输出**：无论输入多大，输出长度固定（SHA-256 → 256 位 = 32 字节）；
  - **单向性**（原像抗性）：由哈希值无法反推输入；
  - **抗碰撞**：很难找到两个不同输入得到相同哈希；
  - **雪崩效应**：输入改一个比特，输出大约一半的比特会变化。

| 算法                                     | 输出长度              | 状态                                 |
| -------------------------------------- | ----------------- | ---------------------------------- |
| MD5                                    | 128 位             | **已破解**，可构造碰撞，不得用于安全用途（仅作非安全校验）    |
| SHA-1                                  | 160 位             | **已被实用碰撞攻击**（2017 SHAttered），禁用于签名 |
| **SHA-256 / SHA-384 / SHA-512**（SHA-2） | 256 / 384 / 512 位 | 安全，主流                              |
| **SHA-3** / BLAKE2 / BLAKE3            | 可变                | 安全，BLAKE3 非常快                      |
| CRC32                                  | 32 位              | **不是**密码学哈希，只能检测随机错误，不防篡改          |

表中三列：算法、输出长度、状态。

生日悖论说明抗碰撞强度只有输出长度的一半：

$$ N\_{\\text{碰撞}} \\approx 2^{n/2} $$

其中：$n$ 是哈希输出位数；找到碰撞大约需要尝试 $2^{n/2}$ 次。SHA-256 约 $2^{128}$ 次，安全；MD5 只有
$2^{64}$ 量级，加上结构性缺陷，已可在普通电脑上秒级生成碰撞。

``` bash
echo -n "hello" | sha256sum              # 2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824
echo -n "hellp" | sha256sum              # 一个字符之差，结果面目全非
sha256sum ubuntu.iso; sha256sum -c SHA256SUMS      # 校验下载文件
openssl dgst -sha256 file.bin
b3sum big.bin                            # BLAKE3
```

## 哈希的用途

  - **完整性校验**：下载文件对照发布的哈希；Git 对象、容器镜像摘要（`sha256:...`）；
  - **口令存储**：必须使用**加盐、慢速**的口令哈希（Argon2、bcrypt、scrypt），**不能**直接用
    SHA-256（太快，易暴力破解）；
  - **数据结构**：哈希表、Merkle 树（区块链、证书透明度）、内容寻址存储；
  - **签名的前置步骤**：先哈希再签名；
  - **消息认证码**：HMAC。

### HMAC：带密钥的哈希

只有持有密钥的人能生成和验证。用来确认消息**来自拥有共享密钥的一方**且未被篡改：

$$ \\text{HMAC}(K, m) = H\\big((K' \\oplus \\text{opad}) ,\\Vert, H((K'
\\oplus \\text{ipad}) ,\\Vert, m)\\big) $$

其中：$H$ 是哈希函数；$K'$ 是补齐到分组长度的密钥；$\\text{ipad}$、$\\text{opad}$
是两个固定填充常量；$\\Vert$ 是拼接；$\\oplus$
是按位异或。嵌套两次是为了避免"长度扩展攻击"——这就是不能简单用
`H(K || m)` 的原因。

``` bash
echo -n "message" | openssl dgst -sha256 -hmac "secret-key"
```

Webhook 签名、JWT 的 HS256、API 请求签名（AWS SigV4）都用到 HMAC。

## 数字签名

流程：

``` mermaid
sequenceDiagram
    participant A as 签名者（有私钥）
    participant B as 验证者（有公钥）
    A->>A: h = Hash(消息)
    A->>A: 签名 s = Sign(私钥, h)
    A->>B: 消息 + 签名 s
    B->>B: h' = Hash(消息)
    B->>B: Verify(公钥, s, h') 是否通过
    Note over B: 通过 → 消息未被篡改，且确实来自私钥持有者
```

图中：签名者先对消息求哈希，再用私钥对哈希做签名；验证者自己重新计算哈希，用公钥验证签名是否与之匹配。消息被改一个字节，哈希就不同，验证失败。

提供的三种保证：

  - **完整性**：内容没被修改；
  - **身份认证**：由持有私钥者发出；
  - **不可否认**：签名者事后不能否认（私钥未泄露的前提下）。

**注意**：签名**不提供机密性**，消息本身依然是明文，需要另外加密。

算法：**RSA-PSS / RSA PKCS\#1 v1.5、ECDSA（P-256）、Ed25519**。推荐
Ed25519（快、短、实现不易出错）；ECDSA 每次签名需要高质量随机数，随机数不佳会泄露私钥。

``` bash
# Ed25519 签名与验证
openssl genpkey -algorithm ed25519 -out priv.pem
openssl pkey -in priv.pem -pubout -out pub.pem
openssl pkeyutl -sign -inkey priv.pem -rawin -in msg.txt -out msg.sig
openssl pkeyutl -verify -pubin -inkey pub.pem -rawin -in msg.txt -sigfile msg.sig

# GPG 签名软件包 / Git 提交
gpg --detach-sign --armor file.tar.gz && gpg --verify file.tar.gz.asc file.tar.gz
git commit -S -m "signed"; git verify-commit HEAD
# SSH 签名（较新 Git 支持）：git config gpg.format ssh
ssh-keygen -Y sign -f ~/.ssh/id_ed25519 -n file msg.txt
```

## 应用场景

  - **TLS 证书**：CA 对证书签名，见 [数字证书与
    PKI](https://junxnone.github.io/xwiki/#/0641_Network_Certificate_PKI)；TLS
    握手中服务器用私钥签名握手信息证明身份；
  - **软件分发**：Linux 包签名（apt/rpm）、容器镜像签名（cosign）、代码签名（Windows
    Authenticode、Apple notarization）；
  - **JWT**：RS256 / ES256 / EdDSA；
  - **DNSSEC**、**DKIM**（邮件签名）、**区块链交易**；
  - **SSH 主机密钥与用户公钥认证**。

## 常见错误

1.  **用不安全的哈希（MD5/SHA-1）做签名或指纹**；
2.  **对哈希而不是消息签名但没有绑定上下文**：应使用域分隔，避免同一签名被用于不同协议；
3.  **密码学比较不用常量时间**：比较 HMAC 或令牌时用 `hmac.compare_digest`，防止时序侧信道；
4.  **私钥泄露**：签名即失去意义，要有吊销和轮换机制；
5.  **签名≠加密**，验证签名必须同时校验**签名者身份**（公钥是否可信，通常由证书保证）。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「6
网络安全与加密」章节。

## 相关文章

  - [对称加密与非对称加密](https://junxnone.github.io/xwiki/#/0639_Network_Crypto_Basics)
  - [数字证书与
    PKI](https://junxnone.github.io/xwiki/#/0641_Network_Certificate_PKI)
  - [证书链与根证书](https://junxnone.github.io/xwiki/#/0642_Network_Cert_Chain)

## Reference

  - [FIPS 180-4 - Secure Hash
    Standard](https://csrc.nist.gov/pubs/fips/180-4/upd1/final)
  - [RFC 2104 - HMAC](https://www.rfc-editor.org/rfc/rfc2104)
  - [RFC 8032 - Edwards-Curve Digital Signature Algorithm
    (EdDSA)](https://www.rfc-editor.org/rfc/rfc8032)
  - [SHAttered](https://shattered.io/)

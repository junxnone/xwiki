-----

| Title     | Network Crypto Basics                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:27:47Z`                               |
| Updated @ | `2026-12-01T14:27:47Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/639) |

-----

# 对称加密与非对称加密

加密的目标是**机密性**：只有授权方能读懂数据。网络通信里同时用到两大类算法：**对称加密**（快，但要先共享密钥）和**非对称加密**（慢，但能解决密钥交换和身份验证）。TLS、SSH、IPsec、WireGuard
都是把两者组合起来使用。

## 对称加密

加密和解密使用**同一个密钥**。

$$ C = E\_K(P), \\qquad P = D\_K(C) $$

其中：$P$ 是明文，$C$ 是密文，$K$ 是共享密钥，$E\_K$ 和 $D\_K$ 分别是用密钥 $K$ 的加密与解密函数。

特点：**速度快**（现代 CPU 有 AES-NI 硬件指令，可达数
GB/s），适合加密大量数据；**难点是密钥分发**——通信双方如何安全地得到同一个密钥？

### 分组密码与工作模式

  - **AES**（高级加密标准）：128 位分组，密钥 128/192/256 位，目前最广泛使用；
  - **ChaCha20**：流密码，在没有 AES 硬件加速的设备（手机、嵌入式）上更快；
  - **已淘汰**：DES（56 位，已被暴力破解）、3DES、RC4、Blowfish。

分组密码需要**工作模式**处理比一个分组更长的数据：

| 模式                | 说明                                      | 是否推荐            |
| ----------------- | --------------------------------------- | --------------- |
| ECB               | 每块独立加密，**相同明文得到相同密文**，泄露模式（著名的"ECB 企鹅"） | 不要使用            |
| CBC               | 每块与前一密文块异或再加密，需要随机 IV，**无完整性保护**        | 旧协议，已不推荐        |
| CTR               | 把计数器加密后与明文异或，变成流密码                      | 可用，需配 MAC       |
| **GCM**           | CTR + 认证标签（**AEAD**），同时提供机密性和完整性        | **推荐**（AES-GCM） |
| ChaCha20-Poly1305 | 流密码 + MAC 的 AEAD                        | **推荐**          |

表中三列：模式、说明、是否推荐。**AEAD**（带关联数据的认证加密）是现代标准：篡改密文会被检测出来，不会产生"能解出但内容被改过"的结果。IV/Nonce
不能在同一密钥下重复使用（GCM 重复 nonce 会灾难性泄露密钥流）。

## 非对称加密

使用一对数学相关的密钥：**公钥**可以公开，**私钥**必须保密。

  - 用**公钥加密 → 私钥解密**：任何人都能发送机密信息给私钥持有者；
  - 用**私钥签名 → 公钥验证**：证明消息确实出自私钥持有者（见
    [哈希与数字签名](https://junxnone.github.io/xwiki/#/0640_Network_Hash_Signature)）。

常见算法：

| 算法                       | 基于的难题    | 用途        | 说明                                                        |
| ------------------------ | -------- | --------- | --------------------------------------------------------- |
| RSA                      | 大整数分解    | 加密、签名     | 密钥长度 ≥ 2048 位（推荐 3072）；运算慢                                |
| **ECDH / ECDSA / EdDSA** | 椭圆曲线离散对数 | 密钥交换 / 签名 | 256 位曲线（P-256、**X25519**、**Ed25519**）安全性相当于 RSA 3072，更快更短 |
| DH（Diffie-Hellman）       | 离散对数     | 密钥交换      | 现多用椭圆曲线版本（ECDH）                                           |
| 后量子算法（ML-KEM、ML-DSA）     | 格问题      | 抗量子计算     | 正在逐步部署（混合模式 X25519+ML-KEM）                                |

表中四列：算法、基于的难题、用途、说明。

## 为什么要两者结合

| 维度   | 对称加密                 | 非对称加密              |
| ---- | -------------------- | ------------------ |
| 密钥   | 一个共享密钥               | 公钥 + 私钥            |
| 速度   | **快**（比非对称快约 1000 倍） | 慢                  |
| 密钥分发 | 困难                   | 容易（公钥公开）           |
| 典型用途 | 加密**数据**             | 密钥交换、**数字签名**、身份认证 |
| 密钥长度 | 128–256 位            | RSA 2048+，ECC 256  |

表中三列：维度、对称、非对称。

**混合加密**是实际做法：先用非对称算法（ECDH）安全地协商出一个**会话密钥**，之后用对称算法（AES-GCM）加密所有数据：

``` mermaid
sequenceDiagram
    participant A as 客户端
    participant B as 服务器
    A->>B: 我的临时公钥 A_pub
    B-->>A: 我的临时公钥 B_pub（带证书和签名）
    Note over A,B: 双方各自用 ECDH 计算出相同的共享秘密 → 派生会话密钥 K
    A->>B: AES-GCM_K（应用数据）
    B-->>A: AES-GCM_K（应用数据）
```

图中：两端只交换公钥，窃听者即使拿到双方公钥也算不出共享秘密；之后全部数据使用速度很快的对称加密。这个过程见 [TLS
握手过程](https://junxnone.github.io/xwiki/#/0643_Network_TLS_Handshake)。

## 前向保密（Forward Secrecy）

使用**临时（ephemeral）密钥**做 DH
交换，每个会话的密钥彼此独立；即使将来服务器长期私钥泄露，也无法解密过去被录下来的流量。TLS
1.3 强制要求，这是选择 `ECDHE` 密码套件的原因。

## 密钥派生与口令

人类记忆的口令熵很低，不能直接当密钥。需要用 **KDF**（密钥派生函数）：

  - 口令 → 密钥：**Argon2、scrypt、PBKDF2**（刻意做得"慢"，增加暴力破解成本）；
  - 共享秘密 → 多个子密钥：**HKDF**；
  - 存储口令用**加盐哈希**（bcrypt、Argon2），不要加密存储，也不要用 MD5/SHA-1。

## 动手

``` bash
# 对称：AES-256-GCM 加密文件（openssl enc 不支持 GCM 的 AEAD，生产建议用 age / gpg / libsodium）
openssl enc -aes-256-cbc -pbkdf2 -salt -in a.txt -out a.enc          # 演示用，CBC 无认证
openssl enc -d -aes-256-cbc -pbkdf2 -in a.enc -out a.dec
age -p -o a.age a.txt                                                 # 现代工具，口令加密

# 非对称：生成密钥对、加密、签名
openssl genpkey -algorithm ed25519 -out ed.key && openssl pkey -in ed.key -pubout -out ed.pub
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:3072 -out rsa.key
openssl pkeyutl -encrypt -pubin -inkey rsa_pub.pem -in small.txt -out small.enc    # RSA 只能加密很短的数据

# 查看某站点协商的密码套件
openssl s_client -connect example.com:443 -tls1_3 </dev/null 2>/dev/null | grep -E "Cipher|Protocol"
nmap --script ssl-enum-ciphers -p 443 example.com         # 仅限授权目标
```

## 常见错误

1.  **自己发明加密算法**或用 ECB、固定 IV；
2.  **把编码当加密**：Base64、URL 编码不是加密；
3.  **混淆加密与哈希**：哈希不可逆，不能"解密"；
4.  **把密钥写进代码仓库**：用密钥管理（KMS、Vault、环境变量）；
5.  **随机数不安全**：密钥、IV、nonce
    必须用密码学安全随机数（`/dev/urandom`、`secrets`、`crypto.randomBytes`）；
6.  **只加密不认证**：用 AEAD 模式。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「6
网络安全与加密」章节。

## 相关文章

  - [哈希与数字签名](https://junxnone.github.io/xwiki/#/0640_Network_Hash_Signature)
  - [数字证书与
    PKI](https://junxnone.github.io/xwiki/#/0641_Network_Certificate_PKI)
  - [TLS
    握手过程](https://junxnone.github.io/xwiki/#/0643_Network_TLS_Handshake)

## Reference

  - [NIST SP 800-38D -
    GCM](https://csrc.nist.gov/pubs/sp/800/38/d/final)
  - [RFC 7539 / RFC 8439 - ChaCha20 and
    Poly1305](https://www.rfc-editor.org/rfc/rfc8439)
  - [RFC 7748 - Elliptic Curves for Security
    (X25519)](https://www.rfc-editor.org/rfc/rfc7748)
  - [Cryptopals / Real-World
    Cryptography](https://www.manning.com/books/real-world-cryptography)

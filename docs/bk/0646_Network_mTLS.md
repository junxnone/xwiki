-----

| Title     | Network mTLS                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:28:11Z`                               |
| Updated @ | `2026-12-01T14:28:11Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/646) |

-----

# mTLS 双向认证

普通 TLS 只有**客户端验证服务器**（单向认证）。**mTLS**（mutual TLS，双向
TLS）要求**服务器也验证客户端**：客户端出示证书并证明持有私钥。这样每一次连接两端都有可靠的**密码学身份**，常用于微服务之间、设备接入、零信任架构（见
[Zero
Trust](https://junxnone.github.io/xwiki/#/0650_Network_Zero_Trust)）和高安全
API。

## 单向与双向

| 维度      | 单向 TLS              | mTLS                    |
| ------- | ------------------- | ----------------------- |
| 服务器出示证书 | 是                   | 是                       |
| 客户端出示证书 | 否                   | **是**                   |
| 客户端身份来源 | 应用层：密码、Token、Cookie | **证书**（连接建立时就确定）        |
| 被攻破时    | 偷走密码 / Token 即可冒充   | 还需要私钥（可放硬件 / TPM 中不可导出） |
| 适用      | 面向公众的网站             | 服务间、设备、B2B API、VPN      |

表中三列：维度、单向 TLS、mTLS。

## 握手差异

``` mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器
    C->>S: ClientHello
    S-->>C: ServerHello + Certificate（服务器证书）
    S-->>C: CertificateRequest（要求客户端证书，附可接受的 CA 列表）
    C->>S: Certificate（客户端证书）
    C->>S: CertificateVerify（用客户端私钥对握手哈希签名）
    C->>S: Finished
    S-->>C: Finished
    Note over C,S: 双方身份都已验证，开始加密通信
```

图中：与单向 TLS 比，多了服务器的 `CertificateRequest`，以及客户端的 `Certificate` 和
`CertificateVerify`；后者通过签名**证明客户端持有该证书对应的私钥**，而不是仅仅拿着一张公开的证书。服务器用受信任的 CA
验证客户端证书链，并可读取证书里的主体（如 `CN`、SAN、SPIFFE ID）作为身份。

## 动手：搭建一套测试 PKI 并验证

``` bash
# 1. 私有 CA
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -nodes -days 3650 \
  -keyout ca.key -out ca.crt -subj "/CN=Demo Root CA"
# 2. 服务器证书
openssl req -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -nodes -keyout server.key -out server.csr -subj "/CN=localhost"
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial -days 365 -out server.crt \
  -extfile <(printf "subjectAltName=DNS:localhost\nextendedKeyUsage=serverAuth")
# 3. 客户端证书（EKU 为 clientAuth）
openssl req -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -nodes -keyout client.key -out client.csr -subj "/CN=alice/O=dev"
openssl x509 -req -in client.csr -CA ca.crt -CAkey ca.key -CAcreateserial -days 365 -out client.crt \
  -extfile <(printf "extendedKeyUsage=clientAuth")
# 4. 测试服务器：要求客户端证书
openssl s_server -accept 8443 -cert server.crt -key server.key -CAfile ca.crt -Verify 1 -www &
# 5. 客户端访问
curl --cacert ca.crt --cert client.crt --key client.key https://localhost:8443/        # 成功
curl --cacert ca.crt https://localhost:8443/                                            # 没有客户端证书 → 握手失败
```

## 服务端配置

Nginx：

``` nginx
server {
    listen 443 ssl;
    ssl_certificate         /etc/ssl/server.crt;
    ssl_certificate_key     /etc/ssl/server.key;
    ssl_client_certificate  /etc/ssl/ca.crt;            # 信任的客户端 CA
    ssl_verify_client       on;                         # on / optional / off
    ssl_verify_depth        2;
    location / {
        proxy_set_header X-Client-DN     $ssl_client_s_dn;           # 把客户端身份传给后端
        proxy_set_header X-Client-Verify $ssl_client_verify;
        proxy_pass http://backend;
    }
}
```

## 典型应用场景

  - **服务网格**：Istio / Linkerd 为每个 Pod 自动签发短期证书（SPIFFE 身份），Sidecar 之间默认
    mTLS，应用无需改代码，见
    [服务网格](https://junxnone.github.io/xwiki/#/0705_Network_Service_Mesh)；
  - **零信任 / 设备身份**：公司设备安装设备证书，才能访问内部系统；
  - **IoT**：每个设备出厂预置唯一证书，接入 MQTT Broker（见
    [MQTT](https://junxnone.github.io/xwiki/#/0632_Network_MQTT)）；
  - **API 与 B2B**：银行、支付接口要求合作方出示证书；
  - **Kubernetes**：控制面组件之间、kubelet 与 API Server；
  - **VPN / 企业 Wi-Fi**：EAP-TLS（证书认证的 802.1X）。

## 与 Token、API Key 对比

  - Token 可以被**拷贝、转发**，窃取后在别处使用；mTLS 绑定了连接和私钥，私钥放在硬件里无法导出；
  - mTLS 的**撤销与轮换**比较复杂：需要 CRL / OCSP 或**短期证书**（小时 / 天级，自动续签）；
  - 复杂度：需要 PKI（签发、分发、轮换、监控）。多数成熟方案用 SPIFFE/SPIRE、cert-manager、Vault
    PKI、step-ca 自动化。

## 排错

``` bash
openssl s_client -connect host:443 -servername host -cert client.crt -key client.key -CAfile ca.crt </dev/null 2>&1 | grep -E "Verify|alert|Acceptable client certificate CA"
curl -v --cert client.crt --key client.key --cacert ca.crt https://host/ 2>&1 | grep -E "SSL|TLS|alert|certificate"
openssl verify -CAfile ca.crt client.crt
openssl x509 -in client.crt -noout -ext extendedKeyUsage,subjectAltName -dates
```

常见错误：

| Alert / 现象                                   | 原因                                       |
| -------------------------------------------- | ---------------------------------------- |
| `certificate required` / `handshake failure` | 客户端没有提供证书                                |
| `bad certificate` / `unknown ca`             | 服务器不信任签发客户端证书的 CA                        |
| `unsupported certificate purpose`            | 证书 EKU 缺 `clientAuth`                    |
| `certificate expired`                        | 客户端证书过期（短期证书续签失败）                        |
| 400 `No required SSL certificate was sent`   | Nginx `ssl_verify_client on` 但客户端没发      |
| 负载均衡后拿不到客户端证书                                | L7 LB 终止了 TLS，需要 L4 透传或由 LB 把证书信息通过头传给后端 |

表中两列：Alert / 现象、原因。

## 安全要点

  - 私钥保存在 TPM / HSM / 密钥环，不要明文放在镜像里；
  - 使用**短期证书 + 自动轮换**，减少吊销需求；
  - 服务器端要**授权**而不仅是认证：只信任证书是不够的，还要检查证书主体是否有权访问该资源；
  - 区分用于不同用途的 CA，不要让**服务器 CA** 同时签客户端证书（除非限制 EKU 与名称约束）；
  - 记录证书指纹和主体到审计日志。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「6
网络安全与加密」章节。

## 相关文章

  - [TLS
    握手过程](https://junxnone.github.io/xwiki/#/0643_Network_TLS_Handshake)
  - [数字证书与
    PKI](https://junxnone.github.io/xwiki/#/0641_Network_Certificate_PKI)
  - [Zero
    Trust](https://junxnone.github.io/xwiki/#/0650_Network_Zero_Trust)

## Reference

  - [RFC 8446 - TLS 1.3 (Client
    Authentication)](https://www.rfc-editor.org/rfc/rfc8446#section-4.3.2)
  - [SPIFFE - Secure Production Identity Framework](https://spiffe.io/)
  - [RFC 5216 - EAP-TLS](https://www.rfc-editor.org/rfc/rfc5216)
  - [step-ca documentation](https://smallstep.com/docs/step-ca/)

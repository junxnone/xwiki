-----

| Title     | Network HTTPS Deploy                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:28:07Z`                               |
| Updated @ | `2026-12-01T14:28:07Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/645) |

-----

# HTTPS 与证书部署

HTTPS 是 HTTP 运行在 TLS 之上，提供加密、完整性和站点身份验证。现在几乎所有网站都应该全站 HTTPS：浏览器会把 HTTP
站点标为"不安全"，HTTP/2、HTTP/3、Service Worker、摄像头 / 定位等 API 都要求
HTTPS。本文是一份**部署清单**。

## 部署步骤总览

``` mermaid
flowchart LR
    A[生成私钥与 CSR] --> B[向 CA 申请 / ACME 自动签发]
    B --> C[安装 fullchain 证书 + 私钥]
    C --> D[配置 TLS 协议与套件]
    D --> E[HTTP 跳转 HTTPS + HSTS]
    E --> F[自动续期与监控]
    F --> G[检测评分与持续维护]
```

图中：从拿到证书开始，到安全配置、强制跳转、自动续期和持续检测，形成一个完整的闭环。

## 1\. 获取证书

最省事的方式是 Let's Encrypt + certbot / Caddy / acme.sh，见 [数字证书与
PKI](https://junxnone.github.io/xwiki/#/0641_Network_Certificate_PKI)：

``` bash
sudo certbot certonly --webroot -w /var/www/html -d example.com -d www.example.com
# 证书位置：/etc/letsencrypt/live/example.com/{fullchain.pem,privkey.pem}
systemctl list-timers | grep certbot          # 自动续期定时器
sudo certbot renew --dry-run
```

多域名 / 通配符：SAN 证书、DNS-01 验证。内部服务：私有 CA 签发。

## 2\. Nginx 配置示例

``` nginx
server {
    listen 80;
    server_name example.com www.example.com;
    return 301 https://$host$request_uri;                 # HTTP 全部跳转
}

server {
    listen 443 ssl;
    http2 on;
    server_name example.com www.example.com;

    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;   # 叶子 + 中间证书
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305;
    ssl_prefer_server_ciphers off;

    ssl_session_cache shared:SSL:10m;                      # 会话缓存，约 4 万个会话
    ssl_session_timeout 1d;
    ssl_session_tickets off;                               # 如不能定期轮换票据密钥就关闭

    ssl_stapling on;                                       # OCSP Stapling
    ssl_stapling_verify on;
    resolver 1.1.1.1 8.8.8.8 valid=300s;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    location / { proxy_pass http://127.0.0.1:8080; proxy_set_header X-Forwarded-Proto https; proxy_set_header Host $host; }
}
```

Apache：`SSLProtocol -all +TLSv1.2
+TLSv1.3`、`SSLCertificateFile`、`SSLCertificateChainFile`；Caddy：只需写域名，自动申请证书与续期。

## 3\. 关键配置解释

| 配置                  | 作用                                                                                                  |
| ------------------- | --------------------------------------------------------------------------------------------------- |
| `fullchain.pem`     | 必须包含中间证书，否则 curl / 移动端等校验失败，见 [证书链与根证书](https://junxnone.github.io/xwiki/#/0642_Network_Cert_Chain) |
| TLS 1.2 + 1.3       | 禁用 TLS 1.0/1.1 与 SSL                                                                                |
| ECDHE + AEAD 套件     | 前向保密 + 认证加密                                                                                         |
| 会话缓存 / Ticket       | 复用会话省去完整握手                                                                                          |
| **OCSP Stapling**   | 服务器附带证书吊销状态，减少客户端查询延迟与隐私泄露                                                                          |
| **HSTS**            | 告诉浏览器此后一段时间只使用 HTTPS，防止 SSL 剥离                                                                      |
| `X-Forwarded-Proto` | 反向代理后让后端知道原始协议，避免重定向死循环、Cookie 无 Secure                                                             |

表中两列：配置、作用。

### HSTS 的谨慎

`Strict-Transport-Security: max-age=31536000; includeSubDomains;
preload` 一旦被浏览器记住，一年内即使证书出问题也无法点击"继续访问"。上线步骤：先 `max-age=300` 测试 → 逐步增加 →
确认所有子域都支持 HTTPS 再加 `includeSubDomains` → 最后考虑 **HSTS Preload** 列表（难以撤销）。

## 4\. 混合内容（Mixed Content）

HTTPS 页面里加载 `http://` 的脚本、样式、图片、iframe 会被阻止或警告：

  - 将资源改为 `https://` 或相对协议路径；
  - CSP `upgrade-insecure-requests` 自动升级；
  - 站内所有 URL、Cookie（加 `Secure`）、第三方嵌入都应使用 HTTPS，见 [Cookie 与
    Session](https://junxnone.github.io/xwiki/#/0625_Network_Cookie_Session)。

## 5\. 常见部署位置

| 位置                 | 说明                            | 注意                                                                  |
| ------------------ | ----------------------------- | ------------------------------------------------------------------- |
| 应用直接 TLS           | 应用进程自己终止 TLS                  | 简单，但证书续期要重启或热加载                                                     |
| 反向代理 / 负载均衡终止 TLS  | Nginx、HAProxy、云 LB 终止，后端 HTTP | 内网明文，需要信任网络；传递 `X-Forwarded-*`                                      |
| CDN 终止 + 回源 HTTPS  | CDN 到用户一段、CDN 到源站一段各自 TLS     | 回源使用"严格"模式并校验源站证书                                                   |
| 端到端（mTLS）          | 各服务间也加密认证                     | 见 [mTLS 双向认证](https://junxnone.github.io/xwiki/#/0646_Network_mTLS) |
| Kubernetes Ingress | cert-manager 自动签发             | 注意 Secret 与 Ingress 命名空间                                            |

表中三列：位置、说明、注意。

## 6\. 自动化续期与监控

  - 90 天证书必须自动续期（certbot timer、Caddy、cert-manager、云厂商托管证书）；
  - 续期后需要**重载**服务（`--deploy-hook "systemctl reload nginx"`）；
  - **监控到期**：Prometheus
    `blackbox_exporter`（`probe_ssl_earliest_cert_expiry`）或脚本告警：

<!-- end list -->

``` bash
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null | openssl x509 -noout -enddate
days=$(( ( $(date -d "$(echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null | openssl x509 -noout -enddate | cut -d= -f2)" +%s) - $(date +%s) ) / 86400 )); echo "剩余 $days 天"
```

## 7\. 验证与评分

``` bash
curl -vI https://example.com 2>&1 | grep -E "SSL|TLS|subject|issuer|expire|HTTP/"
openssl s_client -connect example.com:443 -servername example.com -status </dev/null 2>/dev/null | grep -A3 "OCSP response"
testssl.sh --fast example.com                     # 授权范围内
# 在线：SSL Labs (ssllabs.com/ssltest)、Mozilla Observatory、hardenize.com
```

目标：SSL Labs A / A+，无链错误，支持 TLS 1.3、HSTS、OCSP Stapling。参考 **Mozilla SSL
Configuration Generator** 生成"现代 / 中等 / 兼容"配置。

## 8\. 性能

TLS 开销主要来自握手：

  - 启用 **HTTP/2 / HTTP/3**、TLS 1.3（1-RTT）、会话恢复；
  - 优先 ECDSA 证书（P-256）比 RSA 2048 签名更快；
  - 离用户近的 TLS 终止点（CDN）；
  - 保持连接复用（keep-alive）；
  - 现代 CPU 加密开销可忽略（AES-NI）。

## 常见问题

1.  **浏览器提示"不安全"**：证书过期 / 域名不匹配 / 链不完整 / 混合内容；
2.  **`ERR_TOO_MANY_REDIRECTS`**：前端 CDN 用 HTTP 回源而后端强制跳 HTTPS；用
    `X-Forwarded-Proto` 判断；
3.  **续期失败**：80 端口被占用 / WAF 拦截 `/.well-known/acme-challenge/` / DNS
    凭据过期；
4.  **证书更新后客户端仍报错**：未 reload；LB 多节点不同步；
5.  **旧设备访问失败**：根证书过期（见证书链一文）、不支持 TLS 1.2。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「6
网络安全与加密」章节。

## 相关文章

  - [TLS
    握手过程](https://junxnone.github.io/xwiki/#/0643_Network_TLS_Handshake)
  - [数字证书与
    PKI](https://junxnone.github.io/xwiki/#/0641_Network_Certificate_PKI)
  - [反向代理
    Nginx](https://junxnone.github.io/xwiki/#/0676_Network_Nginx_Reverse_Proxy)

## Reference

  - [Mozilla SSL Configuration
    Generator](https://ssl-config.mozilla.org/)
  - [Let's Encrypt - Getting
    Started](https://letsencrypt.org/getting-started/)
  - [RFC 6797 - HSTS](https://www.rfc-editor.org/rfc/rfc6797)
  - [OWASP TLS Cheat
    Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html)

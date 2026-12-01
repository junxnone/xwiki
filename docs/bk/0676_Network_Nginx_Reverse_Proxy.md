-----

| Title     | Network Nginx Reverse Proxy                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:46:58Z`                               |
| Updated @ | `2026-12-01T14:46:58Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/676) |

-----

# 反向代理 Nginx

**反向代理**（reverse
proxy）位于服务器前面，代表服务器接收客户端请求，再转发给后端，客户端只看到代理而不知道后端。与**正向代理**（代表客户端访问外部）相反。**Nginx**
是最常用的反向代理 / Web 服务器 / 负载均衡器，采用事件驱动（见 [Reactor 与
Proactor](https://junxnone.github.io/xwiki/#/0669_Network_Reactor_Proactor)），资源占用低、并发高。

## 反向代理能做什么

  - **统一入口与路由**：按域名 / 路径把请求分发到不同后端服务（微服务网关）；
  - **TLS 终结**：在代理处加解密，后端用 HTTP，见 [HTTPS
    与证书部署](https://junxnone.github.io/xwiki/#/0645_Network_HTTPS_Deploy)；
  - **负载均衡**：多后端轮询 / 最少连接 / 哈希，健康检查与故障摘除；
  - **缓存与压缩**：缓存静态与可缓存响应、gzip / brotli；
  - **安全隔离**：隐藏后端，限流、访问控制、WAF；
  - **协议转换**：HTTP/2、HTTP/3 对外，HTTP/1.1 对内；WebSocket、gRPC 代理；
  - **静态资源托管**。

<!-- end list -->

``` mermaid
flowchart LR
    U[客户端] -- "HTTPS example.com" --> N["Nginx<br/>TLS 终结 路由 缓存 限流"]
    N -- "/api/" --> A1[应用服务器 1]
    N -- "/api/" --> A2[应用服务器 2]
    N -- "/static/" --> S[静态资源 / 对象存储]
    N -- "/ws/" --> W[WebSocket 服务]
```

图中：客户端只和 Nginx 通信；Nginx 根据路径把请求分发到不同的后端组，`/api/` 在两个实例间负载均衡。

## 最小反向代理配置

``` nginx
# /etc/nginx/conf.d/app.conf
upstream app_backend {
    least_conn;                                   # 负载均衡策略：默认轮询；least_conn 最少连接；ip_hash 按客户端 IP；hash $request_uri consistent
    server 10.0.1.11:8080 max_fails=3 fail_timeout=10s;
    server 10.0.1.12:8080 max_fails=3 fail_timeout=10s;
    server 10.0.1.13:8080 backup;                 # 备用
    keepalive 64;                                 # 到后端的长连接池
}

server {
    listen 443 ssl;
    http2 on;
    server_name example.com;
    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    client_max_body_size 20m;

    location /api/ {
        proxy_pass http://app_backend;            # 注意 proxy_pass 末尾有无 "/" 与 URI 改写的关系
        proxy_http_version 1.1;
        proxy_set_header Connection "";           # 与 upstream keepalive 配合
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 3s;
        proxy_send_timeout    30s;
        proxy_read_timeout    30s;
        proxy_next_upstream error timeout http_502 http_503;     # 失败时换下一个后端（只对幂等请求安全）
    }

    location /static/ { root /var/www; expires 30d; add_header Cache-Control "public, immutable"; }
}
```

``` bash
sudo nginx -t                         # 检查配置语法
sudo systemctl reload nginx           # 平滑重载（不中断连接）
sudo tail -f /var/log/nginx/error.log /var/log/nginx/access.log
curl -sI https://example.com/api/ -H 'Host: example.com'
nginx -T | less                       # 打印生效的完整配置
```

## 关键细节

### proxy\_pass 的 URI 规则

``` nginx
location /api/ { proxy_pass http://backend; }          # 请求 /api/users → 后端收到 /api/users（原样）
location /api/ { proxy_pass http://backend/; }         # 请求 /api/users → 后端收到 /users（去掉匹配的前缀）
location /api/ { proxy_pass http://backend/v2/; }      # 请求 /api/users → 后端收到 /v2/users
```

末尾的 `/` 差异是最常见的路由错误来源。

### 传递真实客户端信息

后端看到的源地址是 Nginx，需通过头部传递：

  - `X-Forwarded-For`：客户端 IP 链（`$proxy_add_x_forwarded_for` 会追加）；
  - `X-Forwarded-Proto`：原始协议（后端据此判断 HTTPS，避免重定向循环和 Cookie `Secure` 问题，见
    [Cookie 与
    Session](https://junxnone.github.io/xwiki/#/0625_Network_Cookie_Session)）；
  - `Host`：保持原始域名；
  - 更标准的 `Forwarded` 头；或使用 **PROXY protocol**（`listen 443
    proxy_protocol;`）在 TCP 层传递客户端地址（HAProxy / 云 LB → Nginx）；
  - 后端必须**只信任来自代理的这些头**，否则客户端可伪造 IP。

### WebSocket、SSE 与长连接

``` nginx
location /ws/ {
    proxy_pass http://ws_backend;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_read_timeout 3600s;
}
location /stream {                         # SSE
    proxy_pass http://backend;
    proxy_buffering off;                   # 关闭缓冲，事件实时到达
    proxy_cache off;
    proxy_read_timeout 1h;
}
```

见 [WebSocket](https://junxnone.github.io/xwiki/#/0629_Network_WebSocket)
与 [Server-Sent
Events](https://junxnone.github.io/xwiki/#/0630_Network_SSE)。**gRPC**：`grpc_pass
grpc://backend;`，需要 `http2`。

### 缓存与限流

``` nginx
proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=api_cache:50m max_size=2g inactive=10m;
location /public-api/ {
    proxy_cache api_cache;
    proxy_cache_valid 200 301 5m;
    proxy_cache_use_stale error timeout updating http_502 http_503;     # 后端故障时返回旧缓存
    proxy_cache_lock on;                                               # 缓存击穿：只让一个请求回源
    add_header X-Cache-Status $upstream_cache_status;                  # HIT / MISS / STALE
    proxy_pass http://app_backend;
}
limit_req_zone  $binary_remote_addr zone=perip:10m rate=10r/s;
limit_conn_zone $binary_remote_addr zone=connperip:10m;
location /login { limit_req zone=perip burst=20 nodelay; limit_conn connperip 20; proxy_pass http://app_backend; }
```

### 健康检查与高可用

开源 Nginx 只有**被动健康检查**（`max_fails`/`fail_timeout`）；主动检查需要 Nginx Plus
或第三方模块（`nginx_upstream_check_module`）、或使用 HAProxy /
Envoy。Nginx 本身是单点，可配合 **keepalived（VRRP 浮动 IP）**、云 LB、DNS 多记录，见 [LVS
Nginx
HAProxy](https://junxnone.github.io/xwiki/#/0702_Network_LVS_Nginx_HAProxy)。

## 性能与调优

``` nginx
worker_processes auto;                     # 每核一个 worker
worker_rlimit_nofile 100000;
events { worker_connections 16384; use epoll; multi_accept on; }
http {
    sendfile on; tcp_nopush on; tcp_nodelay on;
    keepalive_timeout 65; keepalive_requests 1000;
    gzip on; gzip_types text/css application/javascript application/json;
    server_tokens off;                      # 不暴露版本
}
```

最大并发约为 `worker_processes × worker_connections`，而作为反向代理每个请求占 **2
个连接**（客户端侧 + 后端侧）。同时调整系统层面的 `somaxconn`、`ulimit -n`、端口范围，见
[连接队列 backlog](https://junxnone.github.io/xwiki/#/0671_Network_Backlog)。

## 常见问题

1.  **502 Bad Gateway**：后端未启动 / 地址错 / 后端关闭了连接；看 `error.log` 的 `connect()
    failed` 或 `upstream prematurely closed connection`；
2.  **504 Gateway Timeout**：后端处理慢，调 `proxy_read_timeout` 或优化后端；
3.  **413 Request Entity Too Large**：`client_max_body_size`；
4.  **后端拿到的 IP 全是代理 IP**：没传 `X-Forwarded-For` 或后端未配置信任代理；
5.  **重定向到 http / 错误端口**：没传 `X-Forwarded-Proto`、`Host`；或后端用内部地址生成 URL（需
    `proxy_redirect`）；
6.  **WebSocket 失败**：缺 `Upgrade` 头 / 超时过短；
7.  **DNS 缓存**：`proxy_pass http://name` 在启动时解析一次，后端 IP 变化需 `resolver` +
    变量形式或 upstream `resolve`。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「9
代理与隧道」章节。

## 相关文章

  - [代理
    Proxy](https://junxnone.github.io/linux/#/0080_Tools_Networks_Proxy)
  - [4 层与 7
    层负载均衡](https://junxnone.github.io/xwiki/#/0701_Network_L4_L7_LB)
  - [LVS Nginx
    HAProxy](https://junxnone.github.io/xwiki/#/0702_Network_LVS_Nginx_HAProxy)
  - [缓存与 CDN](https://junxnone.github.io/xwiki/#/0626_Network_Cache_CDN)

## Reference

  - [Nginx Documentation -
    ngx\_http\_proxy\_module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)
  - [Nginx Admin Guide - Reverse
    Proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
  - [PROXY protocol
    specification](https://www.haproxy.org/download/1.8/doc/proxy-protocol.txt)

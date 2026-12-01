-----

| Title     | Network REST API                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:19:19Z`                               |
| Updated @ | `2026-12-01T14:19:19Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/627) |

-----

# REST 与 API 设计

**REST**（Representational State Transfer）是一种基于 HTTP 的 API
设计风格：把一切看作**资源**，用 URL 标识资源，用 HTTP
方法表示操作，用状态码表示结果。设计良好的 REST API 可预测、易缓存、易理解。

## 核心原则

  - **资源导向**：URL 是名词，不是动词；
  - **统一接口**：用标准方法（GET/POST/PUT/PATCH/DELETE）操作资源；
  - **无状态**：每个请求包含所需全部信息，服务器不依赖会话上下文（便于水平扩展）；
  - **表示（Representation）**：同一资源可有 JSON、XML 等不同表示，用 `Content-Type` /
    `Accept` 协商；
  - **可缓存**、**分层系统**；
  - （严格的 REST 还要求超媒体 HATEOAS，实际多数"REST API"只做到前几点，更准确地叫"HTTP JSON API"。）

## URL 设计

``` text
GET    /users              获取用户列表
POST   /users              创建用户
GET    /users/42           获取用户 42
PUT    /users/42           整体替换用户 42
PATCH  /users/42           部分更新用户 42
DELETE /users/42           删除用户 42
GET    /users/42/orders    用户 42 的订单（子资源）
```

规则：

  - 用**复数名词**，小写，用连字符（`/order-items`）；
  - 层级表达从属关系，但不要超过两三层；
  - **不在 URL 里放动词**（`/getUser`、`/deleteUser` 不好）。对确实不是 CRUD
    的动作，可建模为资源（`POST /orders/42/cancellation`）或
    `POST /orders/42:cancel`；
  - 过滤、排序、分页放在查询参数：`/users?role=admin&sort=-created_at&page=2&page_size=20`。

## 方法与状态码的正确使用

| 操作   | 方法     | 成功响应                                  |
| ---- | ------ | ------------------------------------- |
| 查询   | GET    | 200 + 正文                              |
| 创建   | POST   | **201** + `Location: /users/43` + 新资源 |
| 整体更新 | PUT    | 200 / 204                             |
| 部分更新 | PATCH  | 200 / 204                             |
| 删除   | DELETE | 204                                   |
| 异步任务 | POST   | **202** + 任务状态 URL                    |

表中三列：操作、方法、成功响应。错误响应用合适的 4xx / 5xx，见 [HTTP 方法 状态码
报头](https://junxnone.github.io/xwiki/#/0624_Network_HTTP_Methods_Status)：参数错
400、未认证 401、无权限 403、不存在 404、冲突 409、校验失败 422、限流 429。

## 统一的错误格式

不要只返回 200 + `{ "success": false }`，也不要只回一个文本。使用标准的
`application/problem+json`（RFC 9457）：

``` json
{
  "type": "https://api.example.com/errors/validation",
  "title": "Validation failed",
  "status": 422,
  "detail": "email 格式不正确",
  "errors": [{ "field": "email", "message": "invalid format" }],
  "request_id": "b3c9..."
}
```

`request_id` 便于把客户端报错与服务端日志关联起来。

## 分页、过滤、排序

| 方式         | 例子                                             | 特点                       |
| ---------- | ---------------------------------------------- | ------------------------ |
| 偏移分页       | `?page=3&page_size=20` / `?offset=40&limit=20` | 简单，深翻页慢，数据变动时可能重复或漏项     |
| **游标分页**   | `?cursor=eyJpZCI6...&limit=20`                 | 稳定、高效，适合大数据 / 实时流，不能随机跳页 |
| 时间 / ID 范围 | `?since_id=100`                                | 增量同步                     |

表中三列：方式、例子、特点。响应里返回总数（可选）和下一页链接（`Link: <...>; rel="next"` 或
`next_cursor`）。

## 版本管理

  - **URL 路径**：`/v1/users`——直观、易缓存、最常用；
  - **请求头**：`Accept: application/vnd.example.v2+json`；
  - 兼容性规则：**新增字段、新增端点属于兼容变更**；删除/改名/改类型要升大版本；
  - 废弃时用 `Deprecation`、`Sunset` 头并留足迁移期。

## 幂等与安全重试

  - GET/PUT/DELETE 天然幂等；
  - POST 创建订单这类操作网络超时重试可能产生重复，使用 **幂等键**：客户端生成 `Idempotency-Key:
    <uuid>`，服务端对相同键只执行一次并返回首次结果；
  - 乐观并发控制：`ETag` + `If-Match`，更新时发现版本变化返回 `412 Precondition Failed`。

## 认证与安全

  - **认证**：OAuth 2.0 / OIDC（`Authorization: Bearer`）、API Key（放头里，不放
    URL）；
  - **传输**：全站 HTTPS；
  - **授权**：对象级（BOLA）校验——每次访问资源都要验证调用者是否有权限访问**该 ID**，这是最常见的 API 漏洞；
  - **限流**：`429` + `Retry-After`，返回 `X-RateLimit-*`；
  - **输入校验**：类型、长度、枚举，防注入；不要把内部错误细节暴露给客户端；
  - **CORS**：见
    [CORS](https://junxnone.github.io/xwiki/#/0628_Network_CORS)；
  - 返回最小必要字段，避免批量赋值（Mass Assignment）。

## 文档与工具

  - **OpenAPI（Swagger）** 描述 API，可自动生成文档、客户端 SDK、服务端桩、测试；
  - 工具：Swagger UI / Redoc、Postman、Insomnia、`curl`、`httpie`、`Hurl`；
  - 契约测试保证前后端一致。

<!-- end list -->

``` bash
curl -s -X POST https://api.example.com/v1/users \
  -H 'Authorization: Bearer $TOKEN' -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: 7c2e-...' -d '{"name":"alice","email":"a@example.com"}' -i
```

## REST 与其他风格

| 风格                   | 特点                | 适用                                                                                       |
| -------------------- | ----------------- | ---------------------------------------------------------------------------------------- |
| REST（JSON over HTTP） | 简单、通用、缓存友好        | 对外公开 API、Web                                                                             |
| GraphQL              | 客户端按需查询字段，单端点     | 复杂前端、聚合多源                                                                                |
| gRPC                 | 二进制、强类型、流式，HTTP/2 | 微服务内部，见 [gRPC 与 Protobuf](https://junxnone.github.io/xwiki/#/0631_Network_gRPC_Protobuf) |
| WebSocket / SSE      | 服务端主动推送           | 实时，见 [WebSocket](https://junxnone.github.io/xwiki/#/0629_Network_WebSocket)              |

表中三列：风格、特点、适用。

## 常见问题

1.  **PUT 与 PATCH 混淆**：PUT 是整体替换，缺字段会被清空；
2.  **所有请求都用 POST**：失去缓存与幂等语义；
3.  **返回结构不一致**：同类接口用统一的信封或直接资源，错误格式统一；
4.  **字段命名**：统一用 snake\_case 或 camelCase，时间用 ISO
    8601（UTC，`2026-12-01T10:00:00Z`）；
5.  **大响应**：分页、字段筛选（`?fields=id,name`）、压缩。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「5
应用层协议」章节。

## 相关文章

  - [HTTP 方法 状态码
    报头](https://junxnone.github.io/xwiki/#/0624_Network_HTTP_Methods_Status)
  - [序列化 JSON
    Protobuf](https://junxnone.github.io/xwiki/#/0692_Network_Serialization)
  - [HTTP
    客户端库](https://junxnone.github.io/xwiki/#/0691_Network_HTTP_Client)

## Reference

  - [Roy Fielding - Architectural Styles and the Design of Network-based
    Software
    Architectures](https://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm)
  - [RFC 9457 - Problem Details for HTTP
    APIs](https://www.rfc-editor.org/rfc/rfc9457)
  - [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
  - [OWASP API Security Top 10](https://owasp.org/API-Security/)

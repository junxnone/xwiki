-----

| Title     | Tools Github Webhooks                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:52:16Z`                               |
| Updated @ | `2026-12-15T10:02:11Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/856) |

-----

# Webhooks

Webhook 让 GitHub 在**事件发生时主动通知**你的服务（HTTP POST），而不是你不停地轮询 API。典型用途：触发外部
CI、通知聊天群、同步数据、驱动机器人。

## 工作流程

    GitHub 仓库事件（push / PR / issue ...）
            │  HTTP POST + JSON
            ▼
    你的服务 (Payload URL) ──> 验证签名 ──> 处理 ──> 返回 2xx

## 创建

仓库或组织的 `Settings → Webhooks → Add webhook`，需要填写：

| 项                | 说明                                           |
| ---------------- | -------------------------------------------- |
| Payload URL      | 接收请求的公网 HTTPS 地址                             |
| Content type     | 推荐 `application/json`                        |
| Secret           | 用于签名校验的共享密钥（务必设置）                            |
| 事件               | 选择要订阅的事件，如 push、pull\_request、issues、release |
| SSL verification | 保持开启                                         |

也可以通过 API 创建，或使用 [GitHub App](0857_Tools_Github_Apps.md)
订阅事件（推荐用于规模化场景）。

## 请求头与载荷

关键请求头：

| Header                | 含义                             |
| --------------------- | ------------------------------ |
| `X-GitHub-Event`      | 事件类型，如 `push`                  |
| `X-GitHub-Delivery`   | 本次投递的唯一 ID                     |
| `X-Hub-Signature-256` | `sha256=` + 载荷的 HMAC-SHA256 签名 |

载荷是事件的 JSON，例如 `push` 包含
`ref`、`before`、`after`、`commits`、`repository`、`pusher`。

## 验证签名（必做）

任何人都能向你的 URL 发请求，必须验证请求确实来自 GitHub：

``` python
import hmac, hashlib

def verify(secret: bytes, body: bytes, header: str) -> bool:
    expected = "sha256=" + hmac.new(secret, body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, header)
```

要点：

  - 使用**原始请求体**字节计算，不要先解析再序列化。
  - 使用常量时间比较（`compare_digest`），避免时序攻击。
  - Secret 存放在环境变量或密钥管理里，见 [清理泄露的密钥](0840_Tools_Git_LeakedSecrets.md)。

## 处理建议

  - **快速返回**：GitHub 要求在 10 秒内响应，耗时的工作放入队列异步处理。
  - **幂等**：同一个事件可能重复投递（重试），用 `X-GitHub-Delivery` 去重。
  - **只订阅需要的事件**，减少无用流量。
  - 分支过滤：`push` 事件对所有分支触发，在代码里判断 `ref`。

## 调试

  - `Settings → Webhooks → Recent Deliveries`
    可以查看每次投递的请求、响应，并**一键重新投递**。
  - 本地开发使用隧道工具把公网地址转发到本机：ngrok、cloudflared、smee.io。
  - 先用 `ping` 事件（创建 webhook 后自动发送）确认连通。

<!-- end list -->

``` bash
gh api repos/org/repo/hooks                 # 列出 webhook
gh api repos/org/repo/hooks/123/pings -X POST
```

## Webhook 与 Actions

|      | Webhook         | GitHub Actions                                              |
| ---- | --------------- | ----------------------------------------------------------- |
| 运行位置 | 你自己的服务          | GitHub 托管 / 自托管 Runner                                      |
| 适合   | 对接外部系统、复杂的服务端逻辑 | 仓库内的 CI/CD 与自动化                                             |
| 触发   | 事件推送            | `on:` 事件，见 [触发条件与事件](0869_Tools_Github_actions_Triggers.md) |

Actions 的 `repository_dispatch` 可以让外部系统反过来触发工作流。

## 失败与重试

GitHub 不会自动重试失败的投递，需要在界面或 API 中手动重新投递；可靠的集成应当配合定期对账（用 [REST
API](0855_Tools_Github_API.md) 补齐漏掉的事件）。

## Reference

  - [GitHub Docs - Webhooks](https://docs.github.com/en/webhooks)
  - [GitHub Docs - Validating webhook
    deliveries](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries)

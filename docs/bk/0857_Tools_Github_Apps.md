-----

| Title     | Tools Github Apps                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:52:18Z`                               |
| Updated @ | `2026-12-15T10:02:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/857) |

-----

# GitHub Apps 与 OAuth

需要让程序代表用户或自身访问 GitHub 时，有三种主要方式：**Personal Access Token**、**OAuth
App**、**GitHub App**。选对类型决定了安全性和可维护性。

## 三者对比

|         | Personal Access Token | OAuth App              | GitHub App          |
| ------- | --------------------- | ---------------------- | ------------------- |
| 代表谁     | 令牌所有者                 | 授权的用户                  | 应用自身或安装它的用户         |
| 权限粒度    | scope（经典）/ 仓库级（细粒度）   | 粗粒度 scope，授权后可访问用户全部仓库 | **细粒度权限，只访问被安装的仓库** |
| 令牌有效期   | 可长期                   | 长期，除非撤销                | 安装令牌 **1 小时**，自动过期  |
| 绑定人员    | 绑定个人账号，人走即失效          | 绑定用户授权                 | 独立于个人，安装在组织         |
| 速率限制    | 5000/小时               | 5000/小时                | 随安装规模扩大             |
| Webhook | 无内置                   | 无                      | **内置**，订阅事件         |
| 推荐      | 个人脚本                  | “使用 GitHub 登录”         | 机器人、集成、CI 服务        |

GitHub 官方推荐新集成**优先使用 GitHub App**。

## GitHub App

### 创建

`Settings → Developer settings → GitHub Apps → New GitHub App`：

  - 设置名称、主页 URL。
  - 选择**权限**（如 Contents: read、Issues: write、Pull requests: write），只给必要的。
  - 订阅事件（如 `pull_request`、`issues`），并配置 Webhook URL，见
    [Webhooks](0856_Tools_Github_Webhooks.md)。
  - 生成**私钥**（`.pem`），妥善保管。

### 认证流程

    1. 使用私钥签发 JWT（10 分钟有效），以“App 身份”认证
    2. 用 JWT 调用 /app/installations/{id}/access_tokens
    3. 得到安装令牌（installation token，1 小时有效）
    4. 用安装令牌调用 API，权限限于该安装的仓库

``` bash
# 使用 gh 与官方 action 生成安装令牌（在 Actions 中）
- uses: actions/create-github-app-token@v1
  id: app
  with:
    app-id: ${{ vars.APP_ID }}
    private-key: ${{ secrets.APP_PRIVATE_KEY }}
- run: gh issue list
  env: { GH_TOKEN: "${{ steps.app.outputs.token }}" }
```

### 常见用途

  - 机器人：自动评论、打标签、合并 PR。
  - 解决 `GITHUB_TOKEN` 的限制：用 `GITHUB_TOKEN` 推送触发的事件**不会再触发其他工作流**，用 App
    令牌可以。
  - 跨仓库操作：`GITHUB_TOKEN` 只限于当前仓库。

## OAuth App

适合让**用户用 GitHub 账号登录**你的网站，并代表用户调用 API。

授权码流程：

    用户 ──> 跳转 github.com/login/oauth/authorize?client_id=...&scope=...
    GitHub ──> 用户同意，回调你的 redirect_uri?code=xxx
    你的服务端 ──> POST /login/oauth/access_token (client_id, client_secret, code)
    GitHub ──> 返回 access_token

无浏览器的设备（CLI）可以使用 **Device Flow**，`gh auth login` 就是这样工作的。

注意：

  - `client_secret` 只能放在服务端。
  - 使用 `state` 参数防止 CSRF。
  - 只申请需要的 scope。

> GitHub App 也可以代表用户授权（User access token），并同样支持 OAuth 流程，通常比 OAuth App
> 更安全。

## 安全建议

  - 私钥、client secret 放入密钥管理，不要提交到仓库，见
    [提交前检查](0827_Tools_Git_PreCommitChecks.md)。
  - 申请最小权限，定期检查已授权的应用。
  - 令牌过期时间尽量短，优先使用自动过期的安装令牌。
  - 个人访问令牌的权限管理见 [仓库权限与团队](0854_Tools_Github_Permissions.md)。

## Reference

  - [GitHub Docs - About creating GitHub
    Apps](https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/about-creating-github-apps)
  - [GitHub Docs - Differences between GitHub Apps and OAuth
    apps](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/differences-between-github-apps-and-oauth-apps)

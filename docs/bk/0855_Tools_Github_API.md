-----

| Title     | Tools Github API                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:52:15Z`                               |
| Updated @ | `2026-12-15T10:02:09Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/855) |

-----

# GitHub REST API 与 GraphQL

GitHub 提供两套 API：**REST API**（资源导向，简单直观）和 **GraphQL
API**（按需取数，一次请求获取关联数据）。自动化、机器人、数据分析大多依赖它们。命令行包装见
[gh CLI](0478_Tools_Github_CLI.md)。

## 认证

``` bash
curl -H "Authorization: Bearer $GITHUB_TOKEN" \
     -H "Accept: application/vnd.github+json" \
     -H "X-GitHub-Api-Version: 2022-11-28" \
     https://api.github.com/user
```

令牌类型见 [Personal Access Token](0307_Tools_Github_Token.md)；Actions
里使用自动提供的 `GITHUB_TOKEN`；机器人推荐 [GitHub
App](0857_Tools_Github_Apps.md)。未认证请求的速率限制很低（每小时 60 次），认证后为 5000 次/小时。

## REST API

资源以 URL 表示，HTTP 方法表示动作：

| 操作         | 请求                                            |
| ---------- | --------------------------------------------- |
| 获取仓库       | `GET /repos/{owner}/{repo}`                   |
| 列出 Issue   | `GET /repos/{owner}/{repo}/issues?state=open` |
| 创建 Issue   | `POST /repos/{owner}/{repo}/issues`           |
| 编辑 Issue   | `PATCH /repos/{owner}/{repo}/issues/{number}` |
| 列出提交       | `GET /repos/{owner}/{repo}/commits`           |
| 读取文件       | `GET /repos/{owner}/{repo}/contents/{path}`   |
| 创建 Release | `POST /repos/{owner}/{repo}/releases`         |

``` bash
curl -X POST -H "Authorization: Bearer $TOKEN" \
  https://api.github.com/repos/org/repo/issues \
  -d '{"title":"Bug","body":"details","labels":["bug"]}'
```

### 分页

列表接口默认每页 30 条，用 `per_page`（最大 100）与 `page` 控制，响应头 `Link` 给出下一页地址：

``` bash
gh api --paginate repos/org/repo/issues -q '.[].title'
```

### 条件请求与限流

  - 响应头 `X-RateLimit-Remaining`、`X-RateLimit-Reset` 显示剩余额度。
  - 带 `If-None-Match`（ETag）的请求，未变化时返回 304，**不消耗额度**。
  - 触发二级限流（短时间大量写操作）会返回 403 或 429，需要退避重试。

## GraphQL API

只有一个端点 `POST https://api.github.com/graphql`，请求体里写查询，**只返回你要的字段**：

``` graphql
query {
  repository(owner: "cli", name: "cli") {
    stargazerCount
    issues(first: 5, states: OPEN, orderBy: {field: CREATED_AT, direction: DESC}) {
      nodes { number title author { login } labels(first: 3) { nodes { name } } }
    }
  }
}
```

``` bash
gh api graphql -f query='query { viewer { login } }'
```

### REST 与 GraphQL 的取舍

|           | REST      | GraphQL                                |
| --------- | --------- | -------------------------------------- |
| 学习成本      | 低         | 较高                                     |
| 一次取多类关联数据 | 需要多次请求    | **一次请求**                               |
| 过度取数      | 返回固定字段，较多 | 只取需要的字段                                |
| 限流        | 按请求数      | 按查询复杂度计分（节点数）                          |
| 覆盖范围      | 最完整       | Projects v2、Discussions 等新功能只有 GraphQL |
| 写入        | 直观        | 使用 mutation                            |

建议：简单任务用 REST，需要组合多层数据或使用 Projects v2 时用 GraphQL。

## 常用工具与库

  - **gh CLI**：`gh api` 直接调用并处理认证、分页。
  - **Octokit**：官方 SDK（JavaScript、.NET 等），社区库如 PyGithub、go-github。
  - **GraphiQL /
    Explorer**：`https://docs.github.com/en/graphql/overview/explorer`
    在线试查询。

## Webhook 与 API

API 是主动拉取，Webhook 是事件推送，两者配合使用，见
[Webhooks](0856_Tools_Github_Webhooks.md)。

## Reference

  - [GitHub REST API](https://docs.github.com/en/rest)
  - [GitHub GraphQL API](https://docs.github.com/en/graphql)

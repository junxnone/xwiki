-----

| Title     | Tools Github actions Secrets                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:58:45Z`                               |
| Updated @ | `2026-12-15T10:02:39Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/871) |

-----

# Secrets 与环境

CI/CD 需要使用令牌、密码、云凭据等敏感信息。GitHub Actions 通过 **Secrets** 安全存储它们，并通过
**Environments（环境）** 为生产部署添加审批与隔离。

## Secrets 与 Variables

|    | Secrets               | Variables          |
| -- | --------------------- | ------------------ |
| 内容 | 敏感信息                  | 非敏感配置              |
| 存储 | 加密，创建后**无法再查看**，只能覆盖  | 明文，可查看             |
| 日志 | 自动脱敏（显示为 `***`）       | 不脱敏                |
| 引用 | `${{ secrets.NAME }}` | `${{ vars.NAME }}` |

## 作用域（由宽到窄）

| 层级 | 设置位置                                              | 适用                |
| -- | ------------------------------------------------- | ----------------- |
| 组织 | Organization → Settings → Secrets                 | 多个仓库共享，可选择授权给哪些仓库 |
| 仓库 | Repo → Settings → Secrets and variables → Actions | 当前仓库              |
| 环境 | Repo → Settings → Environments                    | 仅该环境的作业可用，并可带保护规则 |

同名时：**环境 \> 仓库 \> 组织**。

命令行设置：

``` bash
gh secret set API_TOKEN --body "xxxx"
gh secret set DEPLOY_KEY < ~/.ssh/deploy_key
gh secret set DB_PASS --env production
gh secret list
gh variable set REGION --body "ap-east-1"
```

## 在工作流中使用

``` yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - run: ./deploy.sh
        env:
          API_TOKEN: ${{ secrets.API_TOKEN }}
          REGION: ${{ vars.REGION }}
```

建议**通过环境变量传给脚本**，而不要把 `${{ secrets.X }}` 直接内插到命令字符串里，避免 shell 注入或意外泄露。

## Environments 环境

在环境上可以配置：

| 保护规则                            | 作用                     |
| ------------------------------- | ---------------------- |
| Required reviewers              | 部署到该环境前需指定的人批准（最多 6 人） |
| Wait timer                      | 延迟一段时间后才部署             |
| Deployment branches             | 只允许特定分支/标签部署到该环境       |
| Environment secrets / variables | 只对该环境可见                |

典型流程：

    push main ─> deploy-staging（自动） ─> deploy-production（等待审批 ─> 部署）

``` yaml
jobs:
  staging:
    environment: staging
    ...
  production:
    needs: staging
    environment:
      name: production
      url: https://example.com
    ...
```

## 安全要点

  - **来自 fork 的 PR 拿不到 Secrets**（`pull_request` 事件下），防止恶意 PR
    窃取。`pull_request_target` 会提供 Secrets，**绝不要检出并运行 PR 的代码**。
  - 不要打印 Secrets。即使有自动脱敏，经过编码（base64、拆分）后会绕过。
  - 使用**最小权限**的令牌，设置过期时间；定期轮换。
  - 设置 `GITHUB_TOKEN` 的默认权限为只读，并在需要的 job 里显式提权：

<!-- end list -->

``` yaml
permissions:
  contents: read
  pull-requests: write
```

  - 优先使用 **OIDC** 向云厂商换取短期凭据，而不是长期保存云访问密钥：

<!-- end list -->

``` yaml
permissions:
  id-token: write
  contents: read
steps:
  - uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: arn:aws:iam::123456789012:role/deploy
      aws-region: ap-east-1
```

  - Secrets 单个最大 48KB。更大的内容（证书、密钥文件）用 gpg 加密后提交，再用 Secret 保存口令。

## 多行与文件类 Secret

``` yaml
- run: |
    echo "${{ secrets.SSH_PRIVATE_KEY }}" > key
    chmod 600 key
```

私钥这类多行内容直接设置到 Secret 即可，保留换行。

## 泄露后

一旦 Secret 在日志、PR 或提交中出现，必须立即**轮换**，见
[清理泄露的密钥](0840_Tools_Git_LeakedSecrets.md)。提交前的防护见
[提交前检查](0827_Tools_Git_PreCommitChecks.md)。

相关：[仓库权限与团队](0854_Tools_Github_Permissions.md)、[自托管
Runner](0487_Tools_Github_actions_SelfHosted.md)（自托管 Runner 上的 Secrets
风险更高）。

## Reference

  - [GitHub Docs - Using secrets in GitHub
    Actions](https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions)
  - [GitHub Docs - Security hardening for GitHub
    Actions](https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions)
  - [GitHub Docs - Using environments for
    deployment](https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment)

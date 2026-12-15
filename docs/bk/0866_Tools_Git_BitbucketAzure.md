-----

| Title     | Tools Git BitbucketAzure                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:54:27Z`                               |
| Updated @ | `2026-12-15T10:02:30Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/866) |

-----

# Bitbucket 与 Azure DevOps

除了 GitHub、GitLab，企业里还常见 **Bitbucket**（Atlassian）和 **Azure
DevOps**（Microsoft）。它们与各自公司的其他产品深度集成，适合已经使用这些生态的团队。

## Bitbucket

Bitbucket 有云版（Bitbucket Cloud）与自托管版（Bitbucket Data Center）。

### 特点

  - 与 **Jira**、**Confluence**、Trello 深度集成：提交信息里写 Jira 编号即可自动关联工单。
  - 提供 **Pull Request**、分支权限、默认评审者、合并检查。
  - **Bitbucket Pipelines**：基于 YAML 的内置 CI/CD。

<!-- end list -->

``` yaml
# bitbucket-pipelines.yml
image: node:20
pipelines:
  default:
    - step:
        name: Build and test
        caches: [node]
        script:
          - npm ci
          - npm test
  branches:
    main:
      - step:
          name: Deploy
          deployment: production
          script:
            - ./deploy.sh
```

  - 自 2020 年起**不再支持 Mercurial**，只支持 Git。

### 与 Jira 联动

分支名或提交信息包含工单号：

``` bash
git switch -c feature/PROJ-123-export
git commit -m "PROJ-123 Add CSV export"
```

Jira 工单页面可以直接看到相关分支、提交与 PR，并支持按流程自动流转状态。

## Azure DevOps

Azure DevOps 是一整套服务，Git 仓库只是其中之一：

| 服务               | 作用                                           |
| ---------------- | -------------------------------------------- |
| Azure Repos      | Git 仓库（也支持 TFVC）                             |
| Azure Pipelines  | CI/CD，支持 Linux / Windows / macOS，YAML 或可视化编辑 |
| Azure Boards     | 工作项、看板、Sprint                                |
| Azure Test Plans | 手工与探索性测试管理                                   |
| Azure Artifacts  | 包管理（NuGet、npm、Maven、PyPI）                    |

### 仓库与评审

  - 分支策略（Branch policies）：要求评审人数、关联工作项、构建通过、评论已解决。
  - Pull Request 与 GitHub 类似，并可设置自动评审者。
  - URL 形式：`https://dev.azure.com/{org}/{project}/_git/{repo}`。

### Azure Pipelines

``` yaml
# azure-pipelines.yml
trigger: [main]
pool:
  vmImage: ubuntu-latest
steps:
  - checkout: self
    fetchDepth: 1
  - script: |
      npm ci
      npm test
    displayName: Build and test
```

与 GitHub Actions 的概念对应：

| Azure Pipelines    | GitHub Actions      |
| ------------------ | ------------------- |
| pipeline           | workflow            |
| stage / job / step | — / job / step      |
| task               | action              |
| service connection | secrets / OIDC      |
| variable group     | secrets / variables |

语法对比可参考 [workflow 语法](0483_Tools_Github_actions_Syntax.md)。

### 认证

HTTPS 使用 **Personal Access Token**，或 Git Credential Manager 浏览器登录；SSH
同样支持。凭据缓存见 [凭据管理](0783_Tools_Git_Credential.md)。

## 如何选择

| 情况                          | 倾向                                                     |
| --------------------------- | ------------------------------------------------------ |
| 公司已用 Jira、Confluence        | Bitbucket                                              |
| 公司以 .NET / Azure 为主、需要端到端平台 | Azure DevOps                                           |
| 开源协作、社区生态                   | GitHub                                                 |
| 需要自托管与 DevOps 全链路           | GitLab，见 [自托管 GitLab](0863_Tools_Gitlab_SelfHosted.md) |

综合对比见 [代码托管平台对比](0868_Tools_Git_Platforms.md)。从其他平台迁入见
[迁移仓库与保留历史](0841_Tools_Git_Migrate.md)。

## Reference

  - [Bitbucket Cloud
    Documentation](https://support.atlassian.com/bitbucket-cloud/)
  - [Azure DevOps
    Documentation](https://learn.microsoft.com/en-us/azure/devops/)

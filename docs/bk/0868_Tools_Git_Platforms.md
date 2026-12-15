-----

| Title     | Tools Git Platforms                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:54:31Z`                               |
| Updated @ | `2026-12-15T10:02:34Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/868) |

-----

# 代码托管平台对比

选择代码托管平台时，要从**生态、协作模式、CI/CD、部署方式、成本与合规**几个维度权衡。没有绝对最好，只有最适合团队的。

## 主流平台概览

| 平台                  | 定位                     | 部署方式               |
| ------------------- | ---------------------- | ------------------ |
| **GitHub**          | 全球最大的开源社区与协作平台         | SaaS；企业版可自托管（GHES） |
| **GitLab**          | 一体化 DevOps 平台          | SaaS / 自托管（CE、EE）  |
| **Bitbucket**       | Atlassian 生态，与 Jira 集成 | SaaS / Data Center |
| **Azure DevOps**    | 微软全栈 ALM 平台            | SaaS / Server      |
| **Gitea / Forgejo** | 轻量自托管                  | 自托管                |
| **Gerrit**          | 以评审为核心的 Git 服务         | 自托管                |
| **Gitee 等国内平台**     | 国内访问快、合规               | SaaS / 企业私有化       |

## 功能对比

|           | GitHub            | GitLab                  | Bitbucket    | Azure DevOps | Gitea         |
| --------- | ----------------- | ----------------------- | ------------ | ------------ | ------------- |
| 评审        | Pull Request      | Merge Request           | Pull Request | Pull Request | Pull Request  |
| 内置 CI/CD  | Actions           | GitLab CI               | Pipelines    | Pipelines    | Gitea Actions |
| 包注册表      | Packages          | 有                       | 有限           | Artifacts    | 有             |
| 项目管理      | Issues、Projects   | Issues、Boards、Epics     | 配合 Jira      | Boards（强）    | Issues、看板     |
| 安全扫描      | Dependabot、CodeQL | 内置较完整（SAST、DAST 等，部分付费） | 有限           | 有            | 有限            |
| 自托管       | 企业版               | **完整的社区版**              | Data Center  | Server       | **极轻量**       |
| 开源社区生态    | **最强**            | 一般                      | 较弱           | 较弱           | 较弱            |
| 资源占用（自托管） | 高                 | 高                       | 高            | 高            | **极低**        |

## 选择建议

| 场景                         | 推荐                 |
| -------------------------- | ------------------ |
| 开源项目、需要社区贡献                | GitHub             |
| 要把代码、CI、部署、安全放在一个平台，且能自己运维 | GitLab（自托管）        |
| 公司已用 Jira / Confluence     | Bitbucket          |
| 以 .NET、Azure 云为主的企业        | Azure DevOps       |
| 小团队、个人、资源受限、内网             | Gitea / Forgejo    |
| 对每个提交都要严格评审的大型项目           | Gerrit             |
| 国内团队，访问速度与合规优先             | Gitee 或其他国内平台，或自托管 |

## 决策要点

1.  **谁会参与协作**：外部贡献者多，选择 GitHub；纯内部项目则选择余地大。
2.  **数据能否出境 / 出内网**：决定 SaaS 还是自托管。
3.  **CI/CD 的依赖**：已有的流水线语法、Runner 资源是否可复用，见 [GitHub
    Actions](0122_Tools_Github_actions.md)、[GitLab
    CI/CD](0134_Tools_Gitlab_CICD.md)。
4.  **运维能力**：自托管意味着备份、升级、安全都要自己负责。
5.  **成本**：SaaS 按席位计费，自托管则是服务器与人力成本；CI 分钟数、存储与流量需要计入，见 [监控与 CI
    成本](0876_Tools_Git_CICost.md)。
6.  **可迁移性**：Git 本身是通用的，仓库迁移容易；Issue、PR、CI 配置、Secrets 迁移难，见
    [迁移仓库与保留历史](0841_Tools_Git_Migrate.md)。

## 减少绑定的做法

  - 核心逻辑放在**脚本与 Makefile** 里，CI 配置只负责调用，不要把业务逻辑写进 YAML。
  - 使用标准的 Git 工作流，不依赖平台独有功能。
  - 定期**镜像**到第二个平台，见 [备份与镜像](0842_Tools_Git_Mirror.md)。
  - 文档与设计保存在仓库里，而不是平台的 Wiki。

## 各平台的详细说明

  - GitHub：[GitHub 概览](0259_Tools_Github.md)
  - GitLab：[GitLab](0133_Tools_Gitlab.md)、[自托管
    GitLab](0863_Tools_Gitlab_SelfHosted.md)
  - Gitea 与 Gogs：[Gitea 与 Gogs 自托管](0864_Tools_Git_Gitea.md)
  - Gerrit：[Gerrit 代码评审](0865_Tools_Git_Gerrit.md)
  - Bitbucket 与 Azure DevOps：[Bitbucket 与 Azure
    DevOps](0866_Tools_Git_BitbucketAzure.md)
  - 国内平台：[Gitee 与国内镜像](0867_Tools_Git_Gitee.md)

## Reference

  - [GitLab Docs](https://docs.gitlab.com/)
  - [GitHub Docs](https://docs.github.com/)
  - [Forgejo](https://forgejo.org/)

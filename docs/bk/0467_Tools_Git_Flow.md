-----

| Title     | Tools Git Flow                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:25:07Z`                               |
| Updated @ | `2026-11-30T19:25:07Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/467) |

-----

# Git Flow

**Git Flow** 是 Vincent Driessen 在 2010
年提出的**分支管理模型**：用多个长期分支与多种临时分支，清晰地区分"开发中"、"待发布"、"已发布"、"紧急修复"。它适合**有明确版本发布节奏**（版本号、需要同时维护多个版本）的项目，但对持续交付的
Web 服务偏重，见对比 [Trunk Based](0468_Tools_Git_TrunkBased.md)。

## 分支模型

``` mermaid
gitGraph
    commit id: "v0.1" tag: "v0.1"
    branch develop
    checkout develop
    commit id: "dev"
    branch feature/login
    commit id: "login 1"
    commit id: "login 2"
    checkout develop
    merge feature/login
    branch release/1.0
    commit id: "bump 1.0"
    checkout main
    merge release/1.0 tag: "v1.0"
    checkout develop
    merge release/1.0
    checkout main
    branch hotfix/1.0.1
    commit id: "fix"
    checkout main
    merge hotfix/1.0.1 tag: "v1.0.1"
    checkout develop
    merge hotfix/1.0.1
```

图中：

  - **`main`**（旧称 master）：只存放**已发布**的稳定版本，每个提交对应一个版本标签。
  - **`develop`**：集成分支，包含下一个版本的最新开发成果。
  - **`feature/*`**：从 develop 拉出，开发完合回 develop。
  - **`release/*`**：准备发布，从 develop 拉出，只做版本号、文档、小修，完成后合入 main 并打标签，同时合回
    develop。
  - **`hotfix/*`**：线上紧急修复，从 main 拉出，合入 main（打标签）并合回 develop。

| 分支         | 来源      | 合并到            | 寿命     |
| ---------- | ------- | -------------- | ------ |
| main       | —       | —              | 长期     |
| develop    | main    | —              | 长期     |
| feature/\* | develop | develop        | 功能完成即删 |
| release/\* | develop | main 与 develop | 发布完成即删 |
| hotfix/\*  | main    | main 与 develop | 修复完成即删 |

## 常用命令（不依赖工具）

``` bash
# 功能开发
git switch develop && git pull
git switch -c feature/login
# ... 开发、提交 ...
git switch develop
git merge --no-ff feature/login        # --no-ff 保留"这是一个功能"的合并痕迹，见 merge
git branch -d feature/login

# 发布
git switch -c release/1.0 develop
# 修版本号、文档
git switch main && git merge --no-ff release/1.0
git tag -a v1.0 -m "Release 1.0"       # 见 tag
git switch develop && git merge --no-ff release/1.0
git branch -d release/1.0

# 紧急修复
git switch -c hotfix/1.0.1 main
# 修复
git switch main && git merge --no-ff hotfix/1.0.1 && git tag -a v1.0.1 -m "Hotfix"
git switch develop && git merge --no-ff hotfix/1.0.1
```

也有 `git-flow` 命令行扩展（`git flow feature start login` 等，AVH
版本）把以上步骤封装起来。分支操作见
[branch](0115_Tools_Git_branch.md)，标签见 [tag](0116_Tools_Git_tag.md)，合并见
[merge 与冲突解决](0464_Tools_Git_merge.md)。

## 优缺点

| 优点                            | 缺点                            |
| ----------------------------- | ----------------------------- |
| 角色清晰，适合**有版本号**的软件（客户端、库、嵌入式） | 分支多、流程重；合并频繁、容易冲突             |
| 可并行维护发布与新功能                   | develop 与 main 长期分离，**集成延迟**大 |
| 热修复路径明确                       | 不适合每天多次发布的持续交付                |
| 便于审计每个版本的内容                   | 需要纪律，团队易搞乱分支                  |

作者本人后来也在文章中补充："若你的团队做持续交付的 Web 应用，建议使用更简单的流程（如 GitHub Flow）"。

## 变体与选择

| 工作流             | 特点                                                              | 适合            |
| --------------- | --------------------------------------------------------------- | ------------- |
| **Git Flow**    | main + develop + 三类辅助分支                                         | 有版本发布周期的产品    |
| **GitHub Flow** | main + 短命功能分支 + PR                                              | 持续部署的 Web 服务  |
| **GitLab Flow** | main + 环境分支（staging/production）或发布分支                            | 需要按环境推进的团队    |
| **Trunk Based** | 所有人向主干提交，功能开关控制发布，见 [Trunk Based](0468_Tools_Git_TrunkBased.md) | 高成熟度 CI/CD 团队 |

选择取决于**发布方式**而非流行程度：多版本并行维护用 Git Flow 或"发布分支"变体；每天多次上线用 GitHub
Flow/Trunk Based。

## 实践建议

1.  **提交信息规范**统一，便于生成变更日志，见
    [提交信息规范](0469_Tools_Git_ConventionalCommits.md)。
2.  **保护 main 与 develop**：禁止直接推送，必须经 Pull Request 与评审、CI 通过，见 [Pull
    Requests](0301_Tools_Github_PullRequests.md)。
3.  **功能分支寿命要短**，尽快合并，避免巨大冲突；定期把 develop 合入功能分支。
4.  **标签用语义化版本**（`v1.2.3`）。
5.  发布分支上只允许 bug 修复，不要加新功能。

## 常见问题

1.  **develop 与 main 为什么都要有**：main 永远是可发布的稳定线；develop 允许不稳定的集成。
2.  **hotfix 为什么要合回 develop**：否则下次发布会把修复丢掉。
3.  **能不能只用 main**：小项目完全可以，见 [Trunk
    Based](0468_Tools_Git_TrunkBased.md)。
4.  **与 GitHub Pull Request 的关系**：功能分支合并 develop 通过 PR 完成。

## 相关文章

  - [branch](0115_Tools_Git_branch.md)
  - [Trunk Based](0468_Tools_Git_TrunkBased.md)
  - [merge 与冲突解决](0464_Tools_Git_merge.md)
  - [Pull Requests](0301_Tools_Github_PullRequests.md)

-----

| Title     | Tools Git GithubFlow                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:43:04Z`                               |
| Updated @ | `2026-12-15T10:00:44Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/810) |

-----

# GitHub Flow

GitHub Flow 是 GitHub 提出的一种轻量工作流：**`main` 分支永远可部署，所有改动通过短期分支和 Pull
Request 合入，合并后立即部署**。它去掉了 Git Flow 中的 develop、release 分支，非常适合持续部署的 Web
服务和 SaaS 项目。

## 六步流程

1.  **创建分支**：从 `main` 切出，名称描述工作内容。
2.  **提交改动**：频繁提交，信息清晰。
3.  **打开 Pull Request**：越早越好，可以是 Draft。
4.  **讨论与评审**：评论、修改，CI 自动运行。
5.  **部署与验证**：有些团队在合并前先把分支部署到预发环境验证。
6.  **合并**：评审通过后合入 `main`，随后部署，删除分支。

<!-- end list -->

    main:    A ───────────── M ── (deploy)
              \             /
    feature:   B ─ C ─ D ───      PR

## 与 Git Flow 的对比

| 维度   | GitHub Flow | Git Flow           |
| ---- | ----------- | ------------------ |
| 长期分支 | 只有 `main`   | `main` + `develop` |
| 发布   | 合并即发布       | 经过 release 分支      |
| 适合   | 持续部署        | 有明确版本号、多版本维护       |
| 复杂度  | 低           | 高                  |

需要同时维护多个已发布版本时，GitHub Flow 不够用，可参考
[发布分支与热修复](0812_Tools_Git_ReleaseBranch.md)。

## 保障 main 可部署的前提

  - **分支保护**：要求 PR、至少一个批准、CI 状态检查通过，见
    [分支保护与代码所有者](0813_Tools_Git_Codeowners.md)。
  - **自动化测试**：每个 PR 都跑测试，没有绿色就不能合并。
  - **快速回滚**：出问题可以 `git revert` 合并提交，或回滚部署。
  - **特性开关**：未完成的功能通过开关隐藏，避免长期存在的分支。

## 实用建议

  - 分支存活时间以**小时或天**计，而不是周。
  - 每个 PR 范围小，易评审，见 [Pull Request 最佳实践](0817_Tools_Git_PRPractice.md)。
  - 合并方式常选 [Squash merge](0820_Tools_Git_SquashMerge.md)，让 `main`
    每个提交对应一个功能。

## Reference

  - [GitHub
    Flow](https://docs.github.com/en/get-started/using-github/github-flow)
  - [Scott Chacon - GitHub
    Flow](https://scottchacon.com/2011/08/31/github-flow.html)

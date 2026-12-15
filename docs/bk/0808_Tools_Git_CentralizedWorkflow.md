-----

| Title     | Tools Git CentralizedWorkflow                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:43:01Z`                               |
| Updated @ | `2026-12-15T10:00:41Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/808) |

-----

# 集中式工作流

集中式工作流（Centralized Workflow）是最简单的 Git
协作方式：团队共用一个中央仓库和一条主分支（`main`），所有人都直接向它提交。它的使用方式与
SVN 类似，适合从 SVN 迁移过来的小团队。

## 工作方式

``` 
        中央仓库 origin/main
          ↑  push     ↓  pull
   开发者 A    开发者 B    开发者 C
```

1.  克隆中央仓库。
2.  在本地 `main` 上修改并提交。
3.  推送前先同步他人的提交。
4.  推送到 `origin main`。

<!-- end list -->

``` bash
git clone git@github.com:team/project.git
# ... 编辑、提交 ...
git pull --rebase origin main
git push origin main
```

## 冲突是如何处理的

如果别人先推送了，你的 push 会被拒绝（non-fast-forward）。此时需要先整合他人的改动：

``` bash
git pull --rebase origin main      # 把你的提交重放到最新 main 之上
# 若有冲突：解决后 git add <file> ; git rebase --continue
git push origin main
```

`--rebase` 避免了每次同步都产生合并提交，历史保持线性。详见
[拒绝推送](0843_Tools_Git_RejectedPush.md)。

## 优缺点

| 优点            | 缺点               |
| ------------- | ---------------- |
| 概念最少，学习成本低    | 主干随时可能被未经评审的提交破坏 |
| 历史是一条直线       | 无法并行开发多个互不影响的特性  |
| 无需管理分支        | 缺少代码评审环节         |
| 适合 1\~3 人的小项目 | 难以随团队规模扩展        |

## 适用与演进

适合：个人项目、很小的团队、内部脚本和文档仓库。

团队变大或需要评审时，可以演进为
[功能分支工作流](0809_Tools_Git_FeatureBranch.md)：每个特性在独立分支上开发，通过
Pull Request 合入主干。

## 常见做法

  - 约定频繁小提交、频繁同步，减少冲突。
  - 使用 `git config --global pull.rebase true`，默认变基。
  - 主干配合 CI 跑测试，避免带着问题的提交长时间留在 main 上。

## Reference

  - [Atlassian - Centralized
    Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows)
  - [Pro Git - Distributed
    Workflows](https://git-scm.com/book/en/v2/Distributed-Git-Distributed-Workflows)

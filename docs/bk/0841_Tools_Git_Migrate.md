-----

| Title     | Tools Git Migrate                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:49:48Z`                               |
| Updated @ | `2026-12-15T10:01:43Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/841) |

-----

# 迁移仓库与保留历史

在不同托管平台之间（GitHub ↔ GitLab ↔ Gitee ↔
自建）迁移仓库，或把大仓库拆分、合并时，核心目标是：**完整保留分支、标签与提交历史**。

## 整库迁移

最可靠的方式是镜像克隆：

``` bash
# 1. 镜像克隆旧仓库（含所有分支、标签、引用）
git clone --mirror git@old.example.com:org/repo.git
cd repo.git

# 2. 在新平台创建空仓库，然后推送所有引用
git remote set-url --push origin git@new.example.com:org/repo.git
git push --mirror
```

或直接：

``` bash
git push --mirror git@new.example.com:org/repo.git
```

`--mirror` 会把所有 `refs/*` 同步过去，包含远程跟踪分支与特殊引用。注意，平台的特殊引用（如 GitHub 的
`refs/pull/*`）通常会被拒绝，可以用下面更温和的方式：

``` bash
git push --all new-origin
git push --tags new-origin
```

## 大文件（LFS）

仓库使用了 Git LFS 时，需要额外迁移 LFS 对象：

``` bash
git lfs fetch --all
git push --mirror new-origin
git lfs push --all new-origin
```

## 平台上的非 Git 内容

Git 历史之外的内容**不会**随之迁移，需要单独处理：

| 内容                 | 迁移方式                                          |
| ------------------ | --------------------------------------------- |
| Issues / PR / 评论   | 平台提供的导入工具，或 API 脚本                            |
| Wiki               | 它本身是一个 Git 仓库：`repo.wiki.git`，单独 clone 与 push |
| Releases 与附件       | API 重新创建                                      |
| CI 配置              | 工作流语法不同，需要改写                                  |
| 权限、Webhook、Secrets | 手工重建                                          |

## 迁移后的收尾

1.  通知团队，让所有人更新远程地址：

<!-- end list -->

``` bash
git remote set-url origin git@new.example.com:org/repo.git
```

2.  旧仓库设为只读或归档，并在 README 里放置指向新地址的说明。
3.  更新 CI、构建脚本、依赖声明和文档中的旧地址。
4.  验证新仓库：分支数、标签数、提交数是否一致。

<!-- end list -->

``` bash
git ls-remote old | wc -l ; git ls-remote new | wc -l
git rev-list --all --count
```

## 迁移部分目录并保留历史

把一个子目录拆成独立仓库，用 [filter-repo](0807_Tools_Git_FilterRepo.md)：

``` bash
git clone repo repo-lib && cd repo-lib
git filter-repo --subdirectory-filter libs/foo
```

也可以使用 [subtree split](0821_Tools_Git_subtree.md)。

## 合并多个仓库并保留历史

``` bash
git clone repo-b repo-b-prefixed && cd repo-b-prefixed
git filter-repo --to-subdirectory-filter projects/b      # 先把 B 的文件挪到子目录，避免路径冲突
cd ../repo-a
git remote add b ../repo-b-prefixed
git fetch b
git merge b/main --allow-unrelated-histories
git remote remove b
```

## 从 SVN 迁移

见 [从 SVN 迁移到 Git](0885_Tools_Git_SVNMigrate.md)。

## Reference

  - [GitHub - Duplicating a
    repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/duplicating-a-repository)
  - [git-filter-repo -
    Examples](https://github.com/newren/git-filter-repo/blob/main/Documentation/converting-from-other-systems.md)

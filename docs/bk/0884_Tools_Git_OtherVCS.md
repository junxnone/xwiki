-----

| Title     | Tools Git OtherVCS                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:59:16Z`                               |
| Updated @ | `2026-12-15T10:03:04Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/884) |

-----

# 其他版本控制 SVN Mercurial

Git 是目前最主流的版本控制系统，但 SVN、Mercurial、Perforce 等仍在特定领域大量使用。了解它们的设计差异，有助于理解
Git 的取舍，也便于和这些系统共存或迁移。

## 分类

| 类型  | 代表                                | 特点                                                            |
| --- | --------------------------------- | ------------------------------------------------------------- |
| 集中式 | SVN（Subversion）、Perforce、TFVC、CVS | 单一中央服务器，提交即直接写入中央库，见 [集中式与分布式](0455_Tools_Git_Distributed.md) |
| 分布式 | Git、Mercurial、Bazaar、Fossil       | 每个克隆都是完整仓库，可离线提交                                              |

概览见 [VCS 版本控制](0275_X_VCS.md)。

## SVN（Subversion）

| 特点      | 说明                                                |
| ------- | ------------------------------------------------- |
| 模型      | 集中式；全局递增的**修订号**（r1234）                           |
| 分支与标签   | 只是仓库里的目录复制（`/trunk`、`/branches`、`/tags`），成本低但约定松散 |
| 权限      | 可按目录精细授权（Git 难以做到）                                |
| 大文件与二进制 | 处理较好，支持文件锁（`svn lock`），适合美术资源                     |
| 部分检出    | 可以只检出某个子目录                                        |
| 离线能力    | 弱，提交、查看历史需要联网                                     |

常用命令对照：

| 操作   | SVN                         | Git                       |
| ---- | --------------------------- | ------------------------- |
| 检出   | `svn checkout URL`          | `git clone URL`           |
| 更新   | `svn update`                | `git pull`                |
| 提交   | `svn commit -m`             | `git commit` + `git push` |
| 状态   | `svn status`                | `git status`              |
| 历史   | `svn log`                   | `git log`                 |
| 新建分支 | `svn copy trunk branches/x` | `git switch -c x`         |
| 合并   | `svn merge`                 | `git merge`               |
| 还原文件 | `svn revert file`           | `git restore file`        |

关键差异：SVN 的 `commit` 是**直接上传**，Git 的 `commit` 只在本地，推送是单独一步。

## Mercurial（hg）

与 Git 同年（2005）诞生，也是分布式系统，设计偏向易用与一致。

| 对比项  | Mercurial              | Git                                        |
| ---- | ---------------------- | ------------------------------------------ |
| 命令设计 | 命令少、一致，学习曲线平缓          | 命令多、概念多                                    |
| 历史改写 | 默认较保守（需 `evolve` 扩展）   | `rebase`、`amend` 随意                        |
| 分支   | 命名分支、书签（bookmarks）等多种  | 轻量分支指针                                     |
| 暂存区  | 无（直接提交工作区改动）           | 有 index，见 [index](0829_Tools_Git_Index.md) |
| 大仓库  | Facebook、Mozilla 等深度优化 | 部分克隆、Scalar 等                              |
| 生态   | 较小                     | 占绝对主导                                      |

常见命令：`hg clone`、`hg commit`、`hg pull`、`hg update`、`hg push`、`hg log`、`hg
diff`。Bitbucket 在 2020 年起不再支持 Mercurial。

## 其他

| 系统                                      | 简述                                   |
| --------------------------------------- | ------------------------------------ |
| **Perforce Helix Core**                 | 集中式，擅长超大仓库与大型二进制（游戏、芯片设计），有文件锁与细粒度权限 |
| **Plastic SCM / Unity Version Control** | 为游戏与美术工作流设计，分布式 + 集中式混合              |
| **Fossil**                              | 单文件可执行程序，内置 Wiki、Issue、论坛，适合小型自托管项目  |
| **Jujutsu（jj）**                         | 新兴，使用 Git 作为存储后端，改进了历史操作与冲突处理        |
| **Sapling**                             | Meta 的 Git 兼容客户端，面向大型 monorepo       |

## 与 Git 共存

  - **git-svn**：用 Git 作为 SVN 仓库的客户端，在本地使用分支与离线提交，再同步回 SVN。

<!-- end list -->

``` bash
git svn clone -s https://svn.example.com/repo          # -s 表示标准布局 trunk/branches/tags
git svn rebase                                         # 拉取 SVN 更新
git svn dcommit                                        # 提交回 SVN
```

  - **git-remote-hg** 或 **hg-git**：让 Git 与 Mercurial 互通。
  - 平台级迁移到 Git，见 [从 SVN 迁移到 Git](0885_Tools_Git_SVNMigrate.md)。

## 为什么 Git 胜出

  - **速度**：操作都在本地。
  - **分支廉价**，改变了协作方式（Pull Request、功能分支），见
    [功能分支工作流](0809_Tools_Git_FeatureBranch.md)。
  - **生态**：GitHub、GitLab 等托管服务与海量工具，见
    [代码托管平台对比](0868_Tools_Git_Platforms.md)。
  - **可靠的数据模型**：内容寻址与哈希校验，见 [对象模型](0475_Tools_Git_Objects.md)。

## 仍选择其他系统的理由

  - 需要锁定二进制文件、避免合并冲突（美术资源、CAD）。
  - 数 TB 的超大仓库与细粒度权限（Perforce）。
  - 历史包袱：已有流程与工具深度绑定 SVN。

## Reference

  - [Apache Subversion](https://subversion.apache.org/)
  - [Mercurial](https://www.mercurial-scm.org/)
  - [Perforce Helix Core](https://www.perforce.com/products/helix-core)

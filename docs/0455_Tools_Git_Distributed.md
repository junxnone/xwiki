---
Title | Tools Git Distributed
-- | --
Created @ | `2026-11-30T19:19:37Z`
Updated @| `2026-11-30T19:19:37Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/455)

---
# 集中式与分布式

版本控制系统（VCS，见 [VCS 版本控制](0275_X_VCS.md)）按**仓库存放方式**分为两大类：**集中式**（SVN、CVS、Perforce）与**分布式**（Git、Mercurial）。两者最根本的差别是：**每个开发者手里有没有一份完整的历史**。

## 架构对比

```mermaid
flowchart TD
    subgraph C1["集中式"]
        S["中央服务器 唯一完整历史"]
        A1["开发者 A 只有工作副本"] --> S
        A2["开发者 B 只有工作副本"] --> S
    end
    subgraph D1["分布式"]
        R["远程仓库 约定的中心"]
        B1["开发者 A 完整仓库 含全部历史"] <--> R
        B2["开发者 B 完整仓库 含全部历史"] <--> R
        B1 <-.-> B2
    end
```

图中：

- 左侧集中式：历史只在**中央服务器**；开发者本地只有"某一版本的文件"，提交、查看日志、切换分支都要联网。
- 右侧分布式：**每个克隆都是完整仓库**；提交、查看历史、建分支都在本地完成，只有同步（`push`/`pull`）才需要网络。远程仓库只是"约定的交换中心"，技术上与其他克隆地位相同。

## 主要区别

| 维度 | 集中式（SVN） | 分布式（Git） |
| -- | -- | -- |
| 历史存放 | 仅服务器 | 每个克隆一份完整历史 |
| 离线工作 | 基本不能提交 | 提交、分支、查看历史均可离线 |
| 提交 | 直接写入服务器（一次提交 = 发布） | 先本地提交，再 `push` 发布（提交与发布分离） |
| 分支 | 目录拷贝，较重，合并历史追踪弱 | 一个指针，几乎零成本，合并追踪强，见 [branch](0115_Tools_Git_branch.md) |
| 速度 | 受网络限制 | 绝大多数操作本地完成，快 |
| 单点故障 | 服务器损坏会丢历史（需备份） | 任意克隆都可恢复整个仓库 |
| 权限控制 | 可细到目录/文件 | 通常按仓库，细粒度需平台功能 |
| 大文件/二进制 | 较友好（只取需要的版本） | 克隆含全部历史，大文件需 LFS，见 [Git LFS](0473_Tools_Git_LFS.md) |
| 版本号 | 全局递增数字（r1234） | 哈希（SHA-1），无全局序号 |
| 学习曲线 | 概念少，易上手 | 概念多（暂存区、分支、远程），见 [工作区 暂存区 仓库](0456_Tools_Git_Areas.md) |

表中"提交与发布分离"是分布式最大的工作方式改变：你可以在本地随意提交、整理（见 [交互式 rebase](0466_Tools_Git_InteractiveRebase.md)），满意后再一次性推送。

## 工作流程差异

```bash
# 集中式（SVN）：每次提交都直接进入中央库
svn checkout http://server/repo/trunk
svn update              # 先更新到最新
svn commit -m "fix"     # 提交即发布，需联网

# 分布式（Git）：本地提交，再同步
git clone https://example.com/repo.git
git commit -m "fix"     # 只进入本地仓库，离线可用
git pull --rebase       # 同步他人更新
git push                # 发布，见 init clone add commit 文章
```

分布式并不意味着"没有中心"：团队里通常仍约定一个**权威远程仓库**（GitHub/GitLab），只是它不再是技术上必需，见 [Git Flow](0467_Tools_Git_Flow.md)、[Trunk Based](0468_Tools_Git_TrunkBased.md)。

## 如何选择

| 场景 | 倾向 |
| -- | -- |
| 开源/分布式团队、需要离线与大量分支 | Git |
| 需要目录级权限与单一权威的受控环境 | SVN/Perforce 仍有用武之地 |
| 超大二进制（游戏美术资产） | Perforce，或 Git + LFS |
| 超大单体仓库（monorepo） | Git + 部分克隆/稀疏检出，或 Perforce，见 [sparse-checkout](0474_Tools_Git_SparseCheckout.md) |

现在新项目基本默认 Git；已有 SVN 仓库可用 `git svn clone` 或 `svn2git` 迁移并保留历史。

## 常见问题

1. **分布式是不是不用备份？** 多份克隆提供天然冗余，但未推送的本地提交只存在本机，重要仓库仍需镜像备份。
2. **没有全局版本号怎么办？** 用 tag 标记发布版本（见 [tag](0116_Tools_Git_tag.md)），或 `git describe` 生成形如 `v1.2-14-gabc123` 的描述。
3. **分布式会导致混乱吗？** 靠约定的工作流与评审规则管理，见 [Git Flow](0467_Tools_Git_Flow.md)。

## 相关文章

- [VCS 版本控制](0275_X_VCS.md)
- [Git 概览](0111_Tools_Git.md)
- [工作区 暂存区 仓库](0456_Tools_Git_Areas.md)


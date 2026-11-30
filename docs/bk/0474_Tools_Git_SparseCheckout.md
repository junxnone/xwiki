-----

| Title     | Tools Git SparseCheckout                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:31:12Z`                               |
| Updated @ | `2026-11-30T19:31:12Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/474) |

-----

# sparse-checkout

大型仓库（monorepo）可能有**几十万个文件**，但你日常只改其中一两个目录。**稀疏检出（sparse-checkout）**让工作区**只包含你需要的目录**，其余文件不落盘，从而加快
`status`、`checkout`、IDE 索引与构建。与 **部分克隆（partial clone）**
配合，还能连对象都不下载，是处理超大仓库的组合拳。

## 概念

``` mermaid
flowchart TD
    R["完整历史与对象 .git"] --> W["工作区 只检出指定目录"]
    S["sparse-checkout 规则 目录列表"] --> W
    P["partial clone 过滤 只下载需要的 blob"] --> R
```

图中：**部分克隆**决定**从远程下载哪些对象**（节省网络与 `.git`
体积），**稀疏检出**决定**工作区展开哪些文件**（节省磁盘与文件系统开销）；两者独立，也可单独使用。

## 基本用法（Git 2.25+）

``` bash
# 1. 部分克隆：不下载 blob，按需获取；--sparse 初始只检出根目录文件
git clone --filter=blob:none --sparse https://github.com/org/monorepo.git
cd monorepo

# 2. 指定要检出的目录
git sparse-checkout set services/api libs/common docs
git sparse-checkout list                  # 查看当前规则
git sparse-checkout add tools/scripts     # 追加目录
git sparse-checkout disable               # 关闭，检出全部
git sparse-checkout reapply               # 规则变化后重新应用
```

两种模式：

| 模式                 | 命令                                                | 说明                                |
| ------------------ | ------------------------------------------------- | --------------------------------- |
| **cone 模式**（默认，推荐） | `git sparse-checkout set <目录...>`                 | 按**目录**指定，匹配快（O(目录数)），根目录文件总被包含   |
| non-cone 模式        | `git sparse-checkout set --no-cone '/*' '!/big/'` | 使用 `.gitignore` 风格的通配规则，灵活但慢，已不推荐 |

## 部分克隆 partial clone

``` bash
git clone --filter=blob:none URL             # 无 blob：下载全部提交与树，文件内容按需拉取（最常用）
git clone --filter=tree:0 URL                # 连树对象也按需（更激进，适合 CI 只看最新）
git clone --filter=blob:limit=1m URL         # 不下载大于 1 MB 的 blob
git clone --depth 1 --filter=blob:none URL   # 与浅克隆叠加
git config remote.origin.promisor            # true：该远程是 promisor，缺失对象从它获取
```

| 选项                   | 下载内容                 | 适合                      |
| -------------------- | -------------------- | ----------------------- |
| 完整克隆                 | 全部历史与所有文件            | 默认                      |
| `--depth 1`          | 只最新一次提交（**丢历史**）     | CI 构建                   |
| `--filter=blob:none` | **完整提交历史**，但文件内容按需下载 | 需要 log/blame 但不想下载全部大文件 |
| `--filter=tree:0`    | 只有提交，树和 blob 按需      | 极大仓库只查看提交               |
| `--sparse` + 上面      | 工作区只展开部分目录           | monorepo 日常开发           |

部分克隆后，`git log` 仍快；`git checkout`、`blame`
访问到缺失对象时会**自动联网获取**（需要网络）。对比浅克隆：浅克隆**没有历史**，部分克隆**历史完整**。

## 典型场景

``` bash
# CI：只检出要构建的服务，下载最少
git clone --depth 1 --filter=blob:none --sparse URL ci && cd ci
git sparse-checkout set services/api libs/common

# 开发者：拉取 monorepo 中自己团队的目录
git clone --filter=blob:none --sparse URL && cd monorepo
git sparse-checkout set teams/search shared/proto

# 已有完整克隆，想精简工作区
git sparse-checkout init --cone
git sparse-checkout set src docs
```

## 与其他功能的关系

| 对比                                     | 说明                                                                 |
| -------------------------------------- | ------------------------------------------------------------------ |
| [worktree](0472_Tools_Git_worktree.md) | 多工作目录共享仓库；每个 worktree 可有**自己的** sparse 规则                          |
| [Git LFS](0473_Tools_Git_LFS.md)       | 大文件放外部；sparse 减少文件数，两者互补                                           |
| 子模块                                    | 把 monorepo 拆成多个仓库的另一种思路，见 [submodule](0114_Tools_Git_submodule.md) |
| `git clone --shallow-since`            | 按时间浅克隆，见 [packfile](0477_Tools_Git_packfile.md) 了解传输               |
| `core.fsmonitor`、`feature.manyFiles`   | 进一步加速大仓库 `status`                                                  |

``` bash
git config feature.manyFiles true              # 为大量文件启用优化（索引版本4、untracked cache）
git config core.fsmonitor true                 # 文件系统监视（加速 status）
git maintenance start                          # 后台维护：commit-graph、预取、gc
```

## 常见问题

1.  **提交时包含了未检出的目录吗**：未检出的文件不在工作区，提交不会动它们；仓库内容完整不变。
2.  **`git status` 不显示其他目录的改动**：它们不在工作区，所以自然不存在。
3.  **在稀疏工作区切换分支，目标分支的文件不在规则内**：不会展开，只处理规则范围。
4.  **规则写错导致缺文件**：`git sparse-checkout list` 检查，用 `add`
    追加；构建需要的共享目录别遗漏（如
    `cmake/`、根目录文件已包含）。
5.  **部分克隆后离线无法查看旧文件**：需要先联网获取，或提前 `git fetch --filter=...`/`git
    checkout` 预热。
6.  **服务器不支持 filter**：较旧的服务端不支持，GitHub、GitLab 均支持。

## 相关文章

  - [worktree](0472_Tools_Git_worktree.md)
  - [Git LFS](0473_Tools_Git_LFS.md)
  - [packfile](0477_Tools_Git_packfile.md)
  - [init clone add commit](0457_Tools_Git_Basic.md)

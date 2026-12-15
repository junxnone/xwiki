-----

| Title     | Tools Git CommitGraph                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:49:30Z`                               |
| Updated @ | `2026-12-15T10:01:33Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/836) |

-----

# 提交图与提交图缓存 commit-graph

Git 的历史是一个有向无环图（DAG）。许多命令（`log --graph`、`merge-base`、`branch
--contains`、`rev-list`）都需要遍历这张图。仓库提交很多时，**每次读取和解析提交对象**开销很大。commit-graph
文件是对这张图的**预计算缓存**，大幅加速遍历。

## 为什么慢

普通遍历时，Git 要：

1.  从对象库中找到每个 commit（可能在 pack 文件里，需要解压）。
2.  解析其父提交列表和提交时间。
3.  反复进行，直至遍历完成。

提交数以十万、百万计的仓库中，这些零散读取成为瓶颈。

## commit-graph 保存什么

文件位于 `.git/objects/info/commit-graph`，包含每个提交的：

| 信息                        | 作用                                 |
| ------------------------- | ---------------------------------- |
| 提交的对象 ID                  | 索引                                 |
| 根 tree 的 ID               | 免去再解析提交                            |
| 父提交（以图中的位置编号表示）           | 直接遍历，无需读取对象                        |
| **generation number（代数）** | 提交到根的最长距离，加速可达性判断                  |
| 提交时间                      | 排序用                                |
| （可选）Bloom filter          | 判断某提交是否改动了某路径，加速 `git log -- path` |

## 代数 generation number

若 A 的代数小于 B，则 A 不可能是 B 的祖先。判断“X 是否包含在 Y 里”时，可以提前剪枝，不再沿历史无谓地深入。

    根 ── 1 ── 2 ── 3 ── 4(main)
              \
               2' ── 3'(feature)
    
    generation: 根=1, 后续逐级 +1（取父提交中最大代数 + 1）

## 使用

``` bash
git commit-graph write --reachable          # 为所有可达提交生成
git commit-graph write --reachable --changed-paths    # 同时生成 Bloom filter
git commit-graph verify                     # 校验
git commit-graph write --split              # 增量文件，避免每次全量重写
```

通常无需手动执行：`git gc` 与较新版本的 `git fetch` 会自动维护，配置项：

``` bash
git config --global fetch.writeCommitGraph true
git config --global gc.writeCommitGraph true
git config --global core.commitGraph true      # 读取（默认已开启）
```

另一个 `git maintenance` 命令能在后台定期运行这些任务，见
[大仓库性能优化](0850_Tools_Git_Performance.md)：

``` bash
git maintenance start
```

## 加速效果

在大型仓库（如 Linux 内核）里：

  - `git log --graph`、`git branch --contains`、`git merge-base`
    可从数秒降到毫秒级。
  - 带路径的 `git log -- path/to/file` 配合 Bloom filter 提升明显。

## 与 packfile、index 的关系

  - 对象存储与压缩：[packfile](0477_Tools_Git_packfile.md)
  - 暂存区文件状态缓存：[index](0829_Tools_Git_Index.md)
  - commit-graph：提交遍历的缓存

三者分别优化对象存储、工作区状态检查和历史遍历。

## Reference

  - [gitformat-commit-graph](https://git-scm.com/docs/gitformat-commit-graph)
  - [GitHub Blog - Supercharge your Git experience with
    commit-graph](https://github.blog/engineering/infrastructure/commit-graph/)

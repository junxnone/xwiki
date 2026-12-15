-----

| Title     | Tools Git gc                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:49:18Z`                               |
| Updated @ | `2026-12-15T10:01:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/830) |

-----

# 垃圾回收 gc 与 prune

随着使用，Git 仓库里会积累**松散对象**（loose objects）和**不可达对象**。`git gc`（garbage
collection）负责把松散对象打包、清理不可达对象，并优化仓库。多数情况下 Git 会自动运行，无需手动干预。

## 松散对象与打包

每次 `add`、`commit` 都会在 `.git/objects/xx/yyyy…` 写入一个松散对象（zlib
压缩的单个文件）。数量多时，既占用磁盘空间又拖慢文件系统操作。

`git gc` 会把它们打包成 **packfile**（`.git/objects/pack/*.pack`），并对相似对象做 delta
压缩，详见 [packfile 与 delta 压缩](0477_Tools_Git_packfile.md)。

``` bash
git count-objects -vH
# count: 214            松散对象数
# size: 1.2 MiB
# in-pack: 5310         打包对象数
# size-pack: 8.4 MiB
# garbage: 0
```

## gc 做了什么

`git gc` 依次执行：

1.  `git pack-refs`：把松散的引用文件压缩到 `packed-refs`。
2.  `git reflog expire`：清理过期的 reflog 条目。
3.  `git repack`：把松散对象打包，并合并过多的 pack 文件。
4.  `git prune`：删除不可达且足够旧的松散对象。
5.  `git worktree prune`、`git rerere gc` 等清理。

<!-- end list -->

``` bash
git gc                    # 常规整理
git gc --aggressive       # 更激进的重新压缩，耗时很长，一般不必要
git gc --prune=now        # 立即清除不可达对象（慎用）
git gc --auto             # 仅在达到阈值时运行（Git 在多个命令后自动调用）
```

## 触发阈值

Git 在 `commit`、`merge`、`fetch` 等命令结束后会执行 `gc --auto`，满足以下条件才真正工作：

| 配置                 | 默认值  | 含义            |
| ------------------ | ---- | ------------- |
| `gc.auto`          | 6700 | 松散对象超过该数量     |
| `gc.autoPackLimit` | 50   | pack 文件数超过该数量 |

## 哪些对象会被清理

“不可达对象”指不能从任何引用（分支、标签、reflog、stash）到达的对象，例如被 `reset --hard` 抛弃的提交、被
amend 替换掉的旧提交。

    分支:  A ── B ── C'          C' 是 amend 后的提交
                    \
                     C           孤立的旧提交（仍在 reflog 里）

保护机制：

  - `gc.reflogExpire`（默认 90 天）、`gc.reflogExpireUnreachable`（默认 30 天）决定
    reflog 保留多久。
  - `gc.pruneExpire`（默认 2 周）：不可达对象超过这个时间才会被 `prune` 删除。

因此默认情况下，误删的提交在两周多内仍有机会找回，见 [reflog](0463_Tools_Git_reflog.md)。

## 立即瘦身

仓库因误提交大文件变大，仅 `gc` 无效（那些对象仍被历史引用）。要真正回收，需先重写历史，再强制清理：

``` bash
git filter-repo --strip-blobs-bigger-than 10M      # 见 filter-repo
git reflog expire --expire=now --all
git gc --prune=now --aggressive
```

详见 [filter-repo 改写历史](0807_Tools_Git_FilterRepo.md) 与
[仓库体积过大的原因与瘦身](0837_Tools_Git_RepoSize.md)。

## 检查仓库健康

``` bash
git fsck                    # 检查对象完整性
git fsck --lost-found       # 把悬空对象放到 .git/lost-found
```

见 [gc 与 fsck 检查](0839_Tools_Git_fsck.md)。

## Reference

  - [git-gc](https://git-scm.com/docs/git-gc)
  - [Pro Git - Maintenance and Data
    Recovery](https://git-scm.com/book/en/v2/Git-Internals-Maintenance-and-Data-Recovery)

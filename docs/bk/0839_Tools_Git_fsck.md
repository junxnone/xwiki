-----

| Title     | Tools Git fsck                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:49:44Z`                               |
| Updated @ | `2026-12-15T10:01:39Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/839) |

-----

# gc 与 fsck 检查

`git fsck`（file system
check）检查对象库的**完整性与连通性**，用于发现损坏的对象、丢失的引用，也是找回“悬空”提交的重要工具。`git
gc` 则负责整理与回收，见 [垃圾回收 gc 与 prune](0830_Tools_Git_gc.md)。

## 基本用法

``` bash
git fsck                   # 完整检查
git fsck --full            # 同时检查 pack 文件
git fsck --strict          # 更严格的格式检查
git fsck --lost-found      # 把悬空对象写入 .git/lost-found
git fsck --unreachable     # 列出不可达对象
```

## 输出含义

| 输出                                        | 含义                         | 严重程度     |
| ----------------------------------------- | -------------------------- | -------- |
| `dangling commit <sha>`                   | 没有任何引用指向的提交（如被 reset 丢弃的）  | 正常，可用于找回 |
| `dangling blob <sha>`                     | 没有被任何 tree 引用的文件（add 后又改了） | 正常       |
| `unreachable ...`                         | 同上，不可达                     | 正常       |
| `missing blob/tree/commit <sha>`          | 被引用但**对象缺失**               | **严重**   |
| `broken link from ...`                    | 链接指向不存在的对象                 | **严重**   |
| `error: object corrupt` / `hash mismatch` | 对象内容与哈希不符，已损坏              | **严重**   |
| `notice: HEAD points to an unborn branch` | 新仓库、还没提交                   | 正常       |

悬空对象（dangling）不是错误，它们会在 `gc` 时被清理（默认保留两周）。

## 找回丢失的提交

当 reflog 已无法定位时，可以通过悬空提交找回：

``` bash
git fsck --lost-found
# dangling commit 5f2a8e7...
git show 5f2a8e7
git branch recovered 5f2a8e7        # 为它创建分支
```

更常见的方式见 [reflog](0463_Tools_Git_reflog.md) 与
[误删分支或提交后恢复](0847_Tools_Git_Recover.md)。

## 修复损坏的仓库

### 对象缺失

最简单的办法是从其他克隆或远程取回：

``` bash
git fetch origin                     # 通常能补回缺失对象
git fsck --full
```

### 对象损坏

``` bash
# 找到损坏文件，移走后重新获取
mv .git/objects/ab/cdef... /tmp/
git fetch origin
```

### 引用损坏

分支文件为空或哈希无效：

``` bash
git for-each-ref                      # 看哪个引用异常
git update-ref refs/heads/main <正确的sha>
```

### 没有其他副本

``` bash
git fsck --full                       # 确认问题范围
# 将可用部分复制出来，重新 git init，用 git hash-object / update-ref 逐个恢复
```

这是最后手段，应该优先保证有**定期备份**，见 [备份与镜像](0842_Tools_Git_Mirror.md)。

## 常见损坏原因

  - 磁盘故障、断电导致写入中断。
  - 在网络共享盘 / 云同步盘（Dropbox、OneDrive）上放置 `.git` 目录，同步冲突破坏了对象文件。
  - 杀毒软件误删或锁定 `.git/objects` 里的文件。
  - 手工修改 `.git` 内部文件出错。

## 配合 gc 做定期维护

``` bash
git fsck --full && git gc
git maintenance start        # 后台自动维护（Git 2.29+）
```

## Reference

  - [git-fsck](https://git-scm.com/docs/git-fsck)
  - [Pro Git - Data
    Recovery](https://git-scm.com/book/en/v2/Git-Internals-Maintenance-and-Data-Recovery)

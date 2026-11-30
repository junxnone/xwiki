-----

| Title     | Tools Git reflog                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:20:19Z`                               |
| Updated @ | `2026-11-30T19:20:19Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/463) |

-----

# reflog 找回提交

Git 里"丢"提交其实很难：[reset --hard](0460_Tools_Git_reset.md)、误删分支、错误的
rebase，被抛弃的提交**对象仍在仓库里**，只是没有分支指向它们。**`git reflog`**（reference
log）记录了**本地每一次 HEAD 与分支指针的移动**，是找回这些"悬空提交"的救命工具。

## 它记录什么

``` bash
git reflog
# a1b2c3d HEAD@{0}: reset: moving to HEAD~2
# 9f8e7d6 HEAD@{1}: commit: add login form
# 5c4b3a2 HEAD@{2}: commit: refactor auth
# 1a2b3c4 HEAD@{3}: checkout: moving from main to feature
# 7d6e5f4 HEAD@{4}: pull: Fast-forward
```

每行含：**提交哈希**、**位置 `HEAD@{n}`**（n=0
最新）、**动作**（commit、checkout、reset、rebase、merge、pull…）和说明。`HEAD@{1}`
就是"HEAD 上一次所在位置"。

``` mermaid
flowchart LR
    A["提交 C 在分支上"] -->|"git reset --hard HEAD~2"| B["分支回到 A 提交 B C 无分支指向 悬空"]
    B -->|"reflog 仍记录 HEAD@{1}"| C["git reset --hard HEAD@{1} 找回 C"]
```

图中：`reset --hard` 让分支后退，B、C 不再被分支引用，但 reflog 保留了 C 的位置；用 `HEAD@{1}`
就能让分支"前进"回去。

## 常见找回场景

``` bash
# 1. reset --hard 误操作
git reflog
git reset --hard HEAD@{1}            # 回到操作前（或 git reset --hard a1b2c3d）

# 2. 误删了分支
git reflog                           # 找到删除前该分支最后的提交，如 9f8e7d6
git branch feature 9f8e7d6           # 重建分支

# 3. rebase 搞砸了
git reflog                           # 找到 rebase 开始前："rebase (start)" 之前一行
git reset --hard HEAD@{5}            # 回到 rebase 前的状态，见 rebase

# 4. 切换分支时丢了 detached HEAD 上的提交
git reflog                           # 找到那次提交的哈希
git switch -c rescue 9f8e7d6         # 为它建一个分支保存

# 5. 误 amend 了提交
git reflog                           # amend 前的提交在 HEAD@{1}
git reset --soft HEAD@{1}
```

## 每个分支也有 reflog

``` bash
git reflog show feature              # 分支 feature 的移动历史
git log -g --oneline feature         # 以 log 形式查看 reflog
git log -g --date=iso                # 带时间
git reflog --date=relative           # HEAD@{2.hours.ago}
git show HEAD@{yesterday}            # 昨天 HEAD 所在的提交
git diff HEAD@{1 hour ago} HEAD
```

时间语法如 `HEAD@{2.days.ago}`、`main@{yesterday}`，便于"我今天早上还正常的版本"之类的需求。

## 局限与过期

| 要点          | 说明                                               |
| ----------- | ------------------------------------------------ |
| **仅本地**     | reflog 不会被 `push`/`clone`，别人的机器上看不到你的 reflog     |
| 过期          | 默认保留 90 天（可达提交）/ 30 天（不可达），可配置 `gc.reflogExpire` |
| `git gc`    | 清理过期条目与不可达对象；**对象被 gc 清除后无法恢复**                  |
| 新克隆无 reflog | 全新克隆仓库没有历史移动记录                                   |
| 未提交改动       | 从未提交或暂存的工作区改动不在 reflog，也找不回                      |

被 gc 之前，未被引用的对象也可用 `git fsck --lost-found` 搜寻：

``` bash
git fsck --lost-found                # 列出悬空 (dangling) 的提交与对象
git show <dangling-hash>             # 查看内容
git branch recovered <dangling-hash> # 保存
```

对象存储与回收机制见
[对象模型](0475_Tools_Git_Objects.md)、[packfile](0477_Tools_Git_packfile.md)。

## 养成习惯

  - 做危险操作前**先建备份分支**：`git branch backup`，成本几乎为零。
  - 出错后**先别慌，也别再做更多操作**（尤其不要 `gc`），先看 `git reflog`。
  - 把
    [reset](0460_Tools_Git_reset.md)/[rebase](0274_Tools_Git_Rebase.md)
    的失败当作可逆操作：几乎都能回到 reflog 中的某个点。

## 常见问题

1.  **reflog 里找不到想要的提交**：可能那个提交从未成为 HEAD；用 `git fsck --lost-found`。
2.  **`HEAD@{n}` 与 `HEAD~n` 区别**：`@{n}` 是**时间顺序**上的第 n 个位置（reflog），`~n`
    是**祖先链**上的第 n 个父提交。
3.  **能恢复被 `git clean` 删掉的未跟踪文件吗**：不能，它们从未入库。
4.  **服务器上有 reflog 吗**：裸仓库默认不记录，需配置 `core.logAllRefUpdates`。
5.  **删除了远程分支怎么找回**：在有该分支本地克隆的人那里 `git push origin
    分支`；或平台（GitHub）的"恢复分支"按钮。

## 相关文章

  - [reset](0460_Tools_Git_reset.md)
  - [git log](0459_Tools_Git_log.md)
  - [refs 与 HEAD](0476_Tools_Git_Refs.md)
  - [rebase](0274_Tools_Git_Rebase.md)

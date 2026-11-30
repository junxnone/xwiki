-----

| Title     | Tools Git bisect                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:25:29Z`                               |
| Updated @ | `2026-11-30T19:25:29Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/471) |

-----

# bisect

"上周还是好的，现在坏了"——**`git bisect`** 用**二分查找**在提交历史中定位**引入 bug 的那一个提交**。N
个提交只需约 $\\log\_2 N$ 次测试：1000 个提交最多 10 步，比人工逐个检查快得多，也不需要理解整个历史。

## 原理

``` mermaid
flowchart LR
    G["good 已知正常的提交"] --> M1["测试中点"]
    M1 -->|"正常"| R1["取后半段"]
    M1 -->|"异常"| R2["取前半段"]
    R1 --> M2["再测试中点"]
    R2 --> M2
    M2 --> F["缩小到单个提交 first bad commit"]
```

图中：给定一个"好"的旧提交和一个"坏"的新提交，Git 每次检出**区间正中间**的提交让你测试；你回答 good 或
bad，区间减半，重复直到只剩一个提交——**第一个坏提交**。

用到的数学：每次把候选区间减半，所以步数约为

$$ k = \\lceil \\log\_2 N \\rceil $$

其中：

  - $N$：好提交与坏提交之间的提交数量。
  - $k$：最多需要测试的次数，例如 $N=1000$ 时 $k=10$。

## 手动二分

``` bash
git bisect start
git bisect bad                     # 当前版本有问题（默认 HEAD）
git bisect good v1.2               # 已知正常的版本（标签、哈希或分支）
# Git 检出中间提交：Bisecting: 12 revisions left to test after this (roughly 4 steps)
# 构建并测试，然后告诉 Git：
git bisect good                    # 这个版本正常
git bisect bad                     # 这个版本异常
git bisect skip                    # 无法测试（比如这版本编译不过），跳过
# ... 重复，最终输出：
# a1b2c3d is the first bad commit
git show a1b2c3d                   # 查看引入 bug 的改动
git bisect log                     # 查看过程记录
git bisect reset                   # 结束，回到原来的分支
```

## 自动二分（推荐）

写一个**测试脚本**，退出码决定好坏，让 Git 自动跑完：

``` bash
git bisect start HEAD v1.2
git bisect run ./test.sh
```

| 脚本退出码             | 含义            |
| ----------------- | ------------- |
| `0`               | 好（good）       |
| `1`\~`127`（除 125） | 坏（bad）        |
| `125`             | 无法测试，跳过（skip） |
| ≥ `128`           | 中止 bisect     |

``` bash
#!/bin/sh
# test.sh：构建失败视为 skip，复现 bug 的测试失败视为 bad
make -j8 >/dev/null 2>&1 || exit 125
./run_repro_case || exit 1
exit 0
```

也可以直接用命令：`git bisect run sh -c 'make && ./app --check'`，`git bisect run
pytest tests/test_bug.py -x`。

## 实用技巧

| 场景              | 做法                                                                                |
| --------------- | --------------------------------------------------------------------------------- |
| 不知道哪个版本是好的      | 先用 `git log`/标签找一个较早且确认正常的版本（构建测试验证）                                              |
| 测试不稳定（偶发失败）     | 脚本里重复多次，只在**稳定失败**时返回 bad                                                         |
| 有无法编译的区间        | 返回 125 跳过；若 skip 太多，Git 可能无法给出唯一结果                                                |
| 只关心某目录的改动       | `git bisect start -- path/dir`，只考虑影响该路径的提交                                        |
| 好坏语义反转（找"谁修好了"） | `git bisect start --term-old broken --term-new fixed`，用 `git bisect fixed/broken` |
| 合并提交很多          | `git bisect start --first-parent` 只沿主线二分                                          |
| 在子模块/依赖中        | 对每个检出点运行 `git submodule update` 再测试，见 [submodule](0114_Tools_Git_submodule.md)    |

## 保证二分有效的前提

1.  **好提交确实好、坏提交确实坏**：测试要可靠地复现；先在两端各验证一次。
2.  **提交粒度小且每个提交可构建**：若中间有大量不能编译的提交，二分效率低——这也是整理提交、保持每个提交自洽的理由，见 [交互式
    rebase](0466_Tools_Git_InteractiveRebase.md)。
3.  **问题由单个提交引入**；若是多个提交共同作用，结果可能指向最后一个。
4.  工作区保持干净：bisect 会切换提交，先 `stash`，见 [stash](0331_Tools_Git_stash.md)。

## 后续：定位后做什么

``` bash
git show a1b2c3d                    # 看改动
git log -1 --format=%an a1b2c3d     # 作者，与其沟通
git revert a1b2c3d                  # 若应回退，见 revert
git blame -L 40,60 src/a.c          # 结合 blame 看具体行
```

引入 bug 的提交说明常包含相关 issue 与上下文，有助于理解该行为的初衷，从而做出**正确修复**而不是简单回退；此技巧在 Linux
内核回归排查中非常常见，见 [git
与补丁](https://junxnone.github.io/linux/#/0467_Driver_Dev_Patch)。

## 常见问题

1.  **`bisect` 过程中想换个好版本**：`git bisect reset` 重新开始，或 `git bisect good
    <新哈希>` 添加。
2.  **结果指向合并提交**：用 `--first-parent` 重新二分，或检查合并的两个分支。
3.  **构建要几十分钟**：先用 `ccache`（见 [ccache
    加速](0517_Build_ccache.md)）和增量构建；把复现步骤缩到最小。
4.  **中途退出后继续**：`git bisect log > log.txt`，以后 `git bisect replay
    log.txt`。
5.  **脚本里怎么区分好坏**：只依赖退出码；输出信息可打印到 stderr 便于调试。

## 相关文章

  - [git log](0459_Tools_Git_log.md)
  - [交互式 rebase 整理提交](0466_Tools_Git_InteractiveRebase.md)
  - [revert](0461_Tools_Git_revert.md)
  - [stash](0331_Tools_Git_stash.md)

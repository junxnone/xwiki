-----

| Title     | Tools Git Refs                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:31:22Z`                               |
| Updated @ | `2026-11-30T19:31:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/476) |

-----

# refs 与 HEAD

[对象模型](0475_Tools_Git_Objects.md) 里提交由哈希标识，但没人愿意记 40
位十六进制。**引用（ref）**就是给提交起的**可读名字**：分支名、标签名、远程跟踪分支都是
ref；**`HEAD`** 是一个特殊的 ref，表示"**你当前所处的位置**"。理解它们，就理解了
`checkout`、`reset`、`detached HEAD` 等一系列概念。

## ref 的本质

ref 就是 `.git/refs/` 下的**普通文本文件**，内容是一个提交哈希：

``` bash
cat .git/refs/heads/main               # a1b2c3d4e5f6...（41 字节）
cat .git/refs/tags/v1.0
cat .git/refs/remotes/origin/main
git for-each-ref                        # 列出所有 ref
git show-ref                            # 同上，简洁
git rev-parse main                      # 解析名字为完整哈希
```

``` mermaid
flowchart LR
    HEAD["HEAD"] -->|"符号引用"| M["refs/heads/main"]
    M --> C3["commit C"]
    C3 --> C2["commit B"] --> C1["commit A"]
    F["refs/heads/feature"] --> C2
    T["refs/tags/v1.0"] --> C1
    O["refs/remotes/origin/main"] --> C2
```

图中：`main`、`feature`、`v1.0`、`origin/main` 都只是指向某个提交的指针；**`HEAD`
通常指向一个分支**（符号引用），所以你提交时**当前分支的指针随之前移**。

| ref 类型 | 路径                      | 说明                                            |
| ------ | ----------------------- | --------------------------------------------- |
| 本地分支   | `refs/heads/<名>`        | 提交时自动前移                                       |
| 远程跟踪分支 | `refs/remotes/<远程>/<名>` | 记录上次 `fetch` 时远程的状态，不能直接提交                    |
| 标签     | `refs/tags/<名>`         | 轻量标签固定不动，见 [tag](0116_Tools_Git_tag.md)       |
| stash  | `refs/stash`            | 见 [stash](0331_Tools_Git_stash.md)            |
| `HEAD` | `.git/HEAD`             | 当前位置；其他：`ORIG_HEAD`、`FETCH_HEAD`、`MERGE_HEAD` |

## HEAD

``` bash
cat .git/HEAD
# ref: refs/heads/main        ← 符号引用：HEAD 指向分支 main
git symbolic-ref HEAD         # refs/heads/main
git rev-parse HEAD            # HEAD 指向的提交哈希
```

三个相关的临时 ref：

| 名字           | 含义                                                                                                         |
| ------------ | ---------------------------------------------------------------------------------------------------------- |
| `ORIG_HEAD`  | 危险操作（`reset`、`merge`、`rebase`）前的 HEAD，便于撤销：`git reset --hard ORIG_HEAD`，见 [reset](0460_Tools_Git_reset.md) |
| `FETCH_HEAD` | 最近一次 `fetch` 取回的远程分支末端                                                                                     |
| `MERGE_HEAD` | 正在进行的合并中，被合并的提交                                                                                            |

## detached HEAD

HEAD 也可以**直接指向某个提交**而不经过分支，这叫**分离头指针（detached HEAD）**：

``` bash
git switch --detach v1.0              # 或 git checkout v1.0 / git checkout a1b2c3d
cat .git/HEAD                         # a1b2c3d4...（直接是哈希）
# 提示：You are in 'detached HEAD' state.
```

``` mermaid
flowchart LR
    subgraph N1["正常"]
        H1["HEAD"] --> M1["main"] --> A1["commit"]
    end
    subgraph D1["分离"]
        H2["HEAD"] --> A2["commit v1.0"]
    end
```

图中：左侧 HEAD 经分支指向提交；右侧 HEAD 直接指向提交。在分离状态下**新提交没有分支保护**，一旦切走就只能靠
[reflog](0463_Tools_Git_reflog.md) 找回。

适用：查看旧版本、编译某个标签、`bisect`；**想保留改动就建分支**：

``` bash
git switch -c rescue                  # 在当前分离位置创建分支，保存提交
git switch main                       # 或直接回到分支，丢弃分离状态下的提交（可由 reflog 找回）
```

## 相对引用语法

| 写法                              | 含义                                    |
| ------------------------------- | ------------------------------------- |
| `HEAD~` / `HEAD~1`              | 第一父提交（上一个）                            |
| `HEAD~3`                        | 沿**第一父**向上 3 代                        |
| `HEAD^` / `HEAD^2`              | 合并提交的第一 / 第二个父                        |
| `main@{yesterday}` / `HEAD@{2}` | reflog 中的历史位置                         |
| `v1.0^{commit}` / `HEAD^{tree}` | 取对象类型                                 |
| `main..feature`                 | 范围，见 [git log](0459_Tools_Git_log.md) |
| `:/修复`                          | 说明匹配"修复"的最近提交                         |
| `HEAD:path/file`                | 某提交中的文件                               |

``` bash
git show HEAD~2
git diff HEAD~3 HEAD -- src/
git log main..origin/main
git rev-parse --short HEAD
git describe --tags                   # 基于最近标签的描述：v1.2-14-g1a2b3c4
```

`~` 与 `^` 区别仅在**合并提交**上：`~N` 沿第一父链走 N 步；`^N` 是选第 N 个父。

## 创建、移动与删除 ref

``` bash
git branch feature a1b2c3d            # 创建分支（本质：写一个文件）
git branch -f feature HEAD~2          # 强制移动分支
git update-ref refs/heads/test a1b2c3d     # 底层命令直接创建/更新
git branch -d feature                 # 删除分支
git tag -d v1.0
git push origin --delete feature      # 删除远程分支
git pack-refs --all                   # ref 太多时打包进 .git/packed-refs
```

## 常见问题

1.  **分支"包含"提交是什么意思**：从分支指针沿父链能到达该提交。`git branch --contains <commit>`。
2.  **远程分支 `origin/main` 为什么不会自动更新**：它是本地记录，需要 `git fetch` 更新。
3.  **改了 HEAD 导致仓库"坏了"**：`.git/HEAD` 内容必须是 `ref: refs/heads/...` 或有效哈希。
4.  **`HEAD~` 在 Windows cmd 里报错**：`^` 是转义符，用 `HEAD~1` 或加引号 `"HEAD^"`。
5.  **分支名可以有斜杠吗**：可以（`feature/login`），在磁盘上表现为目录，注意不能同时存在 `feature` 与
    `feature/x`。

## 相关文章

  - [对象模型](0475_Tools_Git_Objects.md)
  - [reflog 找回提交](0463_Tools_Git_reflog.md)
  - [branch](0115_Tools_Git_branch.md)
  - [reset](0460_Tools_Git_reset.md)

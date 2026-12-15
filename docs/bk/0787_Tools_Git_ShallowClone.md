-----

| Title     | Tools Git ShallowClone                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:37:20Z`                               |
| Updated @ | `2026-12-15T09:59:55Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/787) |

-----

# 浅克隆 shallow clone

浅克隆只下载最近的若干次提交，而不是完整历史。对只需要构建最新代码的场景（CI、一次性查看）能显著减少下载量与磁盘占用。

## 基本用法

``` bash
git clone --depth 1 https://github.com/org/repo.git        # 只要最新一次提交
git clone --depth 50 --branch v1.2.0 --single-branch URL   # 指定标签与深度
git clone --shallow-since=2024-01-01 URL                    # 按时间截断
```

| 选项                  | 含义                      |
| ------------------- | ----------------------- |
| `--depth N`         | 每个分支最多取 N 个提交           |
| `--single-branch`   | 只获取一个分支（`--depth` 默认隐含） |
| `--shallow-since`   | 取某日期之后的历史               |
| `--shallow-exclude` | 排除某个标签或分支及其祖先           |
| `--no-tags`         | 不下载标签，进一步减小体积           |

## 在已有浅克隆上调整

``` bash
git fetch --deepen 100         # 再多取 100 层历史
git fetch --unshallow          # 转为完整克隆
git fetch --depth 1 origin <sha>   # 只取某个提交
```

## 原理

浅克隆会在 `.git/shallow` 文件里记录**历史的边界提交**（假装它们没有父提交）：

    完整历史:  A ── B ── C ── D ── E(HEAD)
    --depth 2:                 D ── E     .git/shallow 记录 D

服务器在协商阶段根据客户端声明的 `deepen` 请求，只打包边界以内可达的对象。因此：

  - `git log` 只能看到边界以内的提交。
  - 边界提交被当作根提交，`git blame` 会把更早的改动都归到它身上。
  - 浅克隆可以 fetch，也可以 push，但某些操作（如从浅仓库克隆）受限。

## 局限

  - 无法完整使用 `git bisect`、`git log` 搜索旧历史。
  - `git describe` 可能因缺少标签而得不到版本号，CI 里需要 `--tags` 或 `--unshallow`。
  - 合并基础（merge base）可能缺失，导致 `git diff origin/main...HEAD` 失败，需要加深历史。

## 在 CI 中使用

CI 通常只需最新代码，浅克隆能明显缩短检出时间。GitHub Actions 的 `actions/checkout` 默认就是
`fetch-depth: 1`；需要完整历史（生成变更日志、版本号）时设置 `fetch-depth: 0`。更多加速手段见
[浅克隆与稀疏检出加速 CI](0852_Tools_Git_CIClone.md)。

## Reference

  - [git-clone
    --depth](https://git-scm.com/docs/git-clone#Documentation/git-clone.txt---depthltdepthgt)
  - [Get up to speed with partial clone and shallow
    clone](https://github.blog/open-source/git/get-up-to-speed-with-partial-clone-and-shallow-clone/)

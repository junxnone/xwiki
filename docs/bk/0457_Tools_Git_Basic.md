-----

| Title     | Tools Git Basic                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:19:47Z`                               |
| Updated @ | `2026-11-30T19:19:47Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/457) |

-----

# init clone add commit

最基础的四个动作：**`init`/`clone`** 获得一个仓库，**`add`** 把改动放入暂存区，**`commit`**
把暂存区固化为一次提交。配套的 `status`、`log` 用于观察。三个区域的关系见 [工作区 暂存区
仓库](0456_Tools_Git_Areas.md)，首次使用前请先完成 [Git
配置](0112_Tools_Git_config.md)（用户名与邮箱）。

## 获得仓库

``` bash
git init                           # 在当前目录创建仓库（生成 .git）
git init -b main myproj            # 新建目录并指定初始分支名
git clone https://github.com/u/r.git            # 克隆远程仓库（完整历史）
git clone git@github.com:u/r.git mydir          # SSH 地址，指定目录名，见 SSH Key
git clone --depth 1 URL            # 浅克隆：只要最近 1 次提交，节省时间
git clone --branch v1.0 URL        # 指定分支或标签
git clone --recurse-submodules URL # 同时克隆子模块，见 submodule
```

`clone` 会自动设置名为 `origin` 的远程，并检出默认分支；SSH 认证见 [SSH
Key](0123_Tools_Github_SSHKey.md)，代理见 [Git
代理](0113_Tools_Git_config_proxy.md)，更多克隆方式见
[sparse-checkout](0474_Tools_Git_SparseCheckout.md)。

## 日常循环

``` mermaid
flowchart LR
    A["修改文件"] --> B["git status 查看状态"]
    B --> C["git diff 查看改动"]
    C --> D["git add 暂存"]
    D --> E["git commit 提交"]
    E --> F["git push 推送"]
    F --> A
```

图中：这是一天里最常重复的循环——改、看、暂存、提交、推送；`status` 与 `diff` 是随时可用的"眼睛"。

``` bash
git status                  # 当前状态；-s 精简输出
git add a.txt b.txt         # 暂存指定文件
git add src/                # 暂存目录
git add .                   # 暂存当前目录下所有改动（含新文件）
git add -p                  # 按块选择
git commit -m "feat: add login page"     # 提交，-m 指定说明
git commit                  # 不带 -m：打开编辑器写多行说明
git commit -am "fix typo"   # 暂存已跟踪文件修改并提交（不含新文件）
git commit --amend          # 修改最近一次提交（说明或内容），尚未推送时使用
git push -u origin main     # 首次推送并设置上游，之后只需 git push
git pull                    # 拉取并合并远程更新（fetch + merge）
```

## 写好一次提交

| 要点             | 说明                                                                    |
| -------------- | --------------------------------------------------------------------- |
| 一次提交只做一件事      | 便于评审、回退、`bisect`，见 [bisect](0471_Tools_Git_bisect.md)                 |
| 标题 ≤ 50 字符，祈使句 | "Add login page" 而不是 "Added..."                                       |
| 标题与正文空一行       | 正文说明**为什么**这样改，而不是改了什么                                                |
| 遵循团队规范         | 如 `feat:`/`fix:` 前缀，见 [提交信息规范](0469_Tools_Git_ConventionalCommits.md) |
| 提交前看一眼 diff    | `git diff --staged`，避免误提交调试代码与密钥                                      |

## 常用辅助

``` bash
git status -sb              # 精简并显示分支与领先/落后
git log --oneline -5        # 最近 5 条，见 git log
git show                    # 查看最近一次提交
git rm file                 # 删除文件并暂存
git mv old new              # 重命名并暂存
git remote -v               # 查看远程
git config --global init.defaultBranch main     # 新仓库默认分支名
```

## 常见问题

1.  **提示 `Please tell me who you are`**：未配置用户名邮箱，见 [Git
    配置](0112_Tools_Git_config.md)。
2.  **`git add .` 加入了不该加的文件**：配置
    [.gitignore](0458_Tools_Git_ignore.md)；已暂存的用 `git restore
    --staged 文件`，见 [restore 与 switch](0462_Tools_Git_restore.md)。
3.  **提交写错了**：未推送用 `git commit --amend`；已推送见
    [revert](0461_Tools_Git_revert.md)、[reset](0460_Tools_Git_reset.md)。
4.  **`push` 被拒绝（rejected, non-fast-forward）**：远程有新提交，先 `git pull
    --rebase` 再推送，见 [rebase](0274_Tools_Git_Rebase.md)。
5.  **想只提交文件的一部分**：`git add -p`。
6.  **空目录不能提交**：Git 只跟踪文件，放一个占位文件如 `.gitkeep`。

## 相关文章

  - [工作区 暂存区 仓库](0456_Tools_Git_Areas.md)
  - [.gitignore](0458_Tools_Git_ignore.md)
  - [git log](0459_Tools_Git_log.md)
  - [Git 概览](0111_Tools_Git.md)

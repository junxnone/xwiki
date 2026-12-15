-----

| Title     | Tools Git lazygit                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:59:07Z`                               |
| Updated @ | `2026-12-15T10:02:55Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/879) |

-----

# lazygit 与 tig

在终端里使用 Git，既不想一直敲长命令，又不想离开终端打开图形界面时，可以使用 TUI（文本界面）工具。**lazygit**
是功能完整的交互式界面，**tig** 是偏浏览的只读为主的历史查看器。

## lazygit

### 安装

``` bash
# macOS
brew install lazygit
# Windows
winget install JesseDuffield.lazygit      # 或 scoop install lazygit
# Debian/Ubuntu（较新版本）
sudo apt install lazygit
# Go
go install github.com/jesseduffield/lazygit@latest
```

在任意仓库里执行 `lazygit` 即可。

### 界面布局

    ┌ Status ──────┬ 主视图：diff / 日志 / 冲突 ┐
    │ Files        │                              │
    │ Local branches                              │
    │ Commits                                     │
    │ Stash        │                              │
    └──────────────┴──────────────────────────────┘

左侧是多个面板（Status、Files、Branches、Commits、Stash），用 `Tab` 或数字键 `1`\~`5`
切换，`?` 查看当前面板可用快捷键。

### 常用快捷键

| 面板       | 键          | 作用                                   |
| -------- | ---------- | ------------------------------------ |
| Files    | `Space`    | 暂存 / 取消暂存文件                          |
| Files    | `Enter`    | 进入逐块 / 逐行暂存                          |
| Files    | `c`        | 提交；`A` 修正（amend）上一个提交                |
| Files    | `d`        | 丢弃改动                                 |
| 全局       | `P` / `p`  | push / pull                          |
| Branches | `Space`    | 检出分支；`n` 新建；`M` 合并；`r` rebase        |
| Commits  | `s`        | squash；`f` fixup；`r` reword；`d` drop |
| Commits  | `Ctrl+j/k` | 上移 / 下移提交（重排）                        |
| Commits  | `e`        | 编辑该提交（交互式变基的 edit）                   |
| Commits  | `C` / `V`  | cherry-pick 复制 / 粘贴                  |
| 全局       | `z`        | **撤销**（基于 reflog）                    |
| 全局       | `x`        | 打开命令菜单                               |
| 全局       | `q`        | 退出                                   |

**lazygit 的最大价值在于把交互式变基、逐行暂存、cherry-pick 这些麻烦的操作变成几次按键**。例如重排/合并提交，在
Commits 面板里直接用 `Ctrl+j`、`s` 完成，对应 [拆分 合并
重排提交](0806_Tools_Git_RewriteCommits.md) 的全部功能，并且可以随时用 `z` 撤销。

### 配置

`~/.config/lazygit/config.yml`（Windows 在 `%APPDATA%\lazygit`）：

``` yaml
gui:
  nerdFontsVersion: "3"
  showFileTree: true
git:
  paging:
    colorArg: always
    pager: delta --dark --paging=never       # 使用 delta 美化 diff
customCommands:
  - key: "C"
    context: "files"
    command: "git commit -m 'wip'"
    description: "快速 WIP 提交"
```

## tig

tig 是 ncurses 的 Git 浏览器，**启动快、适合翻看历史**。

``` bash
brew install tig        # 或 apt install tig
tig                     # 查看提交历史
tig status              # 类似 git status，按 u 暂存/取消暂存
tig blame path/to/file  # 逐行 blame
tig show <sha>
tig log -- path/        # 某路径的历史
tig refs                # 分支与标签
```

常用键：`Enter` 打开详情，`j/k` 移动，`/` 搜索，`d` 在 diff 与列表间切换，`q` 返回，`R` 刷新，`h` 帮助。

## 对比

|        | lazygit      | tig        | 命令行      |
| ------ | ------------ | ---------- | -------- |
| 主要用途   | 完整的日常 Git 操作 | 历史浏览、blame | 精确、脚本化   |
| 学习成本   | 低到中          | 低          | 取决于熟练度   |
| 修改历史   | 强（变基、重排）     | 弱          | 强但繁琐     |
| 暂存部分改动 | 强            | 支持         | `add -p` |
| 依赖     | 单个二进制        | ncurses    | —        |

## 相关工具

  - **delta**、**diff-so-fancy**：美化 diff 输出，lazygit 与命令行均可使用。
  - **gitui**（Rust 编写，速度快）：与 lazygit 类似的另一款 TUI。
  - **fzf** 集成：用模糊搜索选择分支、提交（`git branch | fzf`）。
  - 别名简化：见 [别名 alias](0781_Tools_Git_Alias.md)。

## 使用建议

  - 把 lazygit 当作**日常主力**，遇到需要精确控制的操作再回到命令行。
  - 通过 `z` 撤销与 [reflog](0463_Tools_Git_reflog.md) 兜底，可以大胆尝试变基。
  - 在远程服务器、SSH 会话里，TUI 比图形客户端更适用；图形客户端的比较见 [Git
    图形客户端对比](0877_Tools_Git_GUI.md)。

## Reference

  - [lazygit](https://github.com/jesseduffield/lazygit)
  - [tig](https://jonas.github.io/tig/)

-----

| Title     | Tools Git VSCode                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:59:06Z`                               |
| Updated @ | `2026-12-15T10:02:53Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/878) |

-----

# VS Code 的 Git 集成

VS Code 内置了 Git 支持，无需额外安装插件即可完成日常的暂存、提交、分支、diff
与冲突解决。配合少量扩展，可以覆盖大部分图形客户端的功能。

## 源代码管理视图

左侧活动栏的 **Source Control**（`Ctrl+Shift+G`）：

| 功能               | 操作                                           |
| ---------------- | -------------------------------------------- |
| 查看变更             | 列出 Changes、Staged Changes、Merge Changes      |
| 暂存 / 取消暂存        | 文件旁 `+` / `-`；也可以在 diff 里选中若干行后暂存            |
| 提交               | 输入信息后 `Ctrl+Enter`；下拉菜单有 Amend、Commit & Push |
| 对比               | 点击文件打开左右 diff，行内改动高亮                         |
| 放弃改动             | 文件旁的撤销按钮（**不可恢复**）                           |
| 分支               | 左下角状态栏点击分支名切换、创建、删除                          |
| 同步               | 状态栏循环箭头（pull + push）                         |
| Stash、Tag、Remote | 视图 `...` 菜单                                  |

按行/块暂存相当于 `git add -p`，可以把一次编辑拆成多个原子提交，见
[小步提交](0819_Tools_Git_SmallCommits.md)。

## 冲突解决

合并冲突的文件中，编辑器在冲突块上方提供 CodeLens：`Accept Current Change`、`Accept Incoming
Change`、`Accept Both Changes`、`Compare Changes`。较新的版本提供
**三方合并编辑器**（Merge Editor）：左右为两侧版本，下方为结果，可逐块勾选。

也可以把 VS Code 配置为 Git 的外部工具：

``` bash
git config --global core.editor "code --wait"
git config --global merge.tool vscode
git config --global mergetool.vscode.cmd 'code --wait --merge $REMOTE $LOCAL $BASE $MERGED'
git config --global diff.tool vscode
git config --global difftool.vscode.cmd 'code --wait --diff $LOCAL $REMOTE'
```

详细说明见 [差异与合并工具](0782_Tools_Git_DiffMergeTool.md)。

## 常用设置

在 `settings.json` 中：

``` json
{
  "git.autofetch": true,
  "git.confirmSync": false,
  "git.enableSmartCommit": false,
  "git.pruneOnFetch": true,
  "git.rebaseWhenSync": true,
  "git.openRepositoryInParentFolders": "always",
  "diffEditor.ignoreTrimWhitespace": false,
  "scm.defaultViewMode": "tree"
}
```

| 设置                      | 作用                      |
| ----------------------- | ----------------------- |
| `git.autofetch`         | 后台定期 fetch，状态栏显示领先/落后数  |
| `git.rebaseWhenSync`    | “同步”使用 rebase 而不是 merge |
| `git.pruneOnFetch`      | fetch 时清理过期的远程分支        |
| `git.enableSmartCommit` | 无暂存时提交所有改动（容易误提交，建议关闭）  |

## 推荐扩展

| 扩展                       | 功能                                                                          |
| ------------------------ | --------------------------------------------------------------------------- |
| **GitLens**              | 行内 blame、文件/行历史、提交图、比较分支，是最常用的增强                                            |
| **Git Graph**            | 绘制分支图，右键执行 merge、rebase、cherry-pick 等                                       |
| **GitHub Pull Requests** | 在编辑器内评审和创建 PR、管理 Issue，见 [Pull Requests](0301_Tools_Github_PullRequests.md) |
| **GitHub Actions**       | 查看与管理工作流运行                                                                  |
| **Git History**          | 文件与行的历史浏览                                                                   |
| **Conventional Commits** | 引导式生成符合 [规范的提交信息](0469_Tools_Git_ConventionalCommits.md)                    |

行内 blame 的原理与技巧见 [git blame](0789_Tools_Git_blame.md)。扩展的安装管理见 [VS Code
扩展](0488_Tools_VSCode_Extensions.md)。

## 远程与容器环境

  - **Remote - SSH / WSL / Containers**：在远程机器或容器内使用与本地一致的 Git 体验，见 [VS
    Code Remote](0489_Tools_VSCode_Remote.md)。
  - 容器里使用宿主机的 Git 凭据与 SSH agent：VS Code 会自动转发，见
    [凭据管理](0783_Tools_Git_Credential.md)。
  - 云端开发环境见 [Codespaces](0859_Tools_Github_Codespaces.md)。

## 大仓库与性能

  - 工作区文件很多时，状态刷新变慢，可开启 `core.fsmonitor`，见
    [fsmonitor](0851_Tools_Git_FSMonitor.md)。
  - `"git.untrackedChanges": "hidden"` 可隐藏未跟踪文件。
  - 设置 `files.watcherExclude`、`search.exclude` 排除 `node_modules`、构建目录。

## 常见问题

| 现象                 | 处理                                                                                 |
| ------------------ | ---------------------------------------------------------------------------------- |
| 提示 “Git not found” | 安装 Git 或设置 `git.path`                                                              |
| 提交时卡住              | 编辑器被设为 `core.editor` 且未加 `--wait`；或 GPG 签名等待口令，见 [签名提交](0816_Tools_Git_Signing.md) |
| 每次都要输入密码           | 配置 credential helper                                                               |
| 状态栏显示的分支与终端不一致     | 工作区中有多个仓库，检查 `git.repositoryScanMaxDepth`                                          |
| 多根工作区看不到某个仓库       | 检查 `git.autoRepositoryDetection`                                                   |

## Reference

  - [VS Code Docs - Source
    Control](https://code.visualstudio.com/docs/sourcecontrol/overview)
  - [GitLens](https://gitlens.amod.io/)

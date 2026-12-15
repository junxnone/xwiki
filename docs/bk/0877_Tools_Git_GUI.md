-----

| Title     | Tools Git GUI                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:59:04Z`                               |
| Updated @ | `2026-12-15T10:02:51Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/877) |

-----

# Git 图形客户端对比

图形客户端在**可视化历史、挑选改动、处理冲突**方面比命令行直观。选择哪一个，取决于平台、工作流和对高级功能的需求。无论用哪个，理解底层命令仍然有助于排错。

## 常见客户端

| 客户端                | 平台                      | 价格          | 特点                                                      |
| ------------------ | ----------------------- | ----------- | ------------------------------------------------------- |
| **GitHub Desktop** | Windows / macOS         | 免费          | 界面简洁，上手最快，与 GitHub 集成好；高级功能少                            |
| **Sourcetree**     | Windows / macOS         | 免费          | 功能全面，内置 Git Flow、子模块支持；有时较慢                             |
| **GitKraken**      | Windows / macOS / Linux | 免费 / 付费     | 图形化分支图突出，拖拽操作；私有仓库需付费                                   |
| **Fork**           | Windows / macOS         | 一次性买断       | 速度快，界面清爽，交互式变基友好                                        |
| **TortoiseGit**    | Windows                 | 免费          | 集成在资源管理器右键菜单                                            |
| **SmartGit**       | 全平台                     | 个人免费 / 商用付费 | 功能强，适合复杂场景                                              |
| **Git GUI / gitk** | 随 Git 附带                | 免费          | 轻量、无需安装，但界面朴素                                           |
| **Tower**          | Windows / macOS         | 付费          | 面向专业用户的完整功能与撤销支持                                        |
| **IDE 内置**         | —                       | —           | VS Code、JetBrains（IntelliJ/PyCharm/CLion）、Visual Studio |

IDE 内置的 Git 工具和插件见 [VS Code 的 Git 集成](0878_Tools_Git_VSCode.md)。

## 选择要点

### 功能清单

| 功能                      | 重要性                                     |
| ----------------------- | --------------------------------------- |
| 可读的提交历史图（`log --graph`） | 高                                       |
| 逐块（hunk）、逐行暂存（`add -p`） | 高                                       |
| 三方合并与冲突解决界面             | 高                                       |
| 交互式变基、amend、cherry-pick | 中                                       |
| 子模块、LFS、worktree        | 视项目而定                                   |
| 多账号与 SSH / HTTPS 凭据管理   | 视情况                                     |
| 提交签名                    | 视情况，见 [签名提交](0816_Tools_Git_Signing.md) |
| 性能（大仓库打开速度）             | 视仓库大小                                   |

### 场景建议

| 场景                      | 推荐                                              |
| ----------------------- | ----------------------------------------------- |
| 刚学 Git、主要在 GitHub 上协作   | GitHub Desktop                                  |
| 想看清复杂的分支结构              | GitKraken、Fork、Sourcetree                       |
| Windows 且习惯资源管理器        | TortoiseGit                                     |
| 已使用 VS Code / JetBrains | IDE 内置功能 + 少量扩展                                 |
| 大型仓库、追求速度               | 命令行 + [lazygit](0879_Tools_Git_lazygit.md)      |
| 需要 Git Flow 辅助          | Sourcetree，见 [Git Flow](0467_Tools_Git_Flow.md) |

## 图形工具的局限

  - 不同客户端对同一操作的叫法与默认行为不一样，如 “Pull” 可能是 merge 也可能是 rebase。
  - 屏蔽了细节，出问题时难以判断真实状态，应当能回到命令行执行 `git status`、`git reflog`，见
    [reflog](0463_Tools_Git_reflog.md)。
  - 自动 fetch、自动 stash 等“智能”功能偶尔造成意外。
  - 自带 Git 的客户端版本可能与系统 Git 不同，配置（`.gitconfig`）是共享的，但行为可能有差异。

## 使用建议

1.  用图形工具做**浏览与挑选**（历史、diff、部分暂存、冲突解决），用命令行做**精确与批量**的操作。
2.  在客户端设置中使用系统 Git，避免多个版本并存。
3.  统一团队的默认行为：`pull.rebase`、`push.autoSetupRemote` 等写入全局配置，见 [Git
    配置](0112_Tools_Git_config.md)。
4.  合并冲突时配置外部合并工具，见 [差异与合并工具](0782_Tools_Git_DiffMergeTool.md)。
5.  安装见 [安装 Git 与图形客户端](0779_Tools_Git_Install.md)。

## Reference

  - [Git - GUI Clients](https://git-scm.com/downloads/guis)
  - [Pro Git - Graphical
    Interfaces](https://git-scm.com/book/en/v2/Appendix-A:-Git-in-Other-Environments-Graphical-Interfaces)

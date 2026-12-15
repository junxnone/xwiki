-----

| Title     | Tools Git RoadMap                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T15:49:58Z`                               |
| Updated @ | `2026-12-15T10:04:29Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/454) |

-----

# Git RoadMap

> Git 专题路线：从**概念与日常操作**，到**分支与协作工作流**、**内部原理**、**仓库维护与排障**，再到
> **GitHub/GitLab 协作与自动化**。已有文章直接链接，`[ ]` 是规划中尚未成文的内容。开发工具总览见 [开发工具
> RoadMap](/0337_Programing_DevTools_RoadMap)。

## 1 入门

  - 概念
      - [x] [VCS 版本控制](/0275_X_VCS)
      - [x] [Git 概览](/0111_Tools_Git)
      - [x] [集中式与分布式版本控制](/0455_Tools_Git_Distributed)
      - [x] [Git 的设计思想 快照而非差异](/0778_Tools_Git_Snapshot)
      - [x] [安装 Git 与图形客户端](/0779_Tools_Git_Install)
  - 配置
      - [x] [Git 配置](/0112_Tools_Git_config)
      - [x] [Git 代理](/0113_Tools_Git_config_proxy)
      - [x] [Git Bash](/0256_Tools_Git_Bash)
      - [x] [用户名与邮箱 全局与仓库级配置](/0780_Tools_Git_UserConfig)
      - [x] [别名 alias](/0781_Tools_Git_Alias)
      - [x] [编辑器 差异工具 合并工具配置](/0782_Tools_Git_DiffMergeTool)
      - [x] [凭据管理 credential helper](/0783_Tools_Git_Credential)
      - [x] [includeIf 多身份配置](/0784_Tools_Git_IncludeIf)
  - 基本操作
      - [x] [工作区 暂存区 仓库](/0456_Tools_Git_Areas)
      - [x] [init 与 clone](/0457_Tools_Git_Basic)
      - [x] [add 与 commit](/0457_Tools_Git_Basic)
      - [x] [status 与 log](/0459_Tools_Git_log)
      - [x] [.gitignore 与 .gitattributes](/0458_Tools_Git_ignore)
      - [x] [提交信息写法](/0785_Tools_Git_CommitMessage)
      - [x] [远程仓库 remote 与 push pull fetch](/0786_Tools_Git_Remote)
      - [x] [浅克隆与部分克隆](/0787_Tools_Git_ShallowClone)

## 2 查看与撤销

  - 查看
      - [x] [git diff](/0277_Tools_Git_diff)
      - [x] [git log 的格式与过滤](/0459_Tools_Git_log)
      - [x] [git show](/0788_Tools_Git_show)
      - [x] [git blame 与 git log -S -L](/0789_Tools_Git_blame)
      - [x] [git grep](/0791_Tools_Git_grep)
      - [x] [比较两个分支 两个提交](/0792_Tools_Git_Compare)
  - 撤销与恢复
      - [x] [移除暂存文件](/0119_Tools_Git_RMStageFile)
      - [x] [restore 与 switch](/0462_Tools_Git_restore)
      - [x] [reset 的三种模式](/0460_Tools_Git_reset)
      - [x] [revert](/0461_Tools_Git_revert)
      - [x] [commit --amend](/0793_Tools_Git_amend)
      - [x] [clean](/0794_Tools_Git_clean)
      - [x] [reflog 找回丢失的提交](/0463_Tools_Git_reflog)
      - [x] [撤销已推送的提交](/0795_Tools_Git_UndoPushed)
  - 文件与换行
      - [x] [行尾无换行](/0120_Tools_Git_NoNewline)
      - [x] [CRLF 与 LF](/0145_X_CRLF)
      - [x] [大小写敏感与文件重命名](/0796_Tools_Git_CaseRename)
      - [x] [文件权限与 filemode](/0797_Tools_Git_filemode)
      - [x] [中文路径与编码](/0798_Tools_Git_Encoding)

## 3 分支与合并

  - 分支
      - [x] [branch](/0115_Tools_Git_branch)
      - [x] [tag](/0116_Tools_Git_tag)
      - [x] [stash](/0331_Tools_Git_stash)
      - [x] [分支命名与管理](/0799_Tools_Git_BranchNaming)
      - [x] [远程分支与跟踪分支](/0800_Tools_Git_RemoteBranch)
      - [x] [删除与清理分支](/0801_Tools_Git_BranchCleanup)
  - 合并
      - [x] [merge 的原理 fast-forward 与三方合并](/0464_Tools_Git_merge)
      - [x] [冲突产生与解决](/0464_Tools_Git_merge)
      - [x] [merge 策略 ours theirs](/0802_Tools_Git_MergeStrategy)
      - [x] [撤销合并](/0803_Tools_Git_UndoMerge)
      - [x] [rerere 重用冲突解决](/0804_Tools_Git_rerere)
  - 变基与整理
      - [x] [rebase](/0274_Tools_Git_Rebase)
      - [x] [交互式 rebase 整理提交](/0466_Tools_Git_InteractiveRebase)
      - [x] [fixup 与 autosquash](/0466_Tools_Git_InteractiveRebase)
      - [x] [rebase 与 merge 的选择](/0805_Tools_Git_RebaseVsMerge)
      - [x] [cherry-pick](/0465_Tools_Git_CherryPick)
      - [x] [拆分 合并 重排提交](/0806_Tools_Git_RewriteCommits)
      - [x] [filter-repo 改写历史](/0807_Tools_Git_FilterRepo)

## 4 协作工作流

  - 工作流模型
      - [x] [集中式工作流](/0808_Tools_Git_CentralizedWorkflow)
      - [x] [功能分支工作流](/0809_Tools_Git_FeatureBranch)
      - [x] [Git Flow](/0467_Tools_Git_Flow)
      - [x] [GitHub Flow](/0810_Tools_Git_GithubFlow)
      - [x] [Trunk Based Development](/0468_Tools_Git_TrunkBased)
      - [x] [Fork 与 Pull Request 模型](/0811_Tools_Git_ForkPR)
      - [x] [发布分支与热修复](/0812_Tools_Git_ReleaseBranch)
  - 规范
      - [x] [提交信息规范 Conventional
        Commits](/0469_Tools_Git_ConventionalCommits)
      - [x] [分支保护与代码所有者 CODEOWNERS](/0813_Tools_Git_Codeowners)
      - [x] [语义化版本与 Tag 策略](/0814_Tools_Git_SemVer)
      - [x] [变更日志 CHANGELOG 生成](/0815_Tools_Git_Changelog)
      - [x] [签名提交 GPG SSH](/0816_Tools_Git_Signing)
  - 代码评审
      - [x] [Pull Request 最佳实践](/0817_Tools_Git_PRPractice)
      - [x] [代码评审流程与清单](/0818_Tools_Git_ReviewChecklist)
      - [x] [小步提交与大型变更拆分](/0819_Tools_Git_SmallCommits)
      - [x] [Squash merge 与 Rebase merge](/0820_Tools_Git_SquashMerge)

## 5 高级功能

  - 子仓库与大仓库
      - [x] [submodule](/0114_Tools_Git_submodule)
      - [x] [subtree](/0821_Tools_Git_subtree)
      - [x] [worktree](/0472_Tools_Git_worktree)
      - [x] [sparse-checkout](/0474_Tools_Git_SparseCheckout)
      - [x] [部分克隆 partial clone](/0822_Tools_Git_PartialClone)
      - [x] [Git LFS](/0473_Tools_Git_LFS)
      - [x] [monorepo 与 polyrepo](/0823_Tools_Git_Monorepo)
  - 导出与补丁
      - [x] [patch](/0226_Tools_Git_Patch)
      - [x] [archive](/0118_Tools_Git_archive)
      - [x] [format-patch 与 am](/0824_Tools_Git_FormatPatch)
      - [x] [bundle](/0825_Tools_Git_bundle)
  - 自动化与钩子
      - [x] [pre-commit](/0117_Tools_Git_precommit)
      - [x] [hooks 客户端与服务端](/0470_Tools_Git_hooks)
      - [x] [husky 与 lint-staged](/0826_Tools_Git_Husky)
      - [x] [提交前检查 格式化 与 密钥扫描](/0827_Tools_Git_PreCommitChecks)
  - 调试
      - [x] [bisect 二分定位问题提交](/0471_Tools_Git_bisect)
      - [x] [blame 追溯代码来源](/0789_Tools_Git_blame)
      - [x] [日志搜索 pickaxe](/0790_Tools_Git_Pickaxe)

## 6 原理

  - 对象模型
      - [x] [对象模型 blob tree commit tag](/0475_Tools_Git_Objects)
      - [x] [SHA-1 与 SHA-256](/0828_Tools_Git_SHA)
      - [x] [refs HEAD 与 detached HEAD](/0476_Tools_Git_Refs)
      - [x] [index 暂存区的结构](/0829_Tools_Git_Index)
      - [x] [packfile 与 delta 压缩](/0477_Tools_Git_packfile)
      - [x] [垃圾回收 gc 与 prune](/0830_Tools_Git_gc)
  - 内部命令
      - [x] [plumbing 与 porcelain 命令](/0831_Tools_Git_Plumbing)
      - [x] [cat-file hash-object
        update-index](/0832_Tools_Git_PlumbingCmds)
      - [x] [手工构造一个提交](/0833_Tools_Git_ManualCommit)
  - 传输与存储
      - [x] [传输协议 http ssh git](/0834_Tools_Git_Protocol)
      - [x] [fetch refspec 详解](/0835_Tools_Git_Refspec)
      - [x] [浅克隆与历史截断的原理](/0787_Tools_Git_ShallowClone)
      - [x] [提交图与提交图缓存 commit-graph](/0836_Tools_Git_CommitGraph)

## 7 维护与排障

  - 仓库维护
      - [x] [仓库体积过大的原因与瘦身](/0837_Tools_Git_RepoSize)
      - [x] [清理大文件 BFG filter-repo](/0838_Tools_Git_LargeFiles)
      - [x] [gc 与 fsck 检查](/0839_Tools_Git_fsck)
      - [x] [清理泄露的密钥](/0840_Tools_Git_LeakedSecrets)
      - [x] [迁移仓库与保留历史](/0841_Tools_Git_Migrate)
      - [x] [备份与镜像](/0842_Tools_Git_Mirror)
  - 常见问题
      - [x] [拒绝推送 non-fast-forward](/0843_Tools_Git_RejectedPush)
      - [x] [推送失败 与认证问题](/0844_Tools_Git_PushAuth)
      - [x] [detached HEAD 状态](/0845_Tools_Git_DetachedHEAD)
      - [x] [合并后丢失改动](/0846_Tools_Git_LostChanges)
      - [x] [误删分支或提交后恢复](/0847_Tools_Git_Recover)
      - [x] [文件名大小写冲突](/0796_Tools_Git_CaseRename)
      - [x] [换行符与权限造成的假改动](/0848_Tools_Git_FalseDiff)
      - [x] [提交者信息错误的批量修正](/0849_Tools_Git_FixAuthor)
  - 性能
      - [x] [大仓库性能优化](/0850_Tools_Git_Performance)
      - [x] [fsmonitor 与 untracked cache](/0851_Tools_Git_FSMonitor)
      - [x] [浅克隆与稀疏检出加速 CI](/0852_Tools_Git_CIClone)

## 8 GitHub

  - 基础
      - [x] [GitHub 概览](/0259_Tools_Github)
      - [x] [SSH Key](/0123_Tools_Github_SSHKey)
      - [x] [Personal Access Token](/0307_Tools_Github_Token)
      - [x] [多账号切换](/0329_Tools_Github_多账号切换)
  - 协作
      - [x] [Pull Requests](/0301_Tools_Github_PullRequests)
      - [x] [比较 branch 与 commit](/0236_Tools_Github_Compare)
      - [x] [fork 别人的 fork](/0267_Tools_Github_forkfork)
      - [x] [Issues 与标签](/0479_Tools_Github_Issues)
      - [x] [Projects 看板](/0479_Tools_Github_Issues)
      - [x] [Code Review 与评论建议](/0480_Tools_Github_CodeReview)
      - [x] [Releases 与 Assets](/0481_Tools_Github_Releases)
      - [x] [Discussions 与 Wiki](/0853_Tools_Github_Discussions)
      - [x] [仓库权限与团队](/0854_Tools_Github_Permissions)
  - 命令行与 API
      - [x] [gh CLI](/0478_Tools_Github_CLI)
      - [x] [GitHub REST API 与 GraphQL](/0855_Tools_Github_API)
      - [x] [Webhooks](/0856_Tools_Github_Webhooks)
      - [x] [GitHub Apps 与 OAuth](/0857_Tools_Github_Apps)
  - 其他
      - [x] [仓库备份](/0121_Tools_Github_backup)
      - [x] [GitHub Chrome 扩展](/0124_Tools_Github_ChromeExtensions)
      - [x]
        [Sourcegraph](/0125_Tools_Github_ChromeExtensions_Sourcegraph)
      - [x] [Dependabot 与密钥扫描](/0858_Tools_Github_Dependabot)
      - [x] [Codespaces](/0859_Tools_Github_Codespaces)
      - [x] [GitHub Packages](/0860_Tools_Github_Packages)

## 9 GitHub Pages

  - 站点
      - [x] [GitHub Pages](/0126_Tools_Github_Pages)
      - [x] [docsify](/0130_Tools_Github_Pages_docsify)
      - [x] [Jekyll](/0129_Tools_Github_Pages_jekyll)
      - [x] [Hugo](/0567_Tools_Github_Pages_Hugo)
      - [x] [VitePress](/0568_Tools_Github_Pages_VitePress)
      - [x] [镜像](/0128_Tools_Github_Pages_Mirror)
      - [x] [Debug](/0266_Tools_Github_Pages_Debug)
      - [x] [README 统计](/0127_Tools_Github_Pages_ReadmeStats)
      - [x] [自定义域名与 HTTPS](/0566_Tools_Github_Pages_CustomDomain)
      - [x] [Actions 部署 Pages](/0861_Tools_Github_Pages_Actions)
  - 个人站点
      - [x] [Markline](/0131_Tools_Github_Pages_Markline)
      - [x] [百度地图](/0132_Tools_Github_Pages_BaiduMap)
      - [x] [GeoJSON 地图](/0177_Tools_Github_Pages_GeojsonMap)

## 10 GitLab 与其他平台

  - GitLab
      - [x] [GitLab](/0133_Tools_Gitlab)
      - [x] [GitLab CI/CD](/0134_Tools_Gitlab_CICD)
      - [x] [GitLab Runner](/0482_Tools_Gitlab_Runner)
      - [x] [Merge Request 流程](/0862_Tools_Gitlab_MR)
      - [x] [自托管 GitLab](/0863_Tools_Gitlab_SelfHosted)
  - 其他
      - [x] [Gitea 与 Gogs 自托管](/0864_Tools_Git_Gitea)
      - [x] [Gerrit 代码评审](/0865_Tools_Git_Gerrit)
      - [x] [Bitbucket 与 Azure DevOps](/0866_Tools_Git_BitbucketAzure)
      - [x] [Gitee 与国内镜像](/0867_Tools_Git_Gitee)
      - [x] [代码托管平台对比](/0868_Tools_Git_Platforms)

## 11 CI/CD 与自动化

  - GitHub Actions
      - [x] [GitHub Actions](/0122_Tools_Github_actions)
      - [x] [workflow 语法](/0483_Tools_Github_actions_Syntax)
      - [x] [触发条件与事件](/0869_Tools_Github_actions_Triggers)
      - [x] [矩阵构建](/0484_Tools_Github_actions_Matrix)
      - [x] [缓存依赖](/0485_Tools_Github_actions_Cache)
      - [x] [构建产物 artifacts 与发布](/0486_Tools_Github_actions_Artifacts)
      - [x] [复用 workflow 与自定义
        Action](/0870_Tools_Github_actions_Reusable)
      - [x] [Secrets 与环境](/0871_Tools_Github_actions_Secrets)
      - [x] [自托管 Runner](/0487_Tools_Github_actions_SelfHosted)
      - [x] [Actions 调试与排错](/0872_Tools_Github_actions_Debug)
  - 通用
      - [x] [CI 流水线设计原则](/0873_Tools_Git_CIDesign)
      - [x] [自动化发布与版本号](/0874_Tools_Git_AutoRelease)
      - [x] [提交时自动检查与格式化](/0827_Tools_Git_PreCommitChecks)
      - [x] [自动同步与机器人提交](/0875_Tools_Git_BotCommit)
      - [x] [监控与 CI 成本](/0876_Tools_Git_CICost)

## 12 工具与生态

  - 图形与终端
      - [x] [Git 图形客户端对比](/0877_Tools_Git_GUI)
      - [x] [VS Code 的 Git 集成](/0878_Tools_Git_VSCode)
      - [x] [lazygit 与 tig](/0879_Tools_Git_lazygit)
      - [x] [diff 与 merge 工具 Beyond
        Compare](/0782_Tools_Git_DiffMergeTool)
      - [x] [终端提示符显示 Git 状态](/0880_Tools_Git_Prompt)
  - 周边
      - [x] [Git 与 Markdown 文档协作](/0881_Tools_Git_DocsCollab)
      - [x] [Git 管理配置文件 dotfiles](/0882_Tools_Git_Dotfiles)
      - [x] [Git 版本管理 ML 数据 DVC](/0883_Tools_Git_DVC)
      - [x] [其他版本控制 SVN Mercurial](/0884_Tools_Git_OtherVCS)
      - [x] [从 SVN 迁移到 Git](/0885_Tools_Git_SVNMigrate)

## 13 相关 RoadMap

  - 相关路线
      - [x] [开发工具 RoadMap](/0337_Programing_DevTools_RoadMap)
      - [x] [Shell RoadMap](/0334_Programing_Shell_RoadMap)
      - [x] [Linux
        RoadMap](https://junxnone.github.io/linux/#/0130_Linux_RoadMap)

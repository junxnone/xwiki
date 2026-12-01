-----

| Title     | Tools Git RoadMap                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T15:49:58Z`                               |
| Updated @ | `2026-12-01T01:35:15Z`                               |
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
      - [ ] Git 的设计思想 快照而非差异
      - [ ] 安装 Git 与图形客户端
  - 配置
      - [x] [Git 配置](/0112_Tools_Git_config)
      - [x] [Git 代理](/0113_Tools_Git_config_proxy)
      - [x] [Git Bash](/0256_Tools_Git_Bash)
      - [ ] 用户名与邮箱 全局与仓库级配置
      - [ ] 别名 alias
      - [ ] 编辑器 差异工具 合并工具配置
      - [ ] 凭据管理 credential helper
      - [ ] includeIf 多身份配置
  - 基本操作
      - [x] [工作区 暂存区 仓库](/0456_Tools_Git_Areas)
      - [x] [init 与 clone](/0457_Tools_Git_Basic)
      - [x] [add 与 commit](/0457_Tools_Git_Basic)
      - [x] [status 与 log](/0459_Tools_Git_log)
      - [x] [.gitignore 与 .gitattributes](/0458_Tools_Git_ignore)
      - [ ] 提交信息写法
      - [ ] 远程仓库 remote 与 push pull fetch
      - [ ] 浅克隆与部分克隆

## 2 查看与撤销

  - 查看
      - [x] [git diff](/0277_Tools_Git_diff)
      - [x] [git log 的格式与过滤](/0459_Tools_Git_log)
      - [ ] git show
      - [ ] git blame 与 git log -S -L
      - [ ] git grep
      - [ ] 比较两个分支 两个提交
  - 撤销与恢复
      - [x] [移除暂存文件](/0119_Tools_Git_RMStageFile)
      - [x] [restore 与 switch](/0462_Tools_Git_restore)
      - [x] [reset 的三种模式](/0460_Tools_Git_reset)
      - [x] [revert](/0461_Tools_Git_revert)
      - [ ] commit --amend
      - [ ] clean
      - [x] [reflog 找回丢失的提交](/0463_Tools_Git_reflog)
      - [ ] 撤销已推送的提交
  - 文件与换行
      - [x] [行尾无换行](/0120_Tools_Git_NoNewline)
      - [x] [CRLF 与 LF](/0145_X_CRLF)
      - [ ] 大小写敏感与文件重命名
      - [ ] 文件权限与 filemode
      - [ ] 中文路径与编码

## 3 分支与合并

  - 分支
      - [x] [branch](/0115_Tools_Git_branch)
      - [x] [tag](/0116_Tools_Git_tag)
      - [x] [stash](/0331_Tools_Git_stash)
      - [ ] 分支命名与管理
      - [ ] 远程分支与跟踪分支
      - [ ] 删除与清理分支
  - 合并
      - [x] [merge 的原理 fast-forward 与三方合并](/0464_Tools_Git_merge)
      - [x] [冲突产生与解决](/0464_Tools_Git_merge)
      - [ ] merge 策略 ours theirs
      - [ ] 撤销合并
      - [ ] rerere 重用冲突解决
  - 变基与整理
      - [x] [rebase](/0274_Tools_Git_Rebase)
      - [x] [交互式 rebase 整理提交](/0466_Tools_Git_InteractiveRebase)
      - [x] [fixup 与 autosquash](/0466_Tools_Git_InteractiveRebase)
      - [ ] rebase 与 merge 的选择
      - [x] [cherry-pick](/0465_Tools_Git_CherryPick)
      - [ ] 拆分 合并 重排提交
      - [ ] filter-repo 改写历史

## 4 协作工作流

  - 工作流模型
      - [ ] 集中式工作流
      - [ ] 功能分支工作流
      - [x] [Git Flow](/0467_Tools_Git_Flow)
      - [ ] GitHub Flow
      - [x] [Trunk Based Development](/0468_Tools_Git_TrunkBased)
      - [ ] Fork 与 Pull Request 模型
      - [ ] 发布分支与热修复
  - 规范
      - [x] [提交信息规范 Conventional
        Commits](/0469_Tools_Git_ConventionalCommits)
      - [ ] 分支保护与代码所有者 CODEOWNERS
      - [ ] 语义化版本与 Tag 策略
      - [ ] 变更日志 CHANGELOG 生成
      - [ ] 签名提交 GPG SSH
  - 代码评审
      - [ ] Pull Request 最佳实践
      - [ ] 代码评审流程与清单
      - [ ] 小步提交与大型变更拆分
      - [ ] Squash merge 与 Rebase merge

## 5 高级功能

  - 子仓库与大仓库
      - [x] [submodule](/0114_Tools_Git_submodule)
      - [ ] subtree
      - [x] [worktree](/0472_Tools_Git_worktree)
      - [x] [sparse-checkout](/0474_Tools_Git_SparseCheckout)
      - [ ] 部分克隆 partial clone
      - [x] [Git LFS](/0473_Tools_Git_LFS)
      - [ ] monorepo 与 polyrepo
  - 导出与补丁
      - [x] [patch](/0226_Tools_Git_Patch)
      - [x] [archive](/0118_Tools_Git_archive)
      - [ ] format-patch 与 am
      - [ ] bundle
  - 自动化与钩子
      - [x] [pre-commit](/0117_Tools_Git_precommit)
      - [x] [hooks 客户端与服务端](/0470_Tools_Git_hooks)
      - [ ] husky 与 lint-staged
      - [ ] 提交前检查 格式化 与 密钥扫描
  - 调试
      - [x] [bisect 二分定位问题提交](/0471_Tools_Git_bisect)
      - [ ] blame 追溯代码来源
      - [ ] 日志搜索 pickaxe

## 6 原理

  - 对象模型
      - [x] [对象模型 blob tree commit tag](/0475_Tools_Git_Objects)
      - [ ] SHA-1 与 SHA-256
      - [x] [refs HEAD 与 detached HEAD](/0476_Tools_Git_Refs)
      - [ ] index 暂存区的结构
      - [x] [packfile 与 delta 压缩](/0477_Tools_Git_packfile)
      - [ ] 垃圾回收 gc 与 prune
  - 内部命令
      - [ ] plumbing 与 porcelain 命令
      - [ ] cat-file hash-object update-index
      - [ ] 手工构造一个提交
  - 传输与存储
      - [ ] 传输协议 http ssh git
      - [ ] fetch refspec 详解
      - [ ] 浅克隆与历史截断的原理
      - [ ] 提交图与提交图缓存 commit-graph

## 7 维护与排障

  - 仓库维护
      - [ ] 仓库体积过大的原因与瘦身
      - [ ] 清理大文件 BFG filter-repo
      - [ ] gc 与 fsck 检查
      - [ ] 清理泄露的密钥
      - [ ] 迁移仓库与保留历史
      - [ ] 备份与镜像
  - 常见问题
      - [ ] 拒绝推送 non-fast-forward
      - [ ] 推送失败 与认证问题
      - [ ] detached HEAD 状态
      - [ ] 合并后丢失改动
      - [ ] 误删分支或提交后恢复
      - [ ] 文件名大小写冲突
      - [ ] 换行符与权限造成的假改动
      - [ ] 提交者信息错误的批量修正
  - 性能
      - [ ] 大仓库性能优化
      - [ ] fsmonitor 与 untracked cache
      - [ ] 浅克隆与稀疏检出加速 CI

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
      - [ ] Discussions 与 Wiki
      - [ ] 仓库权限与团队
  - 命令行与 API
      - [x] [gh CLI](/0478_Tools_Github_CLI)
      - [ ] GitHub REST API 与 GraphQL
      - [ ] Webhooks
      - [ ] GitHub Apps 与 OAuth
  - 其他
      - [x] [仓库备份](/0121_Tools_Github_backup)
      - [x] [GitHub Chrome 扩展](/0124_Tools_Github_ChromeExtensions)
      - [x]
        [Sourcegraph](/0125_Tools_Github_ChromeExtensions_Sourcegraph)
      - [ ] Dependabot 与密钥扫描
      - [ ] Codespaces
      - [ ] GitHub Packages

## 9 GitHub Pages

  - 站点
      - [x] [GitHub Pages](/0126_Tools_Github_Pages)
      - [x] [docsify](/0130_Tools_Github_Pages_docsify)
      - [x] [Jekyll](/0129_Tools_Github_Pages_jekyll)
      - [x] [镜像](/0128_Tools_Github_Pages_Mirror)
      - [x] [Debug](/0266_Tools_Github_Pages_Debug)
      - [x] [README 统计](/0127_Tools_Github_Pages_ReadmeStats)
      - [ ] 自定义域名与 HTTPS
      - [ ] Actions 部署 Pages
  - 个人站点
      - [x] [Markline](/0131_Tools_Github_Pages_Markline)
      - [x] [百度地图](/0132_Tools_Github_Pages_BaiduMap)
      - [x] [GeoJSON 地图](/0177_Tools_Github_Pages_GeojsonMap)

## 10 GitLab 与其他平台

  - GitLab
      - [x] [GitLab](/0133_Tools_Gitlab)
      - [x] [GitLab CI/CD](/0134_Tools_Gitlab_CICD)
      - [x] [GitLab Runner](/0482_Tools_Gitlab_Runner)
      - [ ] Merge Request 流程
      - [ ] 自托管 GitLab
  - 其他
      - [ ] Gitea 与 Gogs 自托管
      - [ ] Gerrit 代码评审
      - [ ] Bitbucket 与 Azure DevOps
      - [ ] Gitee 与国内镜像
      - [ ] 代码托管平台对比

## 11 CI/CD 与自动化

  - GitHub Actions
      - [x] [GitHub Actions](/0122_Tools_Github_actions)
      - [x] [workflow 语法](/0483_Tools_Github_actions_Syntax)
      - [ ] 触发条件与事件
      - [x] [矩阵构建](/0484_Tools_Github_actions_Matrix)
      - [x] [缓存依赖](/0485_Tools_Github_actions_Cache)
      - [x] [构建产物 artifacts 与发布](/0486_Tools_Github_actions_Artifacts)
      - [ ] 复用 workflow 与自定义 Action
      - [ ] Secrets 与环境
      - [x] [自托管 Runner](/0487_Tools_Github_actions_SelfHosted)
      - [ ] Actions 调试与排错
  - 通用
      - [ ] CI 流水线设计原则
      - [ ] 自动化发布与版本号
      - [ ] 提交时自动检查与格式化
      - [ ] 自动同步与机器人提交
      - [ ] 监控与 CI 成本

## 12 工具与生态

  - 图形与终端
      - [ ] Git 图形客户端对比
      - [ ] VS Code 的 Git 集成
      - [ ] lazygit 与 tig
      - [ ] diff 与 merge 工具 Beyond Compare
      - [ ] 终端提示符显示 Git 状态
  - 周边
      - [ ] Git 与 Markdown 文档协作
      - [ ] Git 管理配置文件 dotfiles
      - [ ] Git 版本管理 ML 数据 DVC
      - [ ] 其他版本控制 SVN Mercurial
      - [ ] 从 SVN 迁移到 Git

## 13 相关 RoadMap

  - 相关路线
      - [x] [开发工具 RoadMap](/0337_Programing_DevTools_RoadMap)
      - [x] [Shell RoadMap](/0334_Programing_Shell_RoadMap)
      - [x] [Linux
        RoadMap](https://junxnone.github.io/linux/#/0130_Linux_RoadMap)

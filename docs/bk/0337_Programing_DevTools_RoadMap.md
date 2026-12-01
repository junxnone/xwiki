-----

| Title     | Programing DevTools RoadMap                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-28T14:28:29Z`                               |
| Updated @ | `2026-12-01T01:33:48Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/337) |

-----

# [开发工具 RoadMap](https://junxnone.github.io/jstools/mdfishbone/?md=https://junxnone.github.io/xwiki/0337_Programing_DevTools_RoadMap.md&base=https://junxnone.github.io/xwiki/%23)

> Git 与协作平台的专题路线见 [Git RoadMap](/0454_Tools_Git_RoadMap)。

## 1 版本控制基础

  - 概念
      - [x] [VCS 版本控制](/0275_X_VCS)
      - [x] [版本号定义](/0146_X_Version)
      - [x] [开源协议](/0147_X_OpenSourceLicense)
      - [x] [集中式与分布式](/0455_Tools_Git_Distributed)
  - Git 入门
      - [x] [Git 概览](/0111_Tools_Git)
      - [x] [Git Bash](/0256_Tools_Git_Bash)
      - [x] [Git 配置](/0112_Tools_Git_config)
      - [x] [Git 代理](/0113_Tools_Git_config_proxy)
      - [x] [工作区 暂存区 仓库](/0456_Tools_Git_Areas)
      - [x] [init clone add commit](/0457_Tools_Git_Basic)
      - [x] [.gitignore](/0458_Tools_Git_ignore)
      - [x] [git log](/0459_Tools_Git_log)
  - 查看与撤销
      - [x] [git diff](/0277_Tools_Git_diff)
      - [x] [移除暂存文件](/0119_Tools_Git_RMStageFile)
      - [x] [行尾无换行](/0120_Tools_Git_NoNewline)
      - [x] [CRLF 与 LF](/0145_X_CRLF)
      - [x] [reset](/0460_Tools_Git_reset)
      - [x] [revert](/0461_Tools_Git_revert)
      - [x] [restore 与 switch](/0462_Tools_Git_restore)
      - [x] [reflog 找回提交](/0463_Tools_Git_reflog)

## 2 Git 进阶

  - 分支
      - [x] [branch](/0115_Tools_Git_branch)
      - [x] [rebase](/0274_Tools_Git_Rebase)
      - [x] [stash](/0331_Tools_Git_stash)
      - [x] [tag](/0116_Tools_Git_tag)
      - [x] [merge 与冲突解决](/0464_Tools_Git_merge)
      - [x] [cherry-pick](/0465_Tools_Git_CherryPick)
      - [x] [交互式 rebase 整理提交](/0466_Tools_Git_InteractiveRebase)
  - 工作流
      - [x] [Git Flow](/0467_Tools_Git_Flow)
      - [x] [Trunk Based](/0468_Tools_Git_TrunkBased)
      - [x] [提交信息规范 Conventional
        Commits](/0469_Tools_Git_ConventionalCommits)
  - 高级功能
      - [x] [submodule](/0114_Tools_Git_submodule)
      - [x] [patch](/0226_Tools_Git_Patch)
      - [x] [archive](/0118_Tools_Git_archive)
      - [x] [pre-commit](/0117_Tools_Git_precommit)
      - [x] [hooks](/0470_Tools_Git_hooks)
      - [x] [bisect](/0471_Tools_Git_bisect)
      - [x] [worktree](/0472_Tools_Git_worktree)
      - [x] [Git LFS](/0473_Tools_Git_LFS)
      - [x] [sparse-checkout](/0474_Tools_Git_SparseCheckout)
  - 原理
      - [x] [对象模型 blob tree commit](/0475_Tools_Git_Objects)
      - [x] [refs 与 HEAD](/0476_Tools_Git_Refs)
      - [x] [packfile](/0477_Tools_Git_packfile)

## 3 协作平台与 CI/CD

  - GitHub
      - [x] [GitHub 概览](/0259_Tools_Github)
      - [x] [SSH Key](/0123_Tools_Github_SSHKey)
      - [x] [Personal Access Token](/0307_Tools_Github_Token)
      - [x] [多账号切换](/0329_Tools_Github_多账号切换)
      - [x] [Pull Requests](/0301_Tools_Github_PullRequests)
      - [x] [比较 branch 与 commit](/0236_Tools_Github_Compare)
      - [x] [fork 别人的 fork](/0267_Tools_Github_forkfork)
      - [x] [仓库备份](/0121_Tools_Github_backup)
      - [x] [gh CLI](/0478_Tools_Github_CLI)
      - [x] [Issues 与 Projects](/0479_Tools_Github_Issues)
      - [x] [Code Review](/0480_Tools_Github_CodeReview)
      - [x] [Releases](/0481_Tools_Github_Releases)
  - 浏览器扩展
      - [x] [GitHub Chrome 扩展](/0124_Tools_Github_ChromeExtensions)
      - [x]
        [Sourcegraph](/0125_Tools_Github_ChromeExtensions_Sourcegraph)
  - GitLab
      - [x] [GitLab](/0133_Tools_Gitlab)
      - [x] [GitLab CI/CD](/0134_Tools_Gitlab_CICD)
      - [x] [GitLab Runner](/0482_Tools_Gitlab_Runner)
  - CI/CD
      - [x] [GitHub Actions](/0122_Tools_Github_actions)
      - [x] [workflow 语法](/0483_Tools_Github_actions_Syntax)
      - [x] [矩阵构建](/0484_Tools_Github_actions_Matrix)
      - [x] [缓存依赖](/0485_Tools_Github_actions_Cache)
      - [x] [构建产物与发布](/0486_Tools_Github_actions_Artifacts)
      - [x] [自托管 Runner](/0487_Tools_Github_actions_SelfHosted)
  - 项目管理
      - [x] [OpenProject](/0174_Tools_OpenProject)

## 4 编辑器与 IDE

  - 编辑器
      - [x] [VS Code](/0299_Windows_VSCode)
      - [x] [VS Code 扩展与设置同步](/0488_Tools_VSCode_Extensions)
      - [x] [Remote SSH 与 Dev Containers](/0489_Tools_VSCode_Remote)
      - [x] [Vim 基础](/0490_Tools_Vim_Basic)
      - [x] [Vim 配置与插件](/0491_Tools_Vim_Config)
  - IDE
      - [x] [Visual Studio](/0144_Tools_VisualStudio)
      - [x] [CLion](/0492_Tools_IDE_CLion)
      - [x] [PyCharm](/0493_Tools_IDE_PyCharm)
  - 代码阅读
      - [x] [OpenGrok](/0143_Tools_opengrok)
      - [x]
        [Sourcegraph](/0125_Tools_Github_ChromeExtensions_Sourcegraph)
      - [x] [ctags](https://junxnone.github.io/linux/#/0003_Tools_ctags)
      - [x] [clangd 与 LSP](/0494_Tools_clangd)
  - 交互式环境
      - [x] [Jupyter](/0163_Tools_Jupyter)
      - [x] [Compiler Explorer](/0253_Tools_CompilerExplorer)

## 5 编译器

  - 原理
      - [x] [编译器概览](/0012_Programing_Compiler)
      - [x] [JIT 与 AOT](/0308_X_JITvsAOT)
      - [x] [预处理 编译 汇编 链接](/0495_Programing_Compiler_Stages)
      - [x] [前端 优化器 后端](/0496_Programing_Compiler_Architecture)
      - [x] [交叉编译](/0497_Programing_Compiler_CrossCompile)
  - GCC
      - [x] [GCC](/0159_Programing_Compiler_GCC)
      - [x] [GCC 安装](/0166_Programing_Compiler_GCC_UbuntuInstall)
      - [x] [GCC 常用选项](/0155_Programing_Compiler_GCC_UseCase)
      - [x] [警告选项 -Wall -Wextra](/0498_Programing_Compiler_GCC_Warnings)
      - [x] [优化选项 -O2 -march](/0499_Programing_Compiler_GCC_Optimize)
  - 其他编译器
      - [x] [LLVM](/0227_Programing_Compiler_LLVM)
      - [x] [ICX](/0013_Programing_Compiler_ICX)
      - [x] [Clang](/0500_Programing_Compiler_Clang)
      - [x] [MSVC cl](/0501_Programing_Compiler_MSVC)
      - [x] [MinGW](/0502_Programing_Compiler_MinGW)
  - 链接
      - [x] [动态库与静态库](/0010_Programing_Library)
      - [x] [库查看工具 nm objdump dumpbin](/0011_Programing_Library_Tools)
      - [x] [ldd](https://junxnone.github.io/linux/#/0124_Tools_ldd)
      - [x] [Windows 查看依赖库](/0279_Windows_CallLib)
      - [x] [链接器 ld lld](/0503_Programing_Compiler_Linker)
      - [x] [链接脚本](/0504_Programing_Compiler_LinkerScript)

## 6 构建系统

  - Make
      - [x] [构建工具概览](/0190_Build)
      - [x] [Make](/0063_Build_Make)
      - [x] [pkg-config](/0064_Build_pkgconfig)
      - [x] [Makefile 规则 目标 依赖](/0505_Build_Make_Rules)
      - [x] [自动变量 $@ $\<](/0506_Build_Make_AutoVar)
      - [x] [模式规则](/0507_Build_Make_Pattern)
      - [x] [Ninja](/0508_Build_Ninja)
  - CMake 基础
      - [x] [CMake 概览](/0053_Build_Cmake)
      - [x] [安装 CMake](/0054_Build_Cmake_Install)
      - [x] [语法](/0055_Build_Cmake_语法)
      - [x] [变量](/0056_Build_Cmake_VAR)
      - [x] [if](/0288_Build_Cmake_if)
      - [x] [message 调试输出](/0057_Build_Cmake_Debug)
      - [x] [命令行](/0151_Build_Cmake_CMD)
      - [x] [option 编译选项](/0228_Build_Cmake_CMD_option)
      - [x] [CMake UseCase](/0060_Build_Cmake_UseCase)
  - CMake 进阶
      - [x] [Generators](/0156_Build_Cmake_Generators)
      - [x] [Platforms](/0058_Build_Cmake_Platforms)
      - [x] [CMake on Windows](/0061_Build_Cmake_Windows)
      - [x] [install 规则](/0059_Build_Cmake_InstallFiles)
      - [x] [CPack](/0062_Build_Cmake_cpack)
      - [x] [target 与现代 CMake](/0509_Build_Cmake_Target)
      - [x] [find\_package 与 Config 文件](/0510_Build_Cmake_FindPackage)
      - [x] [FetchContent](/0511_Build_Cmake_FetchContent)
      - [x] [CMakePresets](/0512_Build_Cmake_Presets)
      - [x] [工具链文件](/0513_Build_Cmake_Toolchain)
  - 其他构建系统
      - [x] [Meson](/0514_Build_Meson)
      - [x] [Bazel](/0515_Build_Bazel)
      - [x] [MSBuild](/0516_Build_MSBuild)
      - [x] [ccache 加速](/0517_Build_ccache)

## 7 包管理器

  - C/C++
      - [x] [vcpkg](/0518_Programing_Package_vcpkg)
      - [x] [Conan](/0519_Programing_Package_Conan)
      - [x] [系统包管理 apt](/0520_Programing_Package_apt)
  - Python
      - [x] [pip](/0095_Programing_Python_pip)
      - [x] [uv](/0315_Programing_Python_Tools_uv)
      - [x] [pipx](/0330_Programing_Python_Tools_pipx)
      - [x] [Conda](/0073_Tools_Conda)
  - JavaScript
      - [x] [yarn](/0178_Tools_yarn)
      - [x] [npm](/0521_Programing_Package_npm)
      - [x] [pnpm](/0522_Programing_Package_pnpm)
  - Windows
      - [x] [winget](/0523_Programing_Package_winget)
      - [x] [Scoop 与 Chocolatey](/0524_Programing_Package_Scoop)

## 8 调试

  - 基础
      - [x] [断点与单步](/0525_Programing_Debug_Breakpoint)
      - [x] [调试符号 -g 与 PDB](/0526_Programing_Debug_Symbols)
      - [x] [日志调试](/0527_Programing_Debug_Logging)
  - GDB
      - [x] [GDB 断点](/0528_Programing_Debug_GDB_Breakpoint)
      - [x] [GDB backtrace](/0529_Programing_Debug_GDB_Backtrace)
      - [x] [查看变量与内存](/0530_Programing_Debug_GDB_Inspect)
      - [x] [多线程调试](/0531_Programing_Debug_GDB_Thread)
      - [x] [core dump 分析](/0532_Programing_Debug_GDB_Core)
      - [x] [gdbserver 远程调试](/0533_Programing_Debug_GDB_Server)
  - 其他调试器
      - [x] [LLDB](/0534_Programing_Debug_LLDB)
      - [x] [Visual Studio 调试器](/0535_Programing_Debug_VisualStudio)
      - [x] [WinDbg](/0536_Programing_Debug_WinDbg)
      - [x] [VS Code 调试配置](/0537_Programing_Debug_VSCode)
  - Python
      - [x] [Python Debug](/0321_Programing_Python_Debug)
      - [x] [pdb 与 ipdb](/0303_Programing_Python_Tools_pdb)
      - [x] [PySnooper](/0304_Programing_Python_Tools_PySnooper)
  - 运行时检查
      - [x] [AddressSanitizer](/0538_Programing_Debug_ASan)
      - [x] [UndefinedBehaviorSanitizer](/0539_Programing_Debug_UBSan)
      - [x] [ThreadSanitizer](/0540_Programing_Debug_TSan)
      - [x] [Valgrind](/0541_Programing_Debug_Valgrind)
  - 构建调试
      - [x] [CMake message](/0057_Build_Cmake_Debug)

## 9 测试与代码质量

  - 测试
      - [x] [测试概览](/0231_Programing_test)
      - [x] [googletest](/0232_Programing_test_googletest)
      - [x] [Catch2](/0542_Programing_test_Catch2)
      - [x] [pytest](/0543_Programing_test_pytest)
      - [x] [mock](/0544_Programing_test_mock)
      - [x] [测试覆盖率 gcov lcov](/0545_Programing_test_Coverage)
      - [x] [集成测试与回归测试](/0546_Programing_test_Integration)
      - [x] [CTest](/0547_Programing_test_CTest)
  - 静态分析
      - [x] [pylint](/0092_Programing_Python_Tools_pylint)
      - [x] [bandit](/0091_Programing_Python_Tools_bandit)
      - [x] [clang-tidy](/0548_Programing_Lint_clangtidy)
      - [x] [cppcheck](/0549_Programing_Lint_cppcheck)
      - [x] [ruff](/0550_Programing_Lint_ruff)
  - 格式化
      - [x] [yapf](/0093_Programing_Python_Tools_yapf)
      - [x] [clang-format](/0551_Programing_Format_clangformat)
      - [x] [EditorConfig](/0552_Programing_Format_EditorConfig)
  - 规范
      - [x] [变量命名](/0278_X_Var)
      - [x] [代码评审清单](/0553_Programing_Review_Checklist)

## 10 文档 Markdown

  - 总览
      - [x] [文档概览](/0191_Doc)
  - Markdown
      - [x] [Markdown 概览](/0135_Doc_Markdown)
      - [x] [文本格式](/0136_Doc_Markdown_Text)
      - [x] [列表](/0137_Doc_Markdown_List)
      - [x] [表格](/0138_Doc_Markdown_Table)
      - [x] [图像](/0139_Doc_Markdown_Image)
      - [x] [GitHub Emoji](/0160_Doc_Markdown_GithubEmoji)
      - [x] [代码块与语法高亮](/0554_Doc_Markdown_Code)
      - [x] [数学公式 LaTeX](/0555_Doc_Markdown_Math)
      - [x] [GFM 扩展语法](/0556_Doc_Markdown_GFM)
      - [x] [markdownlint](/0557_Doc_Markdown_markdownlint)
  - 其他标记语言
      - [x] [YAML](/0140_Doc_YAML)
      - [x] [reStructuredText](/0246_Doc_reStructuredText)
      - [x] [TOML](/0558_Doc_TOML)
      - [x] [AsciiDoc](/0559_Doc_AsciiDoc)

## 11 文档 图表与工具

  - 图表
      - [x] [Mermaid](/0242_Doc_Mermaid)
      - [x] [FlameGraph](/0285_Doc_FlameGraph)
      - [x] [PlantUML](/0560_Doc_PlantUML)
      - [x] [Graphviz](/0561_Doc_Graphviz)
      - [x] [draw.io](/0562_Doc_drawio)
  - Pandoc
      - [x] [文档工具概览](/0271_Doc_Tools)
      - [x] [Pandoc](/0268_Doc_Tools_pandoc)
      - [x] [Markdown 转 PDF](/0269_Doc_Tools_pandoc_md2pdf)
      - [x] [生成目录 TOC](/0273_Doc_Tools_pandoc_mdtoc)
      - [x] [合并 Markdown](/0272_Doc_Tools_pandoc_mergemd)
      - [x] [提取媒体文件](/0270_Doc_Tools_pandoc_extractmedia)
  - API 文档
      - [x] [Doxygen](/0563_Doc_Tools_Doxygen)
      - [x] [Sphinx](/0564_Doc_Tools_Sphinx)
      - [x] [MkDocs](/0565_Doc_Tools_MkDocs)

## 12 文档 站点发布

  - GitHub Pages
      - [x] [GitHub Pages](/0126_Tools_Github_Pages)
      - [x] [Pages 调试](/0266_Tools_Github_Pages_Debug)
      - [x] [Pages 镜像](/0128_Tools_Github_Pages_Mirror)
      - [x] [README Stats](/0127_Tools_Github_Pages_ReadmeStats)
      - [x] [自定义域名](/0566_Tools_Github_Pages_CustomDomain)
  - 静态站点生成
      - [x] [docsify](/0130_Tools_Github_Pages_docsify)
      - [x] [jekyll](/0129_Tools_Github_Pages_jekyll)
      - [x] [Hugo](/0567_Tools_Github_Pages_Hugo)
      - [x] [VitePress](/0568_Tools_Github_Pages_VitePress)
  - Pages 小应用
      - [x] [百度地图](/0132_Tools_Github_Pages_BaiduMap)
      - [x] [部署到 Gitee](/0172_Tools_Github_Pages_BaiduMap_Issues)
      - [x] [Geojson 地图](/0177_Tools_Github_Pages_GeojsonMap)
      - [x] [Markline 时间线](/0131_Tools_Github_Pages_Markline)

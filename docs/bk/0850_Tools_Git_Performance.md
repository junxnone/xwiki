-----

| Title     | Tools Git Performance                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:50:05Z`                               |
| Updated @ | `2026-12-15T10:02:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/850) |

-----

# 大仓库性能优化

当仓库有数十万个文件、数百万个提交时，`git status`、`git checkout`、`git log`
等命令可能慢到影响工作。优化的方法是**减少 Git
需要处理的数据量**，并利用缓存和并行。

## 先找瓶颈

``` bash
GIT_TRACE_PERFORMANCE=1 git status        # 各阶段耗时
GIT_TRACE2_PERF=1 git status
time git status
git count-objects -vH
git ls-files | wc -l                      # 文件数
```

| 症状                      | 常见瓶颈                 |
| ----------------------- | -------------------- |
| `status` 慢              | 工作区文件太多，需要大量 stat 调用 |
| `checkout` / `switch` 慢 | 需要写出大量文件             |
| `log` / `blame` 慢       | 历史很长，对象读取与遍历耗时       |
| `clone` / `fetch` 慢     | 对象太多、网络、服务器打包        |

## 工作区层面

| 手段              | 作用                         | 详情                                                         |
| --------------- | -------------------------- | ---------------------------------------------------------- |
| fsmonitor       | 由文件系统事件告知变更，避免扫描全部文件       | [fsmonitor 与 untracked cache](0851_Tools_Git_FSMonitor.md) |
| untracked cache | 缓存未跟踪文件的扫描结果               | 同上                                                         |
| sparse-checkout | 只检出需要的目录                   | [sparse-checkout](0474_Tools_Git_SparseCheckout.md)        |
| 减少不需要的文件        | 把构建产物放在仓库外，加入 `.gitignore` | [.gitignore](0458_Tools_Git_ignore.md)                     |
| 在 SSD 上工作       | 随机读写更快                     | —                                                          |
| Windows：排除杀毒扫描  | 杀毒软件会拖慢大量小文件操作             | 把仓库目录加入白名单                                                 |

## 对象与历史层面

``` bash
git maintenance start                    # 后台定期执行预取、gc、commit-graph 等
git config core.commitGraph true
git config fetch.writeCommitGraph true
git config gc.writeCommitGraph true
git commit-graph write --reachable --changed-paths
git multi-pack-index write
```

  - [commit-graph](0836_Tools_Git_CommitGraph.md) 加速历史遍历。
  - 定期 `git gc`，避免松散对象过多，见 [gc](0830_Tools_Git_gc.md)。
  - 删除历史中的大文件，见 [清理大文件](0838_Tools_Git_LargeFiles.md)。

## 网络与克隆

| 手段                                     | 说明                                                    |
| -------------------------------------- | ----------------------------------------------------- |
| [浅克隆](0787_Tools_Git_ShallowClone.md)  | CI 等只需最新代码的场景                                         |
| [部分克隆](0822_Tools_Git_PartialClone.md) | 不下载大文件，按需获取                                           |
| 协议 v2                                  | 默认已启用，减少引用通告量                                         |
| 并行传输                                   | `git config submodule.fetchJobs 8`、`fetch.parallel 8` |
| 就近镜像                                   | 在 CI 或办公网放置镜像仓库                                       |

## 并行与多线程选项

``` bash
git config --global core.preloadindex true       # 并行预加载 index（默认已开启）
git config --global core.untrackedCache true
git config --global feature.manyFiles true       # 一组适合大仓库的默认设置
git config --global pack.threads 0               # pack 使用全部 CPU
```

`feature.manyFiles` 启用 untracked cache、index version 4 等优化，是大仓库的好起点。

## 工具

| 工具          | 作用                                                          |
| ----------- | ----------------------------------------------------------- |
| `git-sizer` | 报告仓库的规模指标，帮助发现问题                                            |
| Scalar      | 微软为大仓库开发，已并入 Git（`scalar clone`），一键配置部分克隆、稀疏检出与 maintenance |
| VFS for Git | 虚拟文件系统方案，用于极大仓库                                             |

``` bash
scalar clone https://github.com/org/huge-repo.git
```

## 组织层面

仓库过大本身就是信号，可以考虑拆分或调整结构，见 [monorepo 与
polyrepo](0823_Tools_Git_Monorepo.md)。

## Reference

  - [GitHub Blog - Highlights from Git 2.33 /
    Scalar](https://github.blog/open-source/git/)
  - [git-maintenance](https://git-scm.com/docs/git-maintenance)
  - [git-sizer](https://github.com/github/git-sizer)

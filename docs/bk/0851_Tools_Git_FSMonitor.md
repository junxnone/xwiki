-----

| Title     | Tools Git FSMonitor                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:50:07Z`                               |
| Updated @ | `2026-12-15T10:02:01Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/851) |

-----

# fsmonitor 与 untracked cache

`git status` 的主要工作是回答“哪些文件变了？”。在大工作区中，逐个 `stat` 几十万个文件要很久。**fsmonitor**
与 **untracked cache** 通过缓存和文件系统事件，把它变成近乎常数时间的操作。

## 默认的做法为什么慢

    git status
     ├─ 遍历 index 中的每个已跟踪文件，调用 stat 比较 mtime/size ← 文件数很多时耗时
     └─ 遍历所有目录查找未跟踪的文件                              ← 目录很多时也耗时

## fsmonitor：由文件系统告诉你变了什么

内置的 fsmonitor 守护进程（Git 2.37+，支持 Windows 与 macOS，Linux
较新版本也支持）监听文件系统的变更事件。`git status`
只需向它询问“自上次以来哪些路径变化了”，只检查这些路径。

``` bash
git config core.fsmonitor true
git config core.untrackedCache true
git fsmonitor--daemon status         # 查看守护进程状态
git fsmonitor--daemon stop
```

  - 启用后第一次 `status` 会启动守护进程，之后几乎瞬间返回。
  - 每个仓库一个守护进程，占用少量内存。
  - 全局开启：`git config --global core.fsmonitor true`（只对支持的平台有效）。

旧版本可以使用 Watchman 钩子：

``` bash
git config core.fsmonitor .git/hooks/fsmonitor-watchman
```

## untracked cache：缓存未跟踪文件的扫描

未跟踪文件检查要遍历目录。untracked cache 记录每个目录的 mtime 与上次扫描得到的未跟踪列表，目录未变则直接复用。

``` bash
git config core.untrackedCache true
git update-index --untracked-cache       # 立即启用
git update-index --test-untracked-cache  # 测试文件系统是否支持
```

仅当文件系统的目录 mtime 行为可靠时才有效（本地磁盘通常可以，部分网络文件系统不行）。

## 相关配置

| 配置                             | 作用                                        |
| ------------------------------ | ----------------------------------------- |
| `core.fsmonitor`               | 启用 fsmonitor                              |
| `core.untrackedCache`          | 启用 untracked cache                        |
| `feature.manyFiles`            | 一次性启用适合大仓库的组合（含 untracked cache、index v4） |
| `core.preloadIndex`            | 并行读取 index                                |
| `status.showUntrackedFiles=no` | 不显示未跟踪文件（最快，但会漏掉新文件）                      |

``` bash
git config --global feature.manyFiles true
```

## 效果

在含约 50 万文件的大仓库中，`git status` 常从数十秒降到不足 1 秒。可用下面方式对比：

``` bash
time git -c core.fsmonitor=false status
time git status
```

## 局限

  - 守护进程需要常驻，在资源紧张的环境里需要权衡。
  - 网络文件系统、某些容器卷不支持文件系统事件，会退化为默认行为。
  - 极端情况下漏掉事件会导致 `status` 不准确，可以执行 `git fsmonitor--daemon stop` 后重试。

fsmonitor 的标记存储在 [index](0829_Tools_Git_Index.md) 扩展里。完整的大仓库优化方案见
[大仓库性能优化](0850_Tools_Git_Performance.md)。

## Reference

  - [git-fsmonitor--daemon](https://git-scm.com/docs/git-fsmonitor--daemon)
  - [GitHub Blog - Improve Git monorepo performance with a file system
    monitor](https://github.blog/engineering/infrastructure/improve-git-monorepo-performance-with-a-file-system-monitor/)

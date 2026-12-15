-----

| Title     | Tools Git CIClone                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:50:09Z`                               |
| Updated @ | `2026-12-15T10:02:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/852) |

-----

# 浅克隆与稀疏检出加速 CI

CI 流水线里，`git clone` 往往占据相当比例的时间，尤其是大仓库。大多数 CI
任务只需要**最新代码**（甚至只是其中一部分目录），因此可以只获取这些内容。

## 优化手段

| 手段                          | 减少什么    | 适用             |
| --------------------------- | ------- | -------------- |
| 浅克隆 `--depth`               | 历史深度    | 只需构建/测试最新代码    |
| 部分克隆 `--filter=blob:none`   | 文件内容的下载 | 需要完整历史但不需要全部文件 |
| 稀疏检出                        | 工作区里的文件 | 只构建某个子目录       |
| 缓存 / 镜像                     | 网络往返    | 频繁拉取同一仓库       |
| `--single-branch --no-tags` | 无关的引用   | 只需一个分支         |

## GitHub Actions

默认的 `actions/checkout` 已经是浅克隆（`fetch-depth: 1`）：

``` yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 1            # 默认，仅最新提交
```

只检出部分目录：

``` yaml
- uses: actions/checkout@v4
  with:
    sparse-checkout: |
      services/api
      libs/common
    sparse-checkout-cone-mode: true
```

需要完整历史的场景（计算版本号、生成变更日志、`git describe`、diff 对比基线）：

``` yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0            # 完整历史
```

只需要与主干做 diff 时，不必完整历史，适当加深即可：

``` yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 50
- run: git fetch origin main --depth=50
```

## GitLab CI

``` yaml
variables:
  GIT_DEPTH: "20"             # 浅克隆深度，0 为完整
  GIT_STRATEGY: fetch         # 复用工作目录，增量 fetch，而不是每次 clone
  GIT_CLONE_PATH: $CI_BUILDS_DIR/repo
```

自托管 Runner 可以使用 `fetch` 策略复用上一次的仓库目录，比每次全新克隆快得多，见 [GitLab
Runner](0482_Tools_Gitlab_Runner.md) 与 [自托管
Runner](0487_Tools_Github_actions_SelfHosted.md)。

## 命令行写法

``` bash
# 浅克隆最新一个提交，单分支，不要标签
git clone --depth 1 --single-branch --no-tags --branch main URL repo

# 部分克隆 + 稀疏检出
git clone --filter=blob:none --sparse --depth 1 URL repo
cd repo && git sparse-checkout set services/api

# 已有仓库快速更新
git fetch --depth 1 origin <sha>
git checkout FETCH_HEAD
```

## 常见陷阱

| 问题                               | 原因          | 解决                                                           |
| -------------------------------- | ----------- | ------------------------------------------------------------ |
| `git describe` 报没有标签             | 浅克隆没有标签历史   | `fetch-depth: 0` 或 `git fetch --tags --unshallow`            |
| `git diff origin/main...HEAD` 失败 | 缺少共同祖先      | 加深历史，或使用平台提供的变更文件列表                                          |
| 版本号计算错误                          | 提交计数在浅克隆里不准 | 完整历史                                                         |
| 子模块拉取慢                           | 子模块默认完整克隆   | `submodules: recursive` 同时设 `git submodule update --depth 1` |
| LFS 大文件拖慢                        | 每次都下载       | 仅在需要时 `lfs: true`，配合缓存                                       |

## 同时利用缓存

代码拉取优化后，依赖安装、构建产物缓存是下一个大头，见 [缓存依赖](0485_Tools_Github_actions_Cache.md)。

原理与细节见
[浅克隆](0787_Tools_Git_ShallowClone.md)、[部分克隆](0822_Tools_Git_PartialClone.md)
与 [sparse-checkout](0474_Tools_Git_SparseCheckout.md)。

## Reference

  - [actions/checkout](https://github.com/actions/checkout)
  - [GitLab CI - Git
    strategy](https://docs.gitlab.com/ee/ci/runners/configure_runners.html#git-strategy)

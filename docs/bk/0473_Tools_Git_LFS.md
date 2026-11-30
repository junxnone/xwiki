-----

| Title     | Tools Git LFS                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:25:40Z`                               |
| Updated @ | `2026-11-30T19:25:40Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/473) |

-----

# Git LFS

Git
为**文本源码**设计：每次提交保存完整快照（压缩、增量化）。当仓库里放入**大二进制文件**（模型权重、数据集、设计稿、视频），历史里每个版本都被完整保存，**仓库体积暴涨、克隆缓慢**。**Git
LFS（Large File
Storage）**把大文件**存到外部存储**，仓库里只保留一个**几行的指针文件**；检出时再按需下载真实内容。

## 工作原理

``` mermaid
flowchart LR
    A["工作区 model.bin 500MB"] -->|"git add 触发 clean 过滤器"| B["LFS 本地缓存 .git/lfs 存放真实内容"]
    A --> P["仓库提交的是指针文件 约 130 字节"]
    P -->|"git push"| R["Git 远程 保存指针"]
    B -->|"push 时上传"| S["LFS 服务器 保存大文件"]
    S -->|"git checkout 触发 smudge 过滤器 下载"| A
```

图中：

  - 你 `git add` 大文件时，LFS 的 **clean 过滤器**把内容存入
    `.git/lfs/objects`，并生成**指针文件**纳入提交；
  - `git push` 时，指针走普通 Git 通道，大文件上传到 **LFS 服务器**（GitHub、GitLab 等都提供）；
  - 检出时 **smudge 过滤器**根据指针下载真实文件，所以克隆时间大幅缩短，历史仓库也保持精简。

指针文件的内容：

``` text
version https://git-lfs.github.com/spec/v1
oid sha256:4d7a214614ab2935c943f9e0ff69d22eadbb8f32b1258daaa5e2ca24d17e2393
size 524288000
```

其中 `oid` 是内容的 SHA-256，`size` 是真实文件字节数。

## 安装与使用

``` bash
# 安装（一次）
sudo apt install git-lfs          # 或 brew install git-lfs / Windows 随 Git 安装
git lfs install                   # 在用户级配置过滤器与钩子

# 在仓库里指定哪些文件用 LFS 管理
git lfs track "*.psd"
git lfs track "*.bin" "models/**"
git lfs track                     # 列出当前跟踪规则
cat .gitattributes                # *.psd filter=lfs diff=lfs merge=lfs -text
git add .gitattributes            # 必须提交 .gitattributes！
git add design.psd && git commit -m "add design"
git push origin main              # 同时上传 LFS 对象
```

``` bash
git lfs ls-files                  # 列出 LFS 管理的文件
git lfs status
git lfs pull                      # 下载当前分支需要的 LFS 对象（克隆时未下载时）
git lfs fetch --all               # 下载所有分支的 LFS 对象
git lfs prune                     # 清理本地缓存中旧的 LFS 对象
git lfs env                       # 查看配置与服务器地址
GIT_LFS_SKIP_SMUDGE=1 git clone URL     # 克隆时只拿指针，不下载大文件（CI/只看代码时节省时间）
git lfs clone URL                 # 旧写法，现 git clone 已自动处理
```

注意：**必须先 `git lfs track` 再 `add`**；已经以普通文件提交的大文件，需要迁移历史（见下）。规则文件
`.gitattributes` 的语法与 [.gitignore](0458_Tools_Git_ignore.md) 相近。

## 迁移已有仓库到 LFS

``` bash
# 把历史中的大文件改写为 LFS 指针（会改写历史！需要强推，通知团队）
git lfs migrate info --everything                       # 先统计：哪些扩展名占空间最大
git lfs migrate import --include="*.psd,*.bin" --everything
git push --force-with-lease --all
```

改写历史意味着所有提交哈希改变，协作者必须重新克隆或 rebase；公共仓库需提前协调，见 [交互式
rebase](0466_Tools_Git_InteractiveRebase.md) 与
[仓库瘦身](0477_Tools_Git_packfile.md)。

## 服务端限制与成本

| 平台             | 说明                                                       |
| -------------- | -------------------------------------------------------- |
| GitHub         | 免费账户有 LFS 存储与带宽配额，超出需购买"数据包"；单文件上限约 2 GB（免费）；Fork 共享上游存储 |
| GitLab         | 内置 LFS，按实例/订阅限额；自托管无限制                                   |
| Gitea / Gerrit | 支持（Gerrit 需插件）                                           |
| 自建 LFS 服务器     | `lfs-test-server`、`rudolfs`、S3 兼容存储                      |

带宽也计费：每次 `clone`/`pull`/CI 下载都消耗配额，所以 CI 中应使用缓存或 `GIT_LFS_SKIP_SMUDGE`，见
[GitHub Actions](0122_Tools_Github_actions.md)。

## 适合与不适合

| 适合 LFS                    | 说明             |
| ------------------------- | -------------- |
| 设计稿（PSD、Sketch）、音视频、3D 模型 | 体积大、不可文本合并     |
| 机器学习模型权重、少量数据集            | 版本化但不需要强大的数据管线 |
| 编译好的依赖库、安装包               | 需要和代码同版本       |

| 不适合           | 替代                                                                                                  |
| ------------- | --------------------------------------------------------------------------------------------------- |
| 超大数据集（TB 级）   | DVC、对象存储（S3）、数据湖                                                                                    |
| 频繁变化的大文件      | 每次都上传完整新版本，存储膨胀                                                                                     |
| 构建产物          | Release assets、制品库（Artifactory、GitHub Packages），见 [构建产物与发布](0486_Tools_Github_actions_Artifacts.md) |
| 需要 diff/合并的文本 | 保持普通 Git 管理                                                                                         |

## 常见问题

1.  **克隆后文件只有几行指针内容**：没装 `git-lfs` 或未执行 `git lfs install`；执行 `git lfs
    pull`。
2.  **`push` 时报 `This repository is over its data quota`**：LFS
    配额用尽，清理或购买额度。
3.  **想撤销 LFS 跟踪**：`git lfs untrack "*.bin"` 并 `git lfs migrate export`。
4.  **文件锁定（避免二进制冲突）**：`git lfs lock design.psd` / `unlock`，需要服务端支持，见
    [merge 与冲突解决](0464_Tools_Git_merge.md)。
5.  **LFS 文件无法 diff**：二进制本来就无法文本比较；可配置自定义 diff 驱动。
6.  **子模块与 LFS**：子模块需单独 `git lfs install`，见
    [submodule](0114_Tools_Git_submodule.md)。

## 相关文章

  - [.gitignore](0458_Tools_Git_ignore.md)
  - [packfile](0477_Tools_Git_packfile.md)
  - [构建产物与发布](0486_Tools_Github_actions_Artifacts.md)
  - [sparse-checkout](0474_Tools_Git_SparseCheckout.md)

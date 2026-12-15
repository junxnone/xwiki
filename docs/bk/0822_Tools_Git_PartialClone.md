-----

| Title     | Tools Git PartialClone                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:46:08Z`                               |
| Updated @ | `2026-12-15T10:01:07Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/822) |

-----

# 部分克隆 partial clone

部分克隆（partial
clone）让你在克隆时**暂不下载全部对象**，只在需要时才从服务器按需获取。它特别适合包含大量大文件或很深历史的大仓库。与只截断历史的
[浅克隆](0787_Tools_Git_ShallowClone.md) 不同，部分克隆保留**完整的提交历史**。

## 过滤器 --filter

``` bash
git clone --filter=blob:none URL            # 无 blob 克隆
git clone --filter=tree:0 URL               # 无 tree 与 blob 克隆
git clone --filter=blob:limit=1m URL        # 不下载大于 1MB 的 blob
```

| 过滤器              | 下载内容                | 典型场景          |
| ---------------- | ------------------- | ------------- |
| `blob:none`      | 全部提交和目录树，**不含**文件内容 | 开发者日常使用，最常用   |
| `blob:limit=<n>` | 排除大于 n 的文件          | 避开大二进制文件      |
| `tree:0`         | 仅提交，不含目录树和文件        | CI 中只需读取提交元数据 |

## 工作方式

克隆后，仓库记录了一个 **promisor remote**：被省略的对象“承诺”可以从该远程获取。

    git clone --filter=blob:none
       │
       ├── 下载：全部 commit + tree
       └── 省略：blob（文件内容）
                │
    git checkout / git diff / git blame 需要某个 blob
       └── 自动从 promisor remote 按需下载

检出（checkout）工作区时只会下载当前版本需要的 blob，之后访问历史文件时才补取。

``` bash
git config remote.origin.promisor           # true
git config remote.origin.partialclonefilter # blob:none
```

## 与稀疏检出配合

大型 monorepo 常把两者合用，只下载并检出需要的目录：

``` bash
git clone --filter=blob:none --sparse URL repo
cd repo
git sparse-checkout set services/api libs/common
```

稀疏检出的详细用法见 [sparse-checkout](0474_Tools_Git_SparseCheckout.md)。

## 与浅克隆的对比

|                   | 浅克隆 `--depth` | 部分克隆 `--filter`           |
| ----------------- | ------------- | ------------------------- |
| 历史                | 截断            | 完整                        |
| 缺少的内容             | 旧提交           | 按过滤器省略的对象                 |
| 需要联网              | 否（已有部分）       | 访问被省略对象时需要联网              |
| `git log`、`blame` | 受限            | 正常（`blame` 会按需取 blob）     |
| 服务端要求             | 无特殊           | 需服务器支持（GitHub、GitLab 均支持） |

## 注意事项

  - 离线时访问被省略的对象会失败，**不适合需要离线工作的场景**。
  - `blob:none` 克隆后首次 `blame`、`log -p` 等历史操作可能触发大量零散请求，速度变慢；可用 `git
    fetch --refetch` 或预先 `git backfill`（较新版本）批量获取。
  - 服务器不支持时，`--filter` 会被忽略并提示警告。

## Reference

  - [GitHub Blog - Get up to speed with partial clone and shallow
    clone](https://github.blog/open-source/git/get-up-to-speed-with-partial-clone-and-shallow-clone/)
  - [git-clone
    --filter](https://git-scm.com/docs/git-clone#Documentation/git-clone.txt---filterltfilter-specgt)

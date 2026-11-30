-----

| Title     | Tools Git packfile                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:31:28Z`                               |
| Updated @ | `2026-11-30T19:31:28Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/477) |

-----

# packfile

[对象模型](0475_Tools_Git_Objects.md)
里每个对象最初是一个**松散对象**（`.git/objects/ab/cdef...`
一个文件一个对象，zlib 压缩）。仓库变大后，几十万个小文件既**占空间**（文件系统块浪费）又**慢**。Git 会把它们**打包成
packfile**（`.pack`）：多个对象放在一个文件里，并用 **delta
压缩**让相似对象只存差异。网络传输（`fetch`/`push`）也是用
packfile，所以理解它就理解了 Git 为什么高效，以及如何给仓库瘦身。

## 松散对象与 packfile

``` mermaid
flowchart LR
    L["松散对象 每对象一个文件 zlib 压缩"] -->|"git gc 或 git repack"| P["packfile 多对象一个文件 加 delta 压缩"]
    P --> I["pack 索引 .idx 对象 哈希 到 偏移 的查找表"]
    P -->|"网络传输"| N["fetch 与 push 使用 pack 格式"]
```

图中：`git gc`（或 `repack`）把松散对象归并成 `.pack` 文件并生成 `.idx`
索引；之后读取对象通过索引**快速定位偏移**；`fetch/push`
时发送方临时打包，接收方解包或保存。

``` bash
ls .git/objects/                      # 松散对象目录（2 位目录名）与 pack/ info/
ls -lh .git/objects/pack/             # pack-<hash>.pack 与 .idx
git count-objects -vH                 # 松散对象数、pack 数、占用大小
# count: 120  size: 480.00 KiB  in-pack: 85421  packs: 3  size-pack: 52.3 MiB  garbage: 0
git verify-pack -v .git/objects/pack/pack-*.idx | sort -k3 -n | tail -5     # 查看最大的对象（找大文件）
```

## delta 压缩

pack 中的对象可能存为\*\*"基对象 + 差异（delta）"**。Git
会找**内容相似\*\*的对象（不仅是同一文件的相邻版本，还包括相似文件）做
delta，**最新版本通常存完整内容，旧版本存差异**，使常用的"取最新版"最快。

压缩效果可以用压缩比衡量：

$$ r = \\frac{S\_{\\text{pack}}}{S\_{\\text{loose}}} $$

其中：

  - $S\_{\\text{pack}}$：打包后占用的字节数；
  - $S\_{\\text{loose}}$：同样对象以松散形式占用的字节数；
  - $r$：压缩比，越小越好，典型源码仓库 $r$ 可低至 $0.1 \\sim 0.3$。

| 概念        | 说明                                                          |
| --------- | ----------------------------------------------------------- |
| delta 链深度 | 一个对象可能依赖另一个 delta，再依赖……，`pack.depth` 默认 50；越深越省空间、越慢读取      |
| 窗口        | 在多少个相邻对象里找 delta 基，`pack.window` 默认 10；越大越省空间、越慢            |
| 大文件       | 二进制/已压缩文件 delta 效果差，仓库膨胀，见 [Git LFS](0473_Tools_Git_LFS.md) |

## 垃圾回收 gc

``` bash
git gc                                # 打包松散对象、清理过期 reflog、删除不可达对象（默认保留 2 周）
git gc --aggressive --prune=now       # 更激进地重新打包并立即清除不可达对象（耗时，偶尔用）
git repack -a -d                      # 重新打包所有对象为一个 pack 并删除旧 pack
git repack -a -d -f --depth=50 --window=250      # 强制重新计算 delta，最大压缩
git prune                             # 删除不可达的松散对象
git fsck --full                       # 校验对象完整性、找悬空对象
git maintenance start                 # 后台调度：gc、commit-graph、prefetch（Git 2.30+）
```

`git gc` 会在某些命令（`commit`、`merge`、`fetch`）后自动触发（松散对象超过约 6700
个时）。**不可达对象**（没有分支、标签、reflog 引用）在 gc 之后会被删除，**之后无法用
[reflog](0463_Tools_Git_reflog.md) 找回**，所以 gc 前确认。

## 仓库体积为什么大？如何找大文件

``` bash
# 1. 看 pack 中最大的对象
git rev-list --objects --all | git cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' \
  | awk '$1=="blob"{print $3, $4}' | sort -rn | head -10
# 2. 使用工具
git count-objects -vH
du -sh .git
pip install git-sizer && git-sizer          # 仓库规模统计
```

找到大文件后，若是误提交的二进制：

  - **从历史中移除**：`git filter-repo --path big.bin
    --invert-paths`（改写历史，需强推并通知所有协作者）；
  - **今后使用 LFS**：见 [Git LFS](0473_Tools_Git_LFS.md)；
  - 清理后：`git reflog expire --expire=now --all && git gc --prune=now
    --aggressive`。

## 传输协议中的 pack

  - **fetch/clone**：客户端告诉服务器"我已有哪些提交"，服务器只打包**差集**对象发回（thin
    pack，可引用已有对象做 delta），节省带宽。
  - **push**：本地打包新增对象上传。
  - **浅克隆 `--depth`、部分克隆 `--filter`**：服务端只打包部分对象，见
    [sparse-checkout](0474_Tools_Git_SparseCheckout.md)。
  - **bundle**：把 pack 与引用写成单个文件，用于离线传输：`git bundle create repo.bundle
    --all`。
  - **commit-graph**：额外的提交图缓存文件（`.git/objects/info/commit-graph`），加速
    `log`/`merge-base`；`git commit-graph write --reachable`。

## 常见问题

1.  **`.git` 很大但工作区很小**：历史中有大文件；用上面的方法找出，必要时瘦身。
2.  **`git gc` 后找不回旧提交**：不可达对象已被清除。
3.  **`error: ... pack-... is corrupt`**：磁盘错误或传输中断；`git fsck`，从远程重新
    `fetch`；严重时重新克隆。
4.  **松散对象很多**：运行 `git gc`；`git config gc.auto 6700` 调整阈值。
5.  **服务器 push 慢**：服务器端 pack 过多或损坏，运行 `git gc`；启用 `git maintenance`。
6.  **想看 pack 中某个对象是否 delta**：`git verify-pack -v` 输出 `depth` 列与 `base`
    哈希。

## 相关文章

  - [对象模型](0475_Tools_Git_Objects.md)
  - [Git LFS](0473_Tools_Git_LFS.md)
  - [reflog 找回提交](0463_Tools_Git_reflog.md)
  - [sparse-checkout](0474_Tools_Git_SparseCheckout.md)

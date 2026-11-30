-----

| Title     | Tools Git Objects                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:31:17Z`                               |
| Updated @ | `2026-11-30T19:31:17Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/475) |

-----

# 对象模型 blob tree commit

Git
的本质是一个**内容寻址的键值数据库**：把任何内容放进去，得到一个由内容算出的**哈希**作为键。上层的"分支"、"提交"、"合并"都是建立在这个数据库上的约定。理解四种对象，就能理解
Git 为什么**快、可靠、分支廉价**。

## 四种对象

``` mermaid
flowchart TD
    C["commit 提交 作者 时间 说明 指向根 tree 与 父 commit"] --> T["tree 目录 列出 名字 权限 与 指向的对象"]
    T --> B1["blob 文件内容 a.txt"]
    T --> B2["blob 文件内容 b.txt"]
    T --> T2["tree 子目录 src"]
    T2 --> B3["blob main.c"]
    C --> P["父 commit"]
    TAG["tag 标签对象 可选 指向 commit 附说明与签名"] --> C
```

图中：

  - **blob**：存放**文件内容**（不含文件名），内容相同的文件共享同一个 blob。
  - **tree**：存放**目录结构**，每一项是（权限、类型、哈希、名字），指向 blob 或子 tree。
  - **commit**：一次**快照**，指向一个根 tree，并记录**父提交**、作者、提交者、时间与说明。
  - **tag（附注标签）**：给某个对象（通常是 commit）起名，附带说明与签名，见
    [tag](0116_Tools_Git_tag.md)。

| 对象     | 保存什么                | 由什么决定哈希    |
| ------ | ------------------- | ---------- |
| blob   | 文件字节                | 类型头 + 内容   |
| tree   | 条目列表（模式、名字、子对象哈希）   | 全部条目       |
| commit | 根 tree 哈希、父提交、作者、说明 | 全部字段（含父哈希） |
| tag    | 目标对象、标签名、标注者、说明     | 全部字段       |

## 内容寻址

对象的名字是内容的 SHA-1（默认，新版本可用 SHA-256）哈希：

$$ \\text{id} = \\text{SHA1}(\\text{type} ;\\Vert; \\text{len} ;\\Vert;
\\text{NUL} ;\\Vert; \\text{content}) $$

其中：

  - $\\text{type}$：对象类型字符串加一个空格，如 ` blob  `（另有 `tree`、`commit`、`tag`）；
  - $\\text{len}$：内容长度（十进制字符串）；
  - $\\text{NUL}$：一个值为 0 的分隔字节；
  - $\\text{content}$：对象内容；
  - $\\Vert$：拼接；$\\text{id}$：40 位十六进制对象名。

<!-- end list -->

``` bash
echo "hello" | git hash-object --stdin          # ce013625030ba8dba906f756967f9e9ca394464a
echo "hello" | git hash-object -w --stdin       # -w 同时写入 .git/objects
git cat-file -t ce01362                          # blob：查看类型
git cat-file -p ce01362                          # hello：查看内容
```

内容相同 → 哈希相同 → **自动去重**；内容变了 → 哈希变 →
**完整性校验**；一个提交的哈希包含父提交哈希，所以**改历史会让后续所有哈希改变**，这也是为何
[交互式 rebase](0466_Tools_Git_InteractiveRebase.md) 会产生新提交。

## 亲手观察一个提交

``` bash
git init demo && cd demo
echo "v1" > a.txt && git add a.txt && git commit -m "first"
git cat-file -p HEAD
# tree 8a1e0a5...
# author Alice <a@x.com> 1700000000 +0800
# committer Alice <a@x.com> 1700000000 +0800
#
# first
git cat-file -p HEAD^{tree}
# 100644 blob 6a0c7e8...    a.txt            ← 文件名在 tree，内容在 blob
git cat-file -p 6a0c7e8
# v1
find .git/objects -type f                         # 松散对象：.git/objects/6a/0c7e8...（前两位作目录）
```

## 为什么分支廉价、快照高效

  - **快照而非差异**：每个提交指向完整的 tree；未改动的文件**复用同一个 blob**，所以存储并不"满倍增长"。
  - **分支只是指针**：一个分支是一个文件，内容是 41 字节的提交哈希（见 [refs 与
    HEAD](0476_Tools_Git_Refs.md)），创建分支几乎零成本。
  - **历史是有向无环图（DAG）**：每个提交指向父提交，合并提交有多个父，见 [merge
    与冲突解决](0464_Tools_Git_merge.md)。
  - **对象不可变**：不会被修改，只会新增；无引用的对象最终被垃圾回收，见
    [packfile](0477_Tools_Git_packfile.md)、[reflog](0463_Tools_Git_reflog.md)。

<!-- end list -->

``` mermaid
flowchart LR
    A["commit A tree1"] --> B["commit B tree2 复用未改动文件的 blob"]
    B --> C["commit C tree3"]
    M["main 指针"] --> C
```

图中：每个提交都记录自己的完整 tree，但 tree 里指向的 blob 大多与前一提交**共享**；`main`
只是指向最新提交的一个指针。

## 暂存区与对象

`git add` 做的事：把文件内容写成 **blob**（放进对象库），并在 **index**（`.git/index`）里记录"路径 →
blob 哈希"。`git commit` 则据 index 生成 **tree**，再生成 **commit** 并移动分支，见 [工作区
暂存区 仓库](0456_Tools_Git_Areas.md)。

``` bash
git ls-files --stage                  # 查看暂存区：模式 blob哈希 序号 路径
git write-tree                        # 把当前 index 写成 tree 对象
git commit-tree <tree> -p <parent> -m "msg"    # 手工创建提交对象
```

## 常见问题

1.  **Git 保存的是差异吗**：逻辑上是快照；物理上打包时会做 delta 压缩，见
    [packfile](0477_Tools_Git_packfile.md)。
2.  **改一个字符为什么整个文件是新 blob**：内容变化则哈希变化；打包后会以 delta 存储以节省空间。
3.  **文件改名 Git 怎么知道**：不记录改名，比较内容相似度**推断**（`-M`）。
4.  **SHA-1 碰撞问题**：Git 已加入碰撞检测，并支持 SHA-256 仓库（`git init
    --object-format=sha256`）。
5.  **空目录为什么不能提交**：tree 只包含文件，空目录没有 blob，不会被记录。

## 相关文章

  - [refs 与 HEAD](0476_Tools_Git_Refs.md)
  - [packfile](0477_Tools_Git_packfile.md)
  - [工作区 暂存区 仓库](0456_Tools_Git_Areas.md)
  - [tag](0116_Tools_Git_tag.md)

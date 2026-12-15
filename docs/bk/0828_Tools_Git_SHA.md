-----

| Title     | Tools Git SHA                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:49:14Z`                               |
| Updated @ | `2026-12-15T10:01:18Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/828) |

-----

# SHA-1 与 SHA-256

Git 用**哈希值**作为对象的名字：每个 blob、tree、commit、tag 都由其内容计算出的哈希唯一标识。这个设计让 Git
成为内容寻址的文件系统，也带来了数据完整性保证。

## 对象 ID 如何计算

对象的哈希不是对内容直接求哈希，而是对 **“类型 + 长度 + NUL + 内容”** 求哈希：

``` bash
# 手工验证 blob 的哈希
printf 'hello\n' | git hash-object --stdin
# ce013625030ba8dba906f756967f9e9ca394464a

printf 'blob 6\0hello\n' | sha1sum
# ce013625030ba8dba906f756967f9e9ca394464a
```

因此相同的内容永远得到相同的 ID，不同的内容几乎不会冲突，并且 commit 的 ID 取决于其
tree、父提交、作者、时间和信息，**历史上任何一处改动都会改变其后所有提交的哈希**。

## SHA-1 的问题

SHA-1 是 160 位（40 个十六进制字符）。2017 年 Google 公布了 SHAttered 攻击，实现了对 SHA-1
的**碰撞**：构造出两个不同的 PDF 具有相同哈希。

对 Git 的实际影响：

  - Git 的哈希不是用于认证，而是用于完整性与寻址，攻击者想利用碰撞篡改仓库需要事先构造冲突对象，难度远高于普通碰撞。
  - Git 2.13+ 内置了 **SHA-1DC**（带碰撞检测的 SHA-1）：遇到已知的碰撞攻击模式会直接拒绝对象。
  - 但长期趋势是迁移到更强的哈希算法。

## SHA-256 仓库

Git 2.29 起支持以 SHA-256 初始化仓库（64 个十六进制字符）：

``` bash
git init --object-format=sha256 repo256
cd repo256
git rev-parse --show-object-format      # sha256
echo hi | git hash-object --stdin       # 64 位的哈希
```

|      | SHA-1 仓库 | SHA-256 仓库          |
| ---- | -------- | ------------------- |
| 哈希长度 | 40 字符    | 64 字符               |
| 安全性  | 有碰撞攻击    | 更强                  |
| 兼容性  | 全部工具支持   | 托管平台与部分工具尚不完善       |
| 互操作  | —        | 两种格式的仓库**不能直接互相推送** |

截至目前，主流托管平台（如 GitHub）仍以 SHA-1 为主，SHA-256 属于实验性/逐步支持的状态。互操作机制（对象 ID
映射）还在演进中。

## 缩写与唯一性

日常使用的短哈希只是前缀：

``` bash
git log --oneline            # 默认 7 位起，按仓库大小自动增加
git config core.abbrev 12    # 指定位数
git rev-parse --short=12 HEAD
```

只要前缀在仓库中唯一即可。大型仓库需要更长的前缀才能避免歧义。

## 与对象模型的关系

哈希是对象模型的基础，对象类型与结构见 [对象模型 blob tree commit
tag](0475_Tools_Git_Objects.md)。验证对象完整性用 `git fsck`，见 [gc 与 fsck
检查](0839_Tools_Git_fsck.md)。

## Reference

  - [Git
    hash-function-transition](https://git-scm.com/docs/hash-function-transition)
  - [SHAttered](https://shattered.io/)
  - [Pro Git - Git
    Objects](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects)

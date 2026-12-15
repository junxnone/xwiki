-----

| Title     | Tools Git PlumbingCmds                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:49:22Z`                               |
| Updated @ | `2026-12-15T10:01:26Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/832) |

-----

# cat-file hash-object update-index

三个最基础的底层命令：`hash-object` 把内容写入对象库，`cat-file` 读取对象，`update-index`
把对象登记到暂存区。掌握它们就能看到 Git 的存储细节。概念背景见 [plumbing 与
porcelain](0831_Tools_Git_Plumbing.md)。

## hash-object：写入对象

``` bash
echo 'hello' | git hash-object --stdin        # 只计算哈希
echo 'hello' | git hash-object -w --stdin     # -w：写入 .git/objects
# ce013625030ba8dba906f756967f9e9ca394464a

git hash-object -w README.md                  # 对文件
git hash-object -t blob file                  # 指定类型（blob/tree/commit/tag）
```

写入后，对象保存在 `.git/objects/ce/013625030ba8dba906f756967f9e9ca394464a`。

## cat-file：读取对象

``` bash
git cat-file -t ce0136      # 类型：blob
git cat-file -s ce0136      # 大小（字节）
git cat-file -p ce0136      # 美化输出内容
git cat-file -e ce0136      # 检查是否存在（退出码）
```

查看提交与目录树：

``` bash
git cat-file -p HEAD
# tree 9f1d...
# parent 8a3c...
# author Alice <a@example.com> 1735700000 +0800
# committer Alice <a@example.com> 1735700000 +0800
#
# Add parser

git cat-file -p HEAD^{tree}
# 100644 blob e69de29b...    .gitignore
# 100644 blob ce013625...    README.md
# 040000 tree 4b825dc6...    src
```

批量读取很适合脚本：

``` bash
git cat-file --batch-check <<< HEAD       # 类型与大小
git rev-list --all --objects | git cat-file --batch-check='%(objectname) %(objecttype) %(objectsize) %(rest)'
```

后一条命令是查找仓库里最大对象的常用方法，见 [仓库体积过大的原因与瘦身](0837_Tools_Git_RepoSize.md)。

## update-index：操作暂存区

``` bash
# 把已有 blob 登记到暂存区的某个路径
git update-index --add --cacheinfo 100644 ce013625030ba8dba906f756967f9e9ca394464a docs/hello.txt

# 把工作区文件加入暂存区（相当于 add）
git update-index --add README.md

# 从暂存区移除，但保留工作区文件
git update-index --force-remove old.txt

# 修改可执行位
git update-index --chmod=+x run.sh
```

`--cacheinfo <mode>,<sha>,<path>` 直接指定内容，**不需要文件在工作区存在**。

## 小结：一次 add 的底层

``` bash
echo 'hello' > a.txt
git add a.txt
```

等价于：

``` bash
git hash-object -w a.txt                              # 写入 blob
git update-index --add --cacheinfo 100644 <sha> a.txt # 登记到索引
```

可以用 `git ls-files --stage` 验证，结构见 [index
暂存区的结构](0829_Tools_Git_Index.md)。把这些步骤串起来手工创建提交的完整例子见
[手工构造一个提交](0833_Tools_Git_ManualCommit.md)。

## 小技巧

  - `git cat-file -p <对象>` 是排查“这个哈希到底是什么”的第一步。
  - 带 `^{tree}`、`^{commit}` 后缀可以解引用，如 `HEAD^{tree}`。
  - 对象文件是 zlib 压缩的，不能直接 `cat`；要手工解压可用 `pigz -dc` 或 `zlib-flate
    -uncompress`。

## Reference

  - [git-cat-file](https://git-scm.com/docs/git-cat-file)
  - [git-hash-object](https://git-scm.com/docs/git-hash-object)
  - [git-update-index](https://git-scm.com/docs/git-update-index)

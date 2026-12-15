-----

| Title     | Tools Git FormatPatch                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:46:12Z`                               |
| Updated @ | `2026-12-15T10:01:10Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/824) |

-----

# format-patch 与 am

`git format-patch` 把提交导出为**邮件格式的补丁文件**，`git am`
则把这些补丁文件还原成提交并**保留作者、日期、提交信息**。这是
Linux 内核等邮件列表协作项目的标准流程。

## 与 git diff 生成补丁的区别

|        | `git diff > x.patch` | `git format-patch`  |
| ------ | -------------------- | ------------------- |
| 内容     | 仅文件差异                | 差异 + 作者 + 日期 + 提交信息 |
| 对应应用命令 | `git apply`          | `git am`            |
| 应用后    | 只改工作区，需要自己提交         | 直接生成提交，保留元数据        |
| 多个提交   | 合成一个                 | 每个提交一个文件，保留顺序       |

基础的补丁用法见 [patch](0226_Tools_Git_Patch.md)。

## 生成补丁

``` bash
git format-patch -1                    # 最近一个提交
git format-patch -3                    # 最近三个
git format-patch main..feature         # feature 相对 main 的所有提交
git format-patch origin/main           # 本地领先 origin/main 的提交
git format-patch -o out/ main..feature # 输出到目录
git format-patch --stdout main..feature > all.patch    # 合成一个文件
```

产生的文件名形如 `0001-Fix-null-pointer.patch`，内容为：

    From a1b2c3d... Mon Sep 17 00:00:00 2001
    From: Alice <alice@example.com>
    Date: Tue, 2 Jan 2025 10:00:00 +0800
    Subject: [PATCH 1/3] Fix null pointer
    
    提交说明正文
    ---
     src/a.c | 2 +-
     1 file changed, 1 insertion(+), 1 deletion(-)
    
    diff --git a/src/a.c b/src/a.c
    ...

## 应用补丁

``` bash
git am 0001-Fix-null-pointer.patch
git am out/*.patch                      # 按序应用多个
git am --3way out/*.patch               # 上下文对不上时使用三方合并
git am --signoff out/*.patch            # 追加 Signed-off-by
```

应用失败（冲突）时：

``` bash
# 手动解决冲突，然后
git add <files>
git am --continue
# 或
git am --skip       # 跳过当前补丁
git am --abort      # 放弃整个过程，回到应用前
```

## 邮件发送

`git send-email` 可以直接把补丁发到邮件列表：

``` bash
git send-email --to=dev@lists.example.org out/*.patch
```

需要配置 SMTP。评审者回复后，作者修改并发送 `v2`：

``` bash
git format-patch -v2 -3
```

## 常用选项

| 选项                     | 作用                                     |
| ---------------------- | -------------------------------------- |
| `--cover-letter`       | 生成封面信 `0000-cover-letter.patch`，说明整个系列 |
| `-v<n>`                | 标记补丁版本，如 `[PATCH v2]`                  |
| `--subject-prefix=RFC` | 修改主题前缀                                 |
| `--stat`               | 在补丁中附带统计                               |
| `--base=<commit>`      | 记录补丁基于哪个提交                             |

## Reference

  - [git-format-patch](https://git-scm.com/docs/git-format-patch)
  - [git-am](https://git-scm.com/docs/git-am)
  - [Pro Git - Public Project over
    Email](https://git-scm.com/book/en/v2/Distributed-Git-Contributing-to-a-Project#_project_over_email)

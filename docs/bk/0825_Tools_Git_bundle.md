-----

| Title     | Tools Git bundle                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:46:14Z`                               |
| Updated @ | `2026-12-15T10:01:12Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/825) |

-----

# git bundle

`git bundle` 把仓库的对象和引用打包成**一个普通文件**。这个文件可以通过 U
盘、邮件、网盘传递，另一端像远程仓库一样从中克隆或拉取。适用于**无法联网**或网络受限的环境。

## 典型场景

  - 隔离网络（内网 / 物理隔离）之间传递代码。
  - 网络条件极差，用移动介质传大仓库。
  - 备份整个仓库为单个文件。
  - 把一部分提交通过邮件或聊天工具发给同事，又不想用补丁。

## 创建

``` bash
git bundle create repo.bundle --all              # 所有分支和标签
git bundle create repo.bundle main               # 只打包 main
git bundle create update.bundle main ~10..main   # 只含最近 10 个提交
git bundle create update.bundle v1.0..main       # v1.0 之后的提交（增量）
```

增量包需要接收方**已有基础提交**，否则无法使用。

## 验证与查看

``` bash
git bundle verify repo.bundle      # 检查完整性，以及是否能应用到当前仓库
git bundle list-heads repo.bundle  # 列出包中的引用
```

## 使用

``` bash
# 从 bundle 克隆
git clone repo.bundle my-repo

# 在已有仓库中拉取
git fetch /path/to/update.bundle main:refs/remotes/bundle/main
git pull /path/to/update.bundle main

# 把 bundle 当作远程
git remote add usb /media/usb/update.bundle
git fetch usb
```

## 隔离环境的更新流程

    外网仓库                          内网仓库
       │                                │
       │ 1. 记录上次同步的提交 v1.0       │
       │ 2. git bundle create             │
       │    update.bundle v1.0..main      │
       │ ───── 通过 U 盘 ─────────────>   │
       │                                │ 3. git bundle verify update.bundle
       │                                │ 4. git pull update.bundle main

## 备份

``` bash
git bundle create backup-$(date +%F).bundle --all
```

备份文件小于或等于原仓库大小，且可以直接 `git clone` 还原。与 `git clone --mirror` 相比，bundle
更便于传输和存档，见 [备份与镜像](0842_Tools_Git_Mirror.md)。

## 注意

  - 包里**只有已提交的内容**，不包含工作区文件、暂存区、stash、钩子和配置。
  - 必须指定至少一个引用，不能创建空 bundle。
  - 增量包的前置提交不存在时，`fetch` 会报 “bundle requires these N refs”。

## Reference

  - [git-bundle](https://git-scm.com/docs/git-bundle)
  - [Pro Git -
    Bundling](https://git-scm.com/book/en/v2/Git-Tools-Bundling)

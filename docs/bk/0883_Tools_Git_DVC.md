-----

| Title     | Tools Git DVC                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:59:14Z`                               |
| Updated @ | `2026-12-15T10:03:02Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/883) |

-----

# Git 版本管理 ML 数据 DVC

机器学习项目除了代码，还有**数据集、模型文件、实验结果**，它们体积大、不适合直接提交到 Git。**DVC**（Data Version
Control）在 Git 之上增加数据与流水线的版本管理：Git 保存**轻量的元数据文件**，数据本体存放在远程存储里。

## 问题

| 做法           | 问题                                                 |
| ------------ | -------------------------------------------------- |
| 直接把数据放进 Git  | 仓库迅速膨胀，克隆缓慢，见 [仓库体积过大](0837_Tools_Git_RepoSize.md) |
| 数据放网盘、手动命名版本 | 与代码版本对不上，无法复现实验                                    |
| 只用 Git LFS   | 能存大文件，但没有流水线、实验与指标管理                               |

目标：**任意一个 Git 提交，都能复现对应的数据与模型**。

## 工作原理

    Git 仓库                                 远程存储（S3 / OSS / SSH / NAS / Google Drive）
    ├── data.csv.dvc   <-- 指针文件（哈希）      └── files/md5/ab/cdef...   <-- 数据本体
    ├── dvc.yaml       <-- 流水线定义
    ├── dvc.lock       <-- 流水线运行结果的哈希
    └── .gitignore     <-- data.csv 被忽略

`data.csv.dvc` 内容类似：

``` yaml
outs:
- md5: a1b2c3d4e5f6...
  size: 1048576000
  path: data.csv
```

切换 Git 提交时，`.dvc` 文件的哈希随之变化；执行 `dvc checkout` / `dvc pull`
即可取出对应版本的数据。思路与 [Git
LFS](0473_Tools_Git_LFS.md) 的“指针 + 外部存储”相同，且 DVC 的数据按内容哈希存储，与 Git
的对象模型一致，见 [对象模型](0475_Tools_Git_Objects.md)。

## 基本使用

``` bash
pip install dvc
git init && dvc init
git commit -m "Initialize DVC"

dvc remote add -d storage s3://my-bucket/dvc-store      # 或 ssh://、gdrive://、本地目录
dvc add data/train.csv                                  # 生成 train.csv.dvc 并加入 .gitignore
git add data/train.csv.dvc data/.gitignore
git commit -m "Add training data v1"
dvc push                                                # 数据上传到远程

# 之后：数据更新
dvc add data/train.csv
git commit -am "Update training data v2"
dvc push

# 回到旧版本
git checkout <旧提交>
dvc checkout                                            # 工作区数据同步为该提交对应版本

# 新机器
git clone ... && dvc pull
```

## 流水线与可复现

`dvc.yaml` 定义阶段，DVC 构建依赖图并只重跑受影响的阶段：

``` yaml
stages:
  prepare:
    cmd: python src/prepare.py data/raw.csv data/prepared
    deps: [src/prepare.py, data/raw.csv]
    outs: [data/prepared]
  train:
    cmd: python src/train.py data/prepared model.pkl
    deps: [src/train.py, data/prepared]
    params: [train.lr, train.epochs]
    outs: [model.pkl]
    metrics: [metrics.json]
```

``` bash
dvc repro                  # 运行流水线（仅重跑变化的阶段）
dvc dag                    # 查看依赖图
dvc params diff            # 比较超参数
dvc metrics show / diff    # 查看、比较指标
dvc exp run / show         # 实验管理
```

`dvc.lock` 记录每个阶段的输入输出哈希，一并提交到 Git，保证**代码 + 数据 + 参数**的可复现。

## 与其他工具比较

|          | Git LFS      | DVC               | MLflow / W\&B |
| -------- | ------------ | ----------------- | ------------- |
| 主要目的     | 在 Git 里存大文件  | 数据 + 流水线 + 实验的版本化 | 实验跟踪、模型注册     |
| 存储位置     | 托管平台的 LFS 存储 | 自选（S3、OSS、NAS 等）  | 服务端 / 云       |
| 与 Git 关系 | 深度集成，透明      | 指针文件，需要额外命令       | 独立，记录 Git 提交号 |
| 流水线      | 无            | 有                 | 无（可结合）        |

它们并不互斥：常用 DVC 管数据与流水线，用 MLflow / W\&B 做可视化与模型管理。

## 团队协作实践

  - 数据与模型的变更也走 PR 评审：评审者看到的是 `.dvc` 文件与指标 diff。
  - CI 中使用 `dvc pull` 获取数据，再运行测试与训练，注意凭据管理，见 [Secrets
    与环境](0871_Tools_Github_actions_Secrets.md)。
  - 远程存储开启生命周期与访问控制；定期 `dvc gc` 清理不再引用的数据。
  - 不要对同一路径同时使用 DVC 与 Git 跟踪。

## 注意

  - `.dvc` 文件丢失或远程数据被清理，就无法还原对应版本：远程存储要有备份，见
    [备份与镜像](0842_Tools_Git_Mirror.md)。
  - 数据量小（几十 MB）时，直接用 Git LFS 或普通 Git 更简单。
  - 检出时间长：使用 `dvc pull --targets` 只拉取需要的部分。

## Reference

  - [DVC Documentation](https://dvc.org/doc)
  - [DVC - Get Started](https://dvc.org/doc/start)

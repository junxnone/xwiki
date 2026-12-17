-----

| Title     | Tools Sklearn                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:25:11Z`                               |
| Updated @ | `2026-12-17T10:25:11Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/978) |

-----

# scikit-learn

scikit-learn（sklearn）是 Python 最常用的**经典机器学习**库：分类、回归、聚类、降维、模型选择、预处理，API
统一、文档完善。它建立在 NumPy、[SciPy](0977_Tools_SciPy.md) 与 pandas
之上，是数据分析走向建模的下一步。深度学习请看
[PyTorch](https://junxnone.github.io/aiwiki/#/0168_Tools_Pytorch)。

## 安装

``` bash
pip install scikit-learn
```

导入时模块名是 `sklearn`。

## 统一的 API

所有估计器（estimator）遵循相同接口：

| 方法                 | 作用                  |
| ------------------ | ------------------- |
| `fit(X, y)`        | 从训练数据学习参数           |
| `predict(X)`       | 预测（分类 / 回归）         |
| `predict_proba(X)` | 分类概率                |
| `transform(X)`     | 转换（预处理、降维）          |
| `fit_transform(X)` | 等价于 fit 后 transform |
| `score(X, y)`      | 默认评分（分类准确率、回归 R²）   |

数据格式：**`X` 是二维特征矩阵 `(n_samples, n_features)`，`y` 是一维标签
`(n_samples,)`**。可以直接传 pandas DataFrame / Series 或 NumPy 数组，形状见
[shape 与 reshape](0896_Tools_Numpy_Reshape.md)。

## 完整示例

``` python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, classification_report

df = pd.read_csv("data.csv")
X = df.drop(columns=["label"])
y = df["label"]

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42, stratify=y)

model = RandomForestClassifier(n_estimators=200, random_state=42)
model.fit(X_train, y_train)

pred = model.predict(X_test)
print(accuracy_score(y_test, pred))
print(classification_report(y_test, pred))
```

  - `stratify=y` 保持训练 / 测试集的类别比例一致；
  - `random_state` 固定随机种子，保证可复现，随机数见 [随机数
    random](0903_Tools_Numpy_Random.md)。

## 常用算法

| 任务   | 算法                                                                                                      |
| ---- | ------------------------------------------------------------------------------------------------------- |
| 分类   | `LogisticRegression`、`RandomForestClassifier`、`GradientBoostingClassifier`、`SVC`、`KNeighborsClassifier` |
| 回归   | `LinearRegression`、`Ridge` / `Lasso`、`RandomForestRegressor`、`GradientBoostingRegressor`                |
| 聚类   | `KMeans`、`DBSCAN`、`AgglomerativeClustering`                                                             |
| 降维   | `PCA`、`TSNE`、`TruncatedSVD`                                                                             |
| 异常检测 | `IsolationForest`、`OneClassSVM`                                                                         |

经验：表格数据先用 **线性模型（基线）→ 随机森林 / 梯度提升（性能）**；梯度提升还有更快的
`HistGradientBoosting`，以及外部库 XGBoost、LightGBM。

## 预处理

``` python
from sklearn.preprocessing import StandardScaler, OneHotEncoder, OrdinalEncoder
from sklearn.impute import SimpleImputer

StandardScaler()                            # 标准化：(x - 均值) / 标准差
OneHotEncoder(handle_unknown="ignore")     # 类别 -> 独热编码
SimpleImputer(strategy="median")           # 缺失值填充，pandas 版本见 fillna 与 dropna
```

标准化公式为：

$$ x' = \\frac{x - \\mu}{\\sigma} $$

其中：$x$ 为原始特征值；$\\mu$、$\\sigma$ 为**训练集**上该特征的均值与标准差；$x'$ 为标准化后的值。

### 关键原则：不要数据泄漏

预处理的统计量（均值、方差、类别表、缺失填充值）**只能在训练集上 `fit`**，再应用到测试集：

``` python
scaler = StandardScaler().fit(X_train)
X_train_s = scaler.transform(X_train)
X_test_s = scaler.transform(X_test)        # 用训练集的均值 / 方差
```

在划分前对全部数据 `fit_transform` 会把测试集信息泄漏进训练，使评估偏乐观。解决办法是下面的 Pipeline。

## Pipeline 与 ColumnTransformer

把预处理和模型串成一个整体，交叉验证时每一折自动只用训练部分 `fit`：

``` python
from sklearn.pipeline import Pipeline
from sklearn.compose import ColumnTransformer
from sklearn.linear_model import LogisticRegression

num_cols = X.select_dtypes("number").columns
cat_cols = X.select_dtypes(["object", "category"]).columns

pre = ColumnTransformer([
    ("num", Pipeline([("imp", SimpleImputer(strategy="median")), ("sc", StandardScaler())]), num_cols),
    ("cat", Pipeline([("imp", SimpleImputer(strategy="most_frequent")),
                      ("oh", OneHotEncoder(handle_unknown="ignore"))]), cat_cols),
])

clf = Pipeline([("pre", pre), ("model", LogisticRegression(max_iter=1000))])
clf.fit(X_train, y_train)
clf.score(X_test, y_test)
```

按列类型选择 `select_dtypes` 见 [dtype 与类型系统](0909_Pandas_dtype.md)。`Pipeline`
可以整体保存（`joblib.dump`）和部署。

## 模型评估

### 交叉验证

``` python
from sklearn.model_selection import cross_val_score, StratifiedKFold

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
scores = cross_val_score(clf, X, y, cv=cv, scoring="f1")
scores.mean(), scores.std()
```

**时间序列数据不能随机划分**，要按时间切分（`TimeSeriesSplit`），否则用未来预测过去，见 [shift
与差分](0946_Pandas_TimeSeries_shift_diff.md) 中「先 shift 再
rolling」的泄漏提醒。

### 指标

| 任务    | 常用指标                                          |
| ----- | --------------------------------------------- |
| 分类    | accuracy、precision / recall / F1、ROC AUC、混淆矩阵 |
| 类别不平衡 | F1、PR-AUC、`class_weight="balanced"`           |
| 回归    | MAE、RMSE、R²                                   |
| 聚类    | 轮廓系数、调整兰德指数                                   |

**准确率在类别不平衡时会误导**：99% 是负例，全预测负例也有 99% 准确率。

## 超参数调优

``` python
from sklearn.model_selection import GridSearchCV, RandomizedSearchCV

grid = GridSearchCV(clf, {"model__C": [0.1, 1, 10]}, cv=5, scoring="f1", n_jobs=-1)
grid.fit(X_train, y_train)
grid.best_params_, grid.best_score_
```

参数名用 `步骤名__参数名`；大空间用
`RandomizedSearchCV`。调参只用训练集（内部交叉验证），**最后才用测试集评估一次**。

## 特征与解释

``` python
model.feature_importances_                       # 树模型的特征重要性
pd.Series(model.feature_importances_, index=X.columns).sort_values().plot.barh()    # 见 plot 折线 柱状 散点
from sklearn.inspection import permutation_importance
```

画图见 [plot 折线 柱状 散点](0951_Pandas_Visualization_plot.md)；先用 [相关性
corr](0949_Pandas_Stats_corr.md) 和 [描述统计](0948_Pandas_Stats_Describe.md)
了解数据，通常比直接上复杂模型更有价值。

## 保存与加载

``` python
import joblib
joblib.dump(clf, "model.joblib")
clf = joblib.load("model.joblib")
```

`joblib` 文件基于 pickle，**不要加载不可信来源的文件**；版本升级后可能不兼容，保存时同时记录 sklearn 版本。

## 工作流程小结

1.  明确问题类型（分类 / 回归 / 聚类）与评价指标；
2.  探索数据、清洗，见 [fillna 与
    dropna](0927_Pandas_UseCase_fillna_dropna.md)、[异常值处理](0929_Pandas_UseCase_Outliers.md)；
3.  划分训练 / 测试集（注意时间、分组）；
4.  用 Pipeline 建立**简单基线**；
5.  交叉验证对比不同模型，调参；
6.  在测试集上做最终评估，分析错误；
7.  保存模型，记录数据版本与参数。

## 常见问题

| 现象                                              | 处理                                                       |
| ----------------------------------------------- | -------------------------------------------------------- |
| `ValueError: could not convert string to float` | 类别特征需先编码                                                 |
| `Input contains NaN`                            | 多数模型不接受 NaN，加 imputer（`HistGradientBoosting` 例外）         |
| 训练分数很高、测试很低                                     | 过拟合：简化模型、正则化、增加数据、检查泄漏                                   |
| 线性模型 / SVM / KNN 效果差                            | 特征没有标准化                                                  |
| 每次结果不同                                          | 设置 `random_state`                                        |
| 预测时列顺序 / 类别不一致                                  | 用 Pipeline，保存整体；`OneHotEncoder(handle_unknown="ignore")` |
| 想用 GPU / 大规模深度学习                                | 超出 sklearn 范围，用 PyTorch 等                                |

## Reference

  - [scikit-learn User
    Guide](https://scikit-learn.org/stable/user_guide.html)
  - [Choosing the right
    estimator](https://scikit-learn.org/stable/machine_learning_map.html)
  - [Common pitfalls and recommended
    practices](https://scikit-learn.org/stable/common_pitfalls.html)

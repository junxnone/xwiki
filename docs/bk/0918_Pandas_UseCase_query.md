-----

| Title     | Pandas UseCase query                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:04:00Z`                               |
| Updated @ | `2026-12-17T10:04:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/918) |

-----

# query

`DataFrame.query` 用**字符串表达式**筛选行，写法接近 SQL 的
`WHERE`，在多个条件组合时比布尔掩码更简洁易读。基础的条件筛选见
[条件筛选](0201_Pandas_UseCase_condition.md)，按标签 / 位置的选取见 [loc 与
iloc](0917_Pandas_UseCase_loc_iloc.md)。

## 对比布尔掩码

``` python
import pandas as pd

df = pd.DataFrame({
    "name": ["a", "b", "c", "d"],
    "age": [20, 30, 40, 50],
    "city": ["BJ", "SH", "BJ", "GZ"],
    "score": [60.0, 85.5, 90.0, 70.2],
})

# 布尔掩码
df[(df["age"] > 25) & (df["city"] == "BJ")]

# query
df.query("age > 25 and city == 'BJ'")
```

`query` 中可以直接用列名，用 `and` / `or` / `not`（也支持 `&` `|` `~`），不需要每个条件都加括号和
`df[...]`。

## 常用写法

``` python
df.query("age >= 30")
df.query("30 <= age < 50")                  # 链式比较
df.query("city in ['BJ', 'SH']")            # in
df.query("city not in ['GZ']")
df.query("name.str.startswith('a')", engine="python")   # 调用字符串方法
df.query("score.isna()")                    # 缺失值
df.query("age > score / 3")                 # 列之间运算
```

字符串值必须加引号：双引号包裹整个表达式时，里面用单引号，反之亦然。

## 引用外部变量：@

``` python
min_age = 25
cities = ["BJ", "SH"]
df.query("age > @min_age and city in @cities")
```

`@` 引用的是 Python 局部或全局变量，避免了字符串拼接，也不会有 SQL 注入式的问题。

## 列名带空格或特殊字符

用反引号包住：

``` python
df.query("`user name` == 'a' and `age(years)` > 20")
```

更好的做法是先把列名规范化：

``` python
df.columns = df.columns.str.strip().str.lower().str.replace(r"\W+", "_", regex=True)
```

## 查询索引

``` python
df.query("index > 1")               # 用 index 指代行索引
df.query("ilevel_0 > 1")            # MultiIndex 的某一层，见 MultiIndex
```

MultiIndex 的层级查询见 [MultiIndex](0920_Pandas_UseCase_MultiIndex.md)。

## 链式使用

`query` 返回新 DataFrame，适合在方法链中使用：

``` python
result = (
    df.query("age > 25")
      .assign(level=lambda d: d["score"] // 10)
      .sort_values("score", ascending=False)
      .head(3)
)
```

对比赋值式写法，链式写法不会产生一堆临时变量，也不容易触发
[SettingWithCopyWarning](0185_Pandas_Issues_SettingWithCopyWarning.md)。

## 性能

  - 数据量很大（约 10 万行以上）且表达式含多个算术运算时，`query` 借助 `numexpr` 可能更快，前提是安装了
    `numexpr`；
  - 小数据下 `query` 要解析字符串，反而比布尔掩码略慢，不必为性能而选用；
  - 相关的 `DataFrame.eval` 用同样的语法做列运算：

<!-- end list -->

``` python
df.eval("ratio = score / age")       # 新增列
df["ratio"] = df.eval("score / age")
```

## 使用限制

| 限制                       | 说明                                       |
| ------------------------ | ---------------------------------------- |
| 不能做复杂 Python 逻辑          | 需要自定义函数时用 `df[df["x"].apply(f)]`         |
| 列名需是合法标识符或加反引号           | 否则解析失败                                   |
| 字符串方法需 `engine="python"` | 默认 `numexpr` 引擎不支持                       |
| 与关键字同名的列                 | 如列名叫 `class`、`in`，需加反引号                  |
| 表达式中的错误                  | 多为 `UndefinedVariableError`：列名拼错，或忘了 `@` |

## 选择建议

  - 条件少、简单：布尔掩码即可；
  - 多个条件组合、可读性优先、方法链中：`query`；
  - 需要对筛选结果赋值：用 `df.loc[mask, col] = value`，`query` 返回的是拷贝，不能用来赋值。

## Reference

  - [DataFrame.query](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.query.html)
  - [Indexing: The query()
    method](https://pandas.pydata.org/docs/user_guide/indexing.html#the-query-method)

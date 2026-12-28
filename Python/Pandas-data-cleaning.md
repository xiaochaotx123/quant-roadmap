## 一、什么是数据清洗？

假设我们获得了股票行情数据：
|股票|收盘价|成交量|
|-|-|-|
|AAA|12.5|1000|
|BBB|NaN|1800|
|CCC|error|2200|
|DDD|-10|1400|
|EEE|30.0|-800|  

这些数据并不适合直接进行量化研究。  

例如，负数收盘价、负数成交量以及无法转换为数字的字符串，都需要进行处理。  

**数据清洗（Data Cleaning）的目的，是让原始数据符合后续分析所要求的格式和质量标准**  

## 二、数据类型转换  

### 1. `dtypes`  

查看 DataFrame 各列的数据类型：  

```
print(df.dtypes)
```  

假设有一个 Series：

```
prices = pd.Series(["12.5", "20.0", NaN, "error", None])
```  

显然，这些数据不能直接作为数值进行计算。  

### 2. `pd.to_numeric()`  

```
prices = pd.to_numeric(prices, errors="coerce")
```    

其中 `errors="coerce"` 表示将无法转换为数值的数据切换成缺失值。  

对于这个 `errors` 参数，常用的有两个参数：
- `raise`：转换失败时抛出异常，默认行为
- `coerce`：转换失败时产生缺失值  

在行情数据清洗中，`coerce` 可以帮助我们找到不合法的数值记录，但不能直接认定这些记录已经被处理完毕。  


## 三、缺失值处理  

### 1. `isna()` 与 `notna()`  

```
prices.isna()
```  

用于判断每个元素是否为缺失值，返回布尔类型的 Series  

```
prices.notna()
```  

作用与 `isna()` 相反，用于判断每个元素是否为非缺失值，返回布尔类型的 Series    

统计缺失值数量：  
```
df.isna().sum()
```  

### 2. `dropna()`：删除缺失值  

```
df = df.dropna()
```  

默认删除含有缺失值的行  

但很多时候，我们只关心某些重要列是否存在缺失值，因此可以使用：  
```
df = df.dropna(subset=["volume", "close"])  
```  

这样只有当收盘价或成交量存在缺失值时，才会删除对应的行。  

### 3. `fillna()`：填充缺失值  

```
df["note"] = df["note"].fillna("unknown")
```  

将 `note` 列中的缺失值替换为 `"unknown"`  

注意：**不能为了消除 NaN 就随意填充数据**  

例如，缺失值的收盘价不能直接填充为 0，否则可以产生错误的收益率或者除零问题。缺失成交量也不一定意味着成交量为 0  

填充什么内容，需要根据数据的实际含义决定  

## 四、重复数据处理  

例如下面三条股票价格记录：  

|日期|股票|收盘价|
|-|-|-|
|2026-12-24|AAA|10|
|2026-12-25|AAA|11|
|2026-12-25|AAA|11|  

第一条和第二条虽然都是 AAA 股票，但日期不同，并不属于重复行情。  

第二条和第三条才是完全重复的记录。  

### 1. `duplicated()`  

```
print(df.duplicated()) 
```  

检查是否存在重复记录，返回布尔类型的 Series。默认情况下，重复记录第一次出现的位置不会被标记为 `True`   

### 2. `drop_duplicates()` 

```
df = df.drop_duplicates()
```  

默认保留第一条完全相同的记录  

也可以针对指定的列检查重复  

```
df.duplicated(subset=["data", "symbol"], keep=False) 
```  

这里的 `keep=False` 会标记所有重复出现的键。  

但是，如果同一天、同一只股票存在两个不同的收盘价，我们不能简单地认为保留第一条就一定正确，还需要确定哪条记录可信。  

## 五、不合法数据处理  

**不存在缺失值，不代表数据一定合法。**  

例如本次模拟行情的清洗规则为：

- 收盘价必须大于 0
- 成交量必须大于或等于 0  

使用此前学习的布尔筛选即可：  
```
df = df[(df["close"] > 0) & (df["volume"] >= 0)]
```  

这一步体现的是数据的业务含义，而不仅仅是 Pandas 语法。  


```
import pandas as pd

raw_df = pd.DataFrame(
    {
        "symbol": ["AAA", "AAA", "BBB", "CCC", "DDD", "EEE", "FFF", "GGG"],
        "close": ["12.5", "12.5", "bad", None, "20.0", "0", "18.0", "25.0"],
        "volume": ["1000", "1000", "800", "900", None, "300", "-100", "0"],
        "note": [None, None, "ok", "ok", "ok", "ok", "ok", None]
    }
)


# 1.使用 copy() 创建独立的工作 DataFrame，保证 raw_df 不被修改。
df = raw_df.copy()

# 2.查看各列的数据类型及缺失值数量。
print(df.dtypes)
print(df.isna().sum())

# 3.删除完全重复的记录。
df = df.drop_duplicates()
print(df)

# 4.将 close 和 volume 两列转换为数值类型。
df["close"] = pd.to_numeric(df["close"], errors="coerce")
df["volume"] = pd.to_numeric(df["volume"], errors="coerce")
print(df)
print(df.dtypes)

# 5.再次统计缺失值数量，并解释为什么发生变化。
print(df.isna().sum())
# close 这一列的缺失值数量增加1，原因是close中的一个名为bad的错误数据修改为了缺失值
# not 这一列的缺失值数量减少1，原因是操作3中删除了AAA 12.5 1000 NaN这一行重复数据，所以note这一列的缺失值减少1

# 6.删除 close 或 volume 缺失的记录，不因 note 缺失而删除股票。
df = df.dropna(subset=["close", "volume"])
print(df)

# 7.将 note 的缺失值填充为 "unknown"。
df["note"] = df["note"].fillna("unknown")
print(df)

# 8.删除收盘价不大于0、成交量小于0的非法记录。
df = df[(df["close"] > 0) & (df["volume"] >= 0)]
print(df)

# 9.输出最终 DataFrame、形状，以及未经修改的 raw_df。
print(f"{'\n'}Final DataFrane：")
print(df)
print(df.shape)
print(raw_df)
```
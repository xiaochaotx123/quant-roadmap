```
import pandas as pd

raw_market = pd.DataFrame(
    {
        "symbol": ["AAA", "BBB", "CCC"],
        "close": [12.5, 20.0, 15.0],
        "volume": [1000, 800, 0]
    }
)

alias = raw_market


alias.loc[1, "volume"] = 500

print(raw_market)
print(alias)
```  


- `loc`：按照行、列的**标签**进行访问
- `iloc`：按照行、列的**整数位置**进行访问，位置从0开始  

`loc` 也可以使用整数，只要这个整数确实是一个标签  

## loc 的三种基本用法  

### 1. 单个标签选择  

```
market.loc["BBB", "close"]
```

返回单个数值：`18.0`  

### 2. 多个标签选择  

如果想同时获取多个行、多个列，可以将标签写入列表。   

```
print(market.loc[["DDD", "CCC"], ["volume", "close"]])
```  

注意，这种写法不仅可以选择多行、多列，还能够按照我们指定的顺序排列结果。  

这比你逐个获取数据再使用 f-string 输出更加方便，也更适合处理大量股票数据。  


### 3. 标签切片选择  

对于第4小问，你认为需要先找到标签对应的位置，然后通过循环输出。  

这个思路能够实现功能，但实际上 Pandas 已经提供了相应的功能，不需要自己编写循环。  

例如：
```
print(market.loc["CCC":"DDD"])
```  

输出：
```
     close  volume
CCC   12.0    1000
AAA   20.0     800
DDD   15.0     600
```  


这里有一个非常重要的细节： 
**`loc` 的标签切片包含起始标签和结束标签**  



### 4. Pandas 的一个重要特性：选择方式会影响返回对象的数据类型  

|访问方式|返回类型|维度|
|-|-|-|
|`market.loc["AAA", "close"]`|标量|0|
|`market.loc["AAA", ["close"]]`|Series|1|
|`market.loc[["AAA"], "close"]`|Series|1|
|`market.loc[["AAA"], ["close"]]`|DataFrame|2|  

即使获取的是同一个数值，返回的对象类型也可能不同。  


## iloc 位置索引  

### 1. 基本语法  

```
df.iloc[行位置, 列位置]
```  

与 `loc` 不同，`iloc` 不关心标签是什么，只关心数据所在的位置，位置从 0 开始  

### 2. 三种选择方式  

|用法|实例|含义|
|-|-|-|
|单个位置|`df.iloc[0, 1]`|第一行、第二列|
|位置列表|`df.iloc[[2, 0], [1， 0]]`|按指定位置和顺序选择|
|位置切片|`df.iloc[0:2, :]`|获取前两行的所有列|  

### 3. 特别注意切片的区别  

![alt text](image-10.png)  

```
import pandas as pd

market = pd.DataFrame({
    "close": [12.0, 20.0, 15.0, 18.0],
    "volume": [1000, 800, 0, 1600]
}, index=["CCC", "AAA", "DDD", "BBB"])

# 1.获取 AAA 和 CCC 的收盘价与成交量，按照 AAA、CCC 的顺序输出。（重新完成原来的第2小问）
print(market.loc[["AAA", "CCC"], ["close", "volume"]])
print()

# 2.获取从 AAA 到 BBB 的所有行。（完成原来的第4小问）
print(market.loc["AAA":"BBB"])
print()

# 3.获取从 CCC 到 DDD 的所有行，但只保留 volume 列。
print(market.loc["CCC":"DDD", "volume"])
print()

# 思考题
print(market.loc["AAA", "close"])
print(market.loc[["AAA"], ["close"]])

print(type(market.loc["AAA", "close"])) # 这个是numpy中浮点数类型
print(type(market.loc[["AAA"], ["close"]])) # 这个是pandas中的DataFrame类型
```

```
import pandas as pd

market = pd.DataFrame(
    {
        "close": [18.0, 12.0, 25.0, 10.0],
        "volume": [1500, 600, 2100, 0]
    },
    index=[30, 10, 50, 20]
)

# 1.获取标签为 50 的股票的收盘价。
print(market.iloc[2, 0])

# 2.获取标签为 20 和 30 的两支股票的数据
# 行按照 20、30 的顺序排列，列按照 volume、close 的顺序排列。
print(market.iloc[[3, 0], [1, 0]])

# 3.使用切片获取第二行到第三行的所有数据。
print(market.iloc[1:3, :])

# 4.将标签为 10 的股票的成交量修改为 900。
print(f"修改前成交量为：{market.iloc[1, 1]}")
market.iloc[1, 1] = 900
print(f"修改后成交量为：{market.iloc[1, 1]}")
```  


## len() 和 shape  

### 1. 基本用法  

|表达式|返回值|含义|
|-|-|-|
|`len(market)`|`4`|行数|
|`market.shape`|`(4, 2)`|数据形状|
|`market.shape[0]`|`4`|行数|
|`market.shape[1]`|`2`|列数|  

注意：`len()` 是Python的内置函数，而 `shape` 是Pandas对象的属性，不需要加括号  

### 2. 在量化数据清洗中的实际应用  

```
before = len(cleaned_df)

# 执行某项数据清洗操作

report["removed"] = before - len(cleaned_df)
```

这就是 `len` 非常经典的应用：**通过处理前后的行数差距，统计删除了多少条记录**  

```
import pandas as pd

raw_market = pd.DataFrame(
    {
        "symbol": ["AAA", "BBB", "CCC", "AAA", "DDD"],
        "close": [12.5, None, 15.0, 12.5, 21.0],
        "volume": [1000, 800, 0, 1000, None]
    },
    index=[10, 20, 30, 40, 50]
)

report = {}
report["original_rows"] = raw_market.shape[0]
report["original_columns"] = raw_market.shape[1]
working = raw_market.iloc[0:3, :]
report["final_rows"] = working.shape[0]
report["removed_rows"] = raw_market.shape[0] - working.shape[0]

for idx in report:
    print(idx, report[idx])

```  


## isna() 和 notna()  

这两个方法是数据清洗中非常重要的基础工具，需要熟练掌握。  

### 1. 基本功能  

|方法|遇到缺失值|遇到非缺失值|
|-|-|-|
|`isna()`|True|False|
|`notna()`|False|True|  

这两个方法不会修改原始数据，而是返回对应的布尔类型对象。  

特别注意：**数值 0 并不是缺失值**  

### 2. 与 sum() 结合使用  

在 Python 的数值计算中，布尔值可以参与求和：  

- `True = 1`
- `False = 0`  

因此：  
```
s.isna().sum()
```  

可以统计缺失值的数量，而：  

```
s.notna().sum()
```  

可以统计非缺失值的数量   

当操作对象是 DataFrame 时：  

```
df.isna().sum()
```  

**默认按照列进行统计，返回一个 `Series`，其中包含每一列的缺失值数量**  

如果希望统计整个 DataFrame 中缺失值的总数量，则可以继续求和：  

```
df.isna().sum().sum()
```  

第一次 `sum()` 得到各列的缺失值数量，第二次 `sum()` 得到这些数量相加  

### 3. 哪些数据属于缺失值？  

|数据|是否属于缺失值|  
|-|-|
|`None`|是|
|`np.nan`|是|
|`pd.NA`|是|
|`0`|否|
|`""`（空字符串）|否|
|`"bad"`|否|  

因此，**缺失值和非法数据并不是同一个概念**  

```
import pandas as pd

raw_market = pd.DataFrame(
    {
        "symbol": ["AAA", "BBB", "CCC", "AAA", "DDD"],
        "close": [12.5, None, 15.0, 12.5, 21.0],
        "volume": [1000, 800, 0, 1000, None]
    },
    index=[10, 20, 30, 40, 50]
)


# 1.统计每一列的缺失值数量。
print(raw_market.isna().sum())

# 2.统计整个 DataFrame 的缺失值总数量。
print(raw_market.isna().sum().sum())

# 3.统计 close 列的非缺失值数量。
print(raw_market["close"].notna().sum())

# 4.统计 volume 列的非缺失值数量。
print(raw_market["volume"].notna().sum())

# 5.计算 close 列的缺失率，以百分比输出。
percent = raw_market["close"].isna().sum() * 100 / len(raw_market)
print(f"{percent:.2f}%")
```  


## pd.to_numeric()    

### 1. 基本功能  

将能够转换的内容转换成**数值类型**。  

```

```

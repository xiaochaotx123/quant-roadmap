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
s = pd.Series(["10.5", "bad", None, "0"])

result = pd.to_numeric(s, errors="coerce")
```  

数值类型转换过程  
pd.to_numeric(s, errors="coerce")  

### 2. errors 参数  

目前重点掌握两个参数值。  

|参数|转换失败时的行为|
|-|-|
|`errors="raise"`（默认）|抛出异常|
|`errors="coerce"`|将无法转换的值变成缺失值|  


这也就是为什么在进行数据转换之后，还需要再次检查缺失值的数量  

### 3. 区分三个方法  

|方法|核心作用|
|-|-|
|`isna()`|检测缺失值|
|`fillna()`|填充缺失值|
|`pd.to_numeric()`|转换数值类型|  


```
import pandas as pd

s = pd.Series(["12.5", "bad", None, "0", ""])


# 1.转换前的缺失值数量。
print(s.isna().sum())

# 2.使用 pd.to_numeric() 并设置 errors="coerce" 后的完整 Series。
result = pd.to_numeric(s, errors="coerce")
print(result)

# 3.转换后的缺失值数量。
print(result.isna().sum())

# 4.转换后非缺失值的数量。
print(result.notna().sum())


# 5.原始 Series s 的内容是否发生改变？
print(s)
print(result)
```

```
import pandas as pd

raw_market = pd.DataFrame({
    "symbol": ["AAA", "BBB", "CCC", "DDD", "EEE"],
    "close": ["12.5", "bad", "15.0", None, "21.0"],
    "volume": ["1000", "800", "0", "bad", "500"]
})

# 1.创建独立副本 working。
working = raw_market.copy()

# 2.输出各列原始数据类型。
print(working.dtypes)

# 3.统计转换前各列缺失值数量。
print(working.isna().sum())

# 4.将 close 和 volume 转换成数值类型，无法转换的数据处理为缺失值。
working["close"] = pd.to_numeric(working["close"], errors="coerce")
working["volume"] = pd.to_numeric(working["volume"], errors="coerce")

# 5.再次输出各列的数据类型及缺失值数量。
print(working.isna().sum())

# 5.输出 raw_market，确认原始数据未被修改。
print(raw_market)
```  

## dropna()  

### 1. 基本功能  

`dropna()` 用于删除包含缺失值的行或列，**默认删除存在任意缺失值的行**  

```
result = df.dropna()
```  

默认不会直接删除 `df`，因此需要使用变量接收返回结果  

### 2. subset 参数  

这是实际数据清洗中非常重要的参数。  

```
result = df.dropna(subset=["close", "volume"]) 
```    

它表示只依据 `close` 和 `volume` 两列判断是否删除记录，其他列中的缺失值不影响删除操作  

### 3. how 参数  


|参数|删除条件|
|-|-|
|`how="any"`|被检查的字段中至少存在一个缺失值|
|`how="all"`|被检查的字段全部都是缺失值|  

`how` 可以和 `subset` 搭配使用  

例如：  

```
df.dropna(subset=["close", "volume"], how="all")
```  

只有当一条记录的收盘价和成交量**同时为缺失值**的时候，才会删除该记录  

```
import pandas as pd

market = pd.DataFrame(
    {
        "symbol": ["AAA", "BBB", "CCC", "DDD", "EEE", "FFF"],
        "close": [12.5, None, 15.0, 20.0, 21.0, None],
        "volume": [1000, 800, 0, None, 500, None],
        "note": [None, "ok", "ok", "ok", None, "ok"]
    }
)


print(market.dropna())
print(market.dropna(subset=["close", "volume"]))
print(market.dropna(subset=["close", "volume"], how="all"))
```  

```
import pandas as pd

market = pd.DataFrame(
    {
        "symbol": ["AAA", "BBB", "CCC", "DDD", "EEE", "FFF"],
        "close": [12.5, None, 15.0, 20.0, 21.0, None],
        "volume": [1000, 800, 0, None, 500, None],
        "note": [None, "ok", "ok", "ok", None, "ok"]
    }
)


# 1.创建原始数据的独立副本 working。
working = market.copy()

# 2.统计清洗前的行数。
print(len(working))
pre = len(working)

# 3.删除 close 或 volume 缺失的记录。
working = working.dropna(subset=["close", "volume"])

# 4.统计清洗后行数及删除行数。
print(len(working))
print(f"删除的行数为：{pre - len(working)}")

# 5.确认原始 market 未被修改。
print(market)
```  

## fillna()  

### 1. 基本功能  

`fillna()` 用于填充缺失值  

它与刚刚学习的 `dropna()` 有一个很重要的区别  

![alt text](image-11.png)  

### 2. 三种常用写法  

#### 写法一：统一填充  

```
df = df.fillna(0)
```  

尝试将这整个 DataFrame 中的缺失值填充为 `0`，但必须考虑各列的数据类型是否兼容，以及这种填充值是否合理  

#### 写法二：指定列填充  

这是之前的数据清洗程序中使用过的方法。   

```
df["note"] =  df["note"].fillna("ok")
```  

只填充 `note` 这一列的缺失值，不影响其他列   

#### 写法三：不同列使用不同的填充值    

可以传入一个字典：  
```
df = df.fillna(
    {
        "note": "unknown",
        "status": "unchecked"
    }
)
```  

字典的键值表示列标签，值表示该列对应的填充值  

没有出现在字典中的列不会被填充  

### 3. 是否会修改原始数据？  

注意下面两条语句的区别：  

```
df["note"].fillna("unknown")  
```  

```
df["note"] = df["note"].fillna("unknown")
```  

第一条语句返回填充后的 Series，但没有将结果保存保存回去；第二条语句才会将处理后的结果赋值给对应列  

### 4. 示例  
```
import pandas as pd

market = pd.DataFrame(
    {
        "symbol": ["AAA", "BBB", "CCC", "DDD", "EEE", "FFF"],
        "close": [12.5, None, 15.0, 20.0, 21.0, None],
        "volume": [1000, 800, 0, None, 500, None],
        "note": [None, "ok", "ok", "ok", None, "ok"]
    }
)


# 1.创建独立副本 working。
working = market.copy()

# 2.将 note 列的缺失值填充为 "unknown"。
working["note"] = working["note"].fillna("unknown")

# 3.输出填充后的 DataFrame。
print(working)

# 4.统计填充后各列的缺失值数量。
print(working.isna().sum())

# 5.输出原始 market，验证其内容未发生改变。
print(market)
```

```
import pandas as pd

market = pd.DataFrame(
    {
        "symbol": ["AAA", "BBB", "CCC", "DDD", "EEE", "FFF"],
        "close": [12.5, None, 15.0, 20.0, 21.0, None],
        "volume": [1000, 800, 0, None, 500, None],
        "note": [None, "ok", "ok", "ok", None, "ok"]
    }
)

working = market.copy()

working = working.fillna(
    {
        "note": "unknown",
        "volume": -1
    }
)

print(working.isna().sum())
```  

## duplicated()  

### 1. 基本功能  

`duplicated` 用于检测重复记录，返回一个布尔类型的 Series，而不会删除任何记录  

其判断结果可以受到 `keep` 参数的影响   


```
s = pd.Series(["A", "B", "A", "A", "C"])
```  

|参数|判断规则|
|-|-|
|`keep="first"`|第一次出现的不标记为重复|
|`keep="last"`|最后一次出现的不标记为重复|
|`keep=False`|所有参与重复的记录都标记为重复|   

### 2. subset 参数  

```
df.duplicated()
```  

默认根据所有列判断两条记录是否重复   

而下面的写法：  

```
df.duplicated(
    subset=["data", "symbol"],
    keep=False
)
```  

只依据日期和股票代码组成的联合键判断记录是否重复  

在这量化日频行情数据处理中非常重要，因为在本题的数据规范下，**同一支股票、同一个交易日应该只有一条行情记录**  

即使两条记录的收盘价格不同，它们也可能存在业务键冲突   

### 3. 示例  
```
import pandas as pd

market = pd.DataFrame(
    {
        "date": [
            "2026-12-24", "2026-12-24",
            "2026-12-25", "2026-12-24",
            "2026-12-24", "2026-12-25",
            "2026-12-24"
        ],
        "symbol": [
            "AAA", "AAA", "AAA", "BBB",
            "BBB", "CCC", "AAA"
        ],
        "close": [10, 10, 11, 20, 21, 30, 10],
        "volume": [1000, 1000, 1100, 800, 800, 0, 1000]
    }
)
print(market.duplicated())
print(market.duplicated(keep="last"))
print(market.duplicated(keep=False))

```  

```
import pandas as pd

market = pd.DataFrame(
    {
        "date": [
            "2026-12-24", "2026-12-24",
            "2026-12-25", "2026-12-24",
            "2026-12-24", "2026-12-25",
            "2026-12-24"
        ],
        "symbol": [
            "AAA", "AAA", "AAA", "BBB",
            "BBB", "CCC", "AAA"
        ],
        "close": [10, 10, 11, 20, 21, 30, 10],
        "volume": [1000, 1000, 1100, 800, 800, 0, 1000]
    }
)

# 1.根据 date 和 symbol 两列检测重复记录，标记所有参与重复的行。
market.duplicated(subset=["date", "symbol"], keep=False)

# 2.统计被标记为重复的记录数量。
print(market.duplicated(subset=["date", "symbol"], keep=False).sum())

# 3.利用返回的布尔型 Series，筛选并输出这些记录。
print(market[market.duplicated(subset=["date", "symbol"], keep=False)])
```  


## drop_duplicates()  

### 1. 与 duplicated() 的区别  

这两个方法的判断规则基本相同，但是返回结果不同   

|方法|功能|DataFrame调用时的返回类型|
|-|-|-|
|`duplicated()`|检测重复记录|Series|
|`drop_duplicates()`|删除重复记录|DataFrame|  

### 2. 常用参数  

```
df.drop_duplicates()
```  

删除完全重复的记录，保留第一次出现的记录   

```
df.drop_duplicates(keep="last")
```  

保留最后一次出现的记录   

```
df.drop_duplicates(subset=["date", "symbol"]) 
```  

根据指定的业务键进行去重  

另外，默认情况下，删除记录后会保留原来的行标签。如果需要**重新生成连续的整数行标签**，可以使用 `ignore_index=True`    

### 3. 量化数据清洗中的重要原则  

|data|symbol|close|volume|
|-|-|-|-|
|2026-12-24|BBB|20|800|
|2026-12-24|BBB|21|800|  

虽然它们的业务键相同，但是收盘价不同   

我们虽然没有足够的信息判断哪一条记录正确，所以不能随意保留第一条或者最后一条记录  

合理的处理流程是：  

![alt text](image-12.png)  

### 4. 示例  
```
import pandas as pd

market = pd.DataFrame(
    {
        "date": [
            "2026-12-24", "2026-12-24",
            "2026-12-25", "2026-12-24",
            "2026-12-24", "2026-12-25",
            "2026-12-24"
        ],
        "symbol": [
            "AAA", "AAA", "AAA", "BBB",
            "BBB", "CCC", "AAA"
        ],
        "close": [10, 10, 11, 20, 21, 30, 10],
        "volume": [1000, 1000, 1100, 800, 800, 0, 1000]
    }
)

print(market)

print(market.drop_duplicates())

print(market.drop_duplicates(keep="last"))

print(market.drop_duplicates(keep=False))
```  

```
import pandas as pd

market = pd.DataFrame(
    {
        "date": [
            "2026-12-24", "2026-12-24",
            "2026-12-25", "2026-12-24",
            "2026-12-24", "2026-12-25",
            "2026-12-24"
        ],
        "symbol": [
            "AAA", "AAA", "AAA", "BBB",
            "BBB", "CCC", "AAA"
        ],
        "close": [10, 10, 11, 20, 21, 30, 10],
        "volume": [1000, 1000, 1100, 800, 800, 0, 1000]
    }
)
# 1.创建独立副本 working。
working = market.copy()

# 2.删除完全重复的记录。
pre = len(working)
working = working.drop_duplicates()

# 3.统计删除的记录数量。
print(f"删除的记录数量为：{pre - len(working)}")

print(working)
# 4.检查剩余记录是否存在 date 和 symbol 联合键冲突。
work_dup = working.duplicated(subset=["date", "symbol"])

if work_dup.sum() > 0:
    print(working[work_dup])
    # 5.如果存在冲突，输出冲突记录，并抛出 ValueError 异常。
    raise ValueError("存在联合键冲突，错误！")
else:
    print("不存在联合键冲突")
```    

## 布尔条件筛选  

### 1. 基本原理  

```
mask = df["close"] > 0
result = df[mask]
```  

整个过程可以拆分为两个过程：  

![alt text](image-13.png)  

### 2. 多条件筛选    

|运算符|含义|对应逻辑|
|-|-|-|
|`&`|且|AND|
|`\|`|或|OR|
|`~`|取反|NOT|  

例如：  

```
mask = (df["close"] > 0) & (df["volume"] >= 0)
```  

这表示两个条件必须同时满足   

需要注意，Pandas 中进行逐元素布尔运算中，应使用 `&`、`|`、`~`，而不是直接使用的 `and`、`or`、`not`  

并且应该使用括号将每个比较条件括起来，避免运算符优先级导致错误  

### 3. 示例
```
import pandas as pd

market = pd.DataFrame(
    {
        "symbol": ["AAA", "BBB", "CCC", "DDD", "EEE", "FFF", "GGG"],
        "close": [12.5, 0.0, 15.0, 20.0, None, -2.0, 30.0],
        "volume": [1000, 800, 0, -100, 500, 1200, None]
    }
)

# 1.筛选收盘价大于0的股票。
print(market[market["close"] > 0])

# 2.筛选收盘价大于0，且成交量大于或等于0的股票。
print(market[(market["close"] > 0) & (market["volume"] >= 0)])

# 3.筛选收盘价大于或等于20，或成交量大于或等于1000的股票。
print(market[(market["close"] >= 20) | (market["volume"] >= 1000)])
```  

```
import pandas as pd

market = pd.DataFrame(
    {
        "symbol": ["AAA", "BBB", "CCC", "DDD", "EEE", "FFF", "GGG"],
        "close": [12.5, 0.0, 15.0, 20.0, None, -2.0, 30.0],
        "volume": [1000, 800, 0, -100, 500, 1200, None]
    }
)

# 1.创建布尔类型的 Series，命名为 valid_mask，表示收盘价大于0且成交量大于或等于0的记录。
valid_mask = (market["close"] > 0) & (market["volume"] >= 0)

# 2.使用 valid_mask 筛选合法记录。
print(market[valid_mask])

# 3.使用 ~ 对 valid_mask 取反，筛选不满足条件的记录。
print(market[~valid_mask])

# 4.分别统计满足条件和不满足条件的记录数量。
print(f"满足条件的记录数量：{len(market[valid_mask])}")
print(f"不满足条件的记录数量：{len(market[~valid_mask])}")

# 5.验证以下等式是否成立
print(f"N全部：{len(market)}")
print(f"N满足 + N不满足：{len(market[valid_mask]) + len(market[~valid_mask])}")
```  
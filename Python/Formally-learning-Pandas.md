## 为什么已经学习了NumPy，还要学习Pandas？

这是我们进入Pandas之前，首先需要理解的问题。    

NumPy擅长数值运算，例如：
- 计算多个股票的收益率。
- 计算均值、方差、标准差。
- 利用矩阵运算处理大量数值。
- 通过广播机制完成批量计算。

但是，现实中的股票数据不仅仅包含数字，还包含股票代码、交易日期、行业名称等信息。  

例如：  
|股票代码|交易日期|收盘价|成交量|
|-|-|-|-|
|600000|2026-12-17|10.25|1200000|
|000001|2026-12-17|12.80|2300000|
|600000|2026-12-18|10.50|1500000|  

**这种具有行列标签、不同数据类型的表格数据，使用Pandas处理会更加方便。**  

在量化研究中，我们经常使用Pandas进行数据读取、清洗、筛选、对齐、分组和统计，然后结合NumPy完成相应的数值计算。  

两者是互相配合的关系，而不是学会Pandas后就不需要NumPy了。   


## Pandas的两个核心数据结构  

Pandas首先需要掌握两种数据结构：  

- `Series`：一维、带有索引的数据结构。  
- `DataFrame`：二维、带有行列标签的数据结构  

![alt text](image-5.png)   

可以暂时将DataFrame理解为具有行列坐标的电子表格，其中每一列可以看作一个Series。 


## Series详解  

### 1. 创建Series  

先看一个最基础的例子：
```
import pandas as pd

prices = pd.Series([10.25, 12.80, 1500.00])

print(prices)
```  

输出：
```
0      10.25
1      12.80
2    1500.00
dtype: float64
```  

这里为什么每个数据的前面还有一个数字？    

因为Series拥有一个叫作 `index` 的属性，即**索引**。  

创建Series时，如果没有主动指定索引，**Pandas就会默认生成从0开始的整数索引**。  

### 2. 自定义索引  

```
prices = pd.Series(
    [10.25, 12.80, 1500.00],
    index=["600000", "000001", "600519"],
    name="close"
)

print(prices)
```  
输出：
```
600000      10.25
000001      12.80
600519    1500.00
Name: close, dtype: float64
```  

这时候，每一个价格都拥有了对应的股票代码标签。  

![alt text](image-6.png)  

构造函数中使用的三个参数：

|参数|含义|
|-|-|
|`data`|实际存储的数据|
|`index`|每个数据对应的索引标签|
|`name`|Series的名称|  

需要注意，股票代码通常使用字符串保存，例如 "000001"，从而保留前导零。  

### 3. Series的常用属性  
```
print(prices.index)
print(prices.to_numpy())
print(prices.shape)
print(prices.dtype)
print(prices.name)
```  

|属性或方法|作用|
|-|-|
|`.index`|获取索引|
|`.to_numpy()`|获取对应的NumPy数据|
|`.shape`|获取数据形状|
|`.dtype`|获取数据类型|
|`.name`|获取名称|  

### 4. Series的数值计算  

之前学习的向量化运算依然适用。  

```
print(prices * 1.05)
print(prices.mean())
print(prices.max())
```   

其中：
- `prices * 1.05`：每个元素乘以 1.05，同时保留索引  
- `prices.mean()`：计算平均值
- `prices.max()`：计算最大值  

## DataFrame详解  

### 5. `loc` 和 `iloc`
假设我们创建一个 `Series：`  
```
import pandas as pd

prices = pd.Series(
    [10.5, 20.8, 15.2],
    index=["A", "B", "C"]
)
``` 
它的内部结构可以理解为：
![alt text](image-9.png)  
在Pandas中，我们可以通过两种不同的方式访问数据   

#### `loc`：根据索引标签访问
语法：
```
Series.loc[索引标签]
```  
例如：
```
print(prices.loc["B"])
```  
输出：  
```
20.8
```  
Pandas 会寻找索引标签为 "B" 的数据，并返回对应的值。  

如果想同时获取多个标签对应的数据，可以**传入列表**：
```
print(prices.loc[["C", "A"]])
```  
输出：  
```
C    15.2
A    10.5
dtype: float64
```  
注意，返回的数据按照你指定的标签顺序排列。      

之前在 Series 中，`loc` 只需要指定一个索引标签。而 DataFrame 是二维结构，因此可以同时指定行标签和列标签。  
```
df.loc["B", "close"]
```  
这里的两个参数分别表示：  
- 行标签：`B`  
- 列标签：`close`  

#### `iloc`：根据整数位置访问  

语法：
```
Series.iloc[整数位置]
```  

例如：
```
print(prices.iloc[1])
```  

输出：
```
20.8
```  

它不关心索引标签是什么，只关心数据处于第几个位置。  

与 Python 列表类似，位置从 `0` 开始，也支持负数和切片。  

```
prices.iloc[0]     # 第一个元素
prices.iloc[-1]    # 最后一个元素
prices.iloc[0:2]   # 前两个元素
```    

DataFrame 也有所不同，需要同时指定行索引和列索引。
```
df.iloc[2, 0]
```


### 1. 创建DataFrame  

使用熟悉的Python字典创建DataFrame  
```
import pandas as pd

data = {
    "symbol": ["600000", "000001", "600519"],
    "close": [10.25, 12.80, 1500.00],
    "volume": [1200, 2300, 500]
}

df = pd.DataFrame(data)

print(df)
```  

输出：
```
   symbol    close  volume
0  600000    10.25    1200
1  000001    12.80    2300
2  600519  1500.00     500
```   

这里需要理解字典到DataFrame的转换过程。  

- **字典的键成为列名**  
- 字典的值成为对应的数据  
- **未指定行索引时，默认生成整数索引**
- **各列的长度应当相**同（这里针对字典中存储列表的构造方式）    


![alt text](image-7.png)  


### 2. 常用属性与检查方法  

|属性或者方法|功能|
|-|-|
|`df.shape`|返回列数和行数|
|`df.index`|返回行索引|
|`df.columms`|返回列标签|
|`df.dtypes`|返回各列的数据类型|
|`df.head(n)`|查看前 n 行数据|
|`df.tail(n)`|查看后 n 行数据|
|`df.info()`|显式表格结构及数据类型等信息|  

以后读取真实股票数据时，首先**检查数据结构**是一个很重要的工程习惯。  

注意 `df.dtypes` 是**复数形式**，因为DataFrame的不同列**可以具有不同的数据类型**。  

### 3. Series与DataFrame的关系  

从DataFrame中取出一列：  
```
close = df["close"]

print(close)
print(type(close))
print(close.shape)
```  
得到的是一个Series，形状是 `(3, )`  

如果这样写：
```
close = df[["close"]]
```  
在本例中，得到的就是一个只有一列的DataFrame，其形状是 `(3, 1)`  

![alt text](image-8.png)   

### 4. 使用已有列创建新列  

假设我们需要计算价格乘以成交量的数值：  

```
df["amount"] = df["close"] * df["volume"]
```    

**Pandas会对两列数据进行逐元素运算，并将结果存储到新创建的 `amount` 列中。**  

**不需要使用for循环。**    

```
import pandas as pd

# 1.创建两个 Series，以股票代码作为索引，收盘价作为数据，保留原始排列顺序。
yesterday_close = pd.Series(
    [10.0, 20.0, 12.0, 1000.0, 200.0],
    index=["000001", "000002", "600000", "600519", "300750"],
    dtype=float
)
today_close = pd.Series(
    [190.0, 12.0, 10.4, 1020.0, 21.8],
    index=["300750", "600000", "000001", "600519", "000002"]
)

# 2.使用 loc 查询当日股票 600000 的收盘价
print('\n', today_close.loc["600000"])

# 3.使用 iloc 查询当日第一个位置的收盘价。
print('\n', today_close.iloc[0])

# 4.计算每只股票的收益率：
# 这里我不知道怎么对齐yesterday_close和today_close的标签，所以我只好暴力了
# 但是如果数据量很大，显然不能暴力，所以应该先将标签排序，这样标签对齐后就可以相除了
returns = pd.Series([])
returns["000001"] = today_close["000001"] / yesterday_close["000001"] - 1
returns["000002"] = today_close["000002"] / yesterday_close["000002"] - 1
returns["600000"] = today_close["600000"] / yesterday_close["600000"] - 1
returns["600519"] = today_close["600519"] / yesterday_close["600519"] - 1
returns["300750"] = today_close["300750"] / yesterday_close["300750"] - 1
print('\n', returns)

# 这里我斗胆直接尝试相除，结果发现不需要排序，可以直接相处，并且结果也是没有问题的，输出的结果还
# 自动按照标签排序了！
print(today_close / yesterday_close - 1)


# 5.计算这五只股票的等权平均收益率。
new_returns = today_close / yesterday_close - 1
mean_returns = new_returns.mean()
print('\n', mean_returns)


# 6.筛选所有上涨股票，输出其股票代码、收益率以及上涨股票占比。
print('\n', new_returns[new_returns > 0].index)
print(new_returns[new_returns > 0].values)
print(sum(new_returns > 0) / new_returns.size)

# 7.找出收益率最高的股票，输出其股票代码和收益率。
# print('\n', max(new_returns.values))
# 我不知道怎么通过value反过来求出索引

print(f"收益率最高的股票是是：{new_returns.idxmax()}，其收益率为：{new_returns.max()}")
# 输出：收益率最高的股票是是：000002，其收益率为：0.09000000000000008
```  

### 深入理解 Pandas 索引对齐机制  


**Pandas 根据相同的索引标签匹配数据，而不是根据元素的位置匹配数据。这个机制称为自动索引对齐（Automatic Index Alignment）。**  

例如：  
```
a = pd.Series([10, 20, 30], index=["A", "B", "C"])
b = pd.Series([60, 20, 80], index=["C", "A", "D"])

print(b / a)
```  

运算时可以将其理解为以下过程：  
|标签索引|a 的数据|b 的数据|b / a|
|-|-|-|-|
|A|10|20|2.0|
|B|20|NaN|NaN|
|C|30|60|2.0|
|D|NaN|80|NaN|  

这里的 `NaN`（Not a Number）表示缺失值。  

实际输出：  
```
A    2.0
B    NaN
C    2.0
D    NaN
dtype: float64
```  

对于普通的 `Series` 算术运算，在索引唯一的情况下，可以将其理解为三个步骤：    

1. 取两个 `Series` 索引标签的并集。  
2. 根据索引标签对齐对应数据，不存在的数据填为 `NaN`。  
3. 对齐后进行对应元素的运算。  

所以，即使 `B` 无法匹配，也不会影响 `C` 的计算，因为每个标签都是独立匹配的。  

### 如何获取最大值对应的索引？   
```
max(new_returns.values)
```  
能够获取最大收益率，但 `.values` 已经丢弃了索引标签。  

Pandas 提供了两个非常适合处理这种问题的方法：
|方法|功能|
|-|-|
|`max()`|返回最大值|
|`idxmax()`|返回最大值对应的索引标签|  

例如：
```
s = pd.Series([15, 30, 20], index=["A", "B", "C"])

print(s.max())
print(s.idxmax())
```  

输出：
```
30
B
```  

**如果存在多个相同的最大值，`idxmax()` 返回第一个最大值对应的索引标签。**    

```
import pandas as pd


# 1.创建 DataFrame，使用股票代码作为行索引，三个字段名分别为 yesterday_close、today_close、volume。
df = pd.DataFrame(
    {
        "yesterday_close": [10, 20, 25, 80],
        "today_close": [10.5, 19, 25, 84],
        "volume": [12000, 8000, 15000, 6000]
    },
    index=["000001", "000002", "600000", "600519"],
    dtype=float
)

# 2.输出 DataFrame 的 shape、index、columns。
print(df.shape)
print(df.index)
print(df.columns)

# 3.分别获取 today_close 列对应的 Series 和 DataFrame，使用 type() 验证两者的类型。
tc_series = df["today_close"]
tc_dataframe = df[["today_close"]]
print(type(tc_series), type(tc_dataframe))


# 4.使用 loc 获取股票 600000 的成交量；使用 iloc 获取第二行第一列的数据。
print(df.loc["600000"]["volume"])
print(df.iloc[1, 0])

# 5.计算每只股票的收益率，并将其作为新的一列 returns 加入 DataFrame。
df["returns"] = df["today_close"] / df["yesterday_close"] - 1
print(df)

# 筛选所有上涨股票，仅输出其收益率和成交量。
print(df[df["returns"] > 0][["returns", "volume"]])
```  

### 使用 loc 获取数据  
我的写法是：
```
df.loc["600000"]["volume"]
```  

完全可以正确读取数据。但是，更推荐直接写成：
```
df.loc["600000", "volume"]
```  
前者分两次选择数据，后者一次完成行与列的选择，也更清晰。  


### 同时筛选行与列  
```
df[df["returns"] > 0][["returns", "volume"]]
```  

掌握 loc 之后，我们也可以将它改写为：
```
df.loc[df["returns"] > 0, ["returns", "volume"]]
```  

这里：  
- 第一个参数负责筛选行。
- 第二个参数负责筛选列。  


## 多条件筛选    

假设我们要筛选今日收盘价大于 20，并且成交量小于 10000 的股票：
```
mask = (df["today_close"] > 20) & (df["volume"] < 10000)

result = df.loc[mask]
```  

注意，Pandas 中多个布尔数组进行逐元素逻辑运算时，常用：  
|运算符|含义|
|-|-|
|`&`|并且|
|`\|`|或者|
|`~`|取反|  


不要使用 Python 的 and 和 or 来直接连接两个 Series 条件，并且各个比较条件应该用括号包裹。  


```
import pandas as pd

# 1.创建 DataFrame，使用股票代码作为行索引，三个字段名分别为 yesterday_close、today_close、volume。
df = pd.DataFrame(
    {
        "yesterday_close": [10, 20, 25, 80],
        "today_close": [10.5, 19, 25, 84],
        "volume": [12000, 8000, 15000, 6000]
    },
    index=["000001", "000002", "600000", "600519"],
    dtype=float
)

# 2.输出 DataFrame 的 shape、index、columns。
print(df.shape)
print(df.index)
print(df.columns)

# 3.分别获取 today_close 列对应的 Series 和 DataFrame，使用 type() 验证两者的类型。
tc_series = df["today_close"]
tc_dataframe = df[["today_close"]]
print(type(tc_series), type(tc_dataframe))


# 4.使用 loc 获取股票 600000 的成交量；使用 iloc 获取第二行第一列的数据。
print(df.loc["600000"]["volume"])
print(df.iloc[1, 0])

# 5.计算每只股票的收益率，并将其作为新的一列 returns 加入 DataFrame。
df["returns"] = df["today_close"] / df["yesterday_close"] - 1
print(df)

# 筛选所有上涨股票，仅输出其收益率和成交量。
print(df[df["returns"] > 0][["returns", "volume"]])


scores = pd.Series(
    [0.8, 0.4, 0.6, 0.9],
    index=["600519", "000001", "888888", "600000"]
)

df["score"] = scores

print(df)
print(df.shape)

mask = (df["returns"] > 0) & (df["score"] >= 0.5)
print(df.loc[mask])

print(df.loc[mask, ["returns", "score", "volume"]])

```  

### 为什么 `888888` 没有被加入 DataFrame？  

不是 Series 与 DataFrame 的区别，而是**算术运算与赋值操作**的区别。    

#### 情况一：两个 Series 进行算术运算
```
a + b
```  

这种操作会产生一个新的 Series。对于索引唯一的普通 Series 算术运算，**结果采用两个 Series 索引的并集。**  

某个标签在其中一方不存在时，对应的运算结果就是 **NaN**。  

#### v情况二：向已有 DataFrame 添加一列  
```
df["score"] = scores
```  

这次操作是在已有的 DataFrame 中新增一列，而**不是将两组索引进行合并**。  

因此，Pandas 会以 `df` **已有的行索引**为准，将 `scores` 中对应的数据填入新列。  

这个过程可以近似理解为：  
```
df["score"] = scores.reindex(df.index)
```    

`reindex()` 是调整索引、按照指定索引重新组织数据的方法，暂时了解即可。  

所以：
- `000002` 存在于 `df` 中，却不存在于 `scores `中，因此填入 `NaN`。
- `888888` 存在于 `scores` 中，却不存在于 `df` 的行索引中，因此被忽略。  

**向已有行索引的 DataFrame 添加一列时，按照其现有行索引匹配数据，不会因为传入的 Series 存在额外标签而自动增加行。**      


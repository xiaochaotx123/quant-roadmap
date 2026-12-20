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
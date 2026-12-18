## 视图与副本

```
import numpy as np

a = np.array([10, 20, 30, 40])

b = a[1:3]

b[0] = 99

print(a)
print(b)
```  

结果：
```
[10 99 30 40]
[99 30]
```  

因为**基本切片通常返回的是原数组的视图，共享底层数据**。  

![alt text](image-2.png)  

如果希望得到独立的数据，需要使用 `copy()`：  

```
a = np.array([10, 20, 30, 40])

b = a[1:3].copy()

b[0] = 99

print(a)
print(b)
``` 
输出：
```
[10 20 30 40]
[99 30]
```  

三种操作：  
|操作|含义|
|-|-|
|`b = a`|两个变量引用同一个数组对象|
|`b = a[1:3]`|创建共享底层数据的视图|
|`b = a[1:3].copy()`|创建具有独立数据的副本|  

这在量化研究中十分重要。例如，清洗某组股票价格数据时，如果**错误地修改了原始数据**，后面的因子计算和回测结果都可能受到影响。    

```
import numpy as np

prices = np.array([
    [100, 50, 80],
    [102, 49, 84],
    [101, 50, 84],
    [105, 52, 82],
    [103, 51, 86]
], dtype=float)

market = np.array([0.01, -0.005, 0.02, 0.005])
```  
其中 `market` 表示从 T2 到 T5 这四个交易日对应的市场日收益率。  

### 索引与维度
```
prices[1:4, 1]
prices[:, 1:2]
prices[1:3, 1:]
```  
写出表达式的结果及 `shape`  

并解释为什么整数索引与切片索引得到的数组维度可能不同。  

|表达式|shape|ndim|
|-|-|-|
|`prices[1:4, 1]`|`(3, )`|1|
|`prices[:, 1:2]`|`(5, 1)`|2|
|`prices[1:3, 1:]`|`(2, 2)`|2| 

`shape` 表示**各个轴的长度**，`ndim` 表示**数组维数**    

**整数索引与切片索引的本质区别是：整数索引会消除对应的轴，而切片索引会保留对应的轴，即使这个轴的长度只有1**    

再进一步对比：
|表达式|结果|维度|
|-|-|-|
|`prices[1, 1]`|单个数值 `49.0`|0|
|`prices[1:2, 1]`|`[49.]`|1|  
|`prices[1:2, 1:2]`|`[[49.]]`|2|  

虽然这三个结果只包含一个数值，但它们的维度结构不同。  


### axis  

默认情况下，`np.mean()` 会**消除参与聚合运算的轴**，而不是将该轴的长度变为 `1`   

如果希望保留这个轴，可以使用 `keepdims=True`。  

|表达式|结果 `shape`|
|-|-|
|`np.mean(returns, axis=0)`|`(3, )`|
|`np.mean(returns, axis=0, keepdims=True)`|`(1, 3)`|
|`np.mean(returns, axis=1)`|`(4, )`|
|`np.mean(returns, axis=1, keepdims=True)`|`(4, 1)`|  


### 视图与原数组的索引对应关系  

前面说到，视图与原数组的索引是共享的。如果修改视图，原数组也会被修改。如果修改原数组，视图也会被修改。所以使用 `copy()` 可以创建具有独立数据的副本。  

例如：
```
import numpy as np

prices = np.array([
    [100, 50, 80],
    [102, 49, 84],
    [101, 50, 84],
    [105, 52, 82],
    [103, 51, 86]
], dtype=float)

a = prices[1:3]
b = prices[1:3].copy()

a[0, 1] = 999
b[1, 2] = 777

print(prices)
print(a)
print(b)
```

这里很容易知道：  

`a = prices[1:3]` 是：
```
[[102, 49, 84], [101, 50, 84]]
```
`b = prices[1:3].copy()` 也是：
```
[[102, 49, 84], [101, 50, 84]]
```  

当设置 `a[0, 1] = 999` 时，因为 `a` 和 `prices` 共享底层数据，所以 `prices` 也会被修改。**但是 `prices` 修改的位置就不是 `prices[0, 1]` 了**  而是 `prices[1, 1]` !  

![alt text](image-3.png)  


## NumPy 数据合法性检查  

#### np.isfinite()  

判断数组中的元素是否为**有限数值**  

```
a = np.array([100, np.nan, np.inf, -5])

print(np.isfinite(a))
```  

输出：  
```
[ True False False  True]
```  



```
import numpy as np
def calculate_returns(prices):

    # 1 检查输入是否为二维数组。
    if prices.ndim != 2:
        print("prices 不是二维数组！")
        return None

    # 2 至少包含两个交易日、一只股票。
    day, stock_num = prices.shape
    if (day < 2) or (stock_num < 1):
        # 这里因为数据量不足，无法计算，所以也用不用去判断价格是否为有限正数，抛出异常等了
        print("数据量不足，无法计算！")
        return None

    # 3 所有价格必须为有限正数。
    # 4 数据不合法时抛出 ValueError
    for price in prices:
        if (price <= 0) or (not np.isfinite(price)):
            raise ValueError("数据不合法")

    # 5 使用向量化计算日收益率，不允许使用循环计算。
    returns = (prices[1:, :] - prices[:, :-1]) - 1

    # 6 不得修改原始价格数组。
    # 没有修改

    # 7 返回收益率矩阵。
    return returns

def calculate_excess_returns(returns, market):

    # 1 returns 必须是非空二维数组。
    if (not returns) or (returns.ndim != 2):
        print("错误，returns 不是非空二维数组")
        return None

    # 2 market 必须是一维数组。
    if market.ndim != 1:
        print("错误，market 不是一维数组")
        return None

    # 3 市场收益率数量必须等于收益率矩阵的行数。
    rate_num, stock_num = returns.shape
    if market.size != rate_num:
        print("市场收益率数量不等于收益率矩阵的行数")
        return None

    # 4 两个数组的元素均必须是有限数值。收益率可以为负数或0。
    # 5 数据不合法时抛出 ValueError。
    for rate in returns:
        if not np.isfinite(rate):
            raise ValueError("数据不合法")
    for rate in market:
        if not np.isfinite(rate):
            raise ValueError("数据不合法")

    # 6 使用广播机制计算超额收益率。
    # excess_returns_T = returns.T - market
    # excess_returns = excess_returns_T.T
    # 也可以将market reshape
    excess_returns = returns - market.reshape(market.size, 1)


    # 7 输出形状必须与 returns 一致。
    return excess_returns


def tryexcept(prices, market):
    try:
        returns = calculate_returns(prices)
        excess_returns = calculate_excess_returns(prices, market)
        print(f"prices = {prices}")
        print(f"returns = {returns}")
        print(f"excess_returns = {excess_returns}")

    except ValueError as e:
        print(f"出现了错误：{e}")

market = np.array([0.01, -0.005, 0.02, 0.005])

prices1 = np.array([
    [100, 50, 80],
    [102, 49, 84],
    [101, 50, 84],
    [105, 52, 82],
    [103, 51, 86]
], dtype=float)
tryexcept(prices1[:].copy(), market[:].copy())
```  

### 错误1：遍历二维数组时，得到的不是单个数值  

```
for price in prices:
    if (price <= 0) or (not np.isfinite(price)):
        raise ValueError("数据不合法")
```  


于二维 NumPy 数组，直接使用 `for` 循环，遍历的是第一个轴，也就是每一行  

![alt text](image-4.png)  

第一次循环时：  
```
price = np.array([100., 50., 80.])
```  

于是：  
```
price <= 0
```  

得到的是： 
```
[False False False]
```  

而不是一个布尔值。  

Python 无法直接判断一个包含多个布尔值的数组到底应该被视为 True 还是 False，因此会抛出异常：  
```
ValueError: The truth value of an array with more than one element is ambiguous.
```  

使用 `np.all()` 和 `np.any()` 来判断数组中的所有元素是否都满足条件或至少有一个元素满足条件。     
- `np.all()` 必须是全部为 `True` 才返回 `True`，否则返回 `False`。
- `np.any()` 只要有一个元素为 `True` 就返回 `True`，否则返回 `False`。  

判断所有元素是否都是有限数值：  
```
np.all(np.isfinite(prices))
```

判断是否存在不大于0的价格：  
```
np.any(prices <= 0)
```

修改后正确的版本：
```
import numpy as np
def calculate_returns(prices):

    # 1 检查输入是否为二维数组。
    if prices.ndim != 2:
        raise ValueError("数据量不足，无法计算")

    # 2 至少包含两个交易日、一只股票。
    day, stock_num = prices.shape
    if (day < 2) or (stock_num < 1):
        # 这里因为数据量不足，无法计算，所以也用不用去判断价格是否为有限正数，抛出异常等了
        raise ValueError("数据量不足，无法计算")

    # 3 所有价格必须为有限正数。
    # 4 数据不合法时抛出 ValueError
    # for price in prices:
    #     if (price <= 0) or (not np.isfinite(price)):
    #         raise ValueError("数据不合法")
    if (not np.all(np.isfinite(prices))) or (np.any(prices <= 0)):
        raise ValueError("数据不合法")


    # 5 使用向量化计算日收益率，不允许使用循环计算。
    # returns = (prices[1:, :] - prices[:, :-1]) - 1
    returns = (prices[1:, :] / prices[:-1, :]) - 1

    # 6 不得修改原始价格数组。
    # 没有修改

    # 7 返回收益率矩阵。
    return returns

def calculate_excess_returns(returns, market):

    # 1 returns 必须是非空二维数组。
    if (returns.size == 0) or (returns.ndim != 2):
        raise ValueError("数据不合法")

    # 2 market 必须是一维数组。
    if market.ndim != 1:
        raise ValueError("数据不合法")

    # 3 市场收益率数量必须等于收益率矩阵的行数。
    rate_num, stock_num = returns.shape
    if market.size != rate_num:
        raise ValueError("数据不合法")

    # 4 两个数组的元素均必须是有限数值。收益率可以为负数或0。
    # 5 数据不合法时抛出 ValueError。
    if (not np.all(np.isfinite(returns))) or (not np.all(np.isfinite(market))):
        raise ValueError("数据不合法")

    # 6 使用广播机制计算超额收益率。
    # excess_returns_T = returns.T - market
    # excess_returns = excess_returns_T.T
    # 也可以将market reshape
    excess_returns = returns - market.reshape(market.size, 1)


    # 7 输出形状必须与 returns 一致。
    return excess_returns


def tryexcept(prices, market):
    try:
        returns = calculate_returns(prices)
        excess_returns = calculate_excess_returns(returns, market)
        print(f"prices = {prices}")
        print(f"returns = {returns}")
        print(f"excess_returns = {excess_returns}")

    except ValueError as e:
        print(f"出现了错误：{e}")

market = np.array([0.01, -0.005, 0.02, 0.005])

prices1 = np.array([
    [100, 50, 80],
    [102, 49, 84],
    [101, 50, 84],
    [105, 52, 82],
    [103, 51, 86]
], dtype=float)
tryexcept(prices1[:].copy(), market[:].copy())
```

### 关于 np.NaN  

当数组中包含 `NaN` 时，`NaN <= 0` 的结果时 `False`  

所以必须同时进行有限性检查和正数检查，不能只判断价格是否大于0。  


### np.array_equal()  

`np.array_equal()` 用于判断两个 Numpy 数组的形状是否相同，以及对应位置的元素是否全部相等，最终返回一个布尔值  

#### 与普通的 == 有什么区别  
```
a = np.array([10, 20, 30])
b = np.array([10, 99, 30])

print(a == b)
print(np.array_equal(a, b))
```

会输出：
```
[ True False  True]
False
```  

|操作|返回结果|
|-|-|
|`a == b`|逐元素比较结果组成的布尔数组|
|`np.array_equal(a, b)`|判断整个数组是否相等的布尔值|  

```
prices7 = np.array([
    [33, 22],
    [33.6, 21.3],
    [34.2, 21]
])
market7 = np.array([0.02, -0.04])

pre_prices7 = prices7.copy()
pre_market7 = market7.copy()
tryexcept(pre_prices7, pre_market7)

if (np.array_equal(pre_prices7, prices7)) and (np.array_equal(pre_market7, market7)):
    print("哈哈哈，我完成了！")
# 输出
# 哈哈哈，我完成了！
```  

## 综合量化数据分析  


```
import numpy as np

prices = np.array([
    [100, 100, 100, 100],
    [102,  99, 101, 100],
    [101,   0, 104, 102],
    [103, 100, 102, 101],
    [104, 102, 101, 103]
], dtype=float)

market = np.array([
    1000, 1010, 1005, 1020, 1015
], dtype=float)


def analyze_market(prices, market):
    cleaned = prices[:]
    cleaned[2, 1] = cleaned[1, 1]

    returns = (cleaned[1:] - cleaned[:-1]) / cleaned[1:]
    market_returns = market[1:] / market[:-1] - 1
    excess_returns = returns - market_returns

    mean_excess = np.mean(excess_returns, axis=1)
    volatility = np.std(returns, axis=0)
    up_ratio = np.sum(returns >= 0, axis=0) / prices.shape[0]

    return {
        "returns": returns,
        "market_returns": market_returns,
        "excess_returns": excess_returns,
        "mean_excess": mean_excess,
        "volatility": volatility,
        "up_ratio": up_ratio
    }
```  
**上面的代码存在很多错误，下面是修改后的代码**

```
import numpy as np

prices = np.array([
    [100, 100, 100, 100],
    [102,  99, 101, 100],
    [101,   0, 104, 102],
    [103, 100, 102, 101],
    [104, 102, 101, 103]
], dtype=float)

market = np.array([
    1000, 1010, 1005, 1020, 1015
], dtype=float)


def analyze_market(prices, market):
    # cleaned = prices[:]
    cleaned = prices.copy()

    cleaned[2, 1] = cleaned[1, 1]

    # 合法检测
    if (cleaned.shape[0] < 2) or (market.size < 1):
        raise ValueError("数据量太少，不能计算")
    if (not np.all(np.isfinite(cleaned))) or (not np.all(np.isfinite(market))) or np.any(cleaned <= 0) or np.any(market <= 0):
        raise ValueError("数据不合法！")
    if cleaned.shape[0] != market.size:
        raise ValueError("数据数量不合法！")

    # returns = (cleaned[1:] - cleaned[:-1]) / cleaned[1:]
    returns = (cleaned[1:, :] - cleaned[:-1, :]) / cleaned[:-1, :]

    # market_returns = market[1:] / market[:-1] - 1
    market_returns = (market[1:] / market[:-1]) - 1

    # excess_returns = returns - market_returns
    excess_returns = returns - market_returns.reshape(returns.shape[0], 1)

    mean_excess = np.mean(excess_returns, axis=0)
    volatility = np.std(returns, axis=0)
    # up_ratio = np.sum(returns >= 0, axis=0) / prices.shape[0]
    up_ratio = np.sum(returns > 0, axis = 0) / (cleaned.shape[0] - 1)

    return {
        "returns": returns,
        "market_returns": market_returns,
        "excess_returns": excess_returns,
        "mean_excess": mean_excess,
        "volatility": volatility,
        "up_ratio": up_ratio
    }

print(analyze_market(prices, market))
```


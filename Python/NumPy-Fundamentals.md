### 为什么需要 NumPy？  

```
import numpy as np

prices = np.array([10.5, 10.8, 10.6, 11.0])

new_prices = prices + 1

print(new_prices)
```      
输出：  
```
[11.5 11.8 11.6 12. ]
```


**NumPy 支持对整个数组进行向量化运算（Vectorization），不需要我们显式编写 Python 循环来逐个处理元素。**  

### 认识 ndarray  

NumPy 最核心的数据结构叫做 `ndarray`。  

全称是 N-dimensional array，即 N 维数组。  


```
import numpy as np

prices = np.array([10.5, 10.8, 10.6, 11.0])

print(prices)
print(type(prices))
```  

输出：
```
[10.5 10.8 10.6 11. ]
<class 'numpy.ndarray'>
```  

注意：`prices = [10.5, 10.8, 10.6, 11.0]` 是 Python 原生列表。而 `prices = np.array([10.5, 10.8, 10.6, 11.0])` 是 NumPy 数组。  

**两者不是同一种数据结构。**  

### ndarray 的四个重要属性  

```
import numpy as np

prices = np.array([10.5, 10.8, 10.6, 11.0])

print(prices.ndim)
print(prices.shape)
print(prices.size)
print(prices.dtype)
```  

输出：
```
ndim = 1
shape = (4,)
size = 4
dtype = float64
```  


分别解释：  

|属性|含义|
|-|-|
|`ndim`|数组的维度|
|`shape`|数组每个维度的大小|
|`size`|数组中元素的总数量|
|`dtype`|数组元素的数据类型|    

- `ndim = 1`：这是一个一维数组  
- 'shape = (4, )`：这个一维数组有 4 个元素  
- `size = 4`：总共有 4 个元素  
- `dtype = float64`：数组元素使用 64 位浮点数类型  

#### np.array() 的作用  

`np.array()` 用于根据输入的数据创建一个 NumPy ndarray 对象。  

ndarray 不一定是矩阵。它可以是一维、二维，甚至更高维的数组。  

例如：

```
import numpy as np

# 一维数组
a = np.array([1, 2, 3])

# 二维数组
b = np.array([[1, 2], [3, 4]])

# 三维数组
c = np.array([[[1, 2], [3, 4]]])
```  

它们的数据类型都是：`numpy.ndarray`  
  

```
import numpy as np

prices = np.array([10.5, 10.8, 10.6, 11.0, 10.9])

print(prices)

print(type(prices))

print(prices.ndim)
print(prices.shape)
print(prices.size)
print(prices.dtype)

new_prices = prices + 1
print(new_prices)


prices_list = [10, 20, 30]

print(prices_list + [1, 2, 3])

print(prices_list * 2)


prices_array = np.array([10, 20, 30])

print(prices_array + 1)
print(prices_array * 2)
```

#### 为什么 shape 返回 (5,)？  

`shape` 返回的是一个元组，其中每个元素分别表示对应维度的长度。  



```
import numpy as np

# 任务一
stock_prices = np.array([12.5, 15.5, 15.1, 16.0, 15.8])

# 任务二
print(stock_prices[0])
print(stock_prices[2])
print(stock_prices[-1])
print(stock_prices[-2])

# 任务三
stock_prices[-2] = 15.9
print(stock_prices)

print(type(stock_prices))
```  

### 什么是 np.isfinite()？
`np.isfinite()` 时 Numpy 中用来判断数组是否为**有限值**的函数  

判断元素是否既不是 `inf`（无穷大），也不是 `nan`（非数字）。  

返回一个布尔数组：有限为 `True`，`inf` / `-inf` / `na`n 为 `False`。

### 什么是 raise？  

`raise` 是 Python 中用于**主动抛出异常**的关键字。  

已经学习过 `try-except`:  
- `try`：尝试执行一段代码 
- `except`：捕获指定类型的异常  

而 `raise` 恰好是另一侧的操作：当我们发现某种情况不符合要求时，主动产生一个异常  
```
def check_price(price):
    if price <= 0:
        raise ValueError("股票价格必须大于0")

    return price


try:
    result = check_price(-10)
    print(result)

except ValueError as e:
    print("捕获到异常：", e)

print("程序继续执行")
```  
输出： 
```
捕获到异常： 股票价格必须大于0
程序继续执行
```  

`raise `并不意味着整个程序一定终止。  
- 如果异常被合适的 `except` 捕获，程序可以继续执行。  
- 如果没有被捕获，异常会向外传播，最终导致程序异常终止。  

异常被抛出后，会寻找能够处理它的 except。如果找到了，就转入对应的异常处理代码；如果没有找到，就继续向外传播。  
  

```  
# stock_returns.py  

import numpy as np

def calculate_returns(prices):
    prices = np.array(prices)
    n = len(prices)

    if n == 0:
        return np.array([])
    elif n == 1:
        if (prices[0] <= 0) or (not np.isfinite(prices[0])):
            raise ValueError("数据异常：ValueError")
        else:
            return np.array([])

    stock_profit = []
    for i in range(n):

        if (not np.isfinite(prices[i])) or (prices[i] <= 0):
            raise ValueError("数据异常：ValueError")

        if i > 0:
            profit = (prices[i] - prices[i - 1]) / prices[i - 1]
            stock_profit.append(profit)

    return np.array(stock_profit)


def tryexcept(prices):
    try:
        print(calculate_returns(prices))

    except ValueError as e:
        print(f"数据异常：{e}")
```  

```
# rover.pt

import numpy as np
import stock_returns

prices = [15.2, 15.9, 15.1, 16.0, 15.8]
stock_returns.tryexcept(prices)

prices = [10.0, 11.0, 12.1]
stock_returns.tryexcept(prices)

prices = [10.0, 10.0, 10.0]
stock_returns.tryexcept(prices)

prices = [10.0]
stock_returns.tryexcept(prices)

prices = []
stock_returns.tryexcept(prices)

prices = [10.0, 0.0, 12.0]
stock_returns.tryexcept(prices)

prices = [10.0, np.nan]
stock_returns.tryexcept(prices)

prices = [-10.0]
stock_returns.tryexcept(prices)

prices = [np.nan]
stock_returns.tryexcept(prices)

prices = [np.inf]
stock_returns.tryexcept(prices)

prices = [10.0, -1.0, 12.0]
stock_returns.tryexcept(prices)

prices = [10.0, 0.0, 12.0]
stock_returns.tryexcept(prices)
```  

![alt text](image-1.png)    


```
prices = np.array([10.5, 10.8, 10.2, 11.1, 10.9])

np.mean(prices)  # 平均值
np.max(prices)   # 最大值
np.min(prices)   # 最小值
np.std(prices)   # 标准差
np.sum(prices)   # 求和
```  

### 计算收益率的公式是：  
$$
\text{收益率} = \frac{\text{当前价格} - \text{前一个价格}}{\text{前一个价格}}
$$

也就是：
$$
\text{收益率} = \frac{\text{当前价格}}{\text{前一个价格}} - 1  
$$  

可以使用 Python 中的切片操作直接快速计算收益率，而不需要使用循环：
```
returns = (prices[1:] - prices[:-1]) / prices[:-1]
print(returns)
```
或者是：
```
returns = np.diff(prices) / prices[:-1]
print(returns)
```

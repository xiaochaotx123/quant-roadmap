**广播机制允许 NumPy 在满足一定规则的情况下，对不同形状的数组进行逐元素运算。**  

广播机制最重要的规则：  

**从最后一个维度开始，逐个向前比较。** 两个维度满足以下任意一个条件，就可以兼容：    

- **1. 两个维度相等。**  

- **2. 其中一个维度为1。**  

如果维度数量不同，则在较少维度的数组**前面补1**，再进行比较。    

注意：广播不是任意两个数组都可以相加，它有严格的形状规则。  

举例：  

假设我们有三只股票，记录了四个交易日的收益率：  
```
stock_returns = np.array([
    [0.02, 0.01, -0.01, 0.03],
    [0.01, 0.00, 0.02, 0.01],
    [-0.01, 0.02, 0.01, 0.00]
]) 
```  

它的形状：`(3, 4)`  

代表3只股票、4个交易日。  

同时，我们有市场指数在这四个交易日的收益率：  
```
market_returns = np.array([
    0.01, 0.005, 0.00, 0.02
])
```  
它的形状：`(4,)`    

现在我们想计算每只股票相对于市场的超额收益率：

$$
R_{\text{excess}} = R_{\text{stock}} - R_{\text{market}}
$$

可以直接写：
```
excess_returns = stock_returns - market_returns
```  

为什么可以？  

因为：  
```
stock_returns.shape = (3, 4)
market_returns.shape = (4,)
```  

广播规则允许它们运算，市场收益率会对应到每只股票的相同交易日。  

最终结果形状仍然是：`(3, 4)`  

这里的意义是：我们不需要编写两层循环，就能一次性计算三只股票在四个交易日的超额收益率。  

这也是 NumPy 在金融数据分析中非常重要的原因。  

**广播不意味着 NumPy 一定真的复制了数组中的数据。**  

例如：  
```
A = np.array([
    [10, 20, 30],
    [40, 50, 60]
])

B = np.array([1, 2, 3])
```  

在概念上，B 可以被视为：
```
[[1, 2, 3],
 [1, 2, 3]]
```  

**但 NumPy 通常不需要真的创建这个二维数组，而是通过底层运算机制完成计算。**  

这也是广播机制高效的重要原因之一。  


```
import numpy as np

stock_returns = np.array([
    [0.02, 0.01, -0.01, 0.03],
    [0.01, 0.00, 0.02, 0.01],
    [-0.01, 0.02, 0.01, 0.00]
])

market_returns = np.array([
    0.01, 0.005, 0.00, 0.02
])

stock_costs = np.array([
    [0.001],
    [0.002],
    [0.003]
])

excess_returns = stock_returns - market_returns
print(excess_returns)

net_excess_returns = excess_returns - stock_costs
print(net_excess_returns)

print(f"stock_returns's shape = {stock_returns.shape}")
print(f"market_returns's shape = {market_returns.shape}")
print(f"stock_costs's shape = {stock_costs.shape}")
print(f"excess_returns's shape = {excess_returns.shape}")
print(f"net_excess_returns's shape = {net_excess_returns.shape}")

print(stock_returns)
print(market_returns)
print(stock_costs)
```  


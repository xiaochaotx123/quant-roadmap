### 为什么要学习函数设计？  

**所有功能都堆在一个程序中，没有明确划分职责。**  

如果需要重复分析不同的对象时，如果每次都复制粘贴一大段代码，维护起来会非常麻烦。  

因此，我们需要把程序拆分为多个功能模块。  

例如：  

```
def read_stock_data():
    # 读取股票数据
    pass


def calculate_average():
    # 计算平均收盘价
    pass


def calculate_max():
    # 计算最高收盘价
    pass


def main():
    # 组织整个程序的执行流程
    pass
```  

这样，每个函数只负责一项相对独立的工作。  

这就是函数设计的核心思想之一：**高内聚、低耦合（High Cohesion, Low Coupling）。**  

### 函数的定义与调用  
```
def add(a, b):
    result = a + b
    return result
```  

- `def`：定义函数的关键字
- `add`：函数名称
- `a, b`：函数的参数
- `return`：函数内部的局部变量
- `result`：函数的返回值  

注意：定义函数并不意味着函数内部的代码立即执行。  

```
def add(a, b):
    return a + b


result = add(10, 20)
```    

#### 形参和实参  

|概念|对应内容|
|-|-|
|形式参数（Parameter）|`a, b`|
|实际参数（Argument）|`10, 20`|  

可以理解为：
- 形式参数是函数定义时声明的变量  
- 实际参数是调用函数时传入的具体数据  


### print 和 return 的区别  

```
def add(a, b):
    print(a + b)


x = add(10, 20)
print("x =", x)
```  

输出：
```
30
x = None
```  

因为 `print` 只是将内容输出到控制台，并没有将结果返回给调用者。  

函数没有显示执行 `return` 语句，Python 默认返回 `None`  

### 编写收益率计算函数  
```
def calculate_return(precious_close, current_close, ):
    result = current_close / precious_close - 1.0
    return result


def calculate_average(prices):
    if not prices:
        return None

    total_price = 0
    total_len = len(prices)
    for price in prices:
        total_price += price

    result = total_price / total_len
    return result


print(f"{calculate_return(10.0, 10.5):.2%}")
print(f"{calculate_return(10.5, 10.0):.2%}")

prices = [10.5, 10.8, 10.6, 11.0]
result = calculate_average(prices)
print(result)
```  

### 函数的作用域  

#### 局部变量（Local Variable）  
定义在函数内部的变量，通常称为局部变量。  

```
def calculate():
    total = 100
    return total
```  

这里的 `total `是局部变量。  

**它的作用域主要局限在当前函数内部**，函数外部不能直接通过 `total` 访问它。  


#### 全局变量（Global Variable）  

定义在函数外部的变量，可以称为全局变量。  

```
initial_price = 100

def show_price():
    print(initial_price)

show_price()
```  

函数可以读取外部定义的变量。  

注意：读取全局变量和修改全局变量是两回事。我们后面会专门研究。


**函数可以直接读取全局变量，但默认不能直接通过赋值来重新绑定全局变量。**  

### 函数参数的三种重要用法  

1. 位置参数  
2. 关键字参数 
3. 默认参数  


#### 1. 位置参数  
```
def calculate_value(price, quantity):
    return price * quantity

result = calculate_value(10, 100)

print(result)
```  

这里：
- `price` 接收第一个传入的参数  `10`
- `quantity` 接收第二个传入的 `100`  

这种根据参数位置进行匹配的方式，就叫位置参数。    

**位置很重要，不能随意交换**。  

#### 2. 关键字参数  

```
calculate_value(price=10, quantity=100)
```  

这次不需要依赖位置，而是通过参数名称进行匹配。  

这就是关键字参数。  

关键字参数有一个很重要的优点：可读性更强。  

例如：  
```
calculate_value(quantity=100, price=10)
```  

即使交换了顺序，也不会影响计算结果。  

但是有一个语法规则：  

**位置参数必须放在关键字参数之前。**  

`calculate_value(10, quantity=100)` 正确，而`calculate_value(quantity=100, price=10)` 错误。因为位置参数不能跟在关键字参数后面。  


#### 3. 默认参数  

假设我们要计算一笔交易的成交金额：

$$
V = P \times Q \times M
$$

其中：

- P：价格 (Price)
- Q：数量 (Quantity)
- M：乘数 (Multiplier)

对于普通股票，我们可以把乘数默认设置为1。  

编写函数：
```
def calculate_value(price, quantity, multiplier=1):
    return price * quantity * multiplier
```  


这里：`multiplier=1` 就是默认参数  

调用时 `print(calculate_value(10, 100))` 输出 `1000`，因为没有传入 `multiplier`，Python 自动使用默认值1。  

若是 `print(calculate_value(10, 100, 100))`，输出 `10000`，因为传入了 `multiplier=100`。  

**有默认值的参数必须放在没有默认值的参数之后。**  


### 可变位置参数 *args  

```
def calculate_total_volume(*volumes):
    total = 0

    for volume in volumes:
        total += volume

    return total


result = calculate_total_volume(10000, 12000, 9000)

print(result)
```  

`*volumes` 它可以接收**任意数量**的位置参数，并将这些参数收集到一个**元组（tuple）** 中。  


```
def show_values(*values):
    print(values)
    print(type(values))


show_values(10, 20, 30, 40)
```
输出：
```
(10, 20, 30, 40)
<class 'tuple'>
```  

`args` 不是 Python 的关键字，只是大家约定俗成的命名方式。    

通常我们使用：  
- `*args` 表示任意数量的位置参数  
- `**kwargs` 表示任意数量的关键字参数    


### 可变关键字参数 **kwargs  

**假设我们需要编写一个函数，记录股票的基本信息。**  
 
例如：
- 股票代码：AAPL  
- 股票价格：190.5  
- 成交量：1000000  
- 市场：NASDAQ  

我们可以这么写：  
```
def show_stock_info(symbol, price, volume, market):
    print(symbol)
    print(price)
    print(volume)
    print(market)
```  

但是，如果我们需要记录的信息不断增加，比如还要加入市值、行业、交易日期等，函数参数就会越来越多。  

有没有办法让函数**接收任意数量的关键字参数**？  

有，这就是 `**kwargs` 。  

```
def show_stock_info(**info):
    print(info)
    print(type(info))


show_stock_info(
    symbol="AAPL",
    price=190.5,
    volume=1000000,
    market="NASDAQ"
)
```  

输出：
```
{
    'symbol': 'AAPL',
    'price': 190.5,
    'volume': 1000000,
    'market': 'NASDAQ'
}
<class 'dict'>
```  

但是在函数内部：`**info` 会将这些关键字参数收集到一个**字典（dict）** 中。  

所以：  
```
info = {
    "symbol": "AAPL",
    "price": 190.5,
    "volume": 1000000,
    "market": "NASDAQ"
}
```  

这里有一个非常重要的知识点：  
- `*args` 收集任意数量的位置参数，得到元组。    
- `**kwargs` 收集任意数量的关键字参数，得到字典。  


既然 `kwargs` 是字典，我们之前学习的字典遍历方法就可以直接使用。  

```
def show_stock_info(**info):
    for key, value in info.items():
        print(f"{key}: {value}")


show_stock_info(
    symbol="AAPL",
    price=190.5,
    volume=1000000
)
```  
输出：  

```
symbol: AAPL
price: 190.5
volume: 1000000
```  

`info.items()` 会让我们同时获取字典中的键和值。  


### 函数组合与模块化设计  

```
def calculate_average(prices):
    if not prices:
        return None

    total_price = 0
    for price in prices:
        total_price += price

    result = total_price / len(prices)
    return result

def find_max_price(prices):
    if not prices:
        return None

    max_price = prices[0]
    for price in prices:
        if price > max_price:
            max_price = price

    return max_price

def analyze_prices(prices):
    if not prices:
        return None

    result = {}
    result["average_close"] = calculate_average(prices)
    result["max_close"] = find_max_price(prices)

    return result


prices = [10.5, 10.8, 10.6, 11.0, 10.9]
result = analyze_prices(prices)
print(result)

print(analyze_prices([]))
```  
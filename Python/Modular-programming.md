### 什么是模块（Module）？

现在所有代码基本都写在：`python_functions.py` 中。    

但实际工程项目不会把所有代码都放在一个文件里。  

例如，一个量化研究项目可能有这样的结构：  

![alt text](image.png)  

这里：  

**一个 `.py` 文件就是一个 Python 模块。**  

例如：  

- `price_utils.py` 是一个模块  
- `data_loader.py` 是一个模块。  
- `risk.py` 是一个模块。  

我们可以在一个模块中定义函数，然后在另一个模块中使用这些函数。    

### 如何导入其他模块？  

假设我们创建两个文件。  

**文件1：price_utils.py**  
```
def calculate_return(previous_close, current_close):
    return current_close / previous_close - 1


def calculate_average(prices):
    if not prices:
        return None

    total = 0

    for price in prices:
        total += price

    return total / len(prices)
```  

这里定义了两个函数。  

**文件2：main.py**  

```
from price_utils import calculate_return, calculate_average

prices = [10.5, 10.8, 10.6, 11.0]

average = calculate_average(prices)

daily_return = calculate_return(10.5, 10.8)

print("平均收盘价：", average)
print("日收益率：", f"{daily_return:.2%}")
```  

运行 `main.py`，就能使用 `price_utils.py` 中定义的函数。  

这里最重要的是： 
```
from price_utils import calculate_return, calculate_average
```  

拆开理解：  

|部分|含义|
|-|-|
|`from`|从某个模块中|
|`price_utils`|指定模块|
|`import`|导入|
|`calculate_return`|导入的函数|
|`calculate_average`|导入的函数|  

注意：导入模块时不需要写 `.py` 后缀。  

### 为什么要使用模块？  

主要有三个原因：  

**1. 代码组织：** 不同功能放在不同文件中，结构更加清晰。  
**2. 代码复用：** 一个函数编写一次，可以在多个文件中使用。  
**3. 便于维护：** 修改价格计算逻辑时，不必在庞大的主程序中寻找相关代码。    


### 模块导入方式

两种方式对比：  

|导入方式|调用方式|
|-|-|
|`from price_utils import analyze_prices`|`analyze_prices()`|
|`import price_utils`|`price_utils.analyze_prices()`|  

第一种直接导入指定对象，使用方便。  

第二种导入整个模块，通过模块名称访问其中的功能，命名空间更加清晰，也更不容易发生名称冲突。  

```
import price_utils
```  

Python 将模块对象绑定到当前命名空间中的 `price_utils` 这个名称。  

因此，需要通过：  

```
price_utils.analyze_prices()
```  

访问模块中的函数。  


```
from price_utils import analyze_prices
```  

这条语句将模块中的 `analyze_prices` 函数名称直接绑定到当前模块的命名空间。  

因此可以直接调用：  

```
analyze_prices()
```  


### Python 模块的执行机制  

假设我们在 `price_utils.py` 中写入：  
```
print("price_utils 模块正在执行")

def calculate_average(prices):
    return sum(prices) / len(prices)
```  

然后在  `main.py` 中写：  

```
import price_utils

print("main 程序正在执行")
```  

运行 `main.py` 时，输出：  
```
price_utils 模块正在执行
main 程序正在执行
```  

为什么？  

因为 Python 执行：`import price_utils` 时，并不是简单地把函数复制过来，而是会执行模块中的顶层代码  

执行过程可以理解为：  

**1.** Python 查找 `price_utils` 模块。  
**2.** 创建并初始化模块的命名空间。  
**3.** 执行模块中的顶层代码，包括 `print()` 和函数定义。  
**4.** 完成导入，回到 `main.py`。  
**5.** 继续执行 `main.py` 后面的代码。  

注意：模块第一次导入时会执行其顶层代码。后续在同一个 Python 进程中再次导入，通常直接使用缓存的模块，不会重新执行整个模块。  

**如果我们希望 price_utils.py 可以独立运行测试，但又不希望其他文件导入它时执行测试代码，应该怎么办？**  

Python 提供了一个专门的机制。  

**1. __name__ 变量**    

Python 每个模块都有一个特殊变量：`__name__`    

它的值取决于模块是如何被执行的。  

有两种重要情况：  

|执行方式|`__name__`的值|
|-|-|
|直接运行 `price_utils.py`|`"__main__"`|
|被其他模块导入|`"price_utils"`|  

例如： 
```
print(__name__)
```  

如果直接运行 `price_utils.py`，输出：  

```
__main__
```  

如果通过 `main.py` 导入它，输出：  

```
price_utils
```  

**2. `if __name__ == "__main__":`**  

这是 Python 中非常经典的代码：  
```
if __name__ == "__main__":
    print("这是直接运行模块时执行的代码")
```    

它的含义是：  
只有当当前文件被直接运行时，才执行这个代码块。  
如果当前文件被其他模块导入，这个代码块就不会执行。  
这对于项目开发非常重要。






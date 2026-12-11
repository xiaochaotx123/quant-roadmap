### 为什么需要异常处理？  

**异常是程序运行过程中出现的、需要处理的错误情况。**  

在数据处理过程中，常见的异常包括：  

|异常类型|发生场景|
|-|-|
|`FileNotFoundError`|尝试打开不存在的文件|
|`ValueError`|尝试将字符串转换为数值类型时，字符串包含非数值字符|
|`TypeError`|对不适当类型执行操作|
|`KeyError`|字典中不存在制定的键|
|`ZeroDivisionError`|除数为零|
|`IndexError`|访问列表不存在的下标|  

### 核心知识：try-except  

Python 提供了 `try-except` 机构来处理异常  

基本语法：  
```
try:
    # 尝试执行可能出现异常的代码
    可能发生异常的代码

except 异常类型:
    # 发生指定异常后执行
    异常处理代码
```  

但是也可以不用指定异常类型，直接使用 `except` 来捕捉所有异常  
```
try:
    number = float("abc")

except:
    print("发生错误")
```  

但是这将无法从 except 输出中判断究竟是哪种异常类型    

**原则：尽量捕获自己明确知道如何处理的异常，而不是无差别地捕获所有异常。**  

### 数据处理中的两种典型  

#### FileNotFoundErroe  
```
try:
    with open("stock.csv", "r", encoding="utf-8") as f:
        content = f.read()
        print(content)

except FileNotFoundError:
    print("找不到 stock.csv 文件！")  
```  
这样即使文件不存在，程序也可以按照我们预设的逻辑处理，而不是直接显示一长串错误信息并终止。  

#### ValueError  
```
try:
    close = float(row["close"])

except ValueError:
    print("收盘价格式错误")
```  
- `ValueError`：传入的值不符合转换要求  
- `TypeError`：传入的数据类型不适合执行操作  
```
float("abc")   # ValueError
float(None)    # TypeError
```   
`ValueError` 这里是因为字符串内容不符合浮点数的合法表示格式，`float()` 可以接收字符串，但不是所有的字符串都能转换。  

`int(None)`，这是 `TypeError`，因为传入的是 `NoneType` 类型的对象，而不是 `int()` 可以接受的整数或整数形式字符串。  


### 一个非常重要的语句：continue  
```
for row in reader:

    try:
        close = float(row["close"])

    except ValueError:
        print("数据格式错误，跳过")
        continue

    print(close)
```   

如果某行收盘价无法转换，就跳过这一行，不影响后面的数据处理。  

**异常处理负责识别和处理错误，continue 负责控制循环流程。**  

两者配合，就可以实现错误数据跳过机制。  


```
import csv

valid_count = 0
skipped_count = 0

total_close = 0
max_close = None
total_volume = 0

try:
    with open("stock_dirty.csv", "r", encoding="utf-8", newline="") as f:
        reader = csv.DictReader(f)

        for line_num, row in enumerate(reader, start = 2):
            try:
                close = float(row["close"])
                volume = int(row["volume"])

            except (ValueError, TypeError) as e:
                print(f"第 {line_num} 行数据异常：{e}")
                skipped_count += 1
                continue

            valid_count += 1
            total_close += close
            total_volume += volume

            if (max_close == None) or (max_close < close):
                max_close = close
except FileNotFoundError:
    print("错误：找不到 stock_dirty.csv 文件！")

else:
    print("\n数据分析结果：")
    print("--------------------")

    print(f"有效的数据数量：{valid_count}")
    print(f"跳过数据数量：{skipped_count}")

    if valid_count > 0:
        ave_close = total_close / valid_count

        print(f"平均收盘价：{round(ave_close, 3)}")
        print(f"最高收盘价：{max_close}")
        print(f"总成交量：{total_volume}")
    else:
        print("没有有效数据，无法计算统计结果")

```

#### enumerate(reader, start=2)  
`enumerate` 是 Python 内置函数，作用是在遍历一个可迭代对象时，同时获得「元素」和「序号（索引）」。  
它返回的是一个迭代器，每次产出一个 (序号, 元素) 的元组，所以可以直接解包成两个变量。    

后面的参数 `start` 含义：`start` 指定序号的起始值，默认是 `0`。  
注意：`start` **只影响计数器的起始值，不会跳过任何元素**。元素还是从头开始遍历，只是编号从你给的值开始往上加。    

#### except (ValueError, TypeError) as e  
```
except (ValueError, TypeError) as e:
```  

表示同时捕获 `ValueError` 和 `TypeError`。    
而 `as e `是把捕获到的异常对象保存到变量 `e` 中。  

#### 为什么使用 max_close = None？  
因为 `None` 表示目前还没有最大收盘价。  
第一次遇到有效数据时，`max_close is None` 为真，于是把第一条有效收盘价作为初始最大值。  
后面再逐渐比较。  
这种写法比假设股票价格一定大于某个固定值更加稳健。  

#### try-except-else  
```
try:
    ...

except FileNotFoundError:
    ...

else:
    ...
```  
- `try`：尝试执行代码。  
- `except`：发生匹配的异常时执行。  
- `else`：只有 `try` 代码块没有产生未处理的异常时执行。  

注意，这里内部循环已经处理掉的 `ValueError` 和 `TypeError` 不会导致外层 `else` 被跳过。  





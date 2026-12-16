### 1. 为什么需要构造函数？  

回顾之前编写的 `Stock` 类，我们创建股票对象时，需要执行类似这样的操作：  

```
Stock stock1;

stock1.set_symbol("AAPL");
stock1.set_close(150.5);
stock1.set_volume(10000);
```  

这种写法当然没有问题，但是存在两个不足：  
- 创建一个对象需要编写多行代码。
- 创建对象后，程序员可能忘记给某些成员变量设置合理的值。  

我们能否在创建对象时，就直接完成这些初始化工作？  

例如：  
```
Stock stock1("AAPL", 150.5, 10000);
```  

这就需要使用**构造函数（Constructor）。**  

### 2. 构造函数的基本使用  

先来看一个简单的例子：  
```
#include <iostream>

class Trade {
private:
    double price;

public:
    Trade(double trade_price) {
        price = trade_price;
    }

    double get_price() {
        return price;
    }
};

int main() {
    Trade trade1(100.5);

    std::cout << trade1.get_price() << '\n';

    return 0;
}
```  

输出：
```
100.5
```  

其中：  
```
Trade(double trade_price) {
    price = trade_price;
}
```  

就是**构造函数**。

当执行：  
```
Trade trade1(100.5);
```  

**程序会自动调用相应的构造函数，完成对象的初始化过程。**  

#### 构造函数的特点  
1. **函数名称与类名完全相同**。
2. **没有返回值类型，甚至不需要写 `void`**。 
3. 创建对象时**自动调用**。
4. 可以**接收参数**。
5. 一个类可以拥有**多个构造函数**（构造函数重载）。  


### 3. 成员初始化列表  

刚才的构造函数还可以写成：  
```
Trade(double trade_price) : price(trade_price) {
}
```  

冒号后面的部分：  
```
: price(trade_price)
```  

称为**成员初始化列表（Member Initializer List）。**  

两种写法虽然在这个例子中的最终结果相同，但执行过程不同。  

#### 写法 A：在构造函数体中赋值  
```
Trade(double trade_price) {
    price = trade_price;
}
``` 
成员先经历初始化过程，然后进入函数体，对 `price` 进行赋值。  

#### 写法 B：使用成员初始化列表  
```
Trade(double trade_price) : price(trade_price) {
}
```  
直接使用 `trade_price` 初始化成员变量 `price`。  

**初始化与赋值不是同一个操作。**  

如果存在多个成员变量，可以这样写：  
```
class Trade {
private:
    double price;
    int quantity;

public:
    Trade(double p, int q)
        : price(p), quantity(q) {
    }
};
``` 

创建对象：  
```
Trade trade1(100.5, 200);
```  

此时：
- `price` 初始化为 `100.5`
- `quantity` 初始化为 `200`  

在实际的 C++ 工程开发中，通常优先使用成员初始化列表初始化成员变量。  

另外，成员变量实际的初始化顺序取决于它们在类中的**声明顺序**，而不是初始化列表中的书写顺序。

### 4. 默认构造函数  

```
class Trade {
private:
    double price;

public:
    Trade(double p) : price(p) {
    }
};
```   
以下操作合法：  
```
Trade trade1(100.5);
```  
但是：  
```
Trade trade2;
```
无法通过编译。  

因为我们已经声明了一个需要参数的构造函数，而这个类没有可以无参数调用的构造函数。  

如果希望支持**无参数创建对象**，可以额外定义：  

```
Trade() : price(0.0) {
}
```  

这样就可以同时支持：  
```
Trade trade1(100.5);
Trade trade2;
```  


### 原理
```
Stock(std::string s, double c, int v): symbol("UNKNOWN"),  close(0.0), volume(0){
    get_symbol(s);
    get_close(c);
    get_volume(v);
}   
```  

创建对象时，**初始化列表先执行，函数体后执行**。所以流程是：  

1. 三个成员先被初始化为 `UNKNOWN`、`0.0`、`0`（此时对象是安全状态）  
2. 进入函数体，`set_close(c)` 检查 `c > 0`：`stock3` 传入 `-20.0`，检查失败，`close` **保持** 0  
3. `set_volume(v)` 检查 `v >= 0`：`stock4` 传入 `-1000`，检查失败，`volume` **保持** 0    


## 什么是 Setter 和 Getter？  

先观察下面的 `Order `类，假设它用于表示一笔股票订单。  

```
#include <iostream>

class Order {
private:
    int quantity = 0;

public:
    void set_quantity(int q) {
        if (q >= 0) {
            quantity = q;
        }
    }

    int get_quantity() {
        return quantity;
    }
};
```  

我们定义了两个成员函数：  

|成员函数|作用|名称|
|-|-|-|
|`set_quantity`|修改成员变量|Setter（设置器）|
|`get_quantity`|获取成员变量|Getter（获取器）|  

**Setter 和 Getter 都不是 C++ 关键字，它们只是具体特定用途的成员函数**  


### 为什么不直接修改成员变量？  

假设我们将 `quantity` 设置为 `public`，那么外部代码就可以直接执行：  

```
Order order1;

order1.quantity = -100;
```  

但是负数成交数量不符合我们为这个订单类设定的数据规则。  

如果将成员变量设置为 `private`，并通过 Setter 修改它，就可以在修改之前检查数据是否合法。

这就是封装的实际价值之一：**通过控制外部访问对象内部数据的方式，避免非法数据破坏对象的状态。**  

## 二、构造函数为什么也需要数据校验？  

现在我们给 `Order` 类添加一个构造函数。  

```
Order(int q) : quantity(q) {
}
``` 

表面上没有问题，但是如果执行：  

```
Order order1(-100);
```  

那么 `quantity` 就被直接初始化为了 `-100`。  

即使 Setter 中有数据合法性检查，构造函数也绕过了这项检查。  

因此，我们可以这样修改构造函数：  

```
Order(int q) : quantity(0) {
    set_quantity(q);
}
```  

注意这里的关键区别：  

- `quantity(0)` 负责初始化成员变量。  
- `set_quantity(q)` 负责检查数据，并在合法的情况下修改成员变量。  
- 构造函数可以调用当前对象的其他成员函数。  

这样，我们就不必在构造函数和 Setter 中分别编写两套相同的数据检查逻辑。    


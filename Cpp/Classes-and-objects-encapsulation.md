### 什么是类   

```
class Stock {
public:
    std::string symbol;
    double close;
    int volume;
};
```  

这里：
- `stock` 是一个类  
- `symbol`、`close`、`volume` 是成员变量  

现在可以创建对象：  
```
Stock stock1;
Stock stock2;
```  

`stock1` 和 `stock2` 都是 `Stock` 类的对象   

### 成员函数  

类不仅可以保存数据，还可以定义操作这些数据的函数  

例如：
```
class Stock {
public:
    double close;
    int volume;

    void print_info() {
        std::cout << close << std::endl;
        std::cout << volume << std::endl;
    }
};
```  


其中 `print_info` 就是一个成员函数  

使用对象调用：  

```
Stock stock1;

stock1.close = 10.5;
stock2.volume = 10000;

stock1.print_info();
```  

注意：
```
stock1.print_info();
```
这里的 `.` 是对象成员访问运算符号  

### 封装：public 和 private  

刚才的代码存在一个问题：
```
stock1.close = -100;
```  

我们可以直接将收盘价修改为负数。  

显然，这不符合正常股票行情数据的要求。  

因此，我们希望限制外部代码直接访问成员变量。    

这就涉及封装。  

- **public**：外部代码可以访问    

- **private**：外部代码不能直接访问，只能通过类内部允许的接口进行操作。    

例如：  

```
class Stock{
private:
    double close;

public:
    void set_close(double price){

        if(price > 0){
            close = price;
        }
    }

    double get_close(){
        return double;
    }
};
```  

使用：
```
Stock stock1;

stock1.set_close(10.5);

std::cout << stock1.get_close() << std::endl;
```  

但是：  
```
stock1.close = 10.5;
```  

会产生编译错误，因为 `close` 是私有成员。  

这里有一个重要思想：  

**外部代码不应该随意修改对象内部的数据，而应该通过类提供的接口完成操作。**  

这就是封装的核心思想。  


## int、double、string  

**int、double**  
- `int`（整型）和 `double`（双精度浮点型）是 C++ 语言核心自带的**关键字**。  
- 编译器天生就认识它们，不需要包含任何头文件，也不属于任何命名空间（namespace），所以直接写 `int` 和 `double` 即可。    

**string** 
- C++ 本身没有内置“字符串”这种基本类型（C 语言里是用字符数组 `char[]` 来表示的）。  
- `string` 是 C++ 标准库（STL）用类封装出来的一个功能更强大的字符串类型。
- 标准库的所有组件都放在名为 `std`（standard 的缩写）的命名空间中。 
- 因此，要使用它必须：
    - 包含头文件 `#include <string>`
    - 加上命名空间前缀 `std::string`，告诉编译器：“我要用 `std` 命名空间里的那个 `strin`g 类”。  

#### 为什么没有 `#include <string>` 也能编译  

这里涉及 C++ 一个值得掌握的细节：**间接包含（Transitive Inclusion）**  

最初的代码可能只有：
```
#include <iostream>
```  
但是后面使用了：
```
std::string symbol;
```  
为什么编译器没有报错？  

因为 C++ 标准库的头文件在实现过程中，可能会包含其他头文件。  

例如，你使用的编译器实现中，`<iostream>` 可能间接包含了声明 `std::string` 所需要的内容。  

于是，即使你没有显式写：  
```
#include <string>
```  

编译器仍然能够识别 `std::string`。    

**这种写法规范不规范，也不可靠。** 原因是：**C++ 标准并不保证 <iostream> 一定会间接提供 std::string 的声明。**  

不同编译器、不同标准库实现，甚至不同版本，都可能产生区别。  

因此，正确的写法是：  
```
#include <iostream>
#include <string>
```  

原则是：**使用哪个标准库组件，就应该直接包含提供该组件声明的头文件。**  

**`std::string` 是类类型，创建对象时会调用默认构造函数**  
**而 d`ouble` 和 `int` 是内置类型，在这里没有自动初始化为 0。**    


### 非常实用的 C++ 特性：类内成员初始化（Default Member Initializer）。  

可以直接在成员变量声明时指定默认值：  

```
class Stock {
private:
    std::string symbol{};
    double close = 0.0;
    int volume = 0;

public:
    // 其他成员函数
};
```  

这样，当你创建：  
```
Stock stock4;
```  

三个成员变量就会分别得到：  
- symbol：空字符串
- close：0.0
- volume：0 


### private 再说一点  
  

在 C++ 中，一旦把变量放在 `private:` 下面，就相当于给它们加了"私有锁"。具体规则如下：  

#### 1. 外部不能直接访问  
在类的外部（比如 `main` 函数里），**绝对不能**直接读写私有变量  

例如：在 `main` 里写：  
```
stock1.volume = 100000; // ❌ 编译报错！volume is private
double v = stock1.close; // ❌ 编译报错！
```  

编译器会直接拦截，报错提示 `volume` 是私有的（private）  

#### 2. 只能通过 `public` 函数间接访问/修改  

外面的代码想要操作这些变量，必须通过类提供的 `public` 函数（接口），就像你代码里做的那样：  

- **修改**：调用 `stock1.set_volume(10000000);`
- **读取/输出**：调用 `stock1.print_info();`（或者专门写一个 `get_volume()` 函数返回它的值）  

#### 3. 为什么要这么麻烦？（封装的意义）

在 `public` 的 `set_volume` 函数里写了检查：
```
void set_volume(int stock_volume){
    if(stock_volume > 0){   // 合法性检查
        volume = stock_volume;
    }
}
```  

- 如果 `volume` 是 `public` 的，别人可以直接写 `stock1.volume = -500;`，数据就乱套了（成交量不可能为负数）。  

- 设为 `private` 后，所有修改都必须经过 `set_volume`，由这个函数把关，保证了数据的**安全性**和**有效性**。这就是“封装”。  
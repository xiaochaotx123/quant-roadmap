## 什么是析构函数（Destructor）？  

此前我们已经学习过构造函数  

构造函数负责对象的初始化，而析构函数负责**对象销毁过程中的清理工作**。  

|对比项目|构造函数|析构函数|
|-|-|-|
|调用阶段|创建对象时|销毁对象时|
|主要作用|初始化对象|清理对象所管理的资源|
|函数名称|与类名同名|类名前面加`~`|
|返回类型|无|无|
|参数|可以有|不可以有|  
|重载|可以|不可以（当前C++17范围）|


例如：
```
#include <iostream>
#include <string>

class Stock {
private:
    std::string symbol;

public:
    Stock(const std::string& s) : symbol(s) {
        std::cout << "Construct: " << symbol << '\n';
    }

    ~Stock() {
        std::cout << "Destruct: " << symbol << '\n';
    }
};

int main() {
    Stock stock("AAPL");

    std::cout << "Working...\n";

    return 0;
}
```   

输出结果：  
```
Construct: AAPL
Working...
Destruct: AAPL
```  

注意，程序中没有主动调用 ~Stock()，但析构函数仍然执行了。  

这是因为**局部对象在正常离开作用域时会自动进行销毁**。  

## 三、多个对象的销毁顺序  

对于同一作用域中的普通局部对象，正常情况下，**销毁顺序与构造顺序相反**。  

![alt text](image-2.png)  

例如：  
```
int main() {
    Stock a("A");
    Stock b("B");

    {
        Stock c("C");
    }

    return 0;
}
```  

输出结果：  
```
Construct: A
Construct: B
Construct: C
Destruct: C
Destruct: B
Destruct: A
```  
关键点在于：c 不需要等待整个 main() 函数结束，它**离开所属作用域时就会被销毁**。  

## 四、局部对象与动态分配对象的区别  

![alt text](image-3.png)  

例如：  
```
int main() {
    Stock* p = new Stock("AAPL");

    delete p;

    p = nullptr;

    return 0;
}
```  

其中：  

- `new Stock("AAPL")`：分配存储空间并构造对象。
- `delete p`：调用对象的析构函数，并释放相应的动态存储空间。
- `p = nullptr`：将指针置为空，避免继续通过 p 访问已经销毁的对象。  

**指针变量的生命周期和它所指向对象的生命周期是两个不同的概念。**  

如果局部指针离开作用域，并不会因此自动销毁它所指向的动态分配对象。  

## 为什么析构函数对工程开发非常重要？  

假设未来我们在编写量化回测程序时，需要动态分配一个数组，用来保存大量股票价格。  

```
double* prices = new double[10000];
```  

当不再需要这些数据时，必须使用：

```
delete[] prices;
```  

如果这块动态内存由某个类负责管理，那么应该让该类的析构函数承担释放资源的责任。  

```
class Buffer {
private:
    double* data;

public:
    Buffer() : data(new double[10000]{}) {
    }

    ~Buffer() {
        delete[] data;
    }
};
```  

定义了一个 `Buffer` 类，核心作用是：**创建对象时，自动在堆内存中申请一块能够存 10000 个 `double` 的数组，并把它们全部初始化为 0；在对象销毁时，自动释放这块内存。**  

```
class Buffer{
private:
    double* data;  
```  
- `calss Buffer`：定义一个类，名字叫 `Buffer`。  
- `private`：私有区域，里面的成员函数只能在类内部访问，外部不能直接碰
- `double* data`：定义一个成员变量，类型是 `double*`（指向 `double` 的指针）。它本身不存 10000 个数，只存那块数组内存的**首地址（这块连续数组内存中第一个元素 data[0] 的地址）**  

```
public:
    Buffer() : data(new double[10000]{}) {
    }
```  
这个是**构造函数**，创建 `Buffer` 对象时会自动调用。  

- `buffer`：构造函数名和类名相同，没有参数  
- `: data(...)`：成员初始化列表，用来在对象创建时初始化 `data`  
- `new double[10000]`：在堆内存上动态申请一个长度为 10000 的 `double` 数组，返回首地址赋给 `data` 
- `{}`：（在`new double[10000]{}` 后面）：**值初始化**，把数组里的 10000 个元素全部初始化为 `0.0`。如果不写 `{}`，**它们就是未初始化的随机值**   
- 后面的 `{}` 是构造函数体，这里什么都没有做，因为初始化已经在成员初始化列表中完成了。  

所以：
```
Buffer b;
```  
执行后，`b.data` 就指向一块包含 10000 个 `0.0` 的数组  

```
    ~Buffer() {
        delete[] data;
    }
};
```
这是**析构函数**，对象生命周期结束时自动调用  
- `~Buffer`：析构函数，名字是类名前加 `~`  
- `delete[] data;`：释放之前 `new double[10000]` 申请的那块数组内存
- 为什么用 `delete[]` 而不是 `delete` ？因为申请的是**数组**，必须用 `delete[]` 释放配对，否则行为未定义，可能内存泄漏或崩溃  

注意两项原则：
- `new` 对应 `delete`。
- `new[]` 对应 `delete[]`。   



```
#include <iostream>
#include <string>

class Trace {
private:
    std::string name;

public:
    Trace(const std::string& n) : name(n) {
        std::cout << "Construct: " << name << '\n';
    }

    ~Trace() {
        std::cout << "Destruct: " << name << '\n';
    }

    void show() const {
        std::cout << "Show: " << name << '\n';
    }
};

void observe(const Trace& obj) {
    obj.show();
}

void run() {
    Trace a("A");
    Trace* p = nullptr;

    {
        Trace b("B");
        p = new Trace("C");

        observe(b);
    }

    std::cout << "After block\n";

    delete p;
    p = nullptr;

    std::cout << "After delete\n";
}

int main() {
    Trace start("Main");

    run();

    std::cout << "End main\n";

    return 0;
}
```  

### 为什么 b 离开内部作用域时，动态创建的对象 C 不会被销毁？  
首先 `b` 是**栈上的局部对象（自动存储期）**，由编译器管理，离开作用域时会自动调用析构函数  
`C` 是通过 `new Trace("C")` 在**堆（自由存储区）上动态创建的对象（动态存储期）**，其生命周期由程序员显式通过 `delete` 管理，不受作用域结束影响。  
离开作用域时，指针变量 `p` 本身会失效/销毁，但指针只是一个保存地址的变量，销毁指针**不会自动销毁它指向的堆对象**。因此 `C` 必须等到 `delete p;` 时才调用析构函数并释放内存



### 调用 observe(b) 时，为什么不会产生一个新的 Trace 对象？  

因为 `observe` 的参数类型是：
```
void observe(const Trace& obj)
```  

这里是**按常量引用传递**（`const Trace&`）。引用只是给实参 `b` 起了一个别名，`obj` 直接绑定到 `b` 本身，不会拷贝对象，也不会调用拷贝构造函数，所以不会产生新的 `Trace` 对象，也不会输出新的 `Construct`  

同时，由于 `show` 被声明为 `const` 成员函数，所以可以通过 `const Trace&` 正常调用  

### 如果删除 delete p;，会出现什么问题？  

会出现**内存泄漏**  

|问题|含义|
|-|-|
|内存泄漏|不再需要的动态内存没有被释放|
|未定义行为|程序行为不受C++标准保证|
|程序崩溃|程序异常终止，是一种可能的运行结果|  

一次内存泄露可以完全不影响程序的正常输出。但长期、反复的内存泄露，可能导致内存占用持续增加、内存分配失败等问题。  

### 在 C++ 中，访问对象成员有两种常见方式：

|运算符|使用对象|实例
|-|-|-|
|`.`|对象|`b.show()`|
|`->`|指向对象的指针|`p->show()`|  

这三种调用的效果相同：

```
Trace b("B");

Trace* p = &b;

b.show();

(*p).show();

p->show();
```    




```
Trace* p = nullptr;


Trace b("B");
p = &b;

p->show();
delete p;
p = nullptr;
```

```
#include <iostream>
#include <string>
#include <cmath>

class PriceBuffer{
private:
    std::string symbol;
    double* prices;
    int capacity;
    int count;

public:

    PriceBuffer(const std::string& s, int cap): symbol(s), capacity(cap){
        if(cap > 0) prices = new double[cap]{};
        else{
            // cap = 0;
            capacity = 0;
            prices = nullptr;
        }
        count = 0;
    }
    ~PriceBuffer(){
        delete[] prices;
        std::cout << "Destruct " << symbol << " successfully!" << std::endl;
    }

    bool add_price(double price){
        // if(!std::isfinite(price) || price < 0 || count >= capacity) return false;
        if(!std::isfinite(price) || price <= 0 || count >= capacity) return false;
        if(prices == nullptr) return false;
        prices[count ++] = price;
        return true;
    }

    bool average(double& result) const{
        if(count == 0 || prices == nullptr) return false;
        result = 0;
        for(int i = 0; i < count; i ++) result += prices[i];
        result /= count;
        return true;
    }

    void print_info() const{
        std::cout << "symbol = " << symbol << std::endl;
        std::cout << "capacity = " << capacity << std::endl;
        std::cout << "count = " << count << std::endl;
        for(int i = 0; i < count; i ++) std::cout << prices[i] << " ";
        std::cout << std::endl;
    }

    PriceBuffer(const PriceBuffer&) = delete;
    PriceBuffer& operator=(const PriceBuffer&) = delete;
};

int main(){

    PriceBuffer a("001", 3);
    a.print_info();

    if(a.add_price(100)) std::cout << "add 100 successfully!" << std::endl;
    else std::cout << "add 100 unsuccessfully!" << std::endl;
    a.print_info();

    if(a.add_price(102)) std::cout << "add 102 successfully!" << std::endl;
    else std::cout << "add 102 unsuccessfully!" << std::endl;
    a.print_info();

    if(a.add_price(98)) std::cout << "add 98 successfully!" << std::endl;
    else std::cout << "add 98 unsuccessfully!" << std::endl;
    a.print_info();

    double a_average = -1;
    a.average(a_average);

    if(a_average < 0) std::cout << "average false!" << std::endl;
    else std::cout << "a_average = " << a_average << std::endl;
    a.print_info();

    if(a.add_price(110)) std::cout << "add 110 successfully!" << std::endl;
    else std::cout << "add 110 unsuccessfully!" << std::endl;
    a.print_info();

    if(a.add_price(0)) std::cout << "add 0 successfully!" << std::endl;
    else std::cout << "add 0 unsuccessfully!" << std::endl;
    a.print_info();

    PriceBuffer b("002", 0);
    double b_average = -1;
    if(b.average(b_average)) std::cout << "error!" << std::endl;
    else std::cout << "b_average = " << b_average << std::endl;
    b.print_info();

    PriceBuffer c("003", -5);
    c.print_info();

    {
        PriceBuffer d("004", 2);
        //内部作用域创建了d，生命周期结束时会自动执行析构函数销毁
    }

    return 0;
}
```  


### 为什么构造函数负责动态数组的分配，而析构函数负责释放？不写析构函数会怎样？  

**RAII 与生命周期对称**：构造函数在对象创建时执行，负责让对象进入合法、可用的状态（申请堆内存并初始化成员）；析构函数在对象销毁时执行，负责把对象占用的资源归还系统。两者一一对应，保证资源“有借有还”。  

**不写析构函数的后果**：`PriceBuffer` 构造函数里用 `new double[cap]{}` 申请的堆数组不会被释放，造成**内存泄漏**。对象销毁时只会回收对象自身和指针变量 `prices` 占用的空间，那块 `double` 数组一直留在堆上，程序长期运行或频繁创建对象时会持续耗尽内存。虽然进程退出时操作系统会回收全部内存，但程序运行期间属于资源泄漏。  

### 为什么 `prices` 指针成员在对象销毁时，不会自动释放它指向的动态数组？  

`prices` 只是一个普通的裸指针变量，里面存的只是堆数组的**首地址**。  

对象销毁时，**编译器自动生成的默认析构逻辑**只会销毁成员变量本身（即把 `prices` 这个保存地址的小空间收掉），它并不知道这个地址指向的是不是动态申请的内存，也不知道该用 `delete` 还是 `delete[]`，更不知道这块内存是否还被别的对象共享。  

C++ 不会对裸指针做“自动所有权回收”。只有像 `std::vector`、`std::unique_ptr` 这类封装过的 RAII 类型，才会在自身析构时自动释放所管理的堆内存。  

### 如果将析构函数中的 `delete[] prices` 错误写成 `delete prices`，会产生什么问题？  

**未定义行为（Undefined Behavior）**  

`new[]` 分配的数组必须用 `delete[]` 配对释放；`new` 分配的单对象才用 `delete`  

C++ 要求内存分配与释放方式正确匹配：
|分配方式|正确的释放方式|
|-|-|
|`new double`|`delete`|
|`new double[10]`|`delete[]`|
|`new Stock`|`delete`|
|`new Stock[10]`|`delete[]`|  

### 如果允许直接复制 `PriceBuffer` 对象，两个对象的 `prices` 可能存在怎样的关系？这种关系为什么有风险？  

**关系：**默认拷贝是**浅拷贝（shallow copy）**。复制后，两个对象的 `prices` 指针保存的是**同一个地址**，共同指向同一块堆上的 `double` 数组。  

**风险：**
- **双重释放（double free）**：两个对象销毁时都会执行 `delete[] prices`，同一块内存被释放两次，导致程序崩溃或未定义行为。  

- **悬空指针**：其中一个对象先析构释放数组后，另一个对象的 `prices` 立刻变成悬空指针，继续访问就是未定义行为。  

- **数据互相污染**：通过一个对象修改 `prices[i]`，另一个对象的数据也会被意外改变，破坏对象独立性。  


因此代码中用： 
```
PriceBuffer(const PriceBuffer&) = delete;
PriceBuffer& operator=(const PriceBuffer&) = delete;
```  
来禁用拷贝  


### `delete` 的合法判断  

```
double* p = new double(10);
delete p;
```  
这个合法，因为创建的变量指针 `p` 指向的是 `double` 类型动态分配常量 10，所以直接使用 `delete p`;  


```
double* p = new double[10]{};
delete p;
```  
不合法，因为指针 `p` 指向的是 `double` 类型的动态分配数组，必须使用 `delete[] p`来销毁  

```
double x = 10;
double* p = &x;
delete p;          // 未定义行为
```  

**不合法，因为`x` 是普通局部变量，具有自动存储期，不是通过 `new` 分配的，因此不能使用 `delete p`**    

**能否使用 `delete`，与数据是 `doubl`e、`int` 还是自定义类型无关，而与该对象的分配方式有关。**  

```
double* p = nullptr;
delete[] p;
```   

**释放空指针是合法的**  

**C++ 允许对空指针使用 `delete` 或 d`elete[]`，不会销毁任何对象。**  

所以之前写的析构函数：
```
~PriceBuffer() {
    delete[] prices;
}
```  
不需要提前判断 prices 是否为空指针。  

|指针指向的内容|正确释放方式|
|-|-|
|`new` 创建的对象|`delete`|
|`new[]` 创建的数组|`delete[]`|
|普通局部变量|不需要且不能使用 `delete`|
|`nullptr` 指针|`delete` 或 `delete[]` 均合法|
|已释放的对象|不能再次释放|  
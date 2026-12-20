## 拷贝构造函数的基本语法  

假设我们定义一个管理单个动态数值的类：  

```
class Number {
private:
    double* data;

public:
    Number(double value)
        : data(new double(value)) {}

    ~Number() {
        delete data;
    }
};
```  
这段 C++ 代码定义了一个名为 `Number` 的类，用来"包装"一个 `double` 数值，但它通过**动态内存分配**来保存这个值的  

```
class Number {
private:
    double* data;
```  
- `data` 是一个私有成员的变量，类型是 `double*`，也就是指向 `double` 类型的指针  
- 它不直接保存数值，而是保存一个动态分配的 `double` 变量的地址  

```
public:
    Number(double value)
        : data(new double(value)) {}
```
这个是构造函数：
- 创建 `Number` 对象时，传入一个 `double value` 
- `new double(value)` 在堆上分配一个 `double`，并把它的值初始化为 `value`  
- `data` 指向这块动态分配的内存  

例如：
```
Number n(3.14);
```
此时 `n.data` 指向堆上的一个 `double`，其值为 `3.14`  

```
    ~Number() {
        delete data;
    }
};
```
这个是析构函数：
- 当 `Number` 对象销毁时，释放 `data` 指向的动态内存 
- 防止内存泄漏  

整体作用
```
Number n(3.14);
```  
`Number` 对象内部动态保存了一个 `double` 值，对象销毁时会自动释放这块内存。  

但是有一个严重的问题：没**有定义拷贝构造函数和拷贝赋值运算符**  

例如：
```
Number a(100);
Number b = a;
```  
默认的拷贝构造函数会做"浅拷贝"，导致 `a.data` 和 `b.data` 指向同一块内存。对象销毁时：
```
delete data;
```  
会被执行两次，造成**重复释放内存**，这是未定义行为，可能导致程序崩溃  

如果我们希望下面的代码能够安全地完成深拷贝：  
```
Number a(100);
Number b = a;
```  
就需要自己定义拷贝构造函数：
```
Number(const Number& other) {
    data = new double(*other.data);
}
```  
#### 为什么函数名是 `Number`？ 
因为它仍然是一种构造函数，所以：
- 函数名与类名相同
- 没有返回值类型
- 在创建并拷贝初始化对象时调用  

#### 为什么参数是 `const Number& other`？  
将它拆开：
|部分|含义|
|-|-|
|`Number`|参数所引起的对象类型|
|`&`|引用传递，不额外赋值对象|
|`const`|不通过引用修改对象的非 `mutable` 成员|
|`other`|参数名称，可以自行修改|  

如果执行：
```
Number b = a;
```  
那么就是 `other` 对 `a` 的引用，而当前正在构造的对象是 `b`  

这里还需要说明，`const` 并不会自动保护裸指针指向的数据；我们仍然应该保证拷贝过程中不修改源对象的数据。  

#### 为什么使用引用传递？  

能不能写成：
```
Number(Number other);
```  
不可以。 

如果按照值传递对象，就需要先复制对象来初始化参数 `other`，而复制的对象又需要拷贝构造函数  

C++ 不允许这种形式的拷贝构造函数声明。因此这里使用引用，而不是值传递  

#### 如何实现深拷贝？  
```
data = new double(*other.data);
```  

利用之前学习的成员初始化列表，上面的拷贝构造函数也可以写成：
```
Number(const Number& other)
    : data(new double(*other.data)) {}
```  

对于这个类，两种写法均可实现所需要的深拷贝，推荐使用成员初始化列表。  

## 拷贝赋值运算符  

假设现在执行：
```
Number a(100);
Number b(200);

b = a;
```  

与拷贝构造函数相比，现在的 `b` 已经拥有自己的动态内存。  

因此，我们需要：  
- 保留源对象 `a` 的数据
- 为 `b` 准备独立的资源
- 正确释放 `b` 原来的资源    


拷贝赋值运算符的函数形式如下：  
```
Number& operator=(const Number& other){
    // 在这里实现拷贝赋值
    return *this;
}
```    

#### `operator=` 是什么？  

C++ 允许把某些运算符当作函数名使用，这叫**运算符重载**  

比如：
```
b = a;
```  
C++ 会理解为：
```
b.operator=(a);
```  

也就是说，`=` 被当作一个成员函数使用，函数名就是 `operator=`  
所以：
```
Number& operator=(const Number& other)
```  
其实就是定义了一个叫 `operator=` 的成员函数  

```
b = a; 
```  
等价于  
```
b.operator=(a);
```  
- `b` 是调用者，也就是函数里的当前对象
- `a` 是参数，传给 `other`   
所以：  
- `b` 对应函数里的 `*this`   
- `a` 对应函数里的 `other`  

#### `const Number& other` 是什么？  

- `const` 表示这个函数不会修改 `other`  
- `Number` 表示参数类型是 `Number`  
- `&` 表示使用引用传递，避免复制整个对象  

#### `return *this;` 是什么？  

**在类的成员函数里，`this` 是一个指针，指向当前对象**   

比如：
```
b = a;
```  
调用的是 `b.operator=(a);`   
在这个函数内部：
```
this
```  
就是指向 `b` 的指针，可以理解为 `this == &b`，**`this` 的类型是 `Number`**  

#### `*this` 是什么？    

`*this` 是对 `this` 的解引用  
- `this` 是指针，指向 `b`  
- `*this` 就是 `b` 这个对象本身  
所以：  
`return *this` 这句话的意思就是**返回当前对象本身，也就是 `b`**     

#### 为什么返回 `*this`   
**为了支持连续赋值**  
```
a = b = c;
```  
执行的顺序是：
```
b = c;
```
这个表达式的结果返回 `b`，然后：
```
a = (b = c);
```
就相当于：
```
a = b;
```  
所以 `b = c` 必须返回 `b` 本身，才能继续赋值给 `a`   


所以整体来看：
```
Number& operator=(const Number& other){
    // 在这里实现拷贝赋值
    return *this;
}
```
|部分|含义|
|-|-|
|`Number&`|函数的返回值是 `Number` 对象的引用|
|`operator=`|重载赋值运算符 `=`|
|`const Number& other`|参数是另一个 `Number` 对象的引用，函数不能修改它|
|`return *this;`|返回当前对象本身，也就是 `b`|  

## 自赋值问题  
这是拷贝赋值中一个非常经典的问题。
假设程序执行： 
```
Number a(100);

a = a;
```  

这种情况称为**自赋值（Self-assignment）**。  

假设我们错误地实现拷贝赋值：  

```
// 错误示例，仅作分析
Number& operator=(const Number& other) {
    delete data;

    data = new double(*other.data);

    return *this;
}
```  

当执行 `a = a` 时，`this` 指向 `a`，`other` 也引用 `a`。  

那么释放 data 后，`other.data` 所指向的内存也已经被释放。  

接下来：
```
*other.data
```  

就会尝试访问已经释放的内存，产生未定义行为。  

因此，可以在函数开头增加判断：

```
if (this == &other) {
    return *this;
}
```  

这里比较的是两个对象的地址，用于判断源对象与目标对象是不是同一个对象。  


## 安全地实现拷贝赋值  

还需要考虑一个问题：我们应该先释放旧内存，还是先分配新内存？  

推荐在当前实现中采用**先分配新资源，再释放旧资源**的顺序。  

```
Number& operator=(const Number& other){
    if(this == &other){
        return *this;
    }
    
    double* newData = new double(*other.data);

    delete data;

    data = newData;

    return *this;
}
```  

**原因在于，动态内存分配可能失败并抛出异常。如果提前释放旧资源，而新的内存分配又失败，那么原本有效的对象可能被破坏。**    


```
#include <iostream>
#include <string>
#include <cmath>

class PriceBuffer{
private:
    std::string symbol;
    double* prices;
    int capacity;
    int size;

public:
    PriceBuffer(std::string s, int cap): symbol(s), capacity(0){
        if(cap > 0){
            prices = new double[cap]{};
            capacity = cap;
        }
        else prices = nullptr;
        size = 0;
    }
    ~PriceBuffer(){
        delete[] prices;
        std::cout << "Destruct " << symbol << " successfully!" << std::endl;
    }

    // 这里应该不需要判断prices是否为空指针，因为如果指针为空指针，那么一定有size=capacity=0
    bool addPrice(double price){
        if((price <= 0) || (!std::isfinite(price))) return false;
        if(size >= capacity) return false;
        if(prices == nullptr) return false;
        prices[size ++] = price;
        return true;
    }

    // 比如说修改第3个数，那么实际下标是2
    bool setPrice(int pos, double val){
        // if(pos > size) return false;
        if(pos < 1 || pos > size) return false;
        if((val <= 0) || (!std::isfinite(val))) return false;
        prices[pos - 1] = val;
        return true;
    }

    double getPrice(int pos){
        // if(pos > size) return 0;
        if(pos < 1 || pos > size) return 0.0;
        return prices[pos - 1];
    }

    // 拷贝构造函数，浅拷贝
    PriceBuffer(const PriceBuffer& other):
        symbol(other.symbol),
        prices(nullptr),
        capacity(other.capacity),
        size(other.size){
            if(capacity > 0){
                prices = new double[capacity]{};
                for(int i = 0; i < size; i ++){
                    prices[i] = other.prices[i];
                }
            }
        }


    // 拷贝赋值函数，深拷贝
    PriceBuffer& operator=(const PriceBuffer& other){
        /*
        问题1
        这里直接将新分配的地址赋值给了 prices，导致原来的地址丢失
        应当使用一个临时指针保存新地址 double* newPrices = nullptr
        然后通过这个临时指针分配内存、复制数据、最后释放旧数组，再将新地址交给Prices
        问题2
        没有考虑自赋值，会导致原来的数据丢失，并且会发生内存泄漏
        */
        if(this == &other) return *this;

        std::string newsymbol = other.symbol;
        double* newprice = nullptr;
        if(other.capacity > 0){
            newprice = new double[other.capacity]{};
        }
        int newcapacity = other.capacity;
        int newsize = other.size;
        for(int i = 0; i < other.size; i ++){
            newprice[i] = other.prices[i];
        }
        delete[] prices;
        prices = newprice;
        symbol.swap(newsymbol);
        capacity = newcapacity;
        size = newsize;

        return *this;

    }

    void printinfo(){
        std::cout << "symbol = " << symbol << std::endl;
        std::cout << "capacity = " << capacity << std::endl;
        std::cout << "size = " << size << std::endl;
        if(size == 0) std::cout << "no element" << std::endl;
        else{
            for(int i = 0; i < size; i ++) std::cout << prices[i] << " ";
            std::cout << std::endl;
        }
        std::cout << std::endl;
    }
};
int main(){

    // 测试1
    PriceBuffer a("aaa", 5);
    a.addPrice(100);
    a.addPrice(102);
    a.addPrice(105);
    // PriceBuffer b = a; //拷贝构造函数
    // b.setPrice(1, 200);
    // a.printinfo();
    // b.printinfo();

    // 测试2
    // PriceBuffer c("ccc", 2);
    // c.addPrice(50);
    // c.addPrice(60);
    // c = a;
    // c.printinfo();

    // c.setPrice(1, 1000);
    // c.printinfo();
    // a.printinfo();

    //测试3
    // a.printinfo();
    // a = a;
    // a.printinfo();
    return 0;
}
```  
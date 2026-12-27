## RAII 资源管理机制

### 1. 为什么需要 RAII？  

首先观察下面这段代码：
```
void analyze(bool step){
    double* prices = new double[3]{100, 101, 102};
    if(step){
        return ;
    }
    delete[] prices;
}
```

如果 `step` 为 `true`，函数就会提前结束，导致 `delete[] prices;` 无法执行，从而产生**内存泄漏**  

而在实际工程开发中，一个函数可能存在大量的条件分支、提前返回和异常。  

如果每次申请资源之后，都需要程序员手动考虑所有可能的释放路径，那么代码就会非常容易出现错误。  

RAII 正是为了解决这一类问题。    

### 2. 什么是 RAII？  

**RAII 的全程是 Resource Acquire Is Initialization，即 资源获取即初始化**  

它的核心思想是：  

**将资源的管理与对象的生命周期绑定起来，由对象负责资源的获取和释放。**    

![alt text](image-16.png)  

RAII 利用的是我们之前学习的对象生命周期机制。  

对于一个正常构造完成的局部对象，当程序正常离开其作用域，或者因异常进行栈展开时，其析构函数会自动执行。因此，我们可以将释放资源的操作放在析构函数中。  

### 3. 实现一个简单的 RAII 类  
```
class PriceBuffer{
Private:
    double* data_;
public:
    PriceBuffer(int n): data_(new double[n]{}) {}
    
    ~PriceBuffe(){
        delete[] data_;
    }

    PriceBuffer(const PriceBuffer&) = delete;

    PriceBuffer& operator=(const PriceBuffer&) = delete;

};
```  

使用这个类：  
```
void analyze(bool step){
    PriceBuffer buffer(3);

    if(step){
        return;
    }
}
```  

无论 `stop` 是 `true` 还是 `false`，正常退出函数时，`buffer` 的析构函数都会被调用，动态数组也会被释放  

这里禁止拷贝构造和拷贝赋值，避免多个对象共同持有同一块动态内存而导致重复释放  

### 4. 你早就使用过 RAII  

在算法竞赛中的 `std:: verctor`，本身就是一个能够自动管理资源的类。  

```
#include<vector>

void analyze(bool step){
    std::vector<double> prices{100, 101, 102};
    if(step){
        return;
    }
}
```  

从来不需要手动释放 `vector` 管理的内部存储空间  

原因正是 `vector` 将这些资源的管理绑定到了对象的生命周期上  

RAII 管理的也不仅仅是动态内存，还可以是：
- 文件资源 
- 网络连接
- 线程互斥锁
- 数据库连接 


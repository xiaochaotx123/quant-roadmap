## 三法则（Rule of Three）  

回顾我们目前学习过的三个函数：
```
~ PriceBuffer();

PriceBuffer(const PriceBuffer& other);

PriceBuffer& operator=(const PriceBuffer& other);
```  
分明是析构函数、拷贝构造函数、拷贝赋值运算符   

这三个函数之间存在密切的联系。  

![alt text](image-11.png)   

**三法则：如果一个类需要自定义析构函数、拷贝构造函数或拷贝赋值运算符中的一个，通常也需要考虑另外两个的定义。**  

为什么说“通常”，而不是“一定”？  

因为有些类不应该允许复制，可以通过 = delete 禁止拷贝；还有一些类不需要自己管理动态资源，可以依赖成员类型正确实现的拷贝和销毁行为。  

三法则是一条重要的 C++ 设计原则，并不是编译器强制要求的语法规则。  

## 内存错误检测  

之前错误代码虽然通过了编译，但运行时出现了：
```
free(): double free detected
```  

然而，并不是所有内存错误都会立即导致程序崩溃。  

为了帮助检查这类问题，我们可以使用 **AddressSanitizer（ASan**），即**地址错误检测工具**。  

你可以直接在 Ubuntu 中使用：  

```
g++ -std=c++17 -Wall -Wextra -g fsanitize=address,undefined -fno-omit-frame-pointer PriceBuffer.cpp -o PriceBuffer_check
```
然后运行 `./PriceBuffer_check`  

|参数|作用|
|-|-|
|`-g`|保留调试信息，方便定位错误|
|`-fsanitize=address`|检测数组越界、重复释放、释放后访问等内存问题|
|`-fsanitize=undefined`|检测部分未定义行为|
|`-fno-omit-frame-pointer`|有助于生成更清晰的调用栈信息|  

注意：这些检测工具只能检查实际执行过程中能够检测到的问题，不能保证程序绝对不存在缺陷。  

#### 1. `g`    

**Generate debugging information(生成调试信息)**  
#### 2. `fsanitize=address,undefined`  

这个参数可以拆分为：  

![alt text](image-12.png)  

#### 3. `-fno-omit-frame-pointer`    

这个参数虽然很长，但拆分之后其实很好理解。  

![alt text](image-13.png)  

什么是栈帧（Stack Frame）？  

假设程序的函数调用关系如下：
```
main()
    -> test()
        -> getPrice()
```  

函数调用时可能会在栈上建立各自的栈帧，用于保存局部变量、返回地址等信息。  

![alt text](image-14.png)  

这个参数的主要作用是有助于获得更清晰的函数调用栈信息。但它并不保证所有函数都一定保留栈帧指针。  
```
const int x = 10;

x = 20;  // 编译错误
```  

`const` 用于限制对象的修改。  

```
int a = 10;

const int* p = &a;
```  

这里的 `const int*` 表示：**p 是一个指针，不能通过 p 修改它所指向的 int 对象。**  

但是，指针本身可以改变指向。  

例如：  

```
int a = 10;
int b = 20;

const int* p = &a;

p = &b;  // 合法
```  

因为限制的是通过 `p` 修改对象，而不是限制 `p` 本身。  

### 理解 int* const  

```
#include <iostream>

int main()
{
    int x = 10;
    int y = 20;

    int* const p = &x;

    std::cout << *p << std::endl;

    return 0;
}
```  

这里：`int* const p = &x;` 表示 **p 本身是一个常量指针，它指向的地址不能再改变。**    

注意，这次限制的对象变成了指针本身。  


**可以修改 p 所指向的 int 对象。**  
```
int x = 10;

int* const p = &x;

*p = 30;
```  

这是合法的。  
因为 `p` 虽然不能改变指向，但是它指向的 `x` 并不是常量。  

```
int x = 10;
int y = 20;

int* const p = &x;

p = &y;  // 编译错误
```    
这是不合法的。  
因为 `p` 本身是常量指针，初始化之后不能再改变它保存的地址。  

同样：`p = nullptr;` 也不允许。    

|操作|`const int* p`|`int* const p`|
|-|-|-|  
|`*p = 30`|不允许|允许|
|`p = &y`|允许|不允许|
|`p = nullptr`|允许|不允许|
|`x = 30`|允许|允许|  

### const 与指针的第三种组合  

```
const int* const p;
```  

这次两个位置都有 `const`。  

`const int* const p;`  

- 第一个 `const`：**限制指针修改所指向的对象**  

- 第二个 `const`：**限制指针修改自身保存的内存地址**  


所以：**指针本身不能改变指向，并且不能通过这个指针修改所指向的对象。**  


|**声明**|**修改所指对象**|**改变指针指向**|
|-|-|-|
|`const int* p`|不允许|允许|
|`int* const p`|允许|不允许|
|`const int* const p`|不允许|不允许|  

注意：这里的限制都是针对通过该指针进行的操作。原对象是否能够修改，还取决于原对象自身是不是常量。  







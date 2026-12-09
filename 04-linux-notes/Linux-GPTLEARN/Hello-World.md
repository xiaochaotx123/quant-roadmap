#### 源代码（Source Code）：hello.cpp

就是自己编写的 C++ 代码，是给程序员阅读和编写的
```
# C++

#include <iostream>

int main(){
    std::cout << "Hello Quant!" << std::endl;
    return 0;
}
```  

#### 编译器（Compiler）：g++  

它负责将 C++ 源代码转换成计算机能够执行的程序  

可以理解为一个翻译工具：把程序员编写的代码转换成机器能够理解的指令  

#### 可执行文件（Executable File）：hello  

这是编译器生成的程序文件。操作系统可以加载它，让 CPU 执行其中的机器指令  

**计算机并不是直接执行 C++ 源代码，而是先通过编译器把它转换成可执行文件，再运行这个程序**
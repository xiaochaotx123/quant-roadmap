## 一、前置知识：C++ 文件资源管理  

需要包含头文件：  
```
#include<cstdio>
```  

### 1. 打开文件：`std::fopen()`  
```
std::File* file = std::fopen("test.txt", "w");  
```  

- `std::FILE*`：用于操作文件的指针
- `"w"`：写入模式，文件不存在则创建，存在则清空原有内容  
- 打开文件失败时，返回 nullptr  

### 2. 写入文件：`std::fputs()` 
```
std::fputs("Hello\n", file);
```  

将字符串写入指定文件，不会自动添加换行符  

如果返回 `EOF`，说明写入操作失败；否则此次写入操作成功

### 3. 关闭文件：`std::fclose()`    
```
std::fclose(file);
```  

关闭文件并释放相关资源。返回 `0` 表示成功，返回 `EOF` 表示失败  

可以发现，打开和关闭文件与申请和释放内存有相似之处   

|资源类型|获取资源|释放资源|
|-|-|-|
|动态数组|`new[]`|`delete[]`|
|文件资源|`std::fopen()`|`std::fclose()`|  

## 二、文件打开失败的处理    

这里我们需要认识一个简单的 C++ 异常处理方式。  

```
#include<iostream>
#include<cstdio>

int main(){

    try{
        throw std::runtime_error("An error occurred");
    }
    catch (const std::runtime_error& e){
        std::cout << e.what() << std::endl;
    }
}
```  
其中：
- `throw`：抛出异常
- `std::runtime_error`：表示运行时错误的异常类型
- `catch`：捕获并处理异常
- `e.what()`：获取异常的说明信息  

![alt text](image-17.png)  


```
#include<iostream>
#include<cstdio>
#include<stdexcept>

class FileGuard{
private:
    // 成员file
    std::FILE* file_;

public:
    // 成员FileGuard(const char* path)
    FileGuard(const char* path){
        file_ = std::fopen(path, "w");
        if(file_ == nullptr){
            throw std::runtime_error("An error occurred");
        }
    }
    // 成员bool write(const char* text)
    bool write(const char*text){
        if(file_ == nullptr || text == nullptr) return false;
        return std::fputs(text, file_) != EOF;
    }

    // 成员~FileGuard()
    ~FileGuard(){
        if(file_ != nullptr){
            if(std::fclose(file_) == 0) std::cout << "success close!" << std::endl;
            else std::cout << "error close!" << std::endl;
        }
    }

    // 拷贝构造函数和拷贝赋值函数禁止
    FileGuard(const FileGuard&) = delete;
    FileGuard& operator=(const FileGuard&) = delete;
};

void simulate(const char* path, bool stop){
    FileGuard a(path);
    if(a.write("Start\n")){
        std::cout << "success write Start" << std::endl;
    }
    else std::cout << "error write Start" << std::endl;

    if(stop == true){
        std::cout << "Stop!" << std::endl;
        return ;
    }

    if(a.write("Finish\n")){
        std::cout << "success write Finish" << std::endl;
    }
    else std::cout << "error write Finish" << std::endl;
}

int main(){

    // simulate("day9_raii_early.txt", true);
    // simulate("day9_raii_normal.txt", false);

    try{
        simulate("./day9_missing_dir/test.txt", false);
    }
    catch (const std::runtime_error& e){
        std::cout << "error!" << std::endl;
        std::cout << e.what() << std::endl;
    }
    return 0;
}
```  


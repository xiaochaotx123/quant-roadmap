### 绝对路径  

**绝对路径从文件系统的根目录 / 开始描述文件的位置。**    

例如：
```
/home/rover/quant-preparation/cpp-basics/hello.cpp
```  

**无论你当前处于哪个目录，都可以使用这个路径定位文件。**  

### 相对路径    

**相对路径以当前工作目录为起点。**  

假设你当前位于：
```
/home/rover/quant-preparation/  
```  

那么：
```
cpp-basics/hello.cpp
```

就可以定位到 `hello.cpp`  

### 三个特殊符号  

|符号|含义|
|-|-|
|`.`|当前目录|
|`..`|上一级目录|
|`~`|当前用户的主目录|  

例如：
```
cd ..
```  

进入上一级目录  

```
ls .
```  

查看当前目录的内容  

```
ls ..
```  

查看上一级目录的内容  

```
cd ~/quant-praparation/cpp-basics
```  

进入 C++ 学习目录  

### 1. 关于绝对路径  

**绝对路径是从文件系统的根目录 `/` 开始，而不是用户的主目录开始。**  

例如：  

```
/                       文件系统根目录
/home                   home目录
/home/rover             用户的主目录
/home/rover/quant-preparation
```  

因此：
```
cd /quant-preparation/cpp-basics
```
会失败，因为系统会从文件系统更目录 `/` 开始寻找 `quant-preparation` 目录。  

正确的绝对路径是：  
```
cd /home/rover/quant-preparation/cpp-basics
```  

而从 /home/rover 出发，可以使用相对路径：  
```
cd quant-preparation/cpp-basics
```  



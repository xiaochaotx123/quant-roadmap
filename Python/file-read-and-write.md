### open()函数  

Python 提供了一个 `open()` 函数，用于打开文件，并返回一个文件对象。  

```
f = open("hello.txt", "r", encoding = "utf-8")
```

|参数|含义|
|-|-|
|`"hello.txt"`|你要打开的文件名称|
|`"r"`|打开模式，表示读取|
|`"encoding = "utf-8"`|指定文本编码方式|
|`f`|接收返回的文件对象|    

`f` 并不是文件里面的内容，而是一个文件对象。可以通过它读取文件、写入文件等。

#### 文件打开模式  

|模式|英文|作用|
|-|-|-|
|`r`|read|读取文件|
|`w`|write|写入文件|
|`a`|append|追加文件|  


- `w`：如果文件不存在，就创建文件；如果文件已经存在，就清空原有内容再写入。  
- `a`：如果文件不存在，就创建文件；如果文件已经存在，就追加内容。  



```
f = open("hello.txt", "r", encoding="utf-8")

content = f.read()

print(content)

f.close()
```  

- `content = f.read()`：`read()` 会读取文件的所有内容，返回一个字符串。   

- `f.close()`：关闭文件对象，释放相关资源。如果程序执行过程中发生异常，导致没有执行到 `f.close()`，那么文件可能没有被正常关闭。  
所以还有更好的办法使用with open()  


### with open()语句  

Python 提供了上下文管理器，可以使用 `with` 语句管理文件资源。  

```
with open("hello.txt", "r", encoding="utf-8") as f:
    content = f.read()
    print(content)
```  

- 不需要手动调用 `f.close()`。    
- 进入 `with` 代码块时，文件被打开。  
- 离开 `with` 代码块时，文件会自动关闭，包括代码块因异常退出的情况。  

### write() 写入文件  

```
with open("output.txt", "w", encoding="utf-8") as f:
    f.write("Hello Python!\n")
    f.write("Hello Quant!\n")
```  

运行后，会创建一个 output.txt 文件，内容为： 
```
Hello Python!
Hello Quant!
```  

- `write()` 方法只能传入字符串参数。

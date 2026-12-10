### 什么是 CSV ？
CSV 的全称是 Comma-Separated Values，即逗号分隔值。  

CSV 本质上是一种用于存储表格数据的文本格式。  

### Python 中的 csv 模块 
```
import csv  
```
`csv` 是 Python 自带的标准库模块，不需要额外安装。  

```
csv.DicReader()
```  
它能够将 CSV 中的每条记录读取为一个字典，并且使用表头作为字典的键。  

```
import csv

with open(stock.csv", "r", encoding="utf-8", newline="") as f:
    reader = csv.DicReader(f)

    for row in reader:
        print(row)
```    

- `reader` 是一个可以逐条迭代读取 CSV 记录的对象。  
- `newline=""` 让 CSV 模块自行处理换行符，这是操作 CSV 文件时的推荐写法。  
- `DictReader` 默认读取出来的字段值是字符串。  


```
import csv

total_data_cnt = 0
ave_close = 0.0
max_close = -1.0
total_volume = 0
with open("stock.csv", "r", encoding="utf-8", newline="") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row)
        total_data_cnt += 1
        ave_close += float(row["close"])
        max_close = max(max_close, float(row["close"]))
        total_volume += int(row["volume"])

ave_close /= total_data_cnt
print(f"数据记录的总数量：{total_data_cnt}")
print(f"平均收盘价：{round(ave_close, 3)}")
print(f"最高收盘价：{round(max_close, 3)}")
print(f"总成交量：{total_volume}")

with open("result.txt", "w", encoding="utf-8") as f:
    f.write(f"数据记录的总数量：{total_data_cnt}\n")
    f.write(f"平均收盘价：{round(ave_close, 3)}\n")
    f.write(f"最高收盘价：{round(max_close, 3)}\n")
    f.write(f"总成交量：{total_volume}\n")
```  
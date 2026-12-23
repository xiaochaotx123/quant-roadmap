**因子（Factor）可以理解为根据已有信息构建的、用于研究股票未来收益或风险的量化指标。**   

例如：
|因子|衡量的特征|
|-|-|
|动量因子|过去一段时间的价格表现|
|波动率因子|价格或收益率的波动程度|
|市值因子|公司的市值规模|
|价值因子|公司的估值特征|   

```
import pandas as pd

# 1.创建 DataFrame，以股票代码作为行索引，三个价格字段分别命名为 past_close、current_close、future_close。
df = pd.DataFrame(
    {
        "past_close": [100, 50, 100, 50, 50, 80],
        "current_close": [110, 65, 90, 60, 48, 84],
        "future_close": [108.90, 62.40, 81.00, 58.80, 44.16, 80.64]
    },
    index=["A", "B", "C", "D", "E", "F"]
)

# 2.计算每只股票的20日动量因子，新增 momentum 列。
df["momentum"] = df["current_close"] / df["past_close"] - 1

# 3.计算每只股票的未来5日收益率，新增 future_return 列。
df["future_return"] = df["future_close"] / df["current_close"] - 1

# 4.根据动量因子从高到低，将六只股票平均分为高、中、低三组，每组两只。
# 很好，你考虑到我还没有学sort这个知识点
# print(df["momentum"])
# 输出
# A    0.10
# B    0.30
# C   -0.10
# D    0.20
# E   -0.04
# F    0.05
# Name: momentum, dtype: float64
# 所以高因子组为BD，中因子组为AF，低因子组为CE

# 5.计算三个组的等权平均未来收益率，并计算高低组收益差。
high_returns = df.loc[["B", "D"], "future_return"].mean()
middle_returns = df.loc[["A", "F"], "future_return"].mean()
low_returns = df.loc[["C", "E"], "future_return"].mean()

print(f"high_returns = {high_returns}")
print(f"middle_returns = {middle_returns}")
print(f"low_returns = {low_returns}")
print(f"diff_high_low_returns = {high_returns - low_returns}")
```  


## Pandas 自动排序与因子分层

### sort_values()  

`sort_values()` 是 Pandas 中按照数据值进行排序的方法。  

基本语法：  

```
sorted_df = df.sort_values(
    by="momentum",
    ascending=false
)
```  
参数解释：
- `by`：制定依据哪一列进行排序
- `ascending=True`：升序，从小到大
- `ascending=False`：降序，从大到小  

最重要的是：**DataFrame 排序时移动的是整行数据，而不是仅仅移动某一列的值。**  

另外，sort_values() 默认返回排序后的新 DataFrame，不直接改变原来的 DataFrame。所以我们使用 sorted_df 保存排序结果。


## 使用 iloc 自动分组  

`iloc` 按照整数位置访问数据，之前已经学习过。现在将它和切片结合起来。  

例如：
```
sorted_df.iloc[0:2]
```  
表示取排序后的第0、1行，不包含第2行。  

![alt text](image-3.png)  

这样，我们就不再需要知道每组的具体股票代码了。  

### 进一步思考：如何适应不同股票数量？  

如果有9只股票，每组应该有3只；如果有3000只股票，每组应该有1000只。  

可以使用：
```
group_size = len(df) // 3
```    

其中 `len(df) `会返回 DataFrame 的行数。    

```
import pandas as pd
import numpy as np

def analyze_factor(data):
    df = data.copy()

    if ((len(df) % 3) != 0) or (len(df) < 3):
        raise ValueError("数据长度错误！")

    df["momentum"] = df["current_close"] / df["past_close"] - 1
    df["future_returns"] = df["future_close"] / df["current_close"] - 1

    sorted_df = df.sort_values(
        by="momentum",
        ascending=False
    )

    group_size = len(sorted_df) // 3
    high_group = sorted_df.iloc[0:group_size]
    middle_group = sorted_df.iloc[group_size:2*group_size]
    low_group = sorted_df.iloc[2*group_size:3*group_size]

    high_returns = high_group["future_returns"].mean()
    middle_returns = middle_group["future_returns"].mean()
    low_returns = low_group["future_returns"].mean()

    info = {
        "high_group_stocks": high_group.index,
        "high_returns": high_returns,
        "middle_group_stocks": middle_group.index,
        "middle_returns": middle_returns,
        "low_group_stocks": low_group.index,
        "low_returns": low_returns,
        "diff_high_low_returns": (high_returns - low_returns)
    }
    return info


def tryexc(data):
    try:
        data_info = analyze_factor(data)
        return data_info
    except ValueError as e:
        print(f"错误！{e}")
        return {}


df1 = pd.DataFrame(
    {
        "past_close": [100, 50, 100, 50, 50, 80],
        "current_close": [110, 65, 90, 60, 48, 84],
        "future_close": [108.90, 62.40, 81.00, 58.80, 44.16, 80.64]
    },
    index=["A", "B", "C", "D", "E", "F"]
)
df2 = pd.DataFrame(
    {
        "past_close": [100, 50, 40, 80, 100, 60, 50, 100, 40],
        "current_close": [112, 47, 50, 84, 88, 60, 59, 92, 44],
        "future_close": [
            114.24, 45.12, 49.5, 88.2, 92.4,
            57, 61.95, 89.24, 44.88
        ]
    },
    index=["A", "B", "C", "D", "E", "F", "G", "H", "I"]
)
df3 = pd.DataFrame(
    {
        "past_close": [100, 50, 40, 80, 100, 60, 50, 100],
        "current_close": [112, 47, 50, 84, 88, 60, 59, 92],
        "future_close": [
            114.24, 45.12, 49.5, 88.2, 92.4,
            57, 61.95, 89.24
        ]
    },
    index=["A", "B", "C", "D", "E", "F", "G", "H"]
)

info1 = tryexc(df1)
if len(info1):
    for idx in info1:
        print(info1[idx])

info2 = tryexc(df2)
if len(info2):
    for idx in info2:
        print(info2[idx])

info3 = tryexc(df3)
if len(info3):
    for idx in info3:
        print(info3[idx])

info4 = tryexc(df1.iloc[:0])
if len(info4):
    for idx in info4:
        print(info4[idx])

info5 = tryexc(df1.iloc[:3])
if len(info5):
    for idx in info5:
        print(info5[idx])

# 思考题：
high_low_returns = [info1["diff_high_low_returns"], info2["diff_high_low_returns"], -0.10]

# 1.高低组收益差的算术平均值。
print(sum(high_low_returns) / len(high_low_returns))

# 2.高低组收益差大于0的截面占比。
# 我发现Python中不能对列表直接使用high_low_returns>0
# 所以我打算将high_low_returns转换成nparray
nparray_high_low_returns = np.array(high_low_returns)
print(np.sum(nparray_high_low_returns > 0) / len(nparray_high_low_returns))
```
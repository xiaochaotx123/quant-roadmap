### 1. 检查字段是否存在  

```
"close" in data.columns
```  

判断 DataFrame 是否存在 `close` 列  

如果缺少任何必要字段，要求抛出 `ValueError`  

### 2. 检查重复键  

之前已经学习过：

```
df.duplicated(subset=["data", "symbol"], keep=False) 
```  

在此基础上，布尔 Series 的 `.any()` 可以判断是否存在一个 `True`  


```
import pandas as pd

def clean_market_data(data):

    report = {}
    report["original_rows"] = len(data)
    before = len(data)

    # 检查必要字段
    for col in ["date", "symbol", "close", "volume", "note"]:
        if col not in data.columns:
            raise ValueError(f"Missing necessary field: {col}")

    # 复制原始数据并删除完全重复的记录
    cleaned_df = data.copy()
    cleaned_df = cleaned_df.drop_duplicates()

    report["duplicate_removed"] = before - len(cleaned_df)
    before = len(cleaned_df)
    print(cleaned_df)

    # 转换数值类型
    cleaned_df["close"] = pd.to_numeric(cleaned_df["close"], errors="coerce")
    cleaned_df["volume"] = pd.to_numeric(cleaned_df["volume"], errors="coerce")

    # 处理缺失值
    cleaned_df = cleaned_df.dropna(subset=["date", "symbol", "close", "volume"])
    cleaned_df["note"] = cleaned_df["note"].fillna("unknown")

    report["missing_removed"] = before - len(cleaned_df)
    before = len(cleaned_df)
    print(cleaned_df)

    # 筛选合法价格及成交量
    cleaned_df = cleaned_df[(cleaned_df["close"] > 0) & (cleaned_df["volume"] >= 0)]

    report["invalid_removed"] = before - len(cleaned_df)
    before = len(cleaned_df)
    print(cleaned_df)


    # 检查剩余行情是否存在重复键
    duplicated_sum = cleaned_df.duplicated(subset=["date", "symbol"], keep=False).sum()
    print(duplicated_sum)
    if duplicated_sum > 0:
        raise ValueError("Duplicate market keys!")

    report["final_rows"] = len(cleaned_df)
    # 返回清洗结果与统计报告
    return cleaned_df, report

# cleaned_df是清洗后的DataFrame
# report是记录清洗情况的字典

raw_market = pd.DataFrame({
    "date": [
        "2026-12-24", "2026-12-25", "2026-12-25",
        "2026-12-24", "2026-12-25", "2026-12-25",
        "2026-12-25", "2026-12-25", "2026-12-25",
        "2026-12-25"
    ],
    "symbol": [
        "AAA", "AAA", "AAA", "BBB", "BBB",
        "CCC", "DDD", "EEE", "FFF", None
    ],
    "close": [
        "10", "11", "11", "20", "bad",
        "30", "-1", "21", "40", "15"
    ],
    "volume": [
        "1000", "1100", "1100", "800", "900",
        None, "300", "0", "bad", "500"
    ],
    "note": [
        "ok", None, None, None, "ok",
        "ok", "ok", None, "ok", "ok"
    ]
})


def try_exc(data):
    try:

        result, report = clean_market_data(data)
        print(result)
        print(report)
    except ValueError as e:
        print(e)


# 测试B： 验证缺少 volume 列时，函数能够抛出异常。
test_b = pd.DataFrame(
    {
        "date": ["2026-12-27", "2026-12-28"],
        "symbol": ["AAA", "BBB"],
        "close": [12.3, 23.5],
        "note": ["ok", None],
    }
)
try_exc(test_b)

# 测试C： 验证存在同一日期、同一股票但收盘价不同的记录时，函数能够抛出异常。
conflict_df = pd.DataFrame({
    "date": ["2026-12-25", "2026-12-25"],
    "symbol": ["AAA", "AAA"],
    "close": [10, 12],
    "volume": [1000, 1000],
    "note": ["ok", "ok"]
})

try_exc(conflict_df)


# 原始数据保护： 输出 raw_market，确认其内容没有被修改。
try_exc(raw_market)
print(raw_market)
```
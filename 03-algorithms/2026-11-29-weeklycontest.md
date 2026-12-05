## 4125. 找出镜像例外

```
# C++

class Solution {
public:
    int findMirrorException(vector<int>& nums) {
        vector<bool> vis(110);
        for(int num : nums) vis[num] = true;

        for(int num : nums){
            int x = 0, numx = num;
            while(num){
                x = x * 10 + (num % 10);
                num /= 10;
            }

            if(!vis[x]) return numx;
        }

        return -1;
    }
};
```  

先将 列表nums 转换为 集合num_set，然后对于每个数字num，计算其镜像数rnum，如果rnum不在num_set中，则返回num。
```
# Python

class Solution:
    def findMirrorException(self, nums: list[int]) -> int:
       
        num_set = set(nums)
        
        for num in nums:
            rnum = int(str(num)[::-1])
            if rnum not in num_set:
                return num

        return -1
```  

也可以像 C++ 那样计算每个数字的镜像数，然后判断是否在 nums 中  

```
# Python

class Solution:
    def findMirrorException(self, nums: list[int]) -> int:
        for num in nums:
            x, numx = 0, num
            while numx > 0:
                x = x * 10 + (numx % 10)

                numx //= 10

            if x not in nums:
                return num

        return -1
```  


## 4126. 统计有效的 K 距离字符串数目

```
# C++

const int mod = 1000000000 + 7;

class Solution {
public:
    int countValidStrings(int n, int k) {
        vector<bool> vis(n, false);
        long long ans = 1;
        for(int i = 0; i < n; i ++){
            if(vis[i]) continue;
            vis[i] = true;
            ans = (ans * 26) % mod;
            for(int j = i + k; j < n; j += k){
                vis[j] = true;
                ans = (ans * 25) % mod;
            }
        }
        return ans;
    }
};
```  

```
# Python

mod = 1000000000 + 7

class Solution:
    def countValidStrings(self, n: int, k: int) -> int:
        vis = [False] * n  
        ans = 1

        for i in range(n):
            if vis[i]:
                continue
            vis[i] = True
            ans = (ans * 26) % mod

            for j in range(i + k, n, k):
                if(vis[j]):
                    break
                ans = (ans * 25) % mod
                vis[j] = True

        return ans
```  

**但是看了题解有一种非常巧妙的思路**：区间[0, k - 1] 上 26 种随便填，后面 [k, n - 1] 上只能填 25 种，所以就是 `pow(26, k, mod) * pow(25, n - k, mod) % mod`    

```
# Python

class Solution:
    def countValidStrings(self, n: int, k: int) -> int:
        mod = 1000000000 + 7
        return (pow(26, k, mod) * pow(25, n - k, mod)) % mod
```  

## 4127. 最大广告牌收益  

因为数字广告牌会影响**前后**的距离（要求 `2 * gap`），我们需要维护 **3 种状态**：  

- `dp0[i]`：以城市 `i` 结尾建普通广告牌，且**尚未使用**数字广告牌的收益。  

- `dp1[i]`：以城市 `i` 结尾建普通广告牌，且**已经使用过**数字广告牌的收益。  

- `dp2[i]`：以城市 `i` 结尾建**数字广告牌**的收益。  

同时维护这三个状态的**前缀最大值数组：`pre0[], pre1[], pre2[]`**  

**状态转移：**  

1. `dp0[i]`：前一个广告牌必须是普通广告牌，距离 >= gap。  
    `dp0[i] = pre0[idx1] + revenue[i]`  

2. `dp2[i]`：前一个广告牌必须是普通广告牌，距离 >= 2×gap。  
    `dp2[i] = pre2[idx2] + boost × revenue[i]`  

3. `dp1[i]`：前一个广告牌可能是普通广告牌，也有可能是数字广告牌。如果是普通广告牌，需要满足距离 >= gap；如果是数字广告牌，需要满足距离 >= 2×gap。    
    `dp1[i] = max(dp1[idx1], dp2[idx2]) + revenue[i]`

```
# C++

class Solution {
public:
    long long maxRevenue(vector<int>& positions, vector<int>& revenue, int gap, int boost) {
        int n = int(positions.size());
        vector<long long> f0(n), f1(n), f2(n), pre0(n), pre1(n), pre2(n);

        for(int i = 0; i < n; i ++){
            int idx0 = upper_bound(positions.begin(), positions.begin() + i, positions[i] - gap) - positions.begin() - 1;
            int idx2 = upper_bound(positions.begin(), positions.begin() + i, positions[i] - 2 * gap) - positions.begin() - 1;

            if(idx0 >= 0) f0[i] = pre0[idx0] + revenue[i];
            else f0[i] = revenue[i];
            if(idx2 >= 0) f2[i] = pre0[idx2] + (long long)boost * revenue[i];
            else f2[i] = (long long)boost * revenue[i];

            long long sum1 = 0, sum2 = 0;
            if(idx0 >= 0) sum1 = pre1[idx0];
            if(idx2 >= 0) sum2 = pre2[idx2];

            f1[i] = max(sum1, sum2) + revenue[i];

            pre0[i] = max((i > 0 ? pre0[i - 1] : 0), f0[i]);
            pre1[i] = max((i > 0 ? pre1[i - 1] : 0), f1[i]);
            pre2[i] = max((i > 0 ? pre2[i - 1] : 0), f2[i]);
        }

        return max({pre0[n - 1], pre1[n - 1], pre2[n - 1]});
    }
}; 
```  

```
# Python

class Solution:
    def maxRevenue(self, positions: list[int], revenue: list[int], gap: int, boost: int) -> int:
        n = len(positions)

        pre0 = [0] * n
        pre1 = [0] * n
        pre2 = [0] * n

        for i in range(n):
            idx0 = bisect.bisect_right(positions, positions[i] - gap, 0, i) - 1
            idx2 = bisect.bisect_right(positions, positions[i] - 2 * gap, 0, i) - 1

            f0 = (pre0[idx0] if idx0 >= 0 else 0) + revenue[i]
            f2 = (pre0[idx2] if idx2 >= 0 else 0) + boost * revenue[i]

            sum1 = pre1[idx0] if idx0 >= 0 else 0
            sum2 = pre2[idx2] if idx2 >= 0 else 0
            f1 = max(sum1, sum2) + revenue[i]

            pre0[i] = max((pre0[i - 1] if i >= 1 else 0), f0)
            pre1[i] = max((pre1[i - 1] if i >= 1 else 0), f1)
            pre2[i] = max((pre2[i - 1] if i >= 1 else 0), f2)

        return max({pre0[n - 1], pre1[n - 1], pre2[n - 1]})
```


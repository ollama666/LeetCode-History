## 1. 普通数组的使用

数组题的核心在于：**顺序、连续性、位置与值之间的关系**。很多经典问题，都是围绕这三点展开的。

### 1.1 数组的几个重要性质

1. **顺序性**：数组中的元素是有先后顺序的，很多问题依赖“从左到右 / 从右到左”的遍历顺序。
    
2. **连续性**：子数组（subarray）必须是连续的，这是与子序列（subsequence）最本质的区别。
    
3. **下标可计算**：数组支持 O(1) 访问，这使得“值 ↔ 下标”的映射成为可能。
    
4. **长度固定**：长度 n 决定了很多问题的取值范围（例如只需要关心 [1, n]）。
    

---

### 1.2 常见题目中的关键信号

在读题时，如果你看到下面这些关键词，往往可以快速联想到对应的解法方向：

- **连续 / 子数组** → 前缀和、滑动窗口
    
- **最大 / 最小 / 最优** → 动态规划、前缀极值
    
- **区间 / 重叠** → 排序 + 合并
    
- **不能使用额外空间 / 原地** → 置换、原地哈希
    
- **不允许除法 / 存在 0** → 前后缀分解
    

---

### 1.3 常见的几种用法

- 前缀和（一维 / 双向）
    
- 滑动窗口（固定 / 可变）
    
- 排序后线性扫描
    
- 原地置换（值映射到下标）
    
## 2.例题讲解
### 2.1[最大子数组和](https://leetcode.cn/problems/maximum-subarray/)
>[!quote]+ 最大子数组和
>给你一个整数数组 `nums` ，请你找出一个具有最大和的连续子数组（子数组最少包含一个元素），返回其最大和。
**子数组**是数组中的一个连续部分。
#### 题目中的关键地方
字数组是连续的，但是因为有负数的出现，所以我们并不能用滑动窗口的方法
#### 方法讲解
这里看到子数组，我们可以想到用前缀和的方法进行一个计算，然后再算子数组的大小，同时，我们可以知道最大的子数组，可以由前缀和最大的子数组减去前缀和最小的子数组得到。
代码如下：
```c++
class Solution {

public:

    int maxSubArray(vector<int>& nums) {

        int n = nums.size();

        int ans = INT_MIN;

        int Min = 0;

        int prefix = 0;

        for(int &i : nums) {

            prefix += i;

            ans = max(ans , prefix - Min);

            Min = min(Min , prefix);

        }

        return ans;

    }

};
```
### 2.2[合并区间](https://leetcode.cn/problems/merge-intervals/)
>[!quote]+ 合并区间
>以数组 `intervals` 表示若干个区间的集合，其中单个区间为 `intervals[i] = [starti, endi]` 。请你合并所有重叠的区间，并返回 _一个不重叠的区间数组，该数组需恰好覆盖输入中的所有区间_ 。
#### 方法讲解
我们发现如果想要进行一个区间的重叠，顺序就是很关键的，因此我们先通过排序，将区间的左边按从小到大排列。同时，我们发现当右边界在前一个区间中时，两个区间即可重叠，因此，我们的代码就可以很好的写出。
代码如下：
```c++
class Solution {

public:

    vector<vector<int>> merge(vector<vector<int>>& intervals) {

        int n = intervals.size();

        sort(intervals.begin() , intervals.end());

        vector<vector<int>> res;

        vector<int> temp;

        temp = intervals[0];

        for(int i = 0; i < n; ++i) {

            if(intervals[i][0] >= temp[0] && intervals[i][0] <= temp[1]) {

                temp = {temp[0] , max(intervals[i][1] , temp[1])};

            }else {

                res.push_back(temp);

                temp = intervals[i];

            }

        }

        res.push_back(temp);

        return res;

    }

};
```
### 2.3[轮转数组](https://leetcode.cn/problems/rotate-array/)
>[!quote]+ 轮转数组
>定一个整数数组 `nums`，将数组中的元素向右轮转 `k` 个位置，其中 `k` 是非负数。
#### 方法讲解
这道题不难，可以很明显的观察出，轮转的时候将k相对nums.size()进行一个取余，然后这就是要将数组后移的位数。
代码如下：
```c++
class Solution {

public:

    void rotate(vector<int>& nums, int k) {

        int n = nums.size();

        k %= n;

        if (k == 0) return;

  

        vector<int> vec(nums.end() - k, nums.end());

  

        for (int i = n - 1; i >= k; --i) {

            nums[i] = nums[i - k];

        }

  

        for (int i = 0; i < k; ++i) {

            nums[i] = vec[i];

        }

    }

};
```
### 2.4[除了自身以外数组的乘积](https://leetcode.cn/problems/product-of-array-except-self/)
>[!quote]+ 除了自身以外数组的乘积
>给你一个整数数组 `nums`，返回 数组 `answer` ，其中 `answer[i]` 等于 `nums` 中除了 `nums[i]` 之外其余各元素的乘积 。
题目数据 **保证** 数组 `nums`之中任意元素的全部前缀元素和后缀的乘积都在  **32 位** 整数范围内。
请 **不要使用除法**且在 `O(n)` 时间复杂度内完成此题。
#### 题目中的关键地方
整数的数组，不能使用除法，因为可能是0，通过问题我们可以很自然地想到可以用两次方向相反的前缀和来相乘得到答案。
#### 方法讲解
第一种方法就是通过两个方向得到的前缀和进行一个相乘，即可得到答案。
代码如下：
```c++
class Solution {

public:

    vector<int> productExceptSelf(vector<int>& nums) {

        int n = nums.size();

        vector<int> prefix(n,0);

        vector<int> prelas(n,0);

        prefix[0] = 1;

        prelas[0] = 1;

        for(int i = 1; i < n; ++i) {

            prefix[i] = nums[i-1] * prefix[i-1];

        }

        for(int i = 1; i < n; ++i) {

            prelas[i] = nums[n-i] * prelas[i-1];

        }

        vector<int> answer(n,0);

        for(int i = 0; i < n; ++i) {

            answer[i] = prefix[i] * prelas[n-i-1];

        }

        return answer;

    }

};
```
第二种方法是在第一种方法的基础上进行的一个优化。我们可以在第一次遍历的时候就将一个方向的前缀和算出来，然后再用一个变量来作为反方向的前缀和
代码如下：
```c++
class Solution {

public:

    vector<int> productExceptSelf(vector<int>& nums) {

        int n = nums.size();

        vector<int> answer(n,1);

        answer[0] = 1;

        for(int i = 1; i < n; ++i) {

            answer[i] = nums[i-1] * answer[i-1];

        }

  

        int right = 1;

        for(int i = n-1 ; i >= 0 ; --i) {

            answer[i] = right * answer[i];

            right *= nums[i];

        }

        return answer;

    }

};
```
### 2.5[缺失的第一个正数](https://leetcode.cn/problems/first-missing-positive/)
>[!quote]+ 缺失的第一个正数
>给你一个未排序的整数数组 `nums` ，请你找出其中没有出现的最小的正整数。
请你实现时间复杂度为 `O(n)` 并且只使用常数级别额外空间的解决方案。
#### 题目中的关键地方
整数数组，寻找最小整数，未排序。
#### 方法讲解
这里先看一下我的第一想法：通过遍历寻找最小值和最大值，然后再通过多重的if判断，再得到最后的结果，仅供参考，因为我再看一遍，我也忘了。。。
代码如下：
```c++
class Solution {

public:

    int firstMissingPositive(vector<int>& nums) {

        int n = nums.size();

        int max = 1,min = INT_MAX;

        bool IsExist = false;

        unordered_map<int,int> mp;

        for(int i = 0; i < n; ++i) {

            if(nums[i] > max) {

                max = nums[i];

            }

            if(nums[i] < min && nums[i] >= 1) {

                min = nums[i];

            }

            mp[nums[i]] = i;

        }

        int result = 1;

        if(min > 1) {

            result = 1;

        }else if(min == max){

            result = max + 1;

        }else if(max > min && min == 1){

            for(int i = min; i < max; ++i) {

                if(mp.find(i) == mp.end()) {

                    result = i;

                    IsExist = true;

                    break;

                }

            }

            if(!IsExist) {

                result = max + 1;

            }

        }

        return result;

    }

};
```
### 第二种方法：置换（原地哈希）

我们可以发现，缺失的第一个正数只可能出现在以下三种情况中：

1. `1` 不存在；
    
2. 数组中 `[1, n]` 范围内出现断档；
    
3. `[1, n]` 全部存在，此时答案为 `nums.size() + 1`。
    

因此，**真正会影响答案的数，只可能是 `1` 到 `n` 之间的正整数**。  
小于等于 `0` 的数以及大于 `n` 的数，都不可能成为“第一个缺失的正数”，也不会影响最终判断。

---

基于这一点，我们可以将数组中的值与下标进行一一对应：  
若某个数为 `x`，且 `1 ≤ x ≤ n`，那么它唯一合法的位置就是下标 `x - 1`。

算法的核心思想是：  
**只要当前这个值是合法的，就必须把它送到它对应的位置上。**

对应的判断条件为：

`while(nums[i] > 0 && nums[i] <= n && nums[nums[i] - 1] != nums[i])`

其中：

- `nums[i] > 0 && nums[i] <= n`  
    用来筛选**真正有资格参与答案构成的数字**，确保当前值存在一个合法且有意义的位置；
    
- `nums[nums[i] - 1] != nums[i]`  
    用来避免重复交换和死循环，保证交换是“有效的”。
    

之所以使用 `while` 而不是 `if`，是因为一次交换之后，当前位置得到的新值**可能仍然是一个合法的正整数**，也需要被继续送到它对应的位置上。  
通过 `while`，可以保证：**在当前位置停留时，所有“该走的数”都会被送走。**

---

最后，通过一次线性遍历数组，只要发现某个位置 `i` 上的值不等于 `i + 1`，那么 `i + 1` 就是缺失的第一个正数；  
如果所有位置都匹配，则答案为 `n + 1`。
代码如下：
```c++
class Solution {

public:

    int firstMissingPositive(vector<int>& nums) {

        int n = nums.size();

        for(int i = 0; i < n; ++i) {

            while(nums[i] > 0 && nums[i] <= n && nums[nums[i] - 1] != nums[i]) {

                swap(nums[i] , nums[nums[i] - 1]);

            }

        }

        for(int i = 0 ; i < n; ++i) {

            if(nums[i] != i + 1) return i+1;

        }

        return n+1;

    }

};
```
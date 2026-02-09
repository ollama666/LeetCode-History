## 1.字串的使用
这个分组里面，对于模型的建构，我其实还是不够太理解，所以就直接开始例题的讲解吧。
## 2.例题讲解
### 2.1[和为 K 的子数组](https://leetcode.cn/problems/subarray-sum-equals-k/)
>[!quote]+ 和为K的子数组
>给你一个整数数组 `nums` 和一个整数 `k` ，请你统计并返回 _该数组中和为 `k` 的子数组的个数_ 。
子数组是数组中元素的连续非空序列。
#### 题目中的关键地方
题目中先是我们要返回的是一个子数组，我们要统计和为子数组的个数。我们在做的时候，可能会去想到能否去用滑动窗口来做，答案是不可以的，我们发现这里的是一个整数数组，其实是包含负数的（负数的出现会使我们无法判断窗口应该是如何变化，是要扩张还是收缩），因此我们不能用滑动窗口来做。
#### 方法讲解
方法上面，还是先说暴力的思想，我们发现如果按照暴力的思路来讲，也就是每遍历一个数，就将它可能的所有子数组的和进行一个计算，然后进行匹配，我们的时间复杂度就会到达惊人的O(n^3)，很明显是不能通过所有的测试用例的。
那如何改进你呢？我们就想到了第二个方法：枚举法。我们发现当我们知道[i,j]子数组和的大小的时候，我们就能通过O(1)的时间得到[i,j+1]的子数组的大小,在代码中，我们通过sum的累加来实现数组和的大小的计算的。
代码如下：
```c++
class Solution {

public:

    int subarraySum(vector<int>& nums, int k) {

        int n = nums.size();

        int ans = 0;

  

        // 枚举右端点 i

        for (int i = 0; i < n; ++i) {

            int sum = 0;

            // 从 i 向左枚举左端点 j

            for (int j = i; j >= 0; --j) {

                sum += nums[j];          // O(1) 更新区间 [j..i] 的和

                if (sum == k) ans++;

            }

        }

        return ans;

    }

};

```
现在说是方法三：前缀和。
为了解决区间和中存在负数、无法使用滑动窗口的问题，我们引入**前缀和**的思想。
定义前缀和 `prefix[i]` 表示数组前 `i` 个元素的和，即：
`prefix[i] = nums[0] + nums[1] + ... + nums[i]`
这样，任意子数组 `[j..i]` 的元素和都可以表示为两个前缀和之差：
`sum(j, i) = prefix[i] - prefix[j - 1]`
因此，问题“是否存在一个子数组和为 `k`”，可以转化为：
`prefix[i] - prefix[j - 1] = k ⇒ prefix[j - 1] = prefix[i] - k`
也就是说，在遍历到位置 `i` 时，如果之前出现过前缀和等于 `prefix[i] - k`，那么就存在以 `i` 结尾、和为 `k` 的子数组。

---

#### 哈希表的作用

我们使用哈希表 `mp` 来记录**每一种前缀和出现的次数**：

- key：前缀和的值
    
- value：该前缀和出现的次数
    

在遍历数组的过程中：

1. 逐步累加当前前缀和 `prefix`
    
2. 查询哈希表中是否存在 `prefix - k`
    
3. 若存在，则说明以当前下标为结尾的合法子数组个数可以增加 `mp[prefix - k]`
    
4. 将当前 `prefix` 记录到哈希表中
    

为了处理从下标 `0` 开始的子数组，我们初始化：

`mp[0] = 1`

表示“前缀和为 0 在遍历开始前出现过一次”。
代码如下：
```c++
class Solution {

public:

    int subarraySum(vector<int>& nums, int k) {

        int n = nums.size();

        unordered_map<int,int> mp;

        int prefix = 0;

        int num = 0;

        mp[0] = 1;

        for(int i = 0; i < n; ++i) {

            prefix += nums[i];

            if(mp.count(prefix - k)){

                num+=mp[prefix-k];

            }

            mp[prefix]++;

        }

        return num;

    }

};
```
### 2.2[滑动窗口最大值](https://leetcode.cn/problems/sliding-window-maximum/)
>[!quote]+ 滑动窗口最大值
>给你一个整数数组 `nums`，有一个大小为 `k` 的滑动窗口从数组的最左侧移动到数组的最右侧。你只可以看到在滑动窗口内的 `k` 个数字。滑动窗口每次只向右移动一位。
返回 _滑动窗口中的最大值_ 。
#### 题目中的关键地方
滑动窗口的大小是固定的，每次移动要保留的是最大值。
#### 方法讲解
我们还是先说明最简单的暴力的思想，然后再进行优化。
暴力的思想，每当滑动窗口向右移动一位，就重新遍历窗口内的 `k` 个元素，找到其中的最大值并加入结果数组。这种方法在每一次窗口移动时都需要 `O(k)` 的时间，总时间复杂度为 `O(nk)`，在 `k` 较大时显然会超时。
我们可以想到如果每次都进行一个判断，超时是必然的，我们发现许多的比较操作其实是没有必要发生的，比如说[1  3  -1] -3到 1 [3  -1  -3]这一步，新进入窗口的元素是 `-3`，原本窗口中的最大值 `3` 仍然存在于新窗口中。进一步观察可以发现：
- 一个元素如果在它右侧出现了一个比它更大的元素  
    那么在后续窗口中，它就**不可能再成为最大值**
- 真正有可能成为“当前或未来窗口最大值”的元素，其实只有一小部分
这启发我们：  
**我们只需要维护“有潜力成为最大值的元素”，而不是维护整个窗口。**
那我们怎么维护有潜力成为最大值的元素呢？用单调队列来完成，就像上面说过的，我们只维护有潜力成为最大值的元素，我们以这张图为例，当我们看到[2，1，4]时，4是我们看到的最高的山，同时因为1和2最先离开，所以他们不可能再做为最高的山峰了，因此我们将它们删除，当前队列为[4]。继续往后走遇到2，在滑动窗口为[1,4,2]往后的时候，2有可能作为最大值，因此我们先保留，当前队列为[4,2]。再往后走，遇到3，那么2就不可能再做为最高的山了，将2去掉，则现在的队列保留的是[4,3]，滑动窗口移动到[2,3,2]，队列中4移出，2进来作为可能是后面的最大值，因此现在的队列为[3,2]，我们可以发现最大值永远都是队列中的第一位，因此我们将队列中的第一位记录出来即可。
![[Pasted image 20260209102315.png]]
代码如下：
```c++
class Solution {

public:

    vector<int> maxSlidingWindow(vector<int>& nums, int k) {

        int n = nums.size();

        vector<int> res;

        if(k > n) return res;

        deque<int> dq;

        for(int i = 0; i < n; ++i) {

            while(!dq.empty() && nums[i] > nums[dq.back()]) {

                dq.pop_back();

            }

            dq.push_back(i);

  

            if(i > k - 1 && dq.front() == i - k) {

                dq.pop_front();

            }

  

            if(i >= k - 1) {

                res.push_back(nums[dq.front()]);

            }

        }

        return res;

    }

};
```
部分代码的一个讲解：
while循环里是为了实现滑动窗口从[1,4,2]到[4,2,3]时，队列由[4,2]转变到[4,3]的这一过程。
第一个if循环则是为了当最大值正好被移出的时候，进行的一个移除，也就是滑动窗口从[4,2,3]到[2,3,2]，队列从[4,3]到[3,2]这一步。
第二个if循环则是为了在满足滑动窗口存在时i最小的情况。
### 2.3[最小覆盖子串](https://leetcode.cn/problems/minimum-window-substring/)
>[!quote]+ 最小覆盖字串
>给定两个字符串 `s` 和 `t`，长度分别是 `m` 和 `n`，返回 s 中的 **最短窗口 子串**，使得该子串包含 `t` 中的每一个字符（**包括重复字符**）。如果没有这样的子串，返回空字符串 `""`。
#### 题目中的关键地方
最短窗口字串，要用字串，要满足某一情况，这就使得我们可以使用滑动窗口的方式来做这道题。
#### 方法讲解
滑动窗口的核心判断条件是：只需保证窗口内**t 中各字符的数量≥其在 t 中的需求数**即可（允许窗口内字符数多于需求）。因此我们不用比较所有字符的数量，而是通过统计 “已满足需求的字符种类数” 作为判断窗口合法的依据。
代码如下：
```c++
class Solution {

public:

    string minWindow(string s, string t) {

        int n = s.size(), m = t.size();

        if (m > n) return "";

  

        unordered_map<char, int> mp;

        for (char c : t) mp[c]++;

  

        unordered_map<char, int> need;

        int valid = mp.size();   // 需要满足的字符种类数

        int total = 0;           // 当前满足条件的字符种类数

  

        int left = 0;

        int minLen = INT_MAX;

        int start = 0;           // 记录最优区间起点

  

        for (int right = 0; right < n; ++right) {

            if (mp.count(s[right])) {

                need[s[right]]++;

                if (need[s[right]] == mp[s[right]]) {

                    total++;

                }

            }

  

            while (total == valid) {

                int curLen = right - left + 1;

                if (curLen < minLen) {

                    minLen = curLen;

                    start = left;

                }

  

                if (mp.count(s[left])) {

                    if (need[s[left]] == mp[s[left]]) {

                        total--;

                    }

                    need[s[left]]--;

                }

                left++;

            }

        }

  

        return minLen == INT_MAX ? "" : s.substr(start, minLen);

    }

};
```
>[!warning]+
>这里的while循环里，我们有时候会在这里创建一个string类型的数据来暂时去存储截取的字符串，但是，这会使得内存的占用大大增加，这也是为什么我们用了start来作为一个节点，最后才返回字符串的原因。


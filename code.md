# 算法练习

## 1. 相邻递增子数组检测 I

[LeetCode 题目](https://leetcode.cn/problems/adjacent-increasing-subarrays-detection-i/)

```cpp
class Solution {

public:

    bool hasIncreasingSubarrays(vector<int>& nums, int k) {
        if(k == 1)
            return true;
        int a = 0;
        int b = a + k;
        int p = a, q = b;
        while(b + k - 1 < nums.size())
        {
            for(int i = 1; i < k; i++){
                p = a + i;
                q = b + i;
                if(!(nums[p] > nums[p-1] && nums[q] > nums[q-1]))
                {
                    break;
                }
                if(i == k-1){
                    return true;
                }
            }
            a = a+1;
            b = b+1;
        }
        return false;
    }
};
```

## 2. 相邻递增子数组检测 II

[LeetCode 题目](https://leetcode.cn/problems/adjacent-increasing-subarrays-detection-ii/)

```cpp
class Solution {

public:

    int maxIncreasingSubarrays(vector<int>& nums) {
        int n = nums.size();
        if(n < 2)
            return 0;
        std::vector<int> ends_at(n,1);
        for(int i = 1; i < n; i++){
            if(nums[i-1] < nums[i]){
                ends_at[i] = ends_at[i-1]+1;
            }else{
                ends_at[i] = 1;
            }
        }
        std::vector<int> starts_at(n,1);
        for(int i = n-2; i >= 0; --i){
            if(nums[i] < nums[i+1]){
                starts_at[i] = starts_at[i+1] + 1;
            }else{
                starts_at[i] = 1;
            }
        }
        int re = 1;
        for(int i = 0; i < n-1; i++){
            int m = std::min(ends_at[i],starts_at[i+1]);
            if(re < m){
                re = m;
            }
        }
        return re;
    }
};
```

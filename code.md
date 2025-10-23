### 1. Adjacent Increasing Subarrays Detection I

- **Problem Link**: [https://leetcode.cn/problems/adjacent-increasing-subarrays-detection-i/](https://leetcode.cn/problems/adjacent-increasing-subarrays-detection-i/)

```cpp
#include <vector>
#include <algorithm>

/**
 * @brief Solves the "Adjacent Increasing Subarrays Detection I" problem.
 *
 * This class provides a solution to the LeetCode problem that involves
 * detecting if a given array contains adjacent increasing subarrays of a
 * specified length.
 */
class Solution1 {
public:
    /**
     * @brief Checks for the existence of adjacent increasing subarrays of length k.
     *
     * This method iterates through the array to determine if there are two
     * consecutive, non-overlapping subarrays of length 'k' that are both
     * strictly increasing.
     *
     * @param nums A reference to a vector of integers to be examined.
     * @param k The required length of each increasing subarray.
     * @return true if two adjacent increasing subarrays of length k are found,
     *         false otherwise.
     */
    bool hasIncreasingSubarrays(std::vector<int>& nums, int k) {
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

### 2. Adjacent Increasing Subarrays Detection II

- **Problem Link**: [https://leetcode.cn/problems/adjacent-increasing-subarrays-detection-ii/](https://leetcode.cn/problems/adjacent-increasing-subarrays-detection-ii/)

```cpp
#include <vector>
#include <algorithm>

/**
 * @brief Solves the "Adjacent Increasing Subarrays Detection II" problem.
 *
 * This class provides a solution to the LeetCode problem focused on finding
 * the maximum length of an increasing subarray that can be formed by joining
 * two adjacent increasing subarrays.
 */
class Solution2 {
public:
    /**
     * @brief Calculates the maximum length of two adjacent increasing subarrays.
     *
     * This method computes the lengths of increasing subarrays ending at each
     * position and starting at each position. It then combines this information
     * to find the maximum possible length of an increasing subarray formed by
     * two adjacent ones.
     *
     * @param nums A reference to a vector of integers.
     * @return The maximum length of an increasing subarray that can be formed by
     *         concatenating two adjacent increasing subarrays. Returns 0 if the
     *         input array has fewer than two elements.
     */
    int maxIncreasingSubarrays(std::vector<int>& nums) {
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

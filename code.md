https://leetcode.cn/problems/adjacent-increasing-subarrays-detection-i/



class Solution {

private:

&nbsp;   // Helper function to check if a single subarray is strictly increasing

&nbsp;   bool isIncreasing(vector<int>\& nums, int start, int k) {

&nbsp;       for (int i = start; i < start + k - 1; ++i) {

&nbsp;           if (nums\[i] >= nums\[i + 1]) {

&nbsp;               return false;

&nbsp;           }

&nbsp;       }

&nbsp;       return true;

&nbsp;   }



public:

&nbsp;   bool hasIncreasingSubarrays(vector<int>\& nums, int k) {

&nbsp;       if (nums.size() < 2 \* k) {

&nbsp;           return false;

&nbsp;       }



&nbsp;       // Iterate through all possible starting positions 'a' for the first subarray

&nbsp;       for (int a = 0; a <= nums.size() - 2 \* k; ++a) {

&nbsp;           int b = a + k; // Starting position for the second subarray



&nbsp;           // Check if the first subarray AND the second subarray are both increasing

&nbsp;           if (isIncreasing(nums, a, k) \&\& isIncreasing(nums, b, k)) {

&nbsp;               return true; // Found them!

&nbsp;           }

&nbsp;       }



&nbsp;       return false; // Traversed the whole array, no luck.

&nbsp;   }

};
###2  https://leetcode.cn/problems/adjacent-increasing-subarrays-detection-ii/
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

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
 

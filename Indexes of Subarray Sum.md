## 01. Indexes of Subarray Sum

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/subarray-with-given-sum-1587115621/1?selectedLang=cpp&source=cpp-programming)

### Problem Description

**Task:** Given an array arr[] containing only non-negative integers, find a continuous subarray (a contiguous sequence of elements) whose sum equals a specified value target . You need to return the 1-based indices of the leftmost and rightmost elements of this subarray. You need to find the first subarray whose sum is equal to the target. If no such array is possible then, return [-1].Examples:Input: arr[] = [1, 2, 3, 7, 5], target = 12

#### Examples

##### Example 1

- **Output:**
```text
[1, 5]
```
- **Explanation:** The sum of elements from 1st to 5th position is 15.

##### Example 2

- **Input:**
```text
arr[] = [5, 3, 4], target = 2
```
- **Output:**
```text
[-1]
```
- **Explanation:** There is no subarray with sum 2.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-23 22:40:28
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    vector<int> subarraySum(vector<int> &arr, int target) {
        int n = arr.size();
        int left = 0;
        long long currSum = 0;
        
        for(int right = 0; right < n; right++) {
            currSum += arr[right];
            
            while (currSum > target && left < right) {
                currSum -= arr[left];
                left++;
            }
            
            if (currSum == target) {
                return {left + 1, right + 1};
            }
        }
        
        return {-1};
    }
};
```

*Generated on: 12/23/2026, 10:48:52 PM*
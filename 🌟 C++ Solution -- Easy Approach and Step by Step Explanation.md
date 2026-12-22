## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/total-point-counts-from-intervals/1)

### Problem Description

**Task:** Given an integer n representing the number of points numbered from 0 to n - 1 and a 2D array intervals[][], where each intervals[i] = [l, r, count] represents an operation that adds count to every point in the range [l, r] (inclusive).Initially, the count at each point is 0. Return an array of size n containing the total count at each point after applying all the given operations.Examples:Input: n = 5, intervals[][] = [[0, 1, 9], [1, 3, 5], [2, 4, 7]]Output: [9, 14, 12, 12, 7]Explanation: Initially, all points have a count of 0.Interval [0, 1, 9] updates the counts to [9, 9, 0, 0, 0].Interval [1, 3, 5] updates the counts to [9, 14, 5, 5, 0].Interval [2, 4, 7] updates the counts to [9, 14, 12, 12, 7].Input: n = 4, intervals[][] = [[0, 2, 2], [1, 3, 3]]Output: [2, 5, 5, 3]Explanation: Initially, all points have a count of 0. Interval [0, 2, 2] updates the counts to [2, 2, 2, 0]. Interval [1, 3, 3] updates the counts to [2, 5, 5, 3].

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(m + n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-22 22:32:01
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    vector<int> pointCounts(int n, vector<vector<int>> &intervals) {
    vector<int> diff(n + 1, 0);
    
    for (const auto& interval : intervals) {
        int l = interval[0];
        int r = interval[1];
        int count = interval[2];
        
        diff[l] += count;
        if (r + 1 < n) {
            diff[r + 1] -= count;
        }
    }
    
    vector<int> result(n, 0);
    int current = 0;
    for (int i = 0; i < n; i++) {
        current += diff[i];
        result[i] = current;
    }
    
    return result;
        
    }
};
```

*Generated on: 12/22/2026, 10:33:18 PM*
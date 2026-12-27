## 01. Minimum Jumps

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-number-of-jumps-1587115620/1)

### Problem Description

**Task:** Given an array arr[] of non-negative numbers. Each number tells you the maximum number of steps you can jump forward from that position.For example:If arr[i] = 3, you can jump to index i + 1, i + 2, or i + 3 from position i.If arr[i] = 0, you cannot jump forward from that position.Find the minimum number of jumps needed to move from the first position in the array to the last position.Note: Return -1 if you can't reach the end of the array.Examples : Input: arr[] = [1, 3, 5, 8, 9, 2, 6, 7, 6, 8, 9]

#### Examples

##### Example 1

- **Output:**
```text
3
```
- **Explanation:** We cannot go anywhere from the 1st element.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-27 23:34:25
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    int minJumps(vector<int>& arr) {
        int n = static_cast<int>(arr.size());
        if (n <= 1) return 0;
        if (arr[0] == 0) return -1;

        int jumps = 0;
        int currentEnd = 0;
        int farthest = 0;

        for (int i = 0; i < n - 1; ++i) {
            farthest = max(farthest, i + arr[i]);
            if (i >= farthest) {
                return -1;
            }
            if (i == currentEnd) {
                ++jumps;
                currentEnd = farthest;
                if (currentEnd >= n - 1) {
                    break;
                }
            }
        }

        return (currentEnd >= n - 1) ? jumps : -1;
    }
};
```

*Generated on: 12/27/2026, 11:34:57 PM*
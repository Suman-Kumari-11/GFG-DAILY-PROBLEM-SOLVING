## 01. Lexicographically Largest Bitonic Sequence

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/lexicographically-largest-bitonic-sequence--104046/1)

### Problem Description

**Task:** Given three integers n, l and r, construct the lexicographically largest bitonic sequence of length n such that every element lies within the range [l, r] (inclusive). A bitonic sequence is a sequence that first strictly increases and then strictly decreases, with exactly one peak element.Both the strictly increasing and strictly decreasing parts must contain at least two elements each, including the common peak element. If no such sequence can be constructed, return [-1].Examples:Input: n = 5, l = 3, r = 10Output: [9, 10, 9, 8, 7]Explanation: The sequence strictly increases from 9 to 10 and then strictly decreases from 10 to 7. It is the lexicographically largest valid bitonic sequence of length 5 within the given range.Input: n = 7, l = 2, r = 5Output: [2, 3, 4, 5, 4, 3, 2]Explanation: The sequence strictly increases from 2 to 5 and then strictly decreases from 5 to 2.Input: n = 6, l = 1, r = 3Output: [-1]Explanation: The maximum possible length of a bitonic sequence is 5. Therefore, constructing a sequence of length 6 is not possible.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-27 23:26:51
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
public:
    vector<int> bitonicArray(int n, int l, int r) {
        int d = r - l;

        if (n > 2 * d + 1)
            return {-1};

        int inc = max(2, n - d);

        vector<int> ans;

        // Strictly increasing part
        for (int i = r - inc + 1; i <= r; i++) {
            ans.push_back(i);
        }

        // Strictly decreasing part
        for (int i = r - 1; ans.size() < n; i--) {
            ans.push_back(i);
        }

        return ans;
    }
};
```

*Generated on: 12/27/2026, 11:27:29 PM*
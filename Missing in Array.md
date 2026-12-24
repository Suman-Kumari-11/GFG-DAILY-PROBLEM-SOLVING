## 01. Missing in Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/missing-number-in-array1416/1?selectedLang=cpp&source=cpp-programming)

### Problem Description

**Task:** Given an array arr[] of size n - 1 containing distinct integers in the range [1, n]. The array represents a permutation of the integers from 1 to n with exactly one element missing.Find and return the missing element.Examples:Input: arr[] = [1, 2, 3, 5]

#### Examples

##### Example 1

- **Output:**
```text
2
```
- **Explanation:** Only 1 is present so the missing element is 2.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-24 23:02:05
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    int missingNum(vector<int>& arr) {
        long long n = static_cast<long long>(arr.size()) + 1;
        long long xorAll = 0;
        long long xorArr = 0;

        for (long long i = 1; i <= n; ++i) {
            xorAll ^= i;
        }
        for (int x : arr) {
            xorArr ^= static_cast<long long>(x);
        }

        return static_cast<int>(xorAll ^ xorArr);
    }
};
```

*Generated on: 12/24/2026, 11:02:37 PM*
## 01. Array Leaders

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/leaders-in-an-array-1587115620/1)

### Problem Description

**Task:** Given an array arr[] of non-negative integers, find all the leaders in the array.An element is considered a leader if it is greater than or equal to all the elements to its right side. The rightmost element is always a leader.Note: The leaders must be returned in the same relative order as they appear in the original array.Examples:Input: arr[] = [16, 17, 4, 3, 5, 2]

#### Examples

##### Example 1

- **Output:**
```text
[17, 5, 2]
```
- **Explanation:** Note that there is nothing greater on the right side of 17, 5 and, 2.

##### Example 2

- **Input:**
```text
arr[] = [10, 4, 2, 4, 1]
```
- **Output:**
```text
[10, 4, 4, 1]Explanation: Note that both of the 4s are in output, as to be a leader an equal element is also allowed on the right. sideInput: arr[] = [5, 10, 20, 40]Output: [40]Explanation: When an array is sorted in increasing order, only the rightmost element is leader.Input: arr[] = [30, 10, 10, 5]Output: [30, 10, 10, 5]Explanation: When an array is sorted in non-increasing order, all elements are leaders.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-28 11:46:53
- **Status:** Correct
- **Marks:** 2

```cpp
#include <vector>
#include <algorithm>
using namespace std;

class Solution {
public:
    vector<int> leaders(vector<int>& arr) {
        int n = static_cast<int>(arr.size());
        vector<int> leaders;
        if (n == 0) return leaders;

        int maxRight = arr[n - 1];
        leaders.push_back(maxRight);

        for (int i = n - 2; i >= 0; --i) {
            if (arr[i] >= maxRight) {
                maxRight = arr[i];
                leaders.push_back(maxRight);
            }
        }

        reverse(leaders.begin(), leaders.end());
        return leaders;
    }
};
```

*Generated on: 12/28/2026, 11:53:08 AM*
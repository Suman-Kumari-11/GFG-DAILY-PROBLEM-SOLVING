## 01. Sum of Subarray Ranges

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/sum-of-subarray-ranges--102202/1)

### Problem Description

**Task:** Given an integer array arr[], find the sum of the ranges of all possible non-empty subarrays. The range of a subarray is defined as the difference between its maximum and minimum elements (i.e., maximum - minimum).Note: The sum of all subarray ranges is guaranteed to fit in a 32-bit signed integer.Examples:Input: arr[] = [1, 2, 3]Output: 4Explanation: All possible non-empty subarrays and their corresponding ranges are:[1] - > 1 - 1 = 0[2] - > 2 - 2 = 0[3] - > 3 - 3 = 0[1, 2] - > 2 - 1 = 1[2, 3] - > 3 - 2 = 1[1, 2, 3] - > 3 - 1 = 2Therefore, the sum of all subarray ranges is 0 + 0 + 0 + 1 + 1 + 2 = 4.Input: arr[] = [-32, 0, -2, 72]Output: 318Explanation: All possible non-empty subarrays and their corresponding ranges are:[-32] - > -32 - (-32) = 0[0] - > 0 - 0 = 0[-2] - > -2 - (-2) = 0[72] - > 72 - 72 = 0[-32, 0] - > 0 - (-32) = 32[0, -2] - > 0 - (-2) = 2[-2, 72] - > 72 - (-2) = 74[-32, 0, -2] - > 0 - (-32) = 32[0, -2, 72] - > 72 - (-2) = 74[-32, 0, -2, 72] - > 72 - (-32) = 104Therefore, the sum of all subarray ranges is 0 + 0 + 0 + 0 + 32 + 2 + 74 + 32 + 74 + 104 = 318.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-28 11:40:45
- **Status:** Correct
- **Marks:** 4

```cpp
#include <vector>
#include <stack>
using namespace std;

class Solution {
public:
    int subarrayRanges(vector<int>& arr) {
        int n = static_cast<int>(arr.size());

        auto sumSubarrayMin = [&]() -> long long {
            vector<int> left(n), right(n);
            stack<int> st;

            // Previous strictly smaller element
            for (int i = 0; i < n; ++i) {
                while (!st.empty() && arr[st.top()] > arr[i]) {
                    st.pop();
                }
                left[i] = st.empty() ? (i + 1) : (i - st.top());
                st.push(i);
            }

            while (!st.empty()) st.pop();

            // Next smaller or equal element
            for (int i = n - 1; i >= 0; --i) {
                while (!st.empty() && arr[st.top()] >= arr[i]) {
                    st.pop();
                }
                right[i] = st.empty() ? (n - i) : (st.top() - i);
                st.push(i);
            }

            long long total = 0;
            for (int i = 0; i < n; ++i) {
                total += 1LL * arr[i] * left[i] * right[i];
            }
            return total;
        };

        auto sumSubarrayMax = [&]() -> long long {
            vector<int> left(n), right(n);
            stack<int> st;

            // Previous strictly greater element
            for (int i = 0; i < n; ++i) {
                while (!st.empty() && arr[st.top()] < arr[i]) {
                    st.pop();
                }
                left[i] = st.empty() ? (i + 1) : (i - st.top());
                st.push(i);
            }

            while (!st.empty()) st.pop();

            // Next greater or equal element
            for (int i = n - 1; i >= 0; --i) {
                while (!st.empty() && arr[st.top()] <= arr[i]) {
                    st.pop();
                }
                right[i] = st.empty() ? (n - i) : (st.top() - i);
                st.push(i);
            }

            long long total = 0;
            for (int i = 0; i < n; ++i) {
                total += 1LL * arr[i] * left[i] * right[i];
            }
            return total;
        };

        long long ans = sumSubarrayMax() - sumSubarrayMin();
        return static_cast<int>(ans);
    }
};
```

*Generated on: 12/28/2026, 11:41:25 AM*
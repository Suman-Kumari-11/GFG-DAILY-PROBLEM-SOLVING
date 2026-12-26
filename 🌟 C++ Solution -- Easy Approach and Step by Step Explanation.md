## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-deques-to-sort-an-array/1)

### Problem Description

**Task:** Given an array arr[] of distinct integers, find the minimum number of deques required to arrange the elements in increasing order.Process the elements from left to right. Each element must be inserted at either the front or the back of any existing deque, or into a new empty deque.Once inserted, an element cannot be moved or removed.After processing all elements, each deque must contain its elements in increasing order. The deques can be arranged in some order such that concatenating them gives the sorted array.Examples:Input: arr[] = [3, 6, 0, 9, 5, 4]Output: 2Explanation: After inserting 3, 6, 0, 9, deque holds [0, 3, 6, 9], and 5 cannot be inserted at either end while maintaining the increasing order. Hence, one deque is not enough. The elements can be arranged into two deques: [0, 3] and [4, 5, 6, 9]. Concatenating them forms a sorted array. Hence, the minimum number of deques required is 2.Input: arr[] = [50, 45, 55, 60, 65, 40, 70, 35, 30, 75]Output: 1Explanation: All elements can be inserted into a single deque to obtain [30, 35, 40, 45, 50, 55, 60, 65, 70, 75]. Hence, only one deque is required.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-26 21:39:57
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
public:
    int minDeques(vector<int>& arr) {
        int n = arr.size();

        vector<int> v = arr;
        sort(v.begin(), v.end());

        vector<int> pos(n);

        for (int i = 0; i < n; i++) {
            pos[lower_bound(v.begin(), v.end(), arr[i]) - v.begin()] = i;
        }

        vector<int> left(n, -1), right(n, n);
        stack<int> st;

        // Previous smaller element
        for (int i = 0; i < n; i++) {
            while (!st.empty() && pos[st.top()] > pos[i])
                st.pop();

            if (!st.empty())
                left[i] = st.top();

            st.push(i);
        }

        while (!st.empty())
            st.pop();

        // Next smaller element
        for (int i = n - 1; i >= 0; i--) {
            while (!st.empty() && pos[st.top()] > pos[i])
                st.pop();

            if (!st.empty())
                right[i] = st.top();

            st.push(i);
        }

        vector<int> best(n, n);

        for (int i = 0; i < n; i++) {
            if (left[i] != -1 && right[i] != n) {
                best[left[i]] = min(best[left[i]], right[i]);
            }
        }

        // Suffix minimum
        for (int i = n - 2; i >= 0; i--) {
            best[i] = min(best[i], best[i + 1]);
        }

        // Greedy partition
        int ans = 0;
        int i = 0;

        while (i < n) {
            ans++;

            if (best[i] == n)
                break;

            i = best[i];
        }

        return ans;
    }
};
```

*Generated on: 12/26/2026, 9:40:50 PM*
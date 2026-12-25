## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/nth-term-in-product-of-previous-k-terms-series/1)

### Problem Description

**Task:** Given an integer n and an array arr[] of size k, representing the first k terms of a sequence, find the term F(n). Each subsequent term is defined as the product of the previous k terms.The sequence is defined as follows:F(i) = arr[i], for 0 ≤ i < k.F(i) = F(i - 1) × F(i - 2) × ... × F(i - k), for i ≥ k.Here, F(i) represents the term at index i. Since the answer can be very large, return it modulo 10⁹ + 7.Note: The sequence follows zero-based indexing.Examples:Input: n = 5, arr[] = [1, 2]Output: 32Explanation: Each term is the product of the previous two terms. The sequence is [1, 2, 2, 4, 8, 32]. Therefore, F_5 = 32.Input: n = 5, arr[] = [1, 2, 3]Output: 648Explanation: Each term is the product of the previous three terms. The sequence is [1, 2, 3, 6, 36, 648]. Therefore, F_5 = 648.Input: n = 7, arr[] = [2, 3]Output: 408146688Explanation: The sequence is [2, 3, 6, 18, 108, 1944, 209952, 408146688]. Therefore, F_7 = 408146688.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(k)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-25 22:59:01
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
    static const long long MOD = 1000000007LL;

    long long modPow(long long a, long long b) {
        long long res = 1;

        while (b > 0) {
            if (b & 1)
                res = (res * a) % MOD;

            a = (a * a) % MOD;
            b >>= 1;
        }
        return res;
    }

public:
    int findNthTerm(int n, vector<int>& arr) {
        int k = arr.size();

        if (n < k)
            return arr[n] % MOD;

        vector<long long> window(k);

        long long product = 1;
        int zeros = 0;

        for (int i = 0; i < k; i++) {
            window[i] = arr[i] % MOD;

            if (window[i] == 0)
                zeros++;
            else
                product = (product * window[i]) % MOD;
        }

        for (int i = k; i <= n; i++) {
            long long next = (zeros > 0) ? 0 : product;

            int idx = i % k;
            long long old = window[idx];

            if (old == 0)
                zeros--;
            else
                product = (product * modPow(old, MOD - 2)) % MOD;

            window[idx] = next;

            if (next == 0)
                zeros++;
            else
                product = (product * next) % MOD;

            if (i == n)
                return next;
        }

        return 0;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-12-25 22:53:35
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
    static const long long MOD = 1000000007LL;

    long long modPow(long long a, long long b) {
        long long res = 1;

        while (b > 0) {
            if (b & 1)
                res = (res * a) % MOD;

            a = (a * a) % MOD;
            b >>= 1;
        }
        return res;
    }

public:
    int findNthTerm(int n, vector<int>& arr) {
        int k = arr.size();

        if (n < k)
            return arr[n] % MOD;

        vector<long long> window(k);

        long long product = 1;
        int zeros = 0;

        for (int i = 0; i < k; i++) {
            window[i] = arr[i] % MOD;

            if (window[i] == 0)
                zeros++;
            else
                product = (product * window[i]) % MOD;
        }

        for (int i = k; i <= n; i++) {
            long long next = (zeros > 0) ? 0 : product;

            int idx = i % k;
            long long old = window[idx];

            if (old == 0)
                zeros--;
            else
                product = (product * modPow(old, MOD - 2)) % MOD;

            window[idx] = next;

            if (next == 0)
                zeros++;
            else
                product = (product * next) % MOD;

            if (i == n)
                return next;
        }

        return 0;
    }
};
```

*Generated on: 12/25/2026, 11:01:28 PM*
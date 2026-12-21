## 01. Easy C++ Solution

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/operating-an-array/1?selectedLang=cpp&source=cpp-programming)

### Problem Description

**Task:** Implement the following four operations on an array arr[] of size 1000, initially filled with -1:void insert(int arr[], int index, int x): Insert the element x at the specified index by assigning x to that position.void remove(int arr[], int index): Remove the element at the specified index by assigning -1 to that position.int search(int arr[], int x): Search for the element x in the array and return its index if found; otherwise, return -1.int size(int arr[]): Return the total number of elements currently present in the array. A position containing -1 is considered empty.Given a sequence of queries[][], represented in numeric form:1 index x - Call insert(arr, index, x).2 index - Call remove(arr, index).3 x - Call search(arr, x).4 - Call size(arr).The driver code will process the queries, call the corresponding functions, and print the outputs of search() and size() operations. You only need to implement the above four functions.Note: For insert() and remove() operations, the given index is always guaranteed to be in the range [0, 999].If the element x occurs multiple times in the array, search() should return the index of its first occurrence.Examples: Input: queries[][] = [[1, 2, 10], [1, 5, 20], [1, 0, 30], [2, 2], [3, 20], [4]]Output: [5, 2]Explanation: Initially, all positions of the array contain -1.insert(2, 10): Insert 10 at index 2. Array = [ -1, -1, 10, -1, ...].insert(5, 20): Insert 20 at index 5. Array = [ -1, -1, 10, -1, -1, 20, ...].insert(0, 30): Insert 30 at index 0. Array = [30, -1, 10, -1, -1, 20, ...].remove(2): Remove the element at index 2. Array = [30, -1, -1, -1, -1, 20, ...].search(20): Element 20 is present at index 5, so return 5.size(): There are two elements present in the array, so return 2.Input: queries[][] = [[1, 3, 15], [1, 3, 25], [1, 7, 40], [3, 15], [3, 25], [2, 3], [3, 25], [4]]Output: [3, 3, -1, 1]Explanation: Initially, all positions contain -1.insert(3, 15): Insert 15 at index 3.insert(3, 25): Replace the existing value at index 3 with 25.insert(7, 40): Insert 40 at index 7.search(15): Return -1 because 15 is no longer present.search(25): Return 3.remove(3): Remove the element at index 3 by assigning -1.search(25): Return -1 because 25 has been removed.size(): Only one element (40) remains, so return 1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-21 15:22:59
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    void insert(int arr[], int index, int x) {
        arr[index] = x;
        
    }

    void remove(int arr[], int index) {
        arr[index] = -1;
        
    }

    int search(int arr[], int x) {
        for (int i = 0; i < 1000; i++) {
            if (arr[i] == x) {
                return i;
            }
        }
        return -1;
        
    }

    int size(int arr[]) {
        int count = 0;
        for (int i = 0; i < 1000; i++) {
            if (arr[i] != -1) {
                count++;
            }
        }
        return count;
        
    }
};
```

*Generated on: 12/21/2026, 3:23:48 PM*
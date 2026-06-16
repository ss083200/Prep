# Search a 2D Matrix — LC #74 / LC #240

**Pattern:** Binary Search / Staircase Search  
**Difficulty:** Medium  
**Companies:** Amazon, Microsoft  
**Link:** [LeetCode #74](https://leetcode.com/problems/search-a-2d-matrix/) · [LeetCode #240](https://leetcode.com/problems/search-a-2d-matrix-ii/)

---

## Problem Statement

**LC #74:** You are given an `m x n` integer matrix with two properties: (1) each row is sorted in non-decreasing order, and (2) the first integer of each row is greater than the last integer of the previous row. Given an integer `target`, return `true` if `target` is in the matrix.

**LC #240:** Search a matrix where each **row** is sorted left-to-right and each **column** is sorted top-to-bottom (but rows are NOT globally chained like #74).

### Examples

**Example (LC #74):**
```
Input: matrix = [[1, 3, 5, 7],
                 [10,11,16,20],
                 [23,30,34,60]], target = 3
Output: true
```

**Example (LC #240):**
```
Input: matrix = [[1, 4, 7, 11],
                 [2, 5, 8, 12],
                 [3, 6, 9, 16],
                 [10,13,14,17]], target = 5
Output: true
```

### Constraints
- `1 <= m, n <= 300`
- `-10⁹ <= matrix[i][j], target <= 10⁹`

---

## LC #74 — Treat the grid as one sorted 1D array

> **🔑 Hook: "Unroll the grid into one long sorted line."**
> Because every row continues where the previous left off, the whole matrix is just a sorted array of length `m*n`. Map a 1D index to 2D with `row = idx / n`, `col = idx % n`.

```
[[ 1  3  5  7],          flatten →  1 3 5 7 10 11 16 20 23 30 34 60
 [10 11 16 20],          index i →  row = i / n,  col = i % n
 [23 30 34 60]]          e.g. i=5 → row=1, col=1 → value 11
```

```cpp
bool searchMatrix(vector<vector<int>>& matrix, int target) {
    int m = matrix.size(), n = matrix[0].size();
    int l = 0, r = m * n - 1;             // virtual 1D array indices
    while (l <= r) {
        int mid = l + (r - l) / 2;
        int val = matrix[mid / n][mid % n];  // decode 1D index back to 2D cell
        if (val == target) return true;
        else if (val < target) l = mid + 1;  // go right in the virtual array
        else r = mid - 1;                    // go left
    }
    return false;
}
```
**Complexity:** O(log(m·n)) time, O(1) space.

---

## LC #240 — Staircase Search, O(M + N)

> **🔑 Hook: "Stand top-right and walk like a staircase."**
> From the top-right corner, every value to the **left** is smaller and every value **below** is bigger. So one comparison eliminates an entire row or column.

```
Start here → ┌────────┐ top-right = 11
            │ 1  4  7 11│
            │ 2  5  8 12│    target = 5
            │ 3  6  9 16│
            │10 13 14 17│
            └────────┘
   val > target → move LEFT  (drop this column — all below are even bigger)
   val < target → move DOWN  (drop this row    — all left are even smaller)
```

```cpp
bool searchMatrix(vector<vector<int>>& matrix, int target) {
    int r = 0, c = matrix[0].size() - 1;       // start at top-right corner
    while (r < (int)matrix.size() && c >= 0) {  // stay inside the grid
        if (matrix[r][c] == target) return true;
        else if (matrix[r][c] > target) c--;    // too big → whole column is too big → go left
        else r++;                               // too small → whole row too small → go down
    }
    return false;
}
```

### Dry Run (LC #240) — target = 5
```
start (0,3)=11 > 5 → c-- → (0,2)=7 > 5 → c-- → (0,1)=4 < 5 → r++
     (1,1)=5 == 5 → return true ✓
```
**Complexity:** O(M + N) time, O(1) space.

---

## Complexity Summary
| Problem | Approach | Time | Space |
|---|---|---|---|
| LC #74 | Flatten + binary search | O(log m·n) | O(1) |
| LC #240 | Staircase | O(M + N) | O(1) |

---

## Related Patterns
- [Binary Search](../../Patterns/03_Binary_Search.md)

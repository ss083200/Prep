# Interval List Intersections — LC #986

**Pattern:** Intervals / Two Pointers  
**Difficulty:** Medium  
**Companies:** Meta, Google, Amazon  
**Link:** [LeetCode #986](https://leetcode.com/problems/interval-list-intersections/)

---

## Problem Statement

Given two sorted lists of closed intervals, return their intersection.

### Examples

```
Input: firstList = [[0,2],[5,10],[13,23],[24,25]]
       secondList = [[1,5],[8,12],[15,24],[25,26]]
Output: [[1,2],[5,5],[8,10],[15,23],[24,24],[25,25]]
```

---

## 🔑 Core Intuition

> "Two pointers, one per list. Intersection of [a,b] and [c,d] exists if max(a,c) ≤ min(b,d). Advance the pointer of the interval that ends first."

---

## Approach — Two Pointers — O(M + N) ⭐

```cpp
vector<vector<int>> intervalIntersection(vector<vector<int>>& A, vector<vector<int>>& B) {
    vector<vector<int>> result;
    int i = 0, j = 0;
    
    while (i < A.size() && j < B.size()) {
        int lo = max(A[i][0], B[j][0]);
        int hi = min(A[i][1], B[j][1]);
        
        if (lo <= hi)  // Valid intersection
            result.push_back({lo, hi});
        
        // Advance pointer of interval ending first
        if (A[i][1] < B[j][1]) i++;
        else j++;
    }
    
    return result;
}
```

| Time | Space |
|------|-------|
| O(M + N) | O(M + N) output |

---

## Similar Problems
- [Merge Intervals (LC #56)](https://leetcode.com/problems/merge-intervals/)
- [Insert Interval (LC #57)](https://leetcode.com/problems/insert-interval/)

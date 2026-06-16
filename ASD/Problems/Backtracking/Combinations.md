# Combinations — LC #77

**Pattern:** Backtracking (Pick/Skip)  
**Difficulty:** Medium  
**Companies:** Amazon  
**Link:** [LeetCode #77](https://leetcode.com/problems/combinations/)

---

## Problem Statement

Given two integers `n` and `k`, return all possible combinations of `k` numbers chosen from range `[1, n]`.

### Examples

```
Input: n=4, k=2
Output: [[1,2],[1,3],[1,4],[2,3],[2,4],[3,4]]
```

---

## 🔑 Hook
> "Like subsets but stop when size reaches k. Prune: if remaining elements can't fill k slots, skip entire branch."

---

## Approach 1 — Basic Backtracking — O(k × C(n,k))

```cpp
vector<vector<int>> combine(int n, int k) {
    vector<vector<int>> result;
    vector<int> current;
    
    function<void(int)> backtrack = [&](int start) {
        if (current.size() == k) {
            result.push_back(current);
            return;
        }
        
        for (int i = start; i <= n; i++) {
            current.push_back(i);
            backtrack(i + 1);
            current.pop_back();
        }
    };
    
    backtrack(1);
    return result;
}
```

---

## Approach 2 — With Pruning — O(k × C(n,k)) ⭐

**Prune:** Need `k - current.size()` more elements. If only `n - i + 1` remain and that's fewer, skip.

```cpp
vector<vector<int>> combine(int n, int k) {
    vector<vector<int>> result;
    vector<int> current;
    
    function<void(int)> backtrack = [&](int start) {
        if (current.size() == k) {
            result.push_back(current);
            return;
        }
        
        // Pruning: need (k - current.size()) more, only (n - i + 1) available
        int need = k - current.size();
        for (int i = start; i <= n - need + 1; i++) {  // Pruned upper bound
            current.push_back(i);
            backtrack(i + 1);
            current.pop_back();
        }
    };
    
    backtrack(1);
    return result;
}
```

| Time | Space |
|------|-------|
| O(k × C(n,k)) | O(k) recursion depth |

---

## Complexity Summary

| Approach | Time | Space |
|----------|------|-------|
| Basic | O(k × C(n,k)) | O(k) |
| Pruned | O(k × C(n,k)) faster constant | O(k) |

## Related Patterns
- [Backtracking Subsets/Perms](../../Patterns/33_Backtracking_Subsets_Perms.md)

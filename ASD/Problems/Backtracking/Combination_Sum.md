# Combination Sum — LC #39 / #40

**Pattern:** Backtracking (Pick with/without repeat)  
**Difficulty:** Medium  
**Companies:** Amazon, Google, Meta  
**Link:** [LeetCode #39](https://leetcode.com/problems/combination-sum/) | [LeetCode #40](https://leetcode.com/problems/combination-sum-ii/)

---

## Problem Statement

**LC#39:** Given array `candidates` (distinct) and `target`, find all unique combinations that sum to `target`. Same number may be used unlimited times.

**LC#40:** Each number used at most once. Array may have duplicates.

### Examples

```
LC#39: candidates=[2,3,6,7], target=7 → [[2,2,3],[7]]
LC#40: candidates=[10,1,2,7,6,1,5], target=8 → [[1,1,6],[1,2,5],[1,7],[2,6]]
```

---

## 🔑 Hook
> "LC#39: Can reuse → recurse with same index. LC#40: Can't reuse → recurse with i+1 and skip same-level duplicates."

---

## Approach 1 — Brute Force (Generate All, Filter) — Exponential

Generate all possible combinations of all lengths, filter those summing to target. Impractical.

---

## Approach 2 — Backtracking (Unlimited reuse — LC#39) — O(N^(T/M))

**Idea:** At each step, try each candidate starting from current index. Since reuse is allowed, recurse with same index (not i+1).

```
target=7, candidates=[2,3,6,7]
                    7
         /      |      \      \
    pick2(5)  pick3(4)  pick6(1) pick7(0)✓
      /   |     |   \
  pick2(3) p3(2) p3(1) p6(-2)✗
    / |     |
 p2(1) p3(0)✓ p3(-1)✗
  |
 p3(-2)✗
```

```cpp
vector<vector<int>> combinationSum(vector<int>& candidates, int target) {
    vector<vector<int>> result;
    vector<int> current;
    
    function<void(int, int)> backtrack = [&](int start, int remaining) {
        if (remaining == 0) {
            result.push_back(current);  // Found valid combination
            return;
        }
        if (remaining < 0) return;      // Pruning: sum exceeded
        
        for (int i = start; i < candidates.size(); i++) {
            current.push_back(candidates[i]);
            // Same index i: can reuse this element
            backtrack(i, remaining - candidates[i]);
            current.pop_back();  // Backtrack
        }
    };
    
    backtrack(0, target);
    return result;
}
```

| Time | Space |
|------|-------|
| O(N^(T/M)) where T=target, M=min candidate | O(T/M) recursion depth |

---

## Approach 3 — Backtracking (No reuse + duplicates — LC#40) — O(2^N)

**Key changes:**
1. Sort to group duplicates
2. Recurse with `i+1` (no reuse)
3. Skip same-level duplicates: `if (i > start && candidates[i] == candidates[i-1]) continue`

```cpp
vector<vector<int>> combinationSum2(vector<int>& candidates, int target) {
    sort(candidates.begin(), candidates.end());  // Sort for duplicate handling
    vector<vector<int>> result;
    vector<int> current;
    
    function<void(int, int)> backtrack = [&](int start, int remaining) {
        if (remaining == 0) {
            result.push_back(current);
            return;
        }
        
        for (int i = start; i < candidates.size(); i++) {
            // Skip duplicates at same decision level
            if (i > start && candidates[i] == candidates[i-1]) continue;
            // Pruning: if current candidate > remaining, all after are too
            if (candidates[i] > remaining) break;
            
            current.push_back(candidates[i]);
            backtrack(i + 1, remaining - candidates[i]);  // i+1: no reuse
            current.pop_back();
        }
    };
    
    backtrack(0, target);
    return result;
}
```

| Time | Space |
|------|-------|
| O(2^N) | O(N) recursion depth |

---

## Sorting Optimization (Both variants)

Sort candidates first. Once a candidate exceeds remaining target, break the loop (all subsequent candidates are larger too).

```cpp
sort(candidates.begin(), candidates.end());
// Inside loop:
if (candidates[i] > remaining) break;  // Prune entire branch
```

---

## Visual Dry Run — LC#39: candidates=[2,3,6,7], target=7

```
backtrack(0, 7):
  pick 2, remaining=5 → backtrack(0, 5):
    pick 2, remaining=3 → backtrack(0, 3):
      pick 2, remaining=1 → backtrack(0, 1): all > 1, return
      pick 3, remaining=0 → ✓ [2,2,3]
    pick 3, remaining=2 → backtrack(1, 2): 3>2, return
  pick 3, remaining=4 → backtrack(1, 4):
    pick 3, remaining=1 → return
    pick 6, remaining=-2 → return
  pick 6, remaining=1 → return
  pick 7, remaining=0 → ✓ [7]

Result: [[2,2,3], [7]]
```

---

## Complexity Summary

| Variant | Time | Space | Key Difference |
|---------|------|-------|----------------|
| LC#39 (reuse) | O(N^(T/M)) | O(T/M) | Recurse with same index |
| LC#40 (no reuse) | O(2^N) | O(N) | Recurse with i+1, skip dups |

---

## Similar Problems
- [Combination Sum III (LC #216)](https://leetcode.com/problems/combination-sum-iii/)
- [Combination Sum IV (LC #377)](https://leetcode.com/problems/combination-sum-iv/) — DP
- [Subsets (LC #78)](https://leetcode.com/problems/subsets/)

## Related Patterns
- [Backtracking Subsets/Perms](../../Patterns/33_Backtracking_Subsets_Perms.md)

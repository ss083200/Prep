# Permutations — LC #46 / #47

**Pattern:** Backtracking (Swap / Used Array)  
**Difficulty:** Medium  
**Companies:** Amazon, Meta, Google, Microsoft  
**Link:** [LeetCode #46](https://leetcode.com/problems/permutations/) | [LeetCode #47 (with duplicates)](https://leetcode.com/problems/permutations-ii/)

---

## Problem Statement

Given an array `nums` of distinct integers, return all possible permutations.

**Variant (LC#47):** Array may contain duplicates. Return only unique permutations.

### Examples

```
Input: nums = [1,2,3]
Output: [[1,2,3],[1,3,2],[2,1,3],[2,3,1],[3,1,2],[3,2,1]]

LC#47: nums = [1,1,2]
Output: [[1,1,2],[1,2,1],[2,1,1]]
```

---

## 🔑 Hook
> "At each position, pick any unused element. Swap-based: swap current index with each index ≥ it. Used-array: track which elements are already placed."

---

## Approach 1 — Brute Force (Generate all, filter) — O(N! × N)

Generate all N! arrangements and filter valid ones. Not practical — shown only for completeness.

---

## Approach 2 — Backtracking with Used Array — O(N × N!)

**Idea:** Maintain a `used[]` boolean array. At each position in the permutation, try each unused element.

```
Position 0: try 1, 2, 3
  Position 1 (picked 1): try 2, 3
    Position 2 (picked 2): only 3 → [1,2,3] ✓
    Position 2 (picked 3): only 2 → [1,3,2] ✓
  Position 1 (picked 2): try 1, 3
    ...
```

```cpp
vector<vector<int>> permute(vector<int>& nums) {
    int n = nums.size();
    vector<vector<int>> result;
    vector<int> current;
    vector<bool> used(n, false);
    
    function<void()> backtrack = [&]() {
        if (current.size() == n) {
            result.push_back(current);
            return;
        }
        
        for (int i = 0; i < n; i++) {
            if (used[i]) continue;  // Skip already-used elements
            
            used[i] = true;
            current.push_back(nums[i]);
            backtrack();
            current.pop_back();     // Backtrack
            used[i] = false;
        }
    };
    
    backtrack();
    return result;
}
```

| Time | Space |
|------|-------|
| O(N × N!) | O(N) recursion + used array |

---

## Approach 3 — Backtracking with Swap — O(N × N!) ⭐ OPTIMAL

**Idea:** Fix position `idx`. Swap `nums[idx]` with every element at positions ≥ idx. This places each element at position `idx` exactly once.

```
[1, 2, 3] fix pos 0:
  swap(0,0): [1,2,3] → fix pos 1: swap(1,1)→[1,2,3]✓, swap(1,2)→[1,3,2]✓
  swap(0,1): [2,1,3] → fix pos 1: swap(1,1)→[2,1,3]✓, swap(1,2)→[2,3,1]✓
  swap(0,2): [3,2,1] → fix pos 1: swap(1,1)→[3,2,1]✓, swap(1,2)→[3,1,2]✓
```

```cpp
vector<vector<int>> permute(vector<int>& nums) {
    vector<vector<int>> result;
    
    function<void(int)> backtrack = [&](int idx) {
        if (idx == nums.size()) {
            result.push_back(nums);  // Current arrangement is a permutation
            return;
        }
        
        for (int i = idx; i < nums.size(); i++) {
            swap(nums[idx], nums[i]);   // Place nums[i] at position idx
            backtrack(idx + 1);         // Fix next position
            swap(nums[idx], nums[i]);   // Undo swap (backtrack)
        }
    };
    
    backtrack(0);
    return result;
}
```

| Time | Space |
|------|-------|
| O(N × N!) | O(N) recursion (in-place, no extra array) |

---

## Variant: Permutations II (with Duplicates) — LC #47

**Key:** Sort first. At each decision level, skip if same value was already placed here.

```cpp
vector<vector<int>> permuteUnique(vector<int>& nums) {
    sort(nums.begin(), nums.end());
    vector<vector<int>> result;
    vector<int> current;
    vector<bool> used(nums.size(), false);
    
    function<void()> backtrack = [&]() {
        if (current.size() == nums.size()) {
            result.push_back(current);
            return;
        }
        
        for (int i = 0; i < nums.size(); i++) {
            if (used[i]) continue;
            // Skip duplicate: same value, previous copy not used (ensures order)
            if (i > 0 && nums[i] == nums[i-1] && !used[i-1]) continue;
            
            used[i] = true;
            current.push_back(nums[i]);
            backtrack();
            current.pop_back();
            used[i] = false;
        }
    };
    
    backtrack();
    return result;
}
```

---

## Visual Dry Run — Swap Approach: [1,2,3]

```
backtrack(0):
  swap(0,0)=[1,2,3] → backtrack(1):
    swap(1,1)=[1,2,3] → backtrack(2): swap(2,2) → [1,2,3] ✓
    swap(1,2)=[1,3,2] → backtrack(2): swap(2,2) → [1,3,2] ✓
  swap(0,1)=[2,1,3] → backtrack(1):
    swap(1,1)=[2,1,3] → backtrack(2): [2,1,3] ✓
    swap(1,2)=[2,3,1] → backtrack(2): [2,3,1] ✓
  swap(0,2)=[3,2,1] → backtrack(1):
    swap(1,1)=[3,2,1] → backtrack(2): [3,2,1] ✓
    swap(1,2)=[3,1,2] → backtrack(2): [3,1,2] ✓
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Used array | O(N × N!) | O(N) | Clean, easy to extend for dups |
| Swap | O(N × N!) | O(N) stack only | In-place, no extra array |
| Perms II (dups) | O(N × N!) | O(N) | Sort + skip condition |

---

## Similar Problems
- [Subsets (LC #78)](https://leetcode.com/problems/subsets/)
- [Next Permutation (LC #31)](https://leetcode.com/problems/next-permutation/)
- [Permutation Sequence (LC #60)](https://leetcode.com/problems/permutation-sequence/)

## Related Patterns
- [Backtracking Subsets/Perms](../../Patterns/33_Backtracking_Subsets_Perms.md)

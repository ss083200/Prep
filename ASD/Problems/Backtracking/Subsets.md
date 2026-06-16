# Subsets — LC #78 / #90

**Pattern:** Backtracking (Include/Exclude)  
**Difficulty:** Medium  
**Companies:** Amazon, Meta, Google  
**Link:** [LeetCode #78](https://leetcode.com/problems/subsets/) | [LeetCode #90 (with duplicates)](https://leetcode.com/problems/subsets-ii/)

---

## Problem Statement

Given an integer array `nums` of unique elements, return all possible subsets (the power set). The solution must not contain duplicate subsets.

**Variant (LC#90):** Array may contain duplicates.

### Examples

```
Input: nums = [1,2,3]
Output: [[],[1],[2],[1,2],[3],[1,3],[2,3],[1,2,3]]

LC#90: nums = [1,2,2]
Output: [[],[1],[1,2],[1,2,2],[2],[2,2]]
```

### Constraints
- `1 <= nums.length <= 10`
- `-10 <= nums[i] <= 10`

---

## 🔑 Hook
> "At each element: include it or exclude it. This binary choice tree generates all 2^n subsets."

---

## Approach 1 — Iterative (Cascading) — O(N × 2^N)

**Idea:** Start with `[[]]`. For each num, take all existing subsets and add copies with `num` appended.

```
Start: [[]]
Add 1: [[], [1]]
Add 2: [[], [1], [2], [1,2]]
Add 3: [[], [1], [2], [1,2], [3], [1,3], [2,3], [1,2,3]]
```

```cpp
vector<vector<int>> subsets(vector<int>& nums) {
    vector<vector<int>> result = {{}};  // Start with empty set
    
    for (int num : nums) {
        int sz = result.size();
        for (int i = 0; i < sz; i++) {
            vector<int> subset = result[i];  // Copy existing subset
            subset.push_back(num);            // Add current element
            result.push_back(subset);
        }
    }
    
    return result;
}
```

| Time | Space |
|------|-------|
| O(N × 2^N) | O(N × 2^N) — storing all subsets |

---

## Approach 2 — Bitmask — O(N × 2^N)

**Idea:** Each subset maps to a binary number of length N. Bit `i` = 1 means include `nums[i]`.

```
nums = [1,2,3], n=3 → 2^3 = 8 masks (000 to 111)
000 → []
001 → [1]
010 → [2]
011 → [1,2]
100 → [3]
...
111 → [1,2,3]
```

```cpp
vector<vector<int>> subsets(vector<int>& nums) {
    int n = nums.size();
    int total = 1 << n;  // 2^n
    vector<vector<int>> result;
    
    for (int mask = 0; mask < total; mask++) {
        vector<int> subset;
        for (int i = 0; i < n; i++) {
            if (mask & (1 << i)) {  // Bit i is set
                subset.push_back(nums[i]);
            }
        }
        result.push_back(subset);
    }
    
    return result;
}
```

| Time | Space |
|------|-------|
| O(N × 2^N) | O(N × 2^N) |

---

## Approach 3 — Backtracking (Include/Exclude) — O(N × 2^N) ⭐ OPTIMAL

**Idea:** At each index, make two recursive calls: one INCLUDING the element, one EXCLUDING it.

```
                    []
           /                 \
        [1]                   []
       /     \             /      \
    [1,2]   [1]        [2]       []
    / \     / \        / \       / \
[1,2,3][1,2][1,3][1][2,3][2] [3] []
```

```cpp
vector<vector<int>> subsets(vector<int>& nums) {
    vector<vector<int>> result;
    vector<int> current;
    
    function<void(int)> backtrack = [&](int idx) {
        if (idx == nums.size()) {
            result.push_back(current);  // Leaf node = complete subset
            return;
        }
        
        // INCLUDE nums[idx]
        current.push_back(nums[idx]);
        backtrack(idx + 1);
        current.pop_back();  // UNDO (backtrack)
        
        // EXCLUDE nums[idx]
        backtrack(idx + 1);
    };
    
    backtrack(0);
    return result;
}
```

| Time | Space |
|------|-------|
| O(N × 2^N) | O(N) recursion depth (not counting output) |

---

## Variant: Subsets II (with Duplicates) — LC #90

**Key change:** Sort first. When skipping, skip ALL duplicates at the same level.

```cpp
vector<vector<int>> subsetsWithDup(vector<int>& nums) {
    sort(nums.begin(), nums.end());  // Sort to group duplicates
    vector<vector<int>> result;
    vector<int> current;
    
    function<void(int)> backtrack = [&](int start) {
        result.push_back(current);  // Every node is a valid subset
        
        for (int i = start; i < nums.size(); i++) {
            // Skip duplicates at same decision level
            if (i > start && nums[i] == nums[i-1]) continue;
            
            current.push_back(nums[i]);
            backtrack(i + 1);
            current.pop_back();
        }
    };
    
    backtrack(0);
    return result;
}
```

---

## Visual Dry Run — LC#78: nums = [1,2,3]

```
backtrack(0): include 1
  backtrack(1): include 2
    backtrack(2): include 3 → result: [1,2,3]
    backtrack(2): exclude 3 → result: [1,2]
  backtrack(1): exclude 2
    backtrack(2): include 3 → result: [1,3]
    backtrack(2): exclude 3 → result: [1]
backtrack(0): exclude 1
  backtrack(1): include 2
    backtrack(2): include 3 → result: [2,3]
    backtrack(2): exclude 3 → result: [2]
  backtrack(1): exclude 2
    backtrack(2): include 3 → result: [3]
    backtrack(2): exclude 3 → result: []
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Cascading | O(N × 2^N) | O(N × 2^N) | Simple iterative |
| Bitmask | O(N × 2^N) | O(N × 2^N) | Elegant for small N |
| Backtracking | O(N × 2^N) | O(N) extra | Standard interview approach |

---

## Similar Problems
- [Combination Sum (LC #39)](https://leetcode.com/problems/combination-sum/)
- [Permutations (LC #46)](https://leetcode.com/problems/permutations/)
- [Letter Combinations (LC #17)](https://leetcode.com/problems/letter-combinations-of-a-phone-number/)

## Related Patterns
- [Backtracking Subsets/Perms](../../Patterns/33_Backtracking_Subsets_Perms.md)

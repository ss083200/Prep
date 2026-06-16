# Subsets / Combinations using Bits — LC #78 / #77

**Pattern:** Bit Manipulation / Backtracking  
**Difficulty:** Medium  
**Companies:** Amazon, Meta, Google  
**Link:** [LeetCode #78](https://leetcode.com/problems/subsets/)

---

## Problem Statement

Generate all subsets (power set) of a given set.

### Examples

```
Input: nums = [1,2,3]
Output: [[],[1],[2],[3],[1,2],[1,3],[2,3],[1,2,3]]
```

---

## 🔑 Core Intuition

> "For N elements, there are 2^N subsets. Each subset maps to an N-bit number where bit i indicates if element i is included."

```
╔══════════════════════════════════════════╗
║  nums = [1, 2, 3],  2^3 = 8 subsets     ║
║                                          ║
║  000 → []        100 → [1]             ║
║  001 → [3]       101 → [1,3]           ║
║  010 → [2]       110 → [1,2]           ║
║  011 → [2,3]     111 → [1,2,3]         ║
╚══════════════════════════════════════════╝
```

---

## Approach 1 — Backtracking — O(N · 2^N)

```cpp
vector<vector<int>> subsets(vector<int>& nums) {
    vector<vector<int>> result;
    vector<int> curr;
    backtrack(nums, 0, curr, result);
    return result;
}

void backtrack(vector<int>& nums, int start, vector<int>& curr, vector<vector<int>>& result) {
    result.push_back(curr);
    for (int i = start; i < nums.size(); i++) {
        curr.push_back(nums[i]);
        backtrack(nums, i + 1, curr, result);
        curr.pop_back();
    }
}
```

## Approach 2 — Bitmask Enumeration — O(N · 2^N) ⭐

```cpp
vector<vector<int>> subsets(vector<int>& nums) {
    int n = nums.size();
    vector<vector<int>> result;
    
    for (int mask = 0; mask < (1 << n); mask++) {
        vector<int> subset;
        for (int i = 0; i < n; i++) {
            if (mask & (1 << i)) subset.push_back(nums[i]);
        }
        result.push_back(subset);
    }
    
    return result;
}
```

---

## Approach 3 — Iterative Build — O(N · 2^N)

```cpp
vector<vector<int>> subsets(vector<int>& nums) {
    vector<vector<int>> result = {{}};
    for (int num : nums) {
        int sz = result.size();
        for (int i = 0; i < sz; i++) {
            vector<int> newSet = result[i];
            newSet.push_back(num);
            result.push_back(newSet);
        }
    }
    return result;
}
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Backtracking | O(N · 2^N) | O(N) stack | Standard |
| Bitmask | O(N · 2^N) | O(1) extra | Elegant for small N ⭐ |
| Iterative | O(N · 2^N) | O(2^N) | Build incrementally |

---

## Similar Problems
- [Subsets II (LC #90)](https://leetcode.com/problems/subsets-ii/) — with duplicates
- [Combinations (LC #77)](https://leetcode.com/problems/combinations/)
- [Letter Combinations (LC #17)](https://leetcode.com/problems/letter-combinations-of-a-phone-number/)

# Partition Equal Subset Sum — LC #416

**Pattern:** Subset Sum (0/1 Knapsack variant)  
**Difficulty:** Medium  
**Companies:** Amazon, Google  
**Link:** [LeetCode #416](https://leetcode.com/problems/partition-equal-subset-sum/)

---

## Problem Statement

Given an integer array `nums`, return `true` if you can partition the array into two subsets such that the sum of elements in both subsets is equal.

### Examples

```
Input:  nums = [1,5,11,5]
Output: true (subsets: {1,5,5} and {11})

Input:  nums = [1,2,3,5]
Output: false
```

### Constraints
- `1 <= nums.length <= 200`
- `1 <= nums[i] <= 100`

---

## Intuition

> **🔑 Hook: "Partition into equal halves = find a subset that sums to totalSum/2. This is subset sum = 0/1 Knapsack!"**

If total sum is odd → impossible. Otherwise, find if any subset sums to `totalSum / 2`.

```
╔═══════════════════════════════════════════════════════════════╗
║  REDUCE TO SUBSET SUM                                         ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  nums = [1,5,11,5], total = 22, target = 11                 ║
║                                                               ║
║  dp[j] = can we form sum j using some subset?                ║
║  dp[0] = true (empty subset)                                ║
║                                                               ║
║  Process 1:  dp[1] = true                                    ║
║  Process 5:  dp[6] = true, dp[5] = true                     ║
║  Process 11: dp[11] = true ✓ → return true!                 ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — Brute Force Recursion — O(2^N)

**Idea:** For each element, include in subset 1 or exclude. Check if any subset sums to total/2.

```cpp
bool canPartition(vector<int>& nums) {
    int total = accumulate(nums.begin(), nums.end(), 0);
    if (total % 2 != 0) return false;
    return solve(nums, 0, total / 2);
}

bool solve(vector<int>& nums, int idx, int target) {
    if (target == 0) return true;
    if (idx >= nums.size() || target < 0) return false;
    
    return solve(nums, idx + 1, target - nums[idx]) ||  // Include
           solve(nums, idx + 1, target);                 // Exclude
}
```

| Time | Space |
|------|-------|
| O(2^N) | O(N) stack |

---

## Approach 2 — Memoization — O(N × sum/2)

```cpp
bool canPartition(vector<int>& nums) {
    int total = accumulate(nums.begin(), nums.end(), 0);
    if (total % 2 != 0) return false;
    int target = total / 2;
    vector<vector<int>> memo(nums.size(), vector<int>(target + 1, -1));
    return solve(nums, 0, target, memo);
}

bool solve(vector<int>& nums, int idx, int rem, vector<vector<int>>& memo) {
    if (rem == 0) return true;
    if (idx >= nums.size() || rem < 0) return false;
    if (memo[idx][rem] != -1) return memo[idx][rem];
    
    memo[idx][rem] = solve(nums, idx+1, rem - nums[idx], memo) ||
                     solve(nums, idx+1, rem, memo);
    return memo[idx][rem];
}
```

| Time | Space |
|------|-------|
| O(N × sum/2) | O(N × sum/2) |

---

## Approach 3 — 1D DP (0/1 Knapsack) — O(N × sum/2) ⭐ OPTIMAL

```cpp
bool canPartition(vector<int>& nums) {
    int total = accumulate(nums.begin(), nums.end(), 0);
    if (total % 2 != 0) return false;  // Odd sum → impossible
    
    int target = total / 2;
    vector<bool> dp(target + 1, false);
    dp[0] = true;  // Can always form sum 0 (empty subset)
    
    for (int num : nums) {
        // RIGHT-TO-LEFT: 0/1 knapsack (each element used at most once)
        for (int j = target; j >= num; j--) {
            dp[j] = dp[j] || dp[j - num];
        }
        if (dp[target]) return true;  // Early exit optimization
    }
    
    return dp[target];
}
```

| Time | Space |
|------|-------|
| O(N × sum/2) | O(sum/2) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute recursion | O(2^N) | O(N) | TLE |
| Memoization | O(N × sum/2) | O(N × sum/2) | Top-down |
| 1D DP | O(N × sum/2) | O(sum/2) | Optimal ⭐ |

---

## Similar Problems
- [0/1 Knapsack](https://www.geeksforgeeks.org/problems/0-1-knapsack-problem0945/1)
- [Target Sum (LC #494)](https://leetcode.com/problems/target-sum/)
- [Last Stone Weight II (LC #1049)](https://leetcode.com/problems/last-stone-weight-ii/)

## Related Patterns
- [DP Knapsack](../../Patterns/45_DP_Knapsack.md)

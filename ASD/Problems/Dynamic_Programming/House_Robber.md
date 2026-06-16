# House Robber — LC #198

**Pattern:** 1D DP (Include/Exclude)  
**Difficulty:** Easy  
**Companies:** Amazon, Google, Microsoft  
**Link:** [LeetCode #198](https://leetcode.com/problems/house-robber/)

---

## Problem Statement

You are a robber planning to rob houses along a street. Each house has a certain amount of money. Adjacent houses have security systems — if two adjacent houses were broken into on the same night, police are alerted. Return the maximum amount you can rob without alerting police.

### Examples

```
Input:  nums = [1,2,3,1]
Output: 4 (Rob house 0 + house 2 = 1+3 = 4)

Input:  nums = [2,7,9,3,1]
Output: 12 (Rob house 0 + house 2 + house 4 = 2+9+1 = 12)
```

### Constraints
- `1 <= nums.length <= 100`
- `0 <= nums[i] <= 400`

---

## 🔑 Core Intuition

> "At each house I have TWO choices: ROB it (then I can't rob the previous one) or SKIP it (keep whatever was best up to previous). This is the classic Include/Exclude pattern."

**The decision at house i:**
```
╔═══════════════════════════════════════════════════════════════════╗
║  At house i, I pick the BETTER of two options:                    ║
║                                                                   ║
║  Option A — SKIP house i:                                        ║
║    My best = whatever best I had up to house i-1                 ║
║    dp[i] = dp[i-1]                                               ║
║                                                                   ║
║  Option B — ROB house i:                                         ║
║    I can't use house i-1 (adjacent!), so my best before          ║
║    this is dp[i-2] + current house's money                       ║
║    dp[i] = dp[i-2] + nums[i]                                    ║
║                                                                   ║
║  Final: dp[i] = max(dp[i-1], dp[i-2] + nums[i])                ║
║                                                                   ║
║  Why not skip TWO and use dp[i-3]? Because dp[i-1] already      ║
║  encodes the best answer that INCLUDES the possibility of        ║
║  skipping house i-1. So dp[i-2] is sufficient.                   ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — Brute Force Recursion — O(2^N) ❌ TLE

**Idea:** At each house, branch into "rob" or "skip". Explore all combinations.

```cpp
int rob(vector<int>& nums) {
    return helper(nums, nums.size() - 1);
}

int helper(vector<int>& nums, int i) {
    if (i < 0) return 0;
    
    // Choice: rob house i (skip i-1) OR skip house i
    return max(
        helper(nums, i - 1),            // Skip house i
        helper(nums, i - 2) + nums[i]   // Rob house i
    );
}
```

| Time | Space |
|------|-------|
| O(2^N) | O(N) recursion depth |

**Why it's bad:** Each call branches into 2 sub-calls. Overlapping subproblems — `helper(3)` is computed from both `helper(5)` and `helper(4)`.

---

## Approach 2 — Top-Down Memoization — O(N) time, O(N) space

**Intuition:** Only `n` unique subproblems (one per house index). Cache results.

```cpp
int rob(vector<int>& nums) {
    int n = nums.size();
    vector<int> memo(n, -1);
    return helper(nums, n - 1, memo);
}

int helper(vector<int>& nums, int i, vector<int>& memo) {
    if (i < 0) return 0;
    if (memo[i] != -1) return memo[i];
    
    memo[i] = max(
        helper(nums, i - 1, memo),            // Skip
        helper(nums, i - 2, memo) + nums[i]   // Rob
    );
    return memo[i];
}
```

| Time | Space |
|------|-------|
| O(N) | O(N) memo + O(N) stack |

---

## Approach 3 — Bottom-Up Tabulation — O(N) time, O(N) space

**Intuition:** Fill dp array left to right. dp[i] = max money considering houses 0..i.

```cpp
int rob(vector<int>& nums) {
    int n = nums.size();
    if (n == 1) return nums[0];
    
    vector<int> dp(n);
    dp[0] = nums[0];
    dp[1] = max(nums[0], nums[1]);
    
    for (int i = 2; i < n; i++) {
        dp[i] = max(dp[i - 1], dp[i - 2] + nums[i]);
    }
    
    return dp[n - 1];
}
```

| Time | Space |
|------|-------|
| O(N) | O(N) |

---

## Approach 4 — Space Optimized — O(N) time, O(1) space ⭐ OPTIMAL

**Intuition:** dp[i] only depends on dp[i-1] and dp[i-2]. Just keep two variables.

```cpp
int rob(vector<int>& nums) {
    int prev2 = 0, prev1 = 0;
    // prev2 = dp[i-2], prev1 = dp[i-1]
    
    for (int num : nums) {
        int curr = max(prev1, prev2 + num);
        prev2 = prev1;
        prev1 = curr;
    }
    
    return prev1;
}
```

| Time | Space |
|------|-------|
| O(N) | O(1) |

---

## Visual Dry Run

```
nums = [2, 7, 9, 3, 1]

Approach 4 trace:
  Start: prev2=0, prev1=0

  num=2: curr = max(0, 0+2) = 2  → prev2=0, prev1=2
  num=7: curr = max(2, 0+7) = 7  → prev2=2, prev1=7
  num=9: curr = max(7, 2+9) = 11 → prev2=7, prev1=11
  num=3: curr = max(11, 7+3) = 11 → prev2=11, prev1=11  (skip house 3!)
  num=1: curr = max(11, 11+1) = 12 → prev2=11, prev1=12

  Answer: 12 ✓  (rob houses 0, 2, 4 → 2+9+1=12)
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute recursion | O(2^N) | O(N) | Exponential, TLE |
| Memoization | O(N) | O(N) | Top-down |
| Tabulation | O(N) | O(N) | Bottom-up |
| Space optimized | O(N) | O(1) | Optimal ⭐ |

---

## Similar Problems
- [House Robber II (LC #213)](https://leetcode.com/problems/house-robber-ii/) — circular street
- [House Robber III (LC #337)](https://leetcode.com/problems/house-robber-iii/) — tree structure
- [Delete and Earn (LC #740)](https://leetcode.com/problems/delete-and-earn/)

## Related Patterns
- [DP Fibonacci / Climbing](../../Patterns/44_DP_Fibonacci_Climbing.md)

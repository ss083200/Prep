# Climbing Stairs — LC #70

**Pattern:** 1D DP (Fibonacci)  
**Difficulty:** Easy  
**Companies:** Amazon, Google, Apple  
**Link:** [LeetCode #70](https://leetcode.com/problems/climbing-stairs/)

---

## Problem Statement

You are climbing a staircase. It takes `n` steps to reach the top. Each time you can either climb `1` or `2` steps. In how many distinct ways can you climb to the top?

### Examples

```
Input: n = 2    Output: 2    (1+1, 2)
Input: n = 3    Output: 3    (1+1+1, 1+2, 2+1)
Input: n = 4    Output: 5    (1+1+1+1, 1+1+2, 1+2+1, 2+1+1, 2+2)
```

### Constraints
- `1 <= n <= 45`

---

## 🔑 Core Intuition

> "To reach step n, I must have come from step n-1 (took 1 step) or step n-2 (took 2 steps). So ways(n) = ways(n-1) + ways(n-2). This IS Fibonacci!"

```
╔═══════════════════════════════════════════════════════════════╗
║  WHY IT'S FIBONACCI                                          ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  To reach step n, you MUST have been at:                     ║
║    • step n-1 (and took 1 step)  OR                          ║
║    • step n-2 (and took 2 steps)                             ║
║                                                               ║
║  These are DISJOINT sets (no overlap) → just ADD them.       ║
║                                                               ║
║  Recurrence:  dp[i] = dp[i-1] + dp[i-2]                     ║
║  Base cases:  dp[1] = 1, dp[2] = 2                          ║
║                                                               ║
║  Recursion tree for n=5:                                     ║
║              5                                                ║
║            /   \                                             ║
║           4     3          ← OVERLAPPING: 3 computed twice    ║
║         /  \   / \                                           ║
║        3    2 2   1                                          ║
║       / \                                                    ║
║      2   1                                                   ║
║                                                               ║
║  dp: [_, 1, 2, 3, 5, 8]  → Answer for n=5 is 8             ║
╚═══════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — Brute Force Recursion — O(2^N) ❌ TLE

**Idea:** At each step, branch into "take 1" and "take 2". Count all paths reaching step n.

**Why it's bad:** Binary tree of height n → 2^N nodes. Massive redundant computation (step 3 computed exponentially many times).

```cpp
int climbStairs(int n) {
    if (n <= 2) return n;
    return climbStairs(n - 1) + climbStairs(n - 2);
}
```

| Time | Space |
|------|-------|
| O(2^N) | O(N) recursion stack |

---

## Approach 2 — Top-Down Memoization — O(N) time, O(N) space

**Intuition:** There are only `n` unique subproblems (steps 1 through n). Cache each result. Once `climbStairs(k)` is computed, never recompute it.

```cpp
int climbStairs(int n) {
    vector<int> memo(n + 1, -1);
    return dp(n, memo);
}

int dp(int n, vector<int>& memo) {
    if (n <= 2) return n;
    if (memo[n] != -1) return memo[n];
    
    memo[n] = dp(n - 1, memo) + dp(n - 2, memo);
    return memo[n];
}
```

| Time | Space |
|------|-------|
| O(N) | O(N) memo + O(N) stack |

---

## Approach 3 — Bottom-Up Tabulation — O(N) time, O(N) space

**Intuition:** Fill array from left to right. No recursion overhead.

```cpp
int climbStairs(int n) {
    if (n <= 2) return n;
    vector<int> dp(n + 1);
    dp[1] = 1;
    dp[2] = 2;
    
    for (int i = 3; i <= n; i++) {
        dp[i] = dp[i - 1] + dp[i - 2];
    }
    
    return dp[n];
}
```

| Time | Space |
|------|-------|
| O(N) | O(N) |

---

## Approach 4 — Space Optimized — O(N) time, O(1) space ⭐ OPTIMAL

**Intuition:** We only ever look at the previous 2 values. No need to store the full array — just two variables.

```cpp
int climbStairs(int n) {
    if (n <= 2) return n;
    
    int prev2 = 1, prev1 = 2;  // dp[1]=1, dp[2]=2
    
    for (int i = 3; i <= n; i++) {
        int curr = prev1 + prev2;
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

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute recursion | O(2^N) | O(N) | TLE, exponential |
| Memoization | O(N) | O(N) | Top-down |
| Tabulation | O(N) | O(N) | Bottom-up |
| Space optimized | O(N) | O(1) | Optimal ⭐ |

---

## Similar Problems
- [Min Cost Climbing Stairs (LC #746)](https://leetcode.com/problems/min-cost-climbing-stairs/)
- [House Robber (LC #198)](https://leetcode.com/problems/house-robber/)
- [Fibonacci Number (LC #509)](https://leetcode.com/problems/fibonacci-number/)

## Related Patterns
- [DP Fibonacci / Climbing](../../Patterns/44_DP_Fibonacci_Climbing.md)

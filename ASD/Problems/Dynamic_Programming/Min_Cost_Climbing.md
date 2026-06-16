# Min Cost Climbing Stairs — LC #746

**Pattern:** 1D DP  
**Difficulty:** Easy  
**Companies:** Amazon, Google  
**Link:** [LeetCode #746](https://leetcode.com/problems/min-cost-climbing-stairs/)

---

## Problem Statement

Given `cost[i]` is the cost to step on stair `i`, you can climb 1 or 2 steps. You can start from step 0 or step 1. Find minimum cost to reach the top (past the last step).

### Examples

```
Input: cost = [10,15,20]   Output: 15  (start at index 1, jump 2 steps)
Input: cost = [1,100,1,1,1,100,1,1,100,1]   Output: 6
```

---

## Intuition

> **🔑 Hook: "dp[i] = min cost to reach step i = min(dp[i-1] + cost[i-1], dp[i-2] + cost[i-2]). Answer is dp[n] (past last step)."**

---

## Approach 1 — Brute Force Recursion — O(2^N)

```cpp
int minCostClimbingStairs(vector<int>& cost) {
    int n = cost.size();
    return min(solve(cost, n-1), solve(cost, n-2));
}

int solve(vector<int>& cost, int i) {
    if (i < 0) return 0;
    if (i == 0 || i == 1) return cost[i];
    return cost[i] + min(solve(cost, i-1), solve(cost, i-2));
}
```

| Time | Space |
|------|-------|
| O(2^N) | O(N) stack |

---

## Approach 2 — Memoization — O(N)

```cpp
int minCostClimbingStairs(vector<int>& cost) {
    int n = cost.size();
    vector<int> memo(n, -1);
    return min(solve(cost, n-1, memo), solve(cost, n-2, memo));
}

int solve(vector<int>& cost, int i, vector<int>& memo) {
    if (i < 0) return 0;
    if (i == 0 || i == 1) return cost[i];
    if (memo[i] != -1) return memo[i];
    return memo[i] = cost[i] + min(solve(cost, i-1, memo), solve(cost, i-2, memo));
}
```

| Time | Space |
|------|-------|
| O(N) | O(N) |

---

## Approach 3 — Bottom-Up DP Array — O(N)

```cpp
int minCostClimbingStairs(vector<int>& cost) {
    int n = cost.size();
    vector<int> dp(n + 1, 0);  // dp[i] = min cost to reach step i
    // dp[0] = dp[1] = 0 (can start at either for free)
    
    for (int i = 2; i <= n; i++)
        dp[i] = min(dp[i-1] + cost[i-1], dp[i-2] + cost[i-2]);
    
    return dp[n];
}
```

---

## Approach 4 — Space Optimized — O(1) space ⭐ OPTIMAL

```cpp
int minCostClimbingStairs(vector<int>& cost) {
    int n = cost.size();
    int prev2 = 0, prev1 = 0;  // dp[0]=0, dp[1]=0
    
    for (int i = 2; i <= n; i++) {
        int curr = min(prev1 + cost[i-1], prev2 + cost[i-2]);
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
| Brute recursion | O(2^N) | O(N) | TLE |
| Memoization | O(N) | O(N) | Top-down |
| DP array | O(N) | O(N) | Bottom-up |
| Space optimized | O(N) | O(1) | Optimal ⭐ |

## Related Patterns
- [DP Fibonacci / Climbing](../../Patterns/44_DP_Fibonacci_Climbing.md)

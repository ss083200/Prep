# 0/1 Knapsack

**Pattern:** 2D DP (Knapsack)  
**Difficulty:** Medium  
**Companies:** Amazon, De Shaw, Goldman Sachs  
**Link:** [GeeksforGeeks](https://www.geeksforgeeks.org/problems/0-1-knapsack-problem0945/1)

---

## Problem Statement

Given weights and values of `N` items, put items in a knapsack of capacity `W` to get the maximum total value. Each item can be used **at most once** (0/1 = take or skip).

### Examples

```
Input:  W = 4, weights = [4, 5, 1], values = [1, 2, 3]
Output: 3 (take item 2 with weight=1, value=3)

Input:  W = 7, weights = [1, 3, 4, 5], values = [1, 4, 5, 7]
Output: 9 (items with weight 3+4=7, value 4+5=9)
```

---

## Intuition

> **🔑 Hook: "For each item: include it (value + solve remaining capacity) or exclude it (skip). dp[i][w] = best value using first i items with capacity w."**

```
╔═══════════════════════════════════════════════════════════════════╗
║  0/1 KNAPSACK RECURRENCE                                         ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  dp[i][w] = max value using items 0..i-1 with capacity w        ║
║                                                                   ║
║  dp[i][w] = max(                                                 ║
║      dp[i-1][w],                      ← EXCLUDE item i          ║
║      dp[i-1][w - wt[i]] + val[i]     ← INCLUDE item i          ║
║  )     (only if wt[i] <= w)                                     ║
║                                                                   ║
║  Example: W=7, wt=[1,3,4,5], val=[1,4,5,7]                     ║
║                                                                   ║
║       w:  0  1  2  3  4  5  6  7                                ║
║  i=0(1,1) 0  1  1  1  1  1  1  1                                ║
║  i=1(3,4) 0  1  1  4  5  5  5  5                                ║
║  i=2(4,5) 0  1  1  4  5  6  6  9 ←(items 1+2: 4+5=9)          ║
║  i=3(5,7) 0  1  1  4  5  7  8  9                                ║
║                                                                   ║
║  Answer: dp[4][7] = 9 ✓                                         ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — Brute Force Recursion — O(2^N) ❌ TLE

**Idea:** For each item, branch into "include" or "exclude". Try all 2^N combinations.

```cpp
int knapsack(int W, vector<int>& wt, vector<int>& val, int n) {
    return solve(wt, val, n - 1, W);
}

int solve(vector<int>& wt, vector<int>& val, int i, int w) {
    if (i < 0 || w == 0) return 0;
    
    // Exclude item i
    int exclude = solve(wt, val, i - 1, w);
    
    // Include item i (only if it fits)
    int include = 0;
    if (wt[i] <= w)
        include = val[i] + solve(wt, val, i - 1, w - wt[i]);
    
    return max(exclude, include);
}
```

| Time | Space |
|------|-------|
| O(2^N) | O(N) recursion stack |

---

## Approach 2 — Top-Down Memoization — O(N × W)

**Intuition:** There are only N × W unique states (which item, remaining capacity). Cache them.

```cpp
int knapsack(int W, vector<int>& wt, vector<int>& val, int n) {
    vector<vector<int>> memo(n, vector<int>(W + 1, -1));
    return solve(wt, val, n - 1, W, memo);
}

int solve(vector<int>& wt, vector<int>& val, int i, int w, vector<vector<int>>& memo) {
    if (i < 0 || w == 0) return 0;
    if (memo[i][w] != -1) return memo[i][w];
    
    int exclude = solve(wt, val, i - 1, w, memo);
    int include = 0;
    if (wt[i] <= w)
        include = val[i] + solve(wt, val, i - 1, w - wt[i], memo);
    
    return memo[i][w] = max(exclude, include);
}
```

| Time | Space |
|------|-------|
| O(N × W) | O(N × W) |

---

## Approach 3 — Bottom-Up 2D DP — O(N × W)

```cpp
int knapsack(int W, vector<int>& wt, vector<int>& val, int n) {
    vector<vector<int>> dp(n + 1, vector<int>(W + 1, 0));
    
    for (int i = 1; i <= n; i++) {
        for (int w = 0; w <= W; w++) {
            dp[i][w] = dp[i-1][w];  // Exclude item i
            
            if (wt[i-1] <= w) {
                dp[i][w] = max(dp[i][w], dp[i-1][w - wt[i-1]] + val[i-1]);  // Include
            }
        }
    }
    
    return dp[n][W];
}
```

| Time | Space |
|------|-------|
| O(N × W) | O(N × W) |

---

## Approach 4 — 1D Space-Optimized (Reverse traversal!) — O(N × W) time, O(W) space ⭐

```cpp
int knapsack(int W, vector<int>& wt, vector<int>& val, int n) {
    vector<int> dp(W + 1, 0);
    
    for (int i = 0; i < n; i++) {
        // MUST traverse RIGHT TO LEFT so we use each item at most once
        for (int w = W; w >= wt[i]; w--) {
            dp[w] = max(dp[w], dp[w - wt[i]] + val[i]);
        }
    }
    
    return dp[W];
}
```

**Why RIGHT-TO-LEFT?**
```
╔═══════════════════════════════════════════════════════════════════╗
║  If we go LEFT-TO-RIGHT:                                          ║
║    dp[w - wt[i]] might ALREADY include item i from this          ║
║    iteration → effectively unbounded knapsack (reuse item)        ║
║                                                                   ║
║  RIGHT-TO-LEFT guarantees dp[w - wt[i]] still holds the          ║
║  value from the PREVIOUS item's row → each item used once.       ║
║                                                                   ║
║  Left-to-right = UNBOUNDED knapsack (Coin Change style)          ║
║  Right-to-left = 0/1 knapsack                                    ║
╚═══════════════════════════════════════════════════════════════════╝
```

| Time | Space |
|------|-------|
| O(N × W) | O(W) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute recursion | O(2^N) | O(N) | Exponential |
| Memoization | O(N × W) | O(N × W) | Top-down |
| 2D DP | O(N × W) | O(N × W) | Bottom-up |
| 1D optimized | O(N × W) | O(W) | Optimal, reverse traversal ⭐ |
| 2D DP | O(N × W) | O(N × W) |
| 1D optimized | O(N × W) | O(W) |

---

## Similar Problems
- [Partition Equal Subset Sum (LC #416)](https://leetcode.com/problems/partition-equal-subset-sum/) — subset sum variant
- [Target Sum (LC #494)](https://leetcode.com/problems/target-sum/) — count subsets
- [Coin Change (LC #322)](https://leetcode.com/problems/coin-change/) — unbounded knapsack (forward traversal)

## Related Patterns
- [DP Knapsack](../../Patterns/45_DP_Knapsack.md)

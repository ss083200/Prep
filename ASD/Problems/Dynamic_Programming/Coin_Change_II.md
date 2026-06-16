# Coin Change II — LC #518

**Pattern:** Unbounded Knapsack  
**Difficulty:** Medium  
**Companies:** Amazon, Google  
**Link:** [LeetCode #518](https://leetcode.com/problems/coin-change-ii/)

---

## Problem Statement

Given coins and an amount, return the number of combinations that make up that amount. You may use each coin unlimited times.

### Examples

```
Input: amount=5, coins=[1,2,5]   Output: 4
  → (5), (2+2+1), (2+1+1+1), (1+1+1+1+1)
Input: amount=3, coins=[2]       Output: 0
```

---

## 🔑 Core Intuition — Combinations vs Permutations

> "This is unbounded knapsack COUNTING. The critical trick: iterate coins OUTER, amount INNER → combinations. Reversed → permutations (different problem)."

```
╔═══════════════════════════════════════════════════════════════════╗
║  WHY ORDER OF LOOPS MATTERS                                       ║
║                                                                   ║
║  OUTER=coins, INNER=amounts → COMBINATIONS                      ║
║    Each coin "layer" builds on previous coins                    ║
║    (1+2) is counted once, (2+1) NOT double-counted              ║
║                                                                   ║
║  OUTER=amounts, INNER=coins → PERMUTATIONS                      ║
║    At each amount, we consider ALL coins                         ║
║    (1+2) and (2+1) are counted separately                       ║
║                                                                   ║
║  Coin Change II asks COMBINATIONS → outer=coins                  ║
║  Combination Sum IV (LC#377) asks PERMUTATIONS → outer=amounts  ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — Brute Force Recursion — O(amount^N)

```cpp
int change(int amount, vector<int>& coins) {
    return solve(coins, 0, amount);
}

int solve(vector<int>& coins, int idx, int rem) {
    if (rem == 0) return 1;   // Found a valid combination
    if (rem < 0 || idx == coins.size()) return 0;
    
    // Don't take coin[idx] anymore | Take one more coin[idx]
    return solve(coins, idx + 1, rem) + solve(coins, idx, rem - coins[idx]);
}
```

| Time | Space |
|------|-------|
| Exponential | O(amount) stack |

---

## Approach 2 — Memoization — O(N × amount)

```cpp
int change(int amount, vector<int>& coins) {
    vector<vector<int>> memo(coins.size(), vector<int>(amount + 1, -1));
    return solve(coins, 0, amount, memo);
}

int solve(vector<int>& coins, int idx, int rem, vector<vector<int>>& memo) {
    if (rem == 0) return 1;
    if (rem < 0 || idx == coins.size()) return 0;
    if (memo[idx][rem] != -1) return memo[idx][rem];
    
    memo[idx][rem] = solve(coins, idx + 1, rem, memo) +
                     solve(coins, idx, rem - coins[idx], memo);
    return memo[idx][rem];
}
```

| Time | Space |
|------|-------|
| O(N × amount) | O(N × amount) |

---

## Approach 3 — Bottom-Up 1D DP — O(N × amount) ⭐ OPTIMAL

```cpp
int change(int amount, vector<int>& coins) {
    vector<int> dp(amount + 1, 0);
    dp[0] = 1;  // One way to make 0: use nothing
    
    for (int coin : coins) {                    // OUTER: coins (combinations!)
        for (int j = coin; j <= amount; j++) {  // LEFT-TO-RIGHT: unbounded (reuse ok)
            dp[j] += dp[j - coin];
        }
    }
    
    return dp[amount];
}
```

| Time | Space |
|------|-------|
| O(N × amount) | O(amount) |

**Left-to-right vs Right-to-left:**
- Left-to-right = unbounded (can reuse coins) ← THIS PROBLEM
- Right-to-left = 0/1 (each item once) ← Partition Subset Sum

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute recursion | Exponential | O(amount) | TLE |
| Memoization | O(N × amount) | O(N × amount) | Top-down |
| 1D DP | O(N × amount) | O(amount) | Optimal ⭐ |

---

## Similar Problems
- [Coin Change (LC #322)](https://leetcode.com/problems/coin-change/) — min coins
- [Combination Sum IV (LC #377)](https://leetcode.com/problems/combination-sum-iv/) — permutations

## Related Patterns
- [Knapsack](../../Patterns/45_Knapsack.md)

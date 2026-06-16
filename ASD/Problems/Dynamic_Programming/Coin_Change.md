# Coin Change — LC #322

**Pattern:** Unbounded Knapsack  
**Difficulty:** Medium  
**Companies:** Amazon, Google, Microsoft, Meta  
**Link:** [LeetCode #322](https://leetcode.com/problems/coin-change/)

---

## Problem Statement

Given an integer array `coins` representing coin denominations and an integer `amount`, return the fewest number of coins needed to make up that amount. If impossible, return `-1`. You have unlimited supply of each coin.

### Examples

```
Input:  coins = [1,5,11], amount = 15
Output: 3 (5+5+5)

Input:  coins = [2], amount = 3
Output: -1

Input:  coins = [1], amount = 0
Output: 0
```

### Constraints
- `1 <= coins.length <= 12`
- `1 <= coins[i] <= 2^31 - 1`
- `0 <= amount <= 10^4`

---

## 🔑 Core Intuition

> "At each amount, I have a CHOICE — which coin to use? Try each coin, recurse on remainder, pick the minimum. This is unbounded knapsack because each coin can be used unlimited times."

**Why Greedy FAILS:**
```
coins = [1, 5, 11], amount = 15
Greedy (biggest first): 11 + 1 + 1 + 1 + 1 = 5 coins ❌
Optimal:                 5 + 5 + 5           = 3 coins ✓

Greedy can't "look ahead" — it doesn't know that picking 11 
forces suboptimal choices later. We need DP to explore all paths.
```

**The recurrence:**
```
╔═══════════════════════════════════════════════════════════════════╗
║  minCoins(amount) = min over all coins c:  minCoins(amount-c)+1  ║
║                                                                   ║
║  Base: minCoins(0) = 0                                           ║
║  Invalid: minCoins(negative) = ∞                                 ║
║                                                                   ║
║  Recursion tree for coins=[1,5,11], amount=7:                    ║
║                                                                   ║
║                       7                                           ║
║                 /     |     \                                     ║
║            -1(6)    -5(2)   -11(❌)                              ║
║           /  |  \    / \                                         ║
║         5   1   ❌  1   ❌                                       ║
║        /|\  |       |                                            ║
║       4 0  0       0                                             ║
║       ...                                                         ║
║                                                                   ║
║  Many overlapping subproblems → DP!                              ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — Brute Force Recursion — O(N^amount) ❌ TLE

**Idea:** Try every coin at each step, recurse on remainder, return minimum.

**Why it's bad:** Exponential — amount=10000 with coins=[1,2,5] explores astronomical branches. Massive overlapping subproblems (e.g., amount=5 is computed from amount=6, amount=7, amount=10, etc.)

```cpp
int coinChange(vector<int>& coins, int amount) {
    if (amount == 0) return 0;
    if (amount < 0) return -1;
    
    int minCoins = INT_MAX;
    for (int coin : coins) {
        int sub = coinChange(coins, amount - coin);
        if (sub != -1) {
            minCoins = min(minCoins, sub + 1);
        }
    }
    
    return minCoins == INT_MAX ? -1 : minCoins;
}
```

| Time | Space |
|------|-------|
| O(N^amount) exponential | O(amount) recursion depth |

---

## Approach 2 — Top-Down Memoization — O(amount × N)

**Intuition:** The recursive solution recomputes `coinChange(5)`, `coinChange(3)` etc. hundreds of times. Cache the result for each amount → each subproblem solved only ONCE.

```cpp
int coinChange(vector<int>& coins, int amount) {
    vector<int> memo(amount + 1, -2);  // -2 = not computed yet
    return dp(coins, amount, memo);
}

int dp(vector<int>& coins, int amount, vector<int>& memo) {
    if (amount == 0) return 0;
    if (amount < 0) return -1;
    if (memo[amount] != -2) return memo[amount];  // Already computed!
    
    int minCoins = INT_MAX;
    for (int coin : coins) {
        int sub = dp(coins, amount - coin, memo);
        if (sub != -1) {
            minCoins = min(minCoins, sub + 1);
        }
    }
    
    memo[amount] = (minCoins == INT_MAX) ? -1 : minCoins;
    return memo[amount];
}
```

| Time | Space |
|------|-------|
| O(amount × N) | O(amount) memo + O(amount) stack |

**Key insight:** There are only `amount` unique subproblems. Each is solved once in O(N) time → total O(amount × N).

---

## Approach 3 — Bottom-Up Tabulation — O(amount × N) ⭐ OPTIMAL

**Intuition:** Instead of recursing top-down, fill table from amount=0 upward. Each cell `dp[a]` = minimum coins to make amount `a`. For each amount, try every coin — if we can reach `a` from `a-coin`, take `dp[a-coin] + 1`.

```cpp
int coinChange(vector<int>& coins, int amount) {
    // dp[i] = minimum coins to make amount i
    // Initialize to amount+1 (impossible sentinel — valid answer is always ≤ amount)
    vector<int> dp(amount + 1, amount + 1);
    dp[0] = 0;  // Base: 0 coins needed for amount 0
    
    for (int a = 1; a <= amount; a++) {
        for (int coin : coins) {
            if (coin <= a) {
                // "I used this coin, how many more do I need for the remainder?"
                dp[a] = min(dp[a], dp[a - coin] + 1);
            }
        }
    }
    
    return dp[amount] > amount ? -1 : dp[amount];
}
```

| Time | Space |
|------|-------|
| O(amount × N) | O(amount) |

---

## Visual Dry Run — Bottom-Up

```
coins = [1, 5, 11], amount = 15

Building dp[] left to right:

a=0:  dp[0] = 0  (base case)
a=1:  coin1: dp[0]+1=1  → dp[1]=1
a=2:  coin1: dp[1]+1=2  → dp[2]=2
a=3:  coin1: dp[2]+1=3  → dp[3]=3
a=4:  coin1: dp[3]+1=4  → dp[4]=4
a=5:  coin1: dp[4]+1=5, coin5: dp[0]+1=1 → dp[5]=1 ✓
a=6:  coin1: dp[5]+1=2, coin5: dp[1]+1=2 → dp[6]=2
...
a=10: coin1: dp[9]+1=6, coin5: dp[5]+1=2 → dp[10]=2
a=11: coin1: dp[10]+1=3, coin5: dp[6]+1=3, coin11: dp[0]+1=1 → dp[11]=1
...
a=15: coin1: dp[14]+1=5, coin5: dp[10]+1=3, coin11: dp[4]+1=5 → dp[15]=3

Answer: 3 (using 5+5+5)
```

---

## Why Bottom-Up > Top-Down here

| Aspect | Top-Down | Bottom-Up |
|--------|----------|-----------|
| Stack overflow? | Yes for large amount | No |
| Cache overhead | Hash map or sparse | Simple array |
| Constant factor | Higher (recursion) | Lower (just loops) |
| Both O(amount × N) | ✓ | ✓ |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute force recursion | O(N^amount) | O(amount) | Exponential, TLE |
| Top-down memoization | O(amount × N) | O(amount) | Good but stack-heavy |
| Bottom-up tabulation | O(amount × N) | O(amount) | Optimal ⭐ |

---

## Edge Cases
- `amount = 0` → return 0 (no coins needed)
- Single coin `[2]`, odd amount → return -1
- `coins = [1]` → answer is always `amount`

---

## Similar Problems
- [Coin Change II (LC #518)](https://leetcode.com/problems/coin-change-ii/) — count ways (not min)
- [Perfect Squares (LC #279)](https://leetcode.com/problems/perfect-squares/) — coins = [1,4,9,16,...]
- [Minimum Cost For Tickets (LC #983)](https://leetcode.com/problems/minimum-cost-for-tickets/)

## Related Patterns
- [DP Unbounded Knapsack](../../Patterns/46_DP_Unbounded_Knapsack.md)

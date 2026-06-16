# Rod Cutting — Classic DP

**Pattern:** Unbounded Knapsack  
**Difficulty:** Medium  
**Companies:** Amazon, De Shaw  
**Link:** [GeeksforGeeks](https://www.geeksforgeeks.org/problems/rod-cutting0840/1)

---

## Problem Statement

Given a rod of length `n` and prices for each piece length 1..n, find maximum revenue obtainable by cutting the rod.

### Examples

```
Input: n=8, price=[1,5,8,9,10,17,17,20]
Output: 22  (cut into pieces of length 2+6 → 5+17=22)
```

---

## Intuition

> **🔑 Hook: "Unbounded Knapsack — each cut length can be used UNLIMITED times. dp[i] = max revenue for rod of length i. At every length, try every possible first cut."**

```
╔══════════════════════════════════════════════════════════════════╗
║  WHY is this different from 0/1 Knapsack?                       ║
║                                                                  ║
║  0/1 Knapsack: each item used AT MOST once.                     ║
║  Unbounded:   each item used ANY number of times.               ║
║                                                                  ║
║  Rod can be cut into piece of length 2 MULTIPLE times.         ║
║  A rod of length 8 could be: 2+2+2+2 = four pieces of 2.      ║
║                                                                  ║
║  Recurrence: dp[i] = max { price[j-1] + dp[i-j] }             ║
║                           for j = 1 to i                        ║
║                                                                  ║
║  dp[i-j] is allowed to use the SAME cut lengths again          ║
║  (that's what makes it unbounded).                              ║
║                                                                  ║
║  TRACE: n=4, price=[1,5,8,9] (len 1→1¢, 2→5¢, 3→8¢, 4→9¢)   ║
║                                                                  ║
║  dp[0] = 0                                                       ║
║  dp[1] = price[0] + dp[0] = 1+0 = 1                            ║
║  dp[2] = max(price[0]+dp[1], price[1]+dp[0]) = max(1+1, 5+0)  ║
║        = max(2, 5) = 5   (best: one piece of length 2)         ║
║  dp[3] = max(price[0]+dp[2], price[1]+dp[1], price[2]+dp[0])  ║
║        = max(1+5, 5+1, 8+0) = max(6, 6, 8) = 8                ║
║  dp[4] = max(price[0]+dp[3], price[1]+dp[2],                   ║
║              price[2]+dp[1], price[3]+dp[0])                    ║
║        = max(1+8, 5+5, 8+1, 9+0) = max(9,10,9,9) = 10        ║
║          ↑ best: two pieces of length 2                         ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — Brute Force Recursion — O(2^N)

**Idea:** At each position, try every possible cut length and recurse on remaining rod.

```cpp
int rodCutting(vector<int>& price, int n) {
    if (n == 0) return 0;
    
    int maxVal = INT_MIN;
    for (int i = 1; i <= n; i++) {
        maxVal = max(maxVal, price[i-1] + rodCutting(price, n - i));
    }
    return maxVal;
}
```

| Time | Space |
|------|-------|
| O(2^N) | O(N) stack |

---

## Approach 2 — Memoization — O(N²)

```cpp
int rodCutting(vector<int>& price, int n) {
    vector<int> memo(n + 1, -1);
    return solve(price, n, memo);
}

int solve(vector<int>& price, int n, vector<int>& memo) {
    if (n == 0) return 0;
    if (memo[n] != -1) return memo[n];
    
    int maxVal = INT_MIN;
    for (int i = 1; i <= n; i++)
        maxVal = max(maxVal, price[i-1] + solve(price, n-i, memo));
    
    return memo[n] = maxVal;
}
```

| Time | Space |
|------|-------|
| O(N²) | O(N) |

---

## Approach 3 — Bottom-Up DP — O(N²) ⭐ OPTIMAL

```cpp
int rodCutting(vector<int>& price, int n) {
    vector<int> dp(n + 1, 0);
    
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= i; j++) {
            dp[i] = max(dp[i], price[j-1] + dp[i-j]);
        }
    }
    
    return dp[n];
}
```

| Time | Space |
|------|-------|
| O(N²) | O(N) |

---

## Approach 3b — As Unbounded Knapsack

```cpp
int rodCutting(vector<int>& price, int n) {
    // Treat each length as an "item" with weight=length, value=price[length-1]
    vector<int> dp(n + 1, 0);
    
    for (int len = 1; len <= n; len++) {       // Each item (piece length)
        for (int j = len; j <= n; j++) {       // Unbounded: LEFT-TO-RIGHT
            dp[j] = max(dp[j], dp[j - len] + price[len - 1]);
        }
    }
    
    return dp[n];
}
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute recursion | O(2^N) | O(N) | TLE |
| Memoization | O(N²) | O(N) | Top-down |
| Bottom-up DP | O(N²) | O(N) | Optimal ⭐ |

---

## Similar Problems
- [Coin Change (LC #322)](https://leetcode.com/problems/coin-change/)
- [Integer Break (LC #343)](https://leetcode.com/problems/integer-break/)

## Related Patterns
- [Knapsack](../../Patterns/45_Knapsack.md)

# Stock Buy and Sell II/III/IV — LC #122, #123, #188

**Pattern:** State Machine DP  
**Difficulty:** Medium/Hard  
**Companies:** Amazon, Google, Goldman Sachs  
**Link:** [LC #122](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/) / [LC #123](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iii/) / [LC #188](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iv/)

---

## Problem Statement

Given stock prices for each day:
- **II:** Unlimited transactions. Max profit?
- **III:** At most 2 transactions. Max profit?
- **IV:** At most k transactions. Max profit?

(You must sell before buying again.)

### Examples

```
Input:  prices = [7,1,5,3,6,4] (LC 122)
Output: 7  (buy@1 sell@5, buy@3 sell@6 → 4+3=7)

Input:  prices = [3,3,5,0,0,3,1,4] (LC 123, k=2)
Output: 6  (buy@0 sell@5=3, buy@1 sell@4=3 → 6)
```

---

## Intuition

> **🔑 Hook: "State Machine: at each day you're either HOLDING stock or NOT. Track states for each allowed transaction. Transitions: buy/sell/cooldown."**

```
╔═══════════════════════════════════════════════════════════════════╗
║  STATE MACHINE FOR k TRANSACTIONS                                 ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  States: (transaction_number, holding_or_not)                    ║
║                                                                   ║
║  For k=2:                                                        ║
║    buy1  = max profit after 1st buy                              ║
║    sell1 = max profit after 1st sell                             ║
║    buy2  = max profit after 2nd buy                              ║
║    sell2 = max profit after 2nd sell                             ║
║                                                                   ║
║  Transitions on day i (price p):                                 ║
║    buy1  = max(buy1, -p)          (buy fresh or hold)           ║
║    sell1 = max(sell1, buy1 + p)   (sell 1st or hold)            ║
║    buy2  = max(buy2, sell1 - p)   (buy 2nd using 1st profit)   ║
║    sell2 = max(sell2, buy2 + p)   (sell 2nd or hold)            ║
║                                                                   ║
║  Answer: sell2                                                   ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## LC 122 — Unlimited Transactions

### Approach 1: Brute Force (Recursion) — O(2^N)

```cpp
int maxProfit(vector<int>& prices) {
    return solve(prices, 0, false);
}
int solve(vector<int>& prices, int i, bool holding) {
    if (i == prices.size()) return 0;
    int skip = solve(prices, i+1, holding);
    if (holding) return max(skip, prices[i] + solve(prices, i+1, false));   // sell
    else         return max(skip, -prices[i] + solve(prices, i+1, true));   // buy
}
```

### Approach 2: Greedy — O(N) ⭐ OPTIMAL

```cpp
int maxProfit(vector<int>& prices) {
    int profit = 0;
    for (int i = 1; i < prices.size(); i++) {
        if (prices[i] > prices[i-1]) {
            profit += prices[i] - prices[i-1];  // Capture every upswing
        }
    }
    return profit;
}
```

## LC 123 — At Most 2 Transactions

```cpp
int maxProfit(vector<int>& prices) {
    int buy1 = INT_MIN, sell1 = 0;
    int buy2 = INT_MIN, sell2 = 0;
    
    for (int p : prices) {
        buy1 = max(buy1, -p);
        sell1 = max(sell1, buy1 + p);
        buy2 = max(buy2, sell1 - p);
        sell2 = max(sell2, buy2 + p);
    }
    
    return sell2;
}
```

## LC 188 — At Most k Transactions (General)

```cpp
int maxProfit(int k, vector<int>& prices) {
    int n = prices.size();
    if (n == 0 || k == 0) return 0;
    
    // If k >= n/2, unlimited transactions
    if (k >= n / 2) {
        int profit = 0;
        for (int i = 1; i < n; i++)
            profit += max(0, prices[i] - prices[i-1]);
        return profit;
    }
    
    // buy[j] = max profit with j transactions, currently holding
    // sell[j] = max profit with j transactions, not holding
    vector<int> buy(k + 1, INT_MIN), sell(k + 1, 0);
    
    for (int p : prices) {
        for (int j = 1; j <= k; j++) {
            buy[j] = max(buy[j], sell[j-1] - p);
            sell[j] = max(sell[j], buy[j] + p);
        }
    }
    
    return sell[k];
}
```

---

## Complexity

| Variant | Time | Space |
|---------|------|-------|
| LC 122 (unlimited) | O(N) | O(1) |
| LC 123 (k=2) | O(N) | O(1) |
| LC 188 (k) | O(N×K) | O(K) |

---

## Similar Problems
- [Best Time to Buy Stock (LC #121)](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) — single transaction
- [Best Time with Cooldown (LC #309)](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/)
- [Best Time with Fee (LC #714)](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-transaction-fee/)

## Related Patterns
- [DP Stock](../../Patterns/48_DP_Stock.md)

# 49 — DP: Stock Problems (State Machine DP)

> **Recognize me when:** you buy and sell a stock under some rule — **one transaction, unlimited, at most K, with cooldown, or with a fee** — and must maximize profit. All variants are one **state-machine DP**: you're either *holding* a share or *not holding*, and you transition between those states each day.

---

## The Idea

Model two daily states:
- **hold** = max profit if you currently own a share.
- **cash** = max profit if you currently own no share.

Each day you either keep your state or transition (buy moves cash→hold, sell moves hold→cash). Different rules just tweak the transitions.

```mermaid
stateDiagram-v2
    [*] --> cash
    cash --> hold: buy (−price)
    hold --> cash: sell (+price)
    cash --> cash: rest
    hold --> hold: rest
```

> **One mental model for all six variants.** Once you see "hold vs cash" as a state machine, cooldown adds a delay before re-buying, a fee subtracts on sell, and K-transactions adds a transaction-count dimension. Memorize the machine, not six separate solutions.

---

## Variant 1 — Single Transaction (LC #121)

Track the minimum price so far; profit = best `price − minSoFar`.

```cpp
int maxProfit1(vector<int>& p) {
    int minPrice = INT_MAX, best = 0;
    for (int x : p) {
        minPrice = min(minPrice, x);          // cheapest day to have bought
        best = max(best, x - minPrice);       // sell today at best profit
    }
    return best;
}
```

---

## Variant 2 — Unlimited Transactions (LC #122)

Grab every upward step. Equivalent to the state machine with free re-buying.

```cpp
int maxProfitUnlimited(vector<int>& p) {
    int profit = 0;
    for (int i = 1; i < (int)p.size(); i++)
        if (p[i] > p[i-1]) profit += p[i] - p[i-1];   // capture each rise
    return profit;
}
```

---

## Variant 3 — With Cooldown (LC #309)

After selling you must **rest one day** before buying again. Add a `cooldown` state.

```cpp
int maxProfitCooldown(vector<int>& p) {
    int hold = INT_MIN, cash = 0, cooldown = 0;
    for (int x : p) {
        int prevCash = cash;
        cash = max(cash, hold + x);           // sell today (or stay in cash)
        hold = max(hold, cooldown - x);       // buy today (only from cooldown)
        cooldown = prevCash;                  // yesterday's cash → today's cooldown
    }
    return max(cash, cooldown);
}
```

```mermaid
flowchart LR
    note["Cooldown blocks buying the day after a sell.<br/>hold can only be entered from the cooldown state, not directly from cash."]
```

---

## Variant 4 — With Transaction Fee (LC #714)

Subtract the fee once per completed transaction (on sell).

```cpp
int maxProfitFee(vector<int>& p, int fee) {
    int hold = INT_MIN, cash = 0;
    for (int x : p) {
        cash = max(cash, hold + x - fee);     // sell: pay the fee
        hold = max(hold, cash - x);           // buy
    }
    return cash;
}
```

---

## Variant 5 — At Most K Transactions (LC #188 / #123 for K=2)

Add a dimension for the number of transactions used. `buy[k]`/`sell[k]` track the best profit having started/finished `k` transactions.

```cpp
int maxProfitK(int K, vector<int>& p) {
    if (p.empty()) return 0;
    if (K > (int)p.size() / 2)                // K large ⇒ effectively unlimited
        return maxProfitUnlimited(p);
    vector<int> buy(K + 1, INT_MIN), sell(K + 1, 0);
    for (int x : p)
        for (int k = 1; k <= K; k++) {
            buy[k]  = max(buy[k],  sell[k-1] - x);   // open k-th transaction
            sell[k] = max(sell[k], buy[k] + x);      // close k-th transaction
        }
    return sell[K];
}
```

```mermaid
flowchart LR
    note["K-transaction = state machine × transaction-count axis.<br/>If K ≥ n/2, the cap is irrelevant → fall back to the unlimited greedy."]
```

> **The K ≥ n/2 shortcut.** With at most `n/2` profitable up-moves possible, any larger K behaves like unlimited transactions — collapse to the O(n) greedy and skip the O(nK) table.

---

## Stock Variants — Cheat Sheet

| Variant | Rule | Key state change |
|---|---|---|
| #121 | one transaction | track min price |
| #122 | unlimited | sum positive deltas |
| #309 | cooldown | extra cooldown state |
| #714 | fee | subtract fee on sell |
| #123 / #188 | ≤ 2 / ≤ K | transaction-count axis |

---

## Recognition Signals

- "Buy and sell stock to maximize profit."
- Constraints like "at most K transactions," "cooldown," "transaction fee."
- "Hold vs not hold" decision repeated over a timeline.
- Any timeline where each step toggles between two (or few) states.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Best Time to Buy and Sell Stock (LC #121) | Easy | Single transaction |
| Best Time II (LC #122) | Medium | Unlimited |
| With Cooldown (LC #309) | Medium | Cooldown state |
| With Transaction Fee (LC #714) | Medium | Fee on sell |
| III — at most 2 (LC #123) | Hard | K = 2 |
| IV — at most K (LC #188) | Hard | General K |

---

## Related Files
- Patterns: [DP Fibonacci/Linear](44_DP_Fibonacci_Linear.md), [Greedy (General)](36_Greedy_General.md), [Kadane's](07_Kadanes_Subarray.md)
- Concepts: [Dynamic Programming Concepts](../Concepts/Dynamic_Programming_Concepts.md)
- Problems: [Dynamic Programming](../Problems/Dynamic_Programming/README.md)

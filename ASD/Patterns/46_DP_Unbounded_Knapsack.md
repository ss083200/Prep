# 46 — DP: Unbounded Knapsack

> **Recognize me when:** items can be used an **unlimited number of times** to reach a target or maximize value — coin change (ways/fewest coins), rod cutting, perfect squares, integer break. The tell vs 0/1 knapsack: **the same item repeats**, so the transition looks at the *current* row and you iterate capacity **forward**.

---

## The Idea

Same take-or-skip structure as 0/1 knapsack, but after taking an item you may **take it again** — so the "take" branch references the current state, not the previous item's.

```mermaid
flowchart LR
    note["0/1: dp[i][w] uses dp[i-1][...] (item once).<br/>Unbounded: dp[w] uses dp[w - coin] of the CURRENT pass (item reused)."]
```

> **The single-line difference from 0/1:** iterate capacity **forward** (`low → high`) in the 1-D form. That lets `dp[w - coin]` already include the current coin, enabling repeated use.

---

## Worked Example — Coin Change: Fewest Coins (LC #322)

`dp[a]` = minimum coins to make amount `a`. For each coin, `dp[a] = min(dp[a], dp[a - coin] + 1)`.

```cpp
int coinChange(vector<int>& coins, int amount) {
    vector<int> dp(amount + 1, INT_MAX);
    dp[0] = 0;                                       // 0 coins make amount 0
    for (int coin : coins)
        for (int a = coin; a <= amount; a++)         // FORWARD → reuse coin
            if (dp[a - coin] != INT_MAX)
                dp[a] = min(dp[a], dp[a - coin] + 1);
    return dp[amount] == INT_MAX ? -1 : dp[amount];
}
```

```mermaid
flowchart TD
    A["dp[a] = min over coins of dp[a-coin] + 1"]
    B["base dp[0] = 0"]
    A --> C["forward sweep lets the same coin be used again"]
```

---

## Worked Example — Coin Change II: Count Ways (LC #518)

`dp[a]` = number of **combinations** summing to `a`. Loop **coins outer, amount inner** to count combinations (not permutations).

```cpp
int change(int amount, vector<int>& coins) {
    vector<int> dp(amount + 1, 0);
    dp[0] = 1;                                       // one way: pick nothing
    for (int coin : coins)                           // coin OUTER
        for (int a = coin; a <= amount; a++)         // amount INNER
            dp[a] += dp[a - coin];                   // ways using this coin
    return dp[amount];
}
```

```mermaid
flowchart LR
    note["Coins OUTER, amount INNER → COMBINATIONS (order ignored): {1,2}=={2,1}.<br/>Amount OUTER, coins INNER → PERMUTATIONS (order counts)."]
```

> **Loop order decides combinations vs permutations.** This is the single most error-prone detail in unbounded counting DP. Fixing a coin before sweeping amounts ensures each combination is counted once.

---

## Worked Example — Combination Sum IV (Permutations, LC #377)

Order **matters** here, so flip the loops: amount outer, numbers inner.

```cpp
int combinationSum4(vector<int>& nums, int target) {
    vector<unsigned> dp(target + 1, 0);
    dp[0] = 1;
    for (int a = 1; a <= target; a++)                // amount OUTER
        for (int x : nums)                           // numbers INNER
            if (x <= a) dp[a] += dp[a - x];          // counts ordered sequences
    return dp[target];
}
```

---

## More of the Family

```cpp
// Perfect Squares (LC #279): fewest squares summing to n — unbounded "coins" = 1,4,9,...
int numSquares(int n) {
    vector<int> dp(n + 1, INT_MAX);
    dp[0] = 0;
    for (int i = 1; i * i <= n; i++)
        for (int a = i * i; a <= n; a++)
            dp[a] = min(dp[a], dp[a - i*i] + 1);
    return dp[n];
}
```

- **Rod Cutting:** maximize value cutting a rod into pieces (price per length, reusable lengths).
- **Integer Break (LC #343):** maximize product of a sum's parts.

---

## 0/1 vs Unbounded — Cheat Sheet

| | 0/1 Knapsack | Unbounded Knapsack |
|---|---|---|
| Item usage | at most once | unlimited |
| 1-D capacity loop | **backward** | **forward** |
| Transition row | previous item (`i-1`) | current pass |
| Examples | subset sum, partition | coin change, rod cut |

---

## Recognition Signals

- "Unlimited supply / use items as many times as you want."
- "Coin change," "rod cutting," "perfect squares," "min/max with repetition."
- "Number of ways to make a target" (watch combination vs permutation).
- Repetition allowed → forward capacity sweep.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Coin Change (LC #322) | Medium | Fewest coins |
| Coin Change II (LC #518) | Medium | Count combinations |
| Combination Sum IV (LC #377) | Medium | Count permutations |
| Perfect Squares (LC #279) | Medium | Fewest squares |
| Integer Break (LC #343) | Medium | Max product |
| Rod Cutting (GFG) | Medium | Max value |

---

## Related Files
- Patterns: [0/1 Knapsack](45_DP_01_Knapsack.md), [DP Fibonacci/Linear](44_DP_Fibonacci_Linear.md), [Backtracking: Subsets/Perms](33_Backtracking_Subsets_Perms.md)
- Concepts: [Dynamic Programming Concepts](../Concepts/Dynamic_Programming_Concepts.md)
- Problems: [Dynamic Programming](../Problems/Dynamic_Programming/README.md)

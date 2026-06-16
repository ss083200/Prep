# 45 — DP: 0/1 Knapsack

> **Recognize me when:** you have items each usable **at most once**, and must choose a subset to **maximize value under a capacity** or **hit an exact total** — subset sum, equal-partition, target sum, last stone weight II. The signature is a **2-D state `dp[item][capacity]`** with a take-or-skip choice.

---

## The Idea

For each item you make one binary decision: **take it** (gain value, lose its weight from capacity) or **skip it**. Tabulate over `(items considered, remaining capacity)`.

```mermaid
flowchart TD
    State["dp[i][w] = best using items 0..i-1 with capacity w"]
    State --> Skip["skip item i-1: dp[i-1][w]"]
    State --> Take["take item i-1: val[i-1] + dp[i-1][w - wt[i-1]]"]
    Skip --> Max["dp[i][w] = max(skip, take)"]
    Take --> Max
```

> **"0/1" = each item once:** that's why the transition looks back at row `i-1` (the *previous* item set), never `i`. Reusing the same row would allow taking an item multiple times — that's *unbounded* knapsack (see [46](46_DP_Unbounded_Knapsack.md)).

---

## Template — Classic 0/1 Knapsack

```cpp
int knapsack(vector<int>& wt, vector<int>& val, int W) {
    int n = wt.size();
    vector<vector<int>> dp(n + 1, vector<int>(W + 1, 0));
    for (int i = 1; i <= n; i++)
        for (int w = 0; w <= W; w++) {
            dp[i][w] = dp[i-1][w];                        // skip item i-1
            if (wt[i-1] <= w)                             // can we afford it?
                dp[i][w] = max(dp[i][w],
                               val[i-1] + dp[i-1][w - wt[i-1]]);  // take it
        }
    return dp[n][W];
}
```

### Space-Optimized to 1-D (iterate capacity **backward**)

```cpp
int knapsack1D(vector<int>& wt, vector<int>& val, int W) {
    vector<int> dp(W + 1, 0);
    for (int i = 0; i < (int)wt.size(); i++)
        for (int w = W; w >= wt[i]; w--)                  // BACKWARD is essential
            dp[w] = max(dp[w], val[i] + dp[w - wt[i]]);
    return dp[W];
}
```

> **Why iterate capacity backward in 1-D:** going high→low ensures `dp[w - wt[i]]` still holds the *previous* item's value (not the current item's), preserving the "use each item once" rule. Forward iteration would let an item be picked repeatedly.

---

## Worked Example — Partition Equal Subset Sum (LC #416)

Can the array split into two equal-sum halves? Equivalent to: is there a subset summing to `total / 2`? A **subset-sum** (boolean knapsack) problem.

```cpp
bool canPartition(vector<int>& nums) {
    int sum = accumulate(nums.begin(), nums.end(), 0);
    if (sum & 1) return false;                            // odd total → impossible
    int target = sum / 2;
    vector<bool> dp(target + 1, false);
    dp[0] = true;                                         // empty subset hits 0
    for (int x : nums)
        for (int w = target; w >= x; w--)                 // backward
            dp[w] = dp[w] || dp[w - x];                   // skip OR take x
    return dp[target];
}
```

```mermaid
flowchart LR
    note["Reframe 'equal partition' as 'subset summing to total/2'.<br/>Boolean knapsack: dp[w] = reachable sum w using each number once."]
```

---

## Worked Example — Target Sum (LC #494)

Assign `+`/`−` to each number to reach `target`. Let `P` = positives, `N` = negatives: `P - N = target`, `P + N = sum` ⇒ `P = (sum + target) / 2`. Count subsets summing to `P` — a **counting** knapsack.

```cpp
int findTargetSumWays(vector<int>& nums, int target) {
    int sum = accumulate(nums.begin(), nums.end(), 0);
    if (abs(target) > sum || ((sum + target) & 1)) return 0;
    int P = (sum + target) / 2;
    vector<int> dp(P + 1, 0);
    dp[0] = 1;                                            // one way: empty
    for (int x : nums)
        for (int w = P; w >= x; w--)
            dp[w] += dp[w - x];                           // count ways
    return dp[P];
}
```

---

## The 0/1 Knapsack Family

| Problem | dp meaning | Transition flavor |
|---|---|---|
| Max value (classic) | best value ≤ capacity | `max(skip, take)` |
| Subset Sum / Partition | reachable? | `dp[w] |= dp[w-x]` |
| Count subsets (Target Sum) | # ways | `dp[w] += dp[w-x]` |
| Last Stone Weight II (LC #1049) | closest to sum/2 | subset-sum maximize |

---

## Recognition Signals

- "Choose a subset of items, each used **at most once**."
- "Maximize value within a weight/capacity limit."
- "Can we reach an exact sum / partition into equal halves?"
- "Count subsets achieving target" / assign ± signs.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Partition Equal Subset Sum (LC #416) | Medium | Subset sum |
| Target Sum (LC #494) | Medium | Count subsets |
| Last Stone Weight II (LC #1049) | Medium | Min difference |
| 0/1 Knapsack (GFG) | Medium | Classic value |
| Ones and Zeroes (LC #474) | Medium | 2-capacity knapsack |

---

## Related Files
- Patterns: [Unbounded Knapsack](46_DP_Unbounded_Knapsack.md), [DP Fibonacci/Linear](44_DP_Fibonacci_Linear.md), [Bitmask DP](52_DP_Bitmask.md)
- Concepts: [Dynamic Programming Concepts](../Concepts/Dynamic_Programming_Concepts.md)
- Problems: [Dynamic Programming](../Problems/Dynamic_Programming/README.md)

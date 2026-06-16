# Dynamic Programming — Foundational Concepts

> **Goal:** Build the mental model for DP from the ground up: recognize when DP applies, define state correctly, and transform a brute-force recursion into memoization and then tabulation — with space optimization as the final step.

---

## 1. What Makes a Problem "DP"?

Two properties must both hold:

1. **Optimal substructure** — the optimal answer is built from optimal answers to subproblems.
2. **Overlapping subproblems** — the same subproblems recur many times (so caching pays off).

```mermaid
flowchart TD
    Prob["Big problem"] --> S1["Subproblem A"]
    Prob --> S2["Subproblem B"]
    S1 --> S3["Subproblem C"]
    S2 --> S3
    note["Subproblem C is shared → overlapping → cache it once"]
```

If subproblems **don't** overlap (like merge sort's halves), it's divide-and-conquer, not DP. If you can't combine subproblem optima into the global optimum, DP doesn't apply (use greedy/search).

---

## 2. The Three Stages (always go in this order)

```mermaid
flowchart LR
    R["1. Recursion<br/>(brute force, correct but slow)"] --> M["2. Memoization<br/>(top-down + cache)"] --> T["3. Tabulation<br/>(bottom-up table)"] --> O["4. Space optimization<br/>(rolling array)"]
```

Master this pipeline once and **every** DP problem becomes mechanical. We'll demonstrate on **Fibonacci**, then generalize.

---

## 3. Stage 1 — Recursion (Define the Recurrence)

Write the relation as if a magic helper solves smaller cases.

```cpp
int fib(int n) {
    if (n <= 1) return n;            // base cases
    return fib(n - 1) + fib(n - 2); // recurrence
}
```

This is **exponential O(2ⁿ)** because the same calls repeat:

```mermaid
flowchart TD
    f5["fib(5)"] --> f4["fib(4)"]
    f5 --> f3a["fib(3)"]
    f4 --> f3b["fib(3)"]
    f4 --> f2a["fib(2)"]
    note["fib(3) computed twice, fib(2) three times → overlapping subproblems"]
```

> **State definition** is the single most important DP skill. Here state = `n` (one parameter). Ask: *"What minimal set of parameters uniquely identifies a subproblem?"* That set **is** your DP state.

---

## 4. Stage 2 — Memoization (Top-Down)

Add a cache keyed by the state. Compute each subproblem **once**.

```cpp
vector<int> memo;
int fib(int n) {
    if (n <= 1) return n;
    if (memo[n] != -1) return memo[n];     // already computed?
    return memo[n] = fib(n - 1) + fib(n - 2);
}
// caller: memo.assign(n + 1, -1);
```

- **Time O(n)** (each state solved once), **space O(n)** cache + O(n) recursion stack.
- Pros: write it almost directly from the recurrence; only computes states you actually need.
- Cons: recursion stack can overflow for deep states.

---

## 5. Stage 3 — Tabulation (Bottom-Up)

Fill a table from base cases upward, in an order where dependencies are ready first.

```cpp
int fib(int n) {
    if (n <= 1) return n;
    vector<int> dp(n + 1);
    dp[0] = 0; dp[1] = 1;                   // base cases
    for (int i = 2; i <= n; i++)
        dp[i] = dp[i - 1] + dp[i - 2];      // dependencies already filled
    return dp[n];
}
```

```mermaid
flowchart LR
    dp0["dp[0]=0"] --> dp2["dp[2]"]
    dp1["dp[1]=1"] --> dp2
    dp1 --> dp3["dp[3]"]
    dp2 --> dp3
    dp2 --> dp4["dp[4]"]
    dp3 --> dp4
    note["Fill left→right; each cell needs only earlier cells = the subproblem DAG"]
```

- No recursion stack → no overflow.
- You must figure out the **correct iteration order** (topological order of the subproblem DAG).

---

## 6. Stage 4 — Space Optimization

If `dp[i]` only depends on the last few entries, drop the full array.

```cpp
int fib(int n) {
    if (n <= 1) return n;
    int prev2 = 0, prev1 = 1;
    for (int i = 2; i <= n; i++) {
        int cur = prev1 + prev2;
        prev2 = prev1;
        prev1 = cur;
    }
    return prev1;                            // O(1) space
}
```

> **Rule:** if the transition reaches back only `k` rows, you need only `k+1` rolling rows. Common in grid DP (keep 2 rows) and knapsack (keep 1 row, iterate capacity backward).

---

## 7. The State-Definition Methodology

For any DP problem, answer these in order:

```mermaid
flowchart TD
    Q1["1. What is the state?<br/>(parameters identifying a subproblem)"] --> Q2["2. What is the transition?<br/>(how does a state depend on smaller states?)"]
    Q2 --> Q3["3. What are the base cases?"]
    Q3 --> Q4["4. What is the answer?<br/>(which state / aggregate)"]
    Q4 --> Q5["5. What iteration order makes dependencies ready?"]
```

**Worked example — Climbing Stairs (n steps, 1 or 2 at a time):**
- State: `dp[i]` = ways to reach step `i`.
- Transition: `dp[i] = dp[i-1] + dp[i-2]` (last move was 1 or 2 steps).
- Base: `dp[0] = 1, dp[1] = 1`.
- Answer: `dp[n]`.
- Order: ascending i. (Identical to Fibonacci!)

---

## 8. Common DP State Patterns

| Problem family | State shape | Example |
|---|---|---|
| Linear / 1D | `dp[i]` | Climbing stairs, House robber |
| Two sequences | `dp[i][j]` | LCS, Edit distance |
| Subset / capacity | `dp[i][w]` | 0/1 Knapsack, Subset sum |
| Interval | `dp[i][j]` over range | Matrix chain, Burst balloons |
| Grid | `dp[r][c]` | Unique paths, Min path sum |
| Bitmask | `dp[mask]` | TSP, assignment |
| State machine | `dp[i][state]` | Stock with cooldown |

> **Recognition tip:** counting ("how many ways"), optimization ("min/max cost"), and feasibility ("is it possible") over choices that can't be made greedily are the three big DP flavors.

---

## 9. Top-Down vs Bottom-Up — Which to Use?

| | Memoization (top-down) | Tabulation (bottom-up) |
|---|---|---|
| Ease of writing | Easier (mirror recurrence) | Needs order reasoning |
| Computes unused states | No (lazy) | Yes (all states) |
| Stack overflow risk | Yes (deep recursion) | No |
| Space optimization | Hard | Easy (rolling array) |

**Strategy:** write memoization first to verify correctness, then convert to tabulation if you need space optimization or hit stack limits.

---

## 10. Complexity Reasoning

DP time = **(number of states) × (work per transition)**.

- Fibonacci: n states × O(1) = O(n).
- LCS: n·m states × O(1) = O(n·m).
- Knapsack: n·W states × O(1) = O(n·W).
- Interval DP: n² states × O(n) split = O(n³).

Always compute this product to predict TLE before coding.

---

## Related Files
- Patterns: [DP Fibonacci/Linear](../Patterns/44_DP_Fibonacci_Linear.md), [0/1 Knapsack](../Patterns/45_DP_01_Knapsack.md), [DP Grid/Matrix](../Patterns/50_DP_Grid_Matrix.md)
- Problems: [Dynamic Programming](../Problems/Dynamic_Programming/README.md)
- Concepts: [Arrays & Strings](Arrays_and_Strings.md) (prefix sums are DP's cousin)

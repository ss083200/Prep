# 44 — DP: Fibonacci / Linear (1-D DP)

> **Recognize me when:** the answer for index `i` depends on a **constant number of previous indices** (`i-1`, `i-2`, …) — climbing stairs, house robber, decode ways, min cost. These are the gateway DP problems: one dimension, simple transition, easy to space-optimize to O(1).

---

## The Idea

Define `dp[i]` = answer considering the first `i` elements (or "ending at `i`"). Each `dp[i]` combines a few earlier states. Because only the last one or two states matter, you can roll variables.

```mermaid
flowchart LR
    dp0["dp[i-2]"] --> dpi["dp[i]"]
    dp1["dp[i-1]"] --> dpi
    note["Linear DP: dp[i] = f(dp[i-1], dp[i-2], ...). Constant look-back ⇒ O(1) space possible."]
```

---

## The Four-Step DP Method (applies to every DP file)

1. **State:** what does `dp[i]` mean?
2. **Transition:** how is `dp[i]` built from earlier states?
3. **Base case:** smallest inputs.
4. **Answer:** which state (or aggregate) is the result?

> **Recursion → memo → tabulation → O(1):** every linear DP can be written four ways. Always start from the recurrence; the iterative and space-optimized forms are mechanical rewrites of it.

---

## Worked Example — Climbing Stairs (LC #70)

`dp[i]` = ways to reach step `i`. You arrive from `i-1` (one step) or `i-2` (two steps): `dp[i] = dp[i-1] + dp[i-2]` — Fibonacci.

```mermaid
flowchart TD
    A["dp[i] = dp[i-1] + dp[i-2]"]
    B["base: dp[0]=1, dp[1]=1"]
    A --> C["only last two values needed → two variables"]
```

```cpp
// 1) Recursion + memo (top-down)
int climbMemo(int n, vector<int>& memo) {
    if (n <= 1) return 1;
    if (memo[n] != -1) return memo[n];
    return memo[n] = climbMemo(n-1, memo) + climbMemo(n-2, memo);
}
// 2) Tabulation (bottom-up)
int climbTab(int n) {
    if (n <= 1) return 1;
    vector<int> dp(n+1); dp[0]=dp[1]=1;
    for (int i = 2; i <= n; i++) dp[i] = dp[i-1] + dp[i-2];
    return dp[n];
}
// 3) Space-optimized O(1)
int climbStairs(int n) {
    int twoBack = 1, oneBack = 1;  // twoBack = dp[i-2], oneBack = dp[i-1]
    for (int i = 2; i <= n; i++) {
        int current = twoBack + oneBack;
        twoBack = oneBack;
        oneBack = current;
    }
    return oneBack;
}
```

---

## Worked Example — House Robber (LC #198)

Can't rob adjacent houses. `dp[i] = max(dp[i-1], dp[i-2] + nums[i])` — skip house `i`, or take it plus best up to `i-2`.

```cpp
int rob(vector<int>& nums) {
    int twoBack = 0, oneBack = 0;  // best sum up to i-2 and i-1

    for (int money : nums) {
        // Either skip this house (keep oneBack), or rob it (money + twoBack)
        int current = max(oneBack, twoBack + money);
        twoBack = oneBack;
        oneBack = current;
    }

    return oneBack;
}
```

> **House Robber II (circular, LC #213):** houses form a ring, so house 0 and n-1 are adjacent. Run the linear robber twice — once excluding the first house, once excluding the last — and take the max.

---

## Worked Example — Decode Ways (LC #91)

`dp[i]` = ways to decode `s[0..i-1]`. Add `dp[i-1]` if the single digit is valid (1–9), plus `dp[i-2]` if the two-digit number is 10–26.

```cpp
int numDecodings(string s) {
    int n = s.size();
    int twoBack = 1;                       // dp[0] = 1 (empty prefix = one way)
    int oneBack = (s[0] != '0') ? 1 : 0;  // dp[1]: first char valid if not '0'

    for (int i = 2; i <= n; i++) {
        int current = 0;

        // Option 1: decode the single digit s[i-1]
        if (s[i - 1] != '0') {
            current += oneBack;
        }

        // Option 2: decode the two-digit number s[i-2..i-1]
        int twoDigit = (s[i - 2] - '0') * 10 + (s[i - 1] - '0');
        if (twoDigit >= 10 && twoDigit <= 26) {
            current += twoBack;
        }

        twoBack = oneBack;
        oneBack = current;
    }
    return prev1;
}
```

---

## Recognition Signals

- "Number of ways to reach / climb / decode."
- "Max/min where you can't pick adjacent" (robber-style).
- Transition uses only `dp[i-1]` and `dp[i-2]` (constant look-back).
- 1-D array of choices with a simple recurrence.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Climbing Stairs (LC #70) | Easy | Fibonacci |
| Min Cost Climbing Stairs (LC #746) | Easy | Cost variant |
| House Robber (LC #198) | Medium | Skip-adjacent max |
| House Robber II (LC #213) | Medium | Circular |
| Decode Ways (LC #91) | Medium | Conditional transitions |
| Fibonacci / Tribonacci (LC #509 / #1137) | Easy | Linear recurrence |

---

## Related Files
- Patterns: [0/1 Knapsack DP](45_DP_01_Knapsack.md), [Tree DP](18_Tree_DP.md) (House Robber III), [Grid DP](50_DP_Grid_Matrix.md)
- Concepts: [Dynamic Programming Concepts](../Concepts/Dynamic_Programming_Concepts.md)
- Problems: [Dynamic Programming](../Problems/Dynamic_Programming/README.md)

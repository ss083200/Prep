# 51 — DP: Interval DP

> **Recognize me when:** the answer for a range `[i, j]` is built by **choosing a split point or a "last operation"** inside it — matrix-chain multiplication, burst balloons, palindrome partitioning, stone merging, removing boxes, minimum cost to cut. The state is `dp[i][j]` over a **sub-interval**, and you iterate by **increasing interval length**.

---

## The Idea

`dp[i][j]` = best answer for the subarray/substring from `i` to `j`. To compute it, try every **partition point `k`** (or "the element handled last") inside `[i, j]` and combine the two resulting sub-intervals.

```mermaid
flowchart TD
    Range["dp[i][j] over interval [i..j]"]
    Range --> Split["try every split k in [i..j]"]
    Split --> Combine["dp[i][k] ⊕ dp[k..j] + cost(combine)"]
    Combine --> Best["dp[i][j] = best over all k"]
```

> **Iterate by interval LENGTH, not by index.** `dp[i][j]` needs *shorter* intervals inside it, so you must fill all length-`L` intervals before length-`L+1`. Looping `i`/`j` directly (like other 2-D DP) computes cells before their dependencies are ready.

---

## Template — Interval DP Skeleton

```cpp
// dp[i][j] over interval [i..j]; fill by increasing length
int n = arr.size();
vector<vector<int>> dp(n, vector<int>(n, 0));
for (int len = 2; len <= n; len++)              // interval length
    for (int i = 0; i + len - 1 < n; i++) {
        int j = i + len - 1;
        dp[i][j] = INT_MAX;                      // or 0 / INT_MIN per problem
        for (int k = i; k < j; k++)             // split point
            dp[i][j] = min(dp[i][j],
                           dp[i][k] + dp[k+1][j] + cost(i, k, j));
    }
// answer is dp[0][n-1]
```

---

## Worked Example — Matrix Chain Multiplication

Minimize scalar multiplications to multiply a chain of matrices. `dp[i][j]` = min cost to multiply matrices `i..j`; `k` is the last multiplication split.

```cpp
int matrixChain(vector<int>& dims) {            // dims has n+1 entries for n matrices
    int n = dims.size() - 1;
    vector<vector<int>> dp(n, vector<int>(n, 0));
    for (int len = 2; len <= n; len++)
        for (int i = 0; i + len - 1 < n; i++) {
            int j = i + len - 1;
            dp[i][j] = INT_MAX;
            for (int k = i; k < j; k++) {
                int cost = dp[i][k] + dp[k+1][j]
                         + dims[i] * dims[k+1] * dims[j+1];   // cost to join the two
                dp[i][j] = min(dp[i][j], cost);
            }
        }
    return dp[0][n-1];
}
```

---

## Worked Example — Burst Balloons (LC #312)

Burst balloons for coins; bursting `k` gives `nums[i-1]*nums[k]*nums[j+1]`. Trick: let `k` be the **last** balloon burst in `(i, j)` so its neighbors are the *boundaries* (which survive until last).

```cpp
int maxCoins(vector<int>& nums) {
    int n = nums.size();
    vector<int> a(n + 2, 1);                    // pad both ends with 1
    for (int i = 0; i < n; i++) a[i+1] = nums[i];
    vector<vector<int>> dp(n + 2, vector<int>(n + 2, 0));
    for (int len = 1; len <= n; len++)
        for (int i = 1; i + len - 1 <= n; i++) {
            int j = i + len - 1;
            for (int k = i; k <= j; k++) {       // k burst LAST in (i..j)
                int coins = a[i-1] * a[k] * a[j+1]
                          + dp[i][k-1] + dp[k+1][j];
                dp[i][j] = max(dp[i][j], coins);
            }
        }
    return dp[1][n];
}
```

```mermaid
flowchart LR
    note["Think 'which balloon bursts LAST', not first.<br/>If k is last, a[i-1] and a[j+1] are still present → clean, independent subranges."]
```

> **"Last operation" reframing is the interval-DP superpower.** Choosing what happens *last* (last balloon, last cut, last merge) makes the two sub-intervals independent, which is exactly what DP needs. Picking "first" often leaves entangled state.

---

## Worked Example — Palindrome Partitioning II (LC #132)

Minimum cuts so every piece is a palindrome. `dp[i]` = min cuts for prefix ending at `i`; combine with an interval palindrome check.

```cpp
int minCut(string s) {
    int n = s.size();
    vector<vector<bool>> pal(n, vector<bool>(n, false));
    vector<int> dp(n, 0);
    for (int i = 0; i < n; i++) {
        int cuts = i;                            // worst case: cut before each char
        for (int j = 0; j <= i; j++)
            if (s[j] == s[i] && (i - j < 2 || pal[j+1][i-1])) {
                pal[j][i] = true;
                cuts = (j == 0) ? 0 : min(cuts, dp[j-1] + 1);
            }
        dp[i] = cuts;
    }
    return dp[n-1];
}
```

---

## The Interval-DP Family

| Problem | "Split / last op" choice |
|---|---|
| Matrix Chain Multiplication | last multiplication |
| Burst Balloons (#312) | last balloon burst |
| Minimum Cost to Cut a Stick (#1547) | last cut |
| Palindrome Partitioning II (#132) | last palindrome piece |
| Stone Merge / Min Cost to Merge (#1000) | last merge |
| Remove Boxes (#546) | last group removed (adds a 3rd dim) |
| Egg Drop (#887) | split floors |

---

## Recognition Signals

- "Merge / combine adjacent elements with a cost" until one remains.
- "Partition a string/array into pieces" optimally.
- "Burst / remove / cut" where order affects cost.
- Answer over `[i, j]` built from `[i, k]` and `[k+1, j]`.
- Naturally O(N³) (two endpoints × split point).

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Matrix Chain Multiplication (GFG) | Hard | Last split |
| Burst Balloons (LC #312) | Hard | Last burst |
| Minimum Cost to Cut a Stick (LC #1547) | Hard | Last cut |
| Palindrome Partitioning II (LC #132) | Hard | Min cuts |
| Minimum Cost to Merge Stones (LC #1000) | Hard | k-way merge |
| Stone Game variants (LC #877/#1140) | Medium/Hard | Interval game DP |
| Egg Drop (LC #887) | Hard | Floor split |

---

## Related Files
- Patterns: [LCS Variants](47_DP_LCS_Variants.md), [Grid DP](50_DP_Grid_Matrix.md), [Manacher (palindromes)](40_Manacher_Palindromes.md)
- Concepts: [Dynamic Programming Concepts](../Concepts/Dynamic_Programming_Concepts.md)
- Problems: [Dynamic Programming](../Problems/Dynamic_Programming/README.md)

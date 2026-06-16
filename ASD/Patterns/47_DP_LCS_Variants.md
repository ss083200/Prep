# 47 — DP: LCS Variants (Two-Sequence DP)

> **Recognize me when:** you compare **two strings/sequences** and ask "how similar / how to transform" — longest common subsequence, edit distance, shortest common supersequence, distinct subsequences, interleaving. The state is a **2-D grid `dp[i][j]`** over prefixes of the two inputs, with a **match-or-skip** transition.

---

## The Idea

Lay one string along the rows and the other along the columns. `dp[i][j]` answers the subproblem for `s1[0..i-1]` vs `s2[0..j-1]`. At each cell you either **match** the current characters (move diagonally) or **skip** one (move up/left).

```mermaid
flowchart TD
    Cell["dp[i][j] over prefixes s1[0..i-1], s2[0..j-1]"]
    Cell --> Match["chars equal: 1 + dp[i-1][j-1] (diagonal)"]
    Cell --> SkipA["skip s1 char: dp[i-1][j]"]
    Cell --> SkipB["skip s2 char: dp[i][j-1]"]
```

> **The diagonal is the 'match' move.** Equal characters let you consume both at once (`dp[i-1][j-1]`); unequal characters force you to drop one side (`dp[i-1][j]` or `dp[i][j-1]`). Almost every two-sequence DP is a variation on these three moves.

---

## Worked Example — Longest Common Subsequence (LC #1143)

```cpp
int longestCommonSubsequence(string a, string b) {
    int n = a.size(), m = b.size();
    vector<vector<int>> dp(n + 1, vector<int>(m + 1, 0));
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= m; j++) {
            if (a[i-1] == b[j-1])
                dp[i][j] = 1 + dp[i-1][j-1];               // match → take both
            else
                dp[i][j] = max(dp[i-1][j], dp[i][j-1]);    // skip one side
        }
    return dp[n][m];
}
```

```mermaid
flowchart LR
    note["dp[n][m] is the answer. Row 0 / col 0 = 0 (empty prefix matches nothing).<br/>Each cell only needs the row above + the cell to its left → 1-D rolling possible."]
```

> **Subsequence vs substring:** LCS allows gaps (not contiguous). For longest common *substring*, reset `dp[i][j] = 0` on a mismatch and track the global max — a small but crucial change.

---

## Worked Example — Edit Distance (LC #72)

Minimum insert/delete/replace to turn `a` into `b`. Three operations map to three neighbors.

```cpp
int minDistance(string a, string b) {
    int n = a.size(), m = b.size();
    vector<vector<int>> dp(n + 1, vector<int>(m + 1, 0));
    for (int i = 0; i <= n; i++) dp[i][0] = i;            // delete all of a
    for (int j = 0; j <= m; j++) dp[0][j] = j;            // insert all of b
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= m; j++) {
            if (a[i-1] == b[j-1])
                dp[i][j] = dp[i-1][j-1];                  // no op needed
            else
                dp[i][j] = 1 + min({ dp[i-1][j],          // delete from a
                                     dp[i][j-1],          // insert into a
                                     dp[i-1][j-1] });     // replace
        }
    return dp[n][m];
}
```

```mermaid
flowchart LR
    note["Delete = ↑ (dp[i-1][j]), Insert = ← (dp[i][j-1]), Replace = ↖ (dp[i-1][j-1]).<br/>Base row/col = cost of building from/into an empty string."]
```

---

## The LCS Family — One Pattern, Many Faces

| Problem | Built from LCS / edit grid |
|---|---|
| Longest Common Subsequence (#1143) | base pattern |
| Edit Distance (#72) | 3-op min |
| Shortest Common Supersequence (#1092) | `n + m − LCS` |
| Min Insert/Delete to make equal (#583) | `n + m − 2·LCS` |
| Distinct Subsequences (#115) | count ways, `dp[i][j] += dp[i-1][j-1]` on match |
| Longest Palindromic Subsequence (#516) | LCS of `s` and `reverse(s)` |
| Interleaving String (#97) | boolean grid over two sources |

> **Many "hard" problems are LCS in disguise.** Recognizing "subsequence of two strings" or "transform one string into another" instantly gives you the grid and the three moves — then you only tweak the transition (max → count → boolean).

---

## Distinct Subsequences (counting variant, LC #115)

```cpp
int numDistinct(string s, string t) {
    int n = s.size(), m = t.size();
    vector<vector<unsigned>> dp(n + 1, vector<unsigned>(m + 1, 0));
    for (int i = 0; i <= n; i++) dp[i][0] = 1;            // empty t: one way
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= m; j++) {
            dp[i][j] = dp[i-1][j];                        // skip s[i-1]
            if (s[i-1] == t[j-1])
                dp[i][j] += dp[i-1][j-1];                 // also use it as a match
        }
    return dp[n][m];
}
```

---

## Recognition Signals

- "Longest common subsequence / substring" of two strings.
- "Minimum operations to convert / make two strings equal."
- "Shortest common supersequence," "distinct subsequences," "interleaving."
- "Longest palindromic subsequence" (LCS with its reverse).
- Two inputs → think 2-D grid over prefixes.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Longest Common Subsequence (LC #1143) | Medium | Base grid |
| Edit Distance (LC #72) | Hard | 3-op min |
| Distinct Subsequences (LC #115) | Hard | Counting |
| Shortest Common Supersequence (LC #1092) | Hard | Reconstruct from LCS |
| Longest Palindromic Subsequence (LC #516) | Medium | LCS(s, rev s) |
| Interleaving String (LC #97) | Medium | Boolean grid |

---

## Related Files
- Patterns: [DP: LIS](48_DP_LIS.md), [DP: String Matching](54_DP_String_Matching.md), [Interval DP](51_DP_Interval.md)
- Concepts: [Dynamic Programming Concepts](../Concepts/Dynamic_Programming_Concepts.md), [Arrays and Strings](../Concepts/Arrays_and_Strings.md)
- Problems: [Dynamic Programming](../Problems/Dynamic_Programming/README.md)

# Distinct Subsequences — LC #115

**Pattern:** 2D DP  
**Difficulty:** Hard  
**Companies:** Google, Amazon  
**Link:** [LeetCode #115](https://leetcode.com/problems/distinct-subsequences/)

---

## Problem Statement

Given strings `s` and `t`, return the number of distinct subsequences of `s` which equal `t`.

### Examples

```
Input: s = "rabbbit", t = "rabbit"   Output: 3
Input: s = "babgbag", t = "bag"      Output: 5
```

---

## Intuition

> **🔑 Hook: "At each position in s, you have a choice: USE s[i] to match the current t[j] char, or SKIP s[i]. These two choices produce the transition."**

```
╔══════════════════════════════════════════════════════════════════╗
║  WHY those two transitions?                                     ║
║                                                                  ║
║  dp[i][j] = # ways to form t[0..j-1] using exactly s[0..i-1]   ║
║                                                                  ║
║  Consider s[i-1] vs t[j-1]:                                    ║
║                                                                  ║
║  Case A: s[i-1] == t[j-1]  (characters match)                  ║
║    Option 1: USE s[i-1] to match t[j-1]                        ║
║              → need to form t[0..j-2] from s[0..i-2]           ║
║              → dp[i-1][j-1] ways                                ║
║    Option 2: SKIP s[i-1], don't use it for this match          ║
║              → still need to form t[0..j-1] from s[0..i-2]     ║
║              → dp[i-1][j] ways                                  ║
║    Total: dp[i][j] = dp[i-1][j-1] + dp[i-1][j]                ║
║                                                                  ║
║  Case B: s[i-1] != t[j-1]  (no match)                          ║
║    Can only SKIP s[i-1]:                                        ║
║    dp[i][j] = dp[i-1][j]                                        ║
║                                                                  ║
║  TRACE: s="rabbbit", t="rabbit"                                 ║
║       ""  r  a  b  b  i  t                                      ║
║  ""    1  0  0  0  0  0  0                                      ║
║  r     1  1  0  0  0  0  0    ← s[0]='r' matches t[0]='r'     ║
║  a     1  1  1  0  0  0  0                                      ║
║  b     1  1  1  1  0  0  0                                      ║
║  b     1  1  1  2  1  0  0    ← 2nd 'b': dp[3][3]=dp[2][2]+dp[2][3]=1+1=2 ║
║  b     1  1  1  3  3  0  0    ← 3rd 'b': collects all ways    ║
║  i     1  1  1  3  3  3  0                                      ║
║  t     1  1  1  3  3  3  3  ← answer = 3 ✓                    ║
║                                                                  ║
║  Meaning: 3 ways to pick which of the 3 'b's to use for "bb". ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — Brute Force Recursion — O(2^M)

**Idea:** For each char in s, if it matches current t char → two choices: use it or skip it. If no match → must skip.

```cpp
int numDistinct(string s, string t) {
    return solve(s, t, 0, 0);
}

int solve(string& s, string& t, int i, int j) {
    if (j == t.size()) return 1;    // Fully matched t
    if (i == s.size()) return 0;    // Ran out of s
    
    int ways = solve(s, t, i+1, j); // Skip s[i]
    if (s[i] == t[j])
        ways += solve(s, t, i+1, j+1); // Use s[i] to match t[j]
    
    return ways;
}
```

| Time | Space |
|------|-------|
| O(2^M) | O(M) stack |

---

## Approach 2 — Memoization — O(M × N)

```cpp
int numDistinct(string s, string t) {
    vector<vector<int>> memo(s.size(), vector<int>(t.size(), -1));
    return solve(s, t, 0, 0, memo);
}

int solve(string& s, string& t, int i, int j, vector<vector<int>>& memo) {
    if (j == t.size()) return 1;
    if (i == s.size()) return 0;
    if (memo[i][j] != -1) return memo[i][j];
    
    int ways = solve(s, t, i+1, j, memo);
    if (s[i] == t[j]) ways += solve(s, t, i+1, j+1, memo);
    
    return memo[i][j] = ways;
}
```

| Time | Space |
|------|-------|
| O(M × N) | O(M × N) |

---

## Approach 3 — 2D DP Table — O(M × N)

```cpp
int numDistinct(string s, string t) {
    int m = s.size(), n = t.size();
    vector<vector<unsigned long long>> dp(m+1, vector<unsigned long long>(n+1, 0));
    
    // Empty t can always be formed (empty subsequence)
    for (int i = 0; i <= m; i++) dp[i][0] = 1;
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            dp[i][j] = dp[i-1][j];  // Skip s[i-1]
            if (s[i-1] == t[j-1])
                dp[i][j] += dp[i-1][j-1];  // Use s[i-1]
        }
    }
    
    return dp[m][n];
}
```

---

## Approach 4 — 1D DP (Space Optimized) — O(N) space ⭐ OPTIMAL

```cpp
int numDistinct(string s, string t) {
    int m = s.size(), n = t.size();
    vector<unsigned long long> dp(n + 1, 0);
    dp[0] = 1;  // Empty t matched by empty subsequence
    
    for (int i = 1; i <= m; i++) {
        // RIGHT-TO-LEFT (0/1 style: each s[i] used once per row)
        for (int j = n; j >= 1; j--) {
            if (s[i-1] == t[j-1])
                dp[j] += dp[j-1];
        }
    }
    
    return dp[n];
}
```

| Time | Space |
|------|-------|
| O(M × N) | O(N) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute recursion | O(2^M) | O(M) | TLE |
| Memoization | O(M×N) | O(M×N) | Top-down |
| 2D DP | O(M×N) | O(M×N) | Bottom-up |
| 1D DP | O(M×N) | O(N) | Optimal ⭐ |

---

## Similar Problems
- [Edit Distance (LC #72)](https://leetcode.com/problems/edit-distance/)
- [Longest Common Subsequence (LC #1143)](https://leetcode.com/problems/longest-common-subsequence/)

## Related Patterns
- [String DP](../../Patterns/49_String_DP.md)

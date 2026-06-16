# Wildcard Matching — LC #44

**Pattern:** 2D DP / String Matching  
**Difficulty:** Hard  
**Companies:** Google, Amazon, Meta  
**Link:** [LeetCode #44](https://leetcode.com/problems/wildcard-matching/)

---

## Problem Statement

Given string `s` and pattern `p` where `?` matches any single character and `*` matches any sequence (including empty), determine if they match.

### Examples

```
Input: s="aa", p="a"       Output: false
Input: s="aa", p="*"       Output: true
Input: s="cb", p="?a"      Output: false
Input: s="adceb", p="*a*b" Output: true
```

---

## Intuition

> **🔑 Hook: "Wildcard `*` matches ANY sequence. Think of it as a cursor that can stay still while consuming chars from s. dp[i-1][j] = consumed one more char while `*` is still active."**

```
╔════════════════════════════════════════════════════════════════╗
║  Wildcard vs Regex '*' — KEY DIFFERENCE:                ║
║                                                          ║
║  Regex  '*': zero/more of the PRECEDING element         ║
║    e.g. "a*" = "", "a", "aa", "aaa"...                ║
║    The preceding char 'a' is part of the pair.          ║
║                                                          ║
║  Wildcard '*': zero/more of ANY character               ║
║    e.g. "*" alone = "", "a", "abc", "xyz"...           ║
║    The '*' stands alone, no preceding context.          ║
║                                                          ║
║  Transitions for p[j-1] == '*':                         ║
║    Skip '*' (match empty): dp[i][j] = dp[i][j-1]       ║
║    Use '*' (consume one s char): dp[i][j] = dp[i-1][j] ║
║    WHY dp[i-1][j]? '*' is still active after consuming  ║
║    one char — it can keep consuming more from s.        ║
║                                                          ║
║  TRACE: s="adceb", p="*a*b"                           ║
║         ""  *  a  *  b                                  ║
║  ""       T  T  F  F  F   ← leading '*' matches empty   ║
║  a        F  T  T  T  F   ← '*' ate nothing, 'a' matched║
║  d        F  T  F  T  F   ← second '*' now active      ║
║  c        F  T  F  T  F                                 ║
║  e        F  T  F  T  F                                 ║
║  b        F  T  F  T  T   ← 'b' matched! answer=T ✓    ║
╔════════════════════════════════════════════════════════════════╗
```

---

## Approach 1 — Brute Force Recursion — O(2^(M+N))

```cpp
bool isMatch(string s, string p) {
    return solve(s, p, 0, 0);
}

bool solve(string& s, string& p, int i, int j) {
    if (j == p.size()) return i == s.size();
    if (i == s.size()) {
        // Remaining pattern must be all '*'
        while (j < p.size() && p[j] == '*') j++;
        return j == p.size();
    }
    
    if (p[j] == '*')
        return solve(s, p, i, j+1) || solve(s, p, i+1, j);  // Skip or consume
    
    if (p[j] == '?' || p[j] == s[i])
        return solve(s, p, i+1, j+1);
    
    return false;
}
```

| Time | Space |
|------|-------|
| O(2^(M+N)) | O(M+N) stack |

---

## Approach 2 — Memoization — O(M × N)

```cpp
bool isMatch(string s, string p) {
    vector<vector<int>> memo(s.size()+1, vector<int>(p.size()+1, -1));
    return solve(s, p, 0, 0, memo);
}

bool solve(string& s, string& p, int i, int j, vector<vector<int>>& memo) {
    if (j == p.size()) return i == s.size();
    if (i == s.size()) { while (j < p.size() && p[j]=='*') j++; return j == p.size(); }
    if (memo[i][j] != -1) return memo[i][j];
    
    bool res;
    if (p[j] == '*') res = solve(s, p, i, j+1, memo) || solve(s, p, i+1, j, memo);
    else if (p[j] == '?' || p[j] == s[i]) res = solve(s, p, i+1, j+1, memo);
    else res = false;
    
    return memo[i][j] = res;
}
```

| Time | Space |
|------|-------|
| O(M × N) | O(M × N) |

---

## Approach 3 — Bottom-Up 2D DP — O(M × N) ⭐ OPTIMAL

```cpp
bool isMatch(string s, string p) {
    int m = s.size(), n = p.size();
    vector<vector<bool>> dp(m + 1, vector<bool>(n + 1, false));
    dp[0][0] = true;
    
    // Leading '*' can match empty string
    for (int j = 1; j <= n; j++) {
        if (p[j-1] == '*') dp[0][j] = dp[0][j-1];
    }
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (p[j-1] == '*') {
                dp[i][j] = dp[i][j-1] || dp[i-1][j];
                // dp[i][j-1]: * matches empty
                // dp[i-1][j]: * matches one more char from s
            } else if (p[j-1] == '?' || p[j-1] == s[i-1]) {
                dp[i][j] = dp[i-1][j-1];
            }
        }
    }
    
    return dp[m][n];
}
```

| Time | Space |
|------|-------|
| O(M × N) | O(M × N) |

---

## Approach 4 — 1D Space Optimized — O(M × N) time, O(N) space

```cpp
bool isMatch(string s, string p) {
    int m = s.size(), n = p.size();
    vector<bool> dp(n + 1, false);
    dp[0] = true;
    for (int j = 1; j <= n; j++) if (p[j-1] == '*') dp[j] = dp[j-1];
    
    for (int i = 1; i <= m; i++) {
        bool prev = dp[0];  // dp[i-1][0]
        dp[0] = false;
        for (int j = 1; j <= n; j++) {
            bool temp = dp[j];
            if (p[j-1] == '*') dp[j] = dp[j-1] || dp[j];
            else if (p[j-1] == '?' || p[j-1] == s[i-1]) dp[j] = prev;
            else dp[j] = false;
            prev = temp;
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
| Brute recursion | O(2^(M+N)) | O(M+N) | TLE |
| Memoization | O(M×N) | O(M×N) | Top-down |
| 2D DP | O(M×N) | O(M×N) | Clear |
| 1D optimized | O(M×N) | O(N) | Best space ⭐ |

---

## Similar Problems
- [Regular Expression Matching (LC #10)](https://leetcode.com/problems/regular-expression-matching/)

## Related Patterns
- [String DP](../../Patterns/49_String_DP.md)

# Regular Expression Matching — LC #10

**Pattern:** 2D DP / String Matching  
**Difficulty:** Hard  
**Companies:** Google, Meta, Amazon  
**Link:** [LeetCode #10](https://leetcode.com/problems/regular-expression-matching/)

---

## Problem Statement

Given string `s` and pattern `p` (with `.` matching any single char and `*` matching zero or more of preceding element), implement full regex matching.

### Examples

```
Input: s="aa", p="a"       Output: false
Input: s="aa", p="a*"      Output: true
Input: s="ab", p=".*"      Output: true
```

---

## Intuition

> **🔑 Hook: "For `*`: zero-occurrences OR extend. The tricky case is `dp[i-1][j]` — it means `*` already matched something before, and now it matches one MORE character from s."**

```
╔════════════════════════════════════════════════════════════════╗
║  Transitions for p[j-1] == '*':                         ║
║                                                          ║
║  1. Use '*' ZERO times: dp[i][j] = dp[i][j-2]          ║
║     (pretend "x*" was never in pattern)                 ║
║     e.g. s="b", p="a*b"  → "a*" = nothing → match "b"  ║
║                                                          ║
║  2. Use '*' ONE MORE time (if chars compatible):         ║
║     dp[i][j] = dp[i-1][j]                              ║
║     condition: s[i-1] == p[j-2] OR p[j-2] == '.'       ║
║                                                          ║
║     WHY dp[i-1][j] and NOT dp[i-1][j-2]?               ║
║     Because '*' can match MORE! We consumed one char     ║
║     from s (moved i-1 → i) but kept '*' in play (j      ║
║     stays). This lets '*' eat additional characters.     ║
║                                                          ║
║  TRACE: s="aaa", p="a*"                                ║
║         ""  a  *                                        ║
║  ""      T  F  T   ← dp[0][2]=dp[0][0]=T (zero match)   ║
║  a       F  T  T   ← dp[1][2]: zero=dp[1][0]=F,         ║
║                        one+=dp[0][2]=T → T              ║
║  a       F  F  T   ← dp[2][2]: zero=F, one+=dp[1][2]=T  ║
║  a       F  F  T   ← dp[3][2]=T → answer: s matches a* ✓ ║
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
    
    bool firstMatch = (i < s.size() && (p[j] == '.' || p[j] == s[i]));
    
    if (j + 1 < p.size() && p[j+1] == '*') {
        // '*' → use 0 times OR match 1 and continue with '*'
        return solve(s, p, i, j+2) ||               // Zero matches
               (firstMatch && solve(s, p, i+1, j)); // One+ matches
    }
    
    return firstMatch && solve(s, p, i+1, j+1);
}
```

| Time | Space |
|------|-------|
| O(2^(M+N)) worst | O(M+N) stack |

---

## Approach 2 — Memoization — O(M × N)

```cpp
bool isMatch(string s, string p) {
    vector<vector<int>> memo(s.size()+1, vector<int>(p.size()+1, -1));
    return solve(s, p, 0, 0, memo);
}

bool solve(string& s, string& p, int i, int j, vector<vector<int>>& memo) {
    if (j == p.size()) return i == s.size();
    if (memo[i][j] != -1) return memo[i][j];
    
    bool firstMatch = (i < s.size() && (p[j] == '.' || p[j] == s[i]));
    
    bool result;
    if (j + 1 < p.size() && p[j+1] == '*')
        result = solve(s, p, i, j+2, memo) || (firstMatch && solve(s, p, i+1, j, memo));
    else
        result = firstMatch && solve(s, p, i+1, j+1, memo);
    
    return memo[i][j] = result;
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
    
    // Handle patterns like "a*", "a*b*" matching empty string
    for (int j = 2; j <= n; j++) {
        if (p[j-1] == '*') dp[0][j] = dp[0][j-2];
    }
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (p[j-1] == '*') {
                // Zero matches: skip "x*" → dp[i][j-2]
                dp[i][j] = dp[i][j-2];
                // One+ matches: consume s[i-1] if it matches p[j-2]
                if (p[j-2] == '.' || p[j-2] == s[i-1])
                    dp[i][j] = dp[i][j] || dp[i-1][j];
            } else {
                // Direct match or '.'
                if (p[j-1] == '.' || p[j-1] == s[i-1])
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

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute recursion | O(2^(M+N)) | O(M+N) | TLE |
| Memoization | O(M×N) | O(M×N) | Top-down |
| 2D DP | O(M×N) | O(M×N) | Bottom-up optimal ⭐ |

---

## Similar Problems
- [Wildcard Matching (LC #44)](https://leetcode.com/problems/wildcard-matching/)
- [Edit Distance (LC #72)](https://leetcode.com/problems/edit-distance/)

## Related Patterns
- [String DP](../../Patterns/49_String_DP.md)

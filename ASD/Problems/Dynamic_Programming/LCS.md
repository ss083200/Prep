# Longest Common Subsequence — LC #1143

**Pattern:** 2D DP  
**Difficulty:** Medium  
**Companies:** Amazon, Google, Microsoft  
**Link:** [LeetCode #1143](https://leetcode.com/problems/longest-common-subsequence/)

---

## Problem Statement

Given two strings `text1` and `text2`, return the length of their longest common subsequence. If none, return `0`.

A subsequence is derived by deleting some (or no) characters without changing order.

### Examples

```
Input:  text1 = "abcde", text2 = "ace"
Output: 3  (LCS = "ace")

Input:  text1 = "abc", text2 = "abc"
Output: 3

Input:  text1 = "abc", text2 = "def"
Output: 0
```

### Constraints
- `1 <= text1.length, text2.length <= 1000`

---

## Intuition

> **🔑 Hook: "Compare last chars: if equal, both contribute to LCS (1 + solve rest). If not, try dropping from either string and take the max."**

```
╔═══════════════════════════════════════════════════════════════════╗
║  2D DP TABLE — text1="abcde", text2="ace"                        ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  dp[i][j] = LCS of text1[0..i-1] and text2[0..j-1]             ║
║                                                                   ║
║  Recurrence:                                                      ║
║  if text1[i-1] == text2[j-1]:                                    ║
║      dp[i][j] = dp[i-1][j-1] + 1   (match! include it)         ║
║  else:                                                            ║
║      dp[i][j] = max(dp[i-1][j], dp[i][j-1])  (skip one)        ║
║                                                                   ║
║       ""  a  c  e                                                ║
║  ""  [ 0  0  0  0 ]                                             ║
║   a  [ 0  1  1  1 ]   a==a → dp[0][0]+1 = 1                   ║
║   b  [ 0  1  1  1 ]   b≠a,c,e → carry forward                  ║
║   c  [ 0  1  2  2 ]   c==c → dp[1][1]+1 = 2                   ║
║   d  [ 0  1  2  2 ]   d≠a,c,e → carry forward                  ║
║   e  [ 0  1  2  3 ]   e==e → dp[3][2]+1 = 3 ✓                 ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — Brute Force Recursion — O(2^(M+N)) ❌ TLE

**Idea:** Compare last characters. If match → include + recurse on both shortened. If not → try skipping from either string, take max.

```cpp
int longestCommonSubsequence(string text1, string text2) {
    return solve(text1, text2, text1.size(), text2.size());
}

int solve(string& s1, string& s2, int i, int j) {
    if (i == 0 || j == 0) return 0;
    
    if (s1[i-1] == s2[j-1])
        return 1 + solve(s1, s2, i-1, j-1);  // Match → take it
    
    return max(solve(s1, s2, i-1, j),   // Skip from text1
               solve(s1, s2, i, j-1));   // Skip from text2
}
```

| Time | Space |
|------|-------|
| O(2^(M+N)) | O(M+N) stack |

---

## Approach 2 — Top-Down Memoization — O(M×N)

**Intuition:** Only M×N unique subproblems. Each (i,j) pair solved once.

```cpp
int longestCommonSubsequence(string text1, string text2) {
    int m = text1.size(), n = text2.size();
    vector<vector<int>> memo(m + 1, vector<int>(n + 1, -1));
    return solve(text1, text2, m, n, memo);
}

int solve(string& s1, string& s2, int i, int j, vector<vector<int>>& memo) {
    if (i == 0 || j == 0) return 0;
    if (memo[i][j] != -1) return memo[i][j];
    
    if (s1[i-1] == s2[j-1])
        memo[i][j] = 1 + solve(s1, s2, i-1, j-1, memo);
    else
        memo[i][j] = max(solve(s1, s2, i-1, j, memo), solve(s1, s2, i, j-1, memo));
    
    return memo[i][j];
}
```

| Time | Space |
|------|-------|
| O(M×N) | O(M×N) |

---

## Approach 3 — Bottom-Up 2D DP — O(M×N) ⭐

```cpp
int longestCommonSubsequence(string text1, string text2) {
    int m = text1.size(), n = text2.size();
    vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (text1[i-1] == text2[j-1]) {
                dp[i][j] = dp[i-1][j-1] + 1;  // Characters match
            } else {
                dp[i][j] = max(dp[i-1][j], dp[i][j-1]);  // Skip one
            }
        }
    }
    
    return dp[m][n];
}
```

| Time | Space |
|------|-------|
| O(M×N) | O(M×N) |

---

## Approach 4 — Space-Optimized 1D — O(M×N) time, O(N) space

```cpp
int longestCommonSubsequence(string text1, string text2) {
    int m = text1.size(), n = text2.size();
    vector<int> dp(n + 1, 0);
    
    for (int i = 1; i <= m; i++) {
        int prev = 0;  // dp[i-1][j-1] from previous iteration
        for (int j = 1; j <= n; j++) {
            int temp = dp[j];  // Save before overwrite
            if (text1[i-1] == text2[j-1]) {
                dp[j] = prev + 1;
            } else {
                dp[j] = max(dp[j], dp[j-1]);
            }
            prev = temp;
        }
    }
    
    return dp[n];
}
```

| Time | Space |
|------|-------|
| O(M×N) | O(N) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute recursion | O(2^(M+N)) | O(M+N) | Exponential |
| Memoization | O(M×N) | O(M×N) | Top-down |
| 2D Tabulation | O(M×N) | O(M×N) | Bottom-up |
| 1D Optimized | O(M×N) | O(N) | Optimal space ⭐ |

---

## Similar Problems
- [Edit Distance (LC #72)](https://leetcode.com/problems/edit-distance/)
- [Longest Palindromic Subsequence (LC #516)](https://leetcode.com/problems/longest-palindromic-subsequence/)
- [Shortest Common Supersequence (LC #1092)](https://leetcode.com/problems/shortest-common-supersequence/)

## Related Patterns
- [DP LCS](../../Patterns/46_DP_LCS.md)

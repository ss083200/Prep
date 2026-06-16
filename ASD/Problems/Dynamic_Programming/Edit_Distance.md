# Edit Distance — LC #72

**Pattern:** 2D DP  
**Difficulty:** Medium  
**Companies:** Amazon, Google, Microsoft  
**Link:** [LeetCode #72](https://leetcode.com/problems/edit-distance/)

---

## Problem Statement

Given two strings `word1` and `word2`, return the minimum number of operations required to convert `word1` to `word2`. Operations: Insert, Delete, Replace a character.

### Examples

```
Input:  word1 = "horse", word2 = "ros"
Output: 3
  horse → rorse (replace h with r)
  rorse → rose (delete r)
  rose → ros (delete e)

Input:  word1 = "intention", word2 = "execution"
Output: 5
```

### Constraints
- `0 <= word1.length, word2.length <= 500`

---

## Intuition

> **🔑 Hook: "If last chars match → no operation needed (dp[i-1][j-1]). If not → try all 3 operations and take minimum + 1."**

```
╔═══════════════════════════════════════════════════════════════════╗
║  THREE OPERATIONS AS DP TRANSITIONS                               ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  dp[i][j] = min ops to convert word1[0..i-1] → word2[0..j-1]   ║
║                                                                   ║
║  If word1[i-1] == word2[j-1]:                                    ║
║      dp[i][j] = dp[i-1][j-1]     (no operation needed)          ║
║  Else:                                                            ║
║      dp[i][j] = 1 + min(                                        ║
║          dp[i-1][j-1],   ← Replace word1[i-1] with word2[j-1]  ║
║          dp[i-1][j],     ← Delete word1[i-1]                    ║
║          dp[i][j-1]      ← Insert word2[j-1] into word1        ║
║      )                                                            ║
║                                                                   ║
║  Base cases:                                                      ║
║    dp[i][0] = i  (delete all chars from word1)                   ║
║    dp[0][j] = j  (insert all chars from word2)                   ║
║                                                                   ║
║       ""  r  o  s                                                ║
║  ""  [ 0  1  2  3 ]                                             ║
║   h  [ 1  1  2  3 ]  h≠r → min(0,1,1)+1 = 1                   ║
║   o  [ 2  2  1  2 ]  o==o → dp[1][1] = 1                       ║
║   r  [ 3  2  2  2 ]  r≠s → min(1,2,1)+1 = 2                   ║
║   s  [ 4  3  3  2 ]  s==s → dp[3][2] = 2                       ║
║   e  [ 5  4  4  3 ]  e≠s → min(2,3,2)+1 = 3 ✓                 ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — Brute Force Recursion — O(3^(M+N)) ❌ TLE

**Idea:** Compare last characters. If match → move both pointers. If not → try all 3 operations, take min.

```cpp
int minDistance(string word1, string word2) {
    return solve(word1, word2, word1.size(), word2.size());
}

int solve(string& w1, string& w2, int i, int j) {
    if (i == 0) return j;  // Insert remaining j chars
    if (j == 0) return i;  // Delete remaining i chars
    
    if (w1[i-1] == w2[j-1])
        return solve(w1, w2, i-1, j-1);  // Match! No operation.
    
    return 1 + min({
        solve(w1, w2, i-1, j-1),  // Replace
        solve(w1, w2, i-1, j),    // Delete from word1
        solve(w1, w2, i, j-1)     // Insert into word1
    });
}
```

| Time | Space |
|------|-------|
| O(3^(M+N)) exponential | O(M+N) stack |

---

## Approach 2 — Top-Down Memoization — O(M×N)

**Intuition:** Only M×N unique states (i,j). Cache them.

```cpp
int minDistance(string word1, string word2) {
    int m = word1.size(), n = word2.size();
    vector<vector<int>> memo(m + 1, vector<int>(n + 1, -1));
    return solve(word1, word2, m, n, memo);
}

int solve(string& w1, string& w2, int i, int j, vector<vector<int>>& memo) {
    if (i == 0) return j;
    if (j == 0) return i;
    if (memo[i][j] != -1) return memo[i][j];
    
    if (w1[i-1] == w2[j-1])
        memo[i][j] = solve(w1, w2, i-1, j-1, memo);
    else
        memo[i][j] = 1 + min({
            solve(w1, w2, i-1, j-1, memo),
            solve(w1, w2, i-1, j, memo),
            solve(w1, w2, i, j-1, memo)
        });
    
    return memo[i][j];
}
```

| Time | Space |
|------|-------|
| O(M×N) | O(M×N) |

---

## Approach 3 — Bottom-Up 2D DP — O(M×N) ⭐

```cpp
int minDistance(string word1, string word2) {
    int m = word1.size(), n = word2.size();
    vector<vector<int>> dp(m + 1, vector<int>(n + 1));
    
    // Base cases
    for (int i = 0; i <= m; i++) dp[i][0] = i;
    for (int j = 0; j <= n; j++) dp[0][j] = j;
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (word1[i-1] == word2[j-1]) {
                dp[i][j] = dp[i-1][j-1];  // Match: no operation
            } else {
                dp[i][j] = 1 + min({dp[i-1][j-1],   // Replace
                                    dp[i-1][j],       // Delete
                                    dp[i][j-1]});     // Insert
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

## Approach 4 — Space Optimized 1D — O(M×N) time, O(N) space

**Intuition:** Each row only depends on current row (left) and previous row. Keep two rows or one row + prev diagonal.

```cpp
int minDistance(string word1, string word2) {
    int m = word1.size(), n = word2.size();
    vector<int> prev(n + 1), curr(n + 1);
    
    for (int j = 0; j <= n; j++) prev[j] = j;
    
    for (int i = 1; i <= m; i++) {
        curr[0] = i;
        for (int j = 1; j <= n; j++) {
            if (word1[i-1] == word2[j-1])
                curr[j] = prev[j-1];
            else
                curr[j] = 1 + min({prev[j-1], prev[j], curr[j-1]});
        }
        swap(prev, curr);
    }
    
    return prev[n];
}
```

| Time | Space |
|------|-------|
| O(M×N) | O(N) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute recursion | O(3^(M+N)) | O(M+N) | Exponential |
| Memoization | O(M×N) | O(M×N) | Top-down |
| 2D Tabulation | O(M×N) | O(M×N) | Bottom-up |
| 1D Optimized | O(M×N) | O(N) | Optimal space ⭐ |

---

## Similar Problems
- [Longest Common Subsequence (LC #1143)](https://leetcode.com/problems/longest-common-subsequence/)
- [Delete Operation for Two Strings (LC #583)](https://leetcode.com/problems/delete-operation-for-two-strings/)
- [One Edit Distance (LC #161)](https://leetcode.com/problems/one-edit-distance/)

## Related Patterns
- [DP LCS / String DP](../../Patterns/46_DP_LCS.md)

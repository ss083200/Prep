# Unique Paths — LC #62 / #63

**Pattern:** Grid DP  
**Difficulty:** Medium  
**Companies:** Amazon, Google  
**Link:** [LC #62](https://leetcode.com/problems/unique-paths/) / [LC #63](https://leetcode.com/problems/unique-paths-ii/)

---

## Problem Statement

A robot is on an `m x n` grid, starting at top-left, trying to reach bottom-right. It can only move right or down. How many unique paths exist?

**Variant II (LC #63):** Same but with obstacles (`1` = blocked cell).

### Examples

```
Input:  m = 3, n = 7    Output: 28
Input:  m = 3, n = 2    Output: 3
```

---

## Intuition

> **🔑 Hook: "dp[i][j] = dp[i-1][j] + dp[i][j-1] — you can only arrive from above or from the left."**

```
╔═══════════════════════════════════════════════════════╗
║  3×3 grid:                                            ║
║    1  1  1                                            ║
║    1  2  3                                            ║
║    1  3  6  ← 6 paths to reach (2,2)                ║
╚═══════════════════════════════════════════════════════╝
```

---

## Approach 1 — Brute Force Recursion — O(2^(M+N))

**Idea:** From each cell, branch into "go right" and "go down". Count all paths to destination.

```cpp
int uniquePaths(int m, int n) {
    return solve(0, 0, m, n);
}
int solve(int r, int c, int m, int n) {
    if (r == m-1 && c == n-1) return 1;
    if (r >= m || c >= n) return 0;
    return solve(r+1, c, m, n) + solve(r, c+1, m, n);
}
```

| Time | Space |
|------|-------|
| O(2^(M+N)) | O(M+N) stack |

---

## Approach 2 — Memoization — O(M×N)

```cpp
int uniquePaths(int m, int n) {
    vector<vector<int>> memo(m, vector<int>(n, -1));
    return solve(0, 0, m, n, memo);
}
int solve(int r, int c, int m, int n, vector<vector<int>>& memo) {
    if (r == m-1 && c == n-1) return 1;
    if (r >= m || c >= n) return 0;
    if (memo[r][c] != -1) return memo[r][c];
    return memo[r][c] = solve(r+1, c, m, n, memo) + solve(r, c+1, m, n, memo);
}
```

| Time | Space |
|------|-------|
| O(M×N) | O(M×N) |

---

## Approach 3 — Bottom-Up 2D DP — O(M×N)

```cpp
int uniquePaths(int m, int n) {
    vector<vector<int>> dp(m, vector<int>(n, 1));
    for (int i = 1; i < m; i++)
        for (int j = 1; j < n; j++)
            dp[i][j] = dp[i-1][j] + dp[i][j-1];
    return dp[m-1][n-1];
}
```

---

## Approach 4 — 1D Space Optimized — O(M×N) time, O(N) space ⭐

```cpp
int uniquePaths(int m, int n) {
    vector<int> dp(n, 1);  // First row: all 1s
    
    for (int i = 1; i < m; i++)
        for (int j = 1; j < n; j++)
            dp[j] += dp[j-1];  // dp[j] (from above) + dp[j-1] (from left)
    
    return dp[n-1];
}
```

| Time | Space |
|------|-------|
| O(M×N) | O(N) |

---

## LC #63 — With Obstacles

```cpp
int uniquePathsWithObstacles(vector<vector<int>>& grid) {
    int n = grid[0].size();
    vector<int> dp(n, 0);
    dp[0] = 1;
    
    for (auto& row : grid) {
        for (int j = 0; j < n; j++) {
            if (row[j] == 1) dp[j] = 0;            // Obstacle → 0 paths
            else if (j > 0) dp[j] += dp[j-1];
        }
    }
    
    return dp[n-1];
}
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute recursion | O(2^(M+N)) | O(M+N) | Exponential |
| Memoization | O(M×N) | O(M×N) | Top-down |
| 2D DP | O(M×N) | O(M×N) | Bottom-up |
| 1D DP | O(M×N) | O(N) | Optimal ⭐ |

---

## Similar Problems
- [Minimum Path Sum (LC #64)](https://leetcode.com/problems/minimum-path-sum/)
- [Dungeon Game (LC #174)](https://leetcode.com/problems/dungeon-game/)

## Related Patterns
- [DP Grid](../../Patterns/49_DP_Grid.md)

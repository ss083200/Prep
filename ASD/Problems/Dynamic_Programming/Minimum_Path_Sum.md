# Minimum Path Sum — LC #64

**Pattern:** 2D Grid DP  
**Difficulty:** Medium  
**Companies:** Amazon, Goldman Sachs  
**Link:** [LeetCode #64](https://leetcode.com/problems/minimum-path-sum/)

---

## Problem Statement

Given an `m x n` grid filled with non-negative numbers, find a path from top-left to bottom-right that minimizes the sum. You can only move right or down.

### Examples

```
Input: grid = [[1,3,1],[1,5,1],[4,2,1]]   Output: 7  (1→3→1→1→1)
Input: grid = [[1,2,3],[4,5,6]]            Output: 12
```

---

## Intuition

> **🔑 Hook: "dp[i][j] = grid[i][j] + min(dp[i-1][j], dp[i][j-1]). Each cell is reachable only from top or left."**

---

## Approach 1 — Brute Force Recursion — O(2^(M+N))

**Idea:** From each cell, try going right or down. Find minimum sum path.

```cpp
int minPathSum(vector<vector<int>>& grid) {
    return solve(grid, 0, 0);
}

int solve(vector<vector<int>>& grid, int i, int j) {
    int m = grid.size(), n = grid[0].size();
    if (i == m-1 && j == n-1) return grid[i][j];
    if (i >= m || j >= n) return INT_MAX;
    
    return grid[i][j] + min(solve(grid, i+1, j), solve(grid, i, j+1));
}
```

| Time | Space |
|------|-------|
| O(2^(M+N)) | O(M+N) stack |

---

## Approach 2 — Memoization — O(M×N)

```cpp
int minPathSum(vector<vector<int>>& grid) {
    int m = grid.size(), n = grid[0].size();
    vector<vector<int>> memo(m, vector<int>(n, -1));
    return solve(grid, 0, 0, memo);
}

int solve(vector<vector<int>>& grid, int i, int j, vector<vector<int>>& memo) {
    int m = grid.size(), n = grid[0].size();
    if (i == m-1 && j == n-1) return grid[i][j];
    if (i >= m || j >= n) return INT_MAX;
    if (memo[i][j] != -1) return memo[i][j];
    
    return memo[i][j] = grid[i][j] + min(solve(grid, i+1, j, memo),
                                          solve(grid, i, j+1, memo));
}
```

| Time | Space |
|------|-------|
| O(M×N) | O(M×N) |

---

## Approach 3 — 2D DP Table — O(M×N) time, O(M×N) space

```cpp
int minPathSum(vector<vector<int>>& grid) {
    int m = grid.size(), n = grid[0].size();
    vector<vector<int>> dp(m, vector<int>(n, 0));
    dp[0][0] = grid[0][0];
    
    for (int j = 1; j < n; j++) dp[0][j] = dp[0][j-1] + grid[0][j];
    for (int i = 1; i < m; i++) dp[i][0] = dp[i-1][0] + grid[i][0];
    
    for (int i = 1; i < m; i++)
        for (int j = 1; j < n; j++)
            dp[i][j] = grid[i][j] + min(dp[i-1][j], dp[i][j-1]);
    
    return dp[m-1][n-1];
}
```

---

## Approach 4 — 1D DP Row — O(M×N) time, O(N) space

```cpp
int minPathSum(vector<vector<int>>& grid) {
    int m = grid.size(), n = grid[0].size();
    vector<int> dp(n, 0);
    dp[0] = grid[0][0];
    for (int j = 1; j < n; j++) dp[j] = dp[j-1] + grid[0][j];
    
    for (int i = 1; i < m; i++) {
        dp[0] += grid[i][0];
        for (int j = 1; j < n; j++)
            dp[j] = grid[i][j] + min(dp[j], dp[j-1]);  // dp[j]=from top, dp[j-1]=from left
    }
    
    return dp[n-1];
}
```

---

## Approach 5 — In-Place Modification — O(1) space ⭐ OPTIMAL

```cpp
int minPathSum(vector<vector<int>>& grid) {
    int m = grid.size(), n = grid[0].size();
    
    for (int j = 1; j < n; j++) grid[0][j] += grid[0][j-1];
    for (int i = 1; i < m; i++) grid[i][0] += grid[i-1][0];
    
    for (int i = 1; i < m; i++)
        for (int j = 1; j < n; j++)
            grid[i][j] += min(grid[i-1][j], grid[i][j-1]);
    
    return grid[m-1][n-1];
}
```

| Time | Space |
|------|-------|
| O(M×N) | O(1) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute recursion | O(2^(M+N)) | O(M+N) | TLE |
| Memoization | O(M×N) | O(M×N) | Top-down |
| 2D DP | O(M×N) | O(M×N) | Bottom-up |
| 1D DP row | O(M×N) | O(N) | Space efficient |
| In-place | O(M×N) | O(1) | Modifies input ⭐ |

---

## Similar Problems
- [Unique Paths (LC #62)](https://leetcode.com/problems/unique-paths/)
- [Triangle (LC #120)](https://leetcode.com/problems/triangle/)

## Related Patterns
- [Grid DP](../../Patterns/46_Grid_DP.md)

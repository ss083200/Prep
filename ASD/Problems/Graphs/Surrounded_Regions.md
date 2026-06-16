# Surrounded Regions — LC #130

**Pattern:** Boundary DFS  
**Difficulty:** Medium  
**Companies:** Google, Amazon  
**Link:** [LeetCode #130](https://leetcode.com/problems/surrounded-regions/)

---

## Problem Statement

Given an `m x n` board containing `'X'` and `'O'`, capture all regions that are 4-directionally surrounded by `'X'`. A region is captured by flipping all `'O'`s into `'X'`s. `'O'`s on the border (and connected to border) cannot be captured.

### Examples

```
Input:                 Output:
X X X X               X X X X
X O O X      →        X X X X
X X O X               X X X X
X O X X               X O X X
```

---

## Intuition

> **🔑 Hook: "Instead of finding captured regions, find UNCAPTURABLE ones — DFS from all border 'O's, mark them safe. Everything else gets captured."**

```
╔═══════════════════════════════════════════════════════════════╗
║  REVERSE THINKING: Mark safe, capture the rest               ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  1. DFS/BFS from all border 'O's → mark as 'S' (safe)       ║
║  2. Remaining 'O's → captured → flip to 'X'                 ║
║  3. 'S' → flip back to 'O'                                  ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

---

## Optimal — Boundary DFS

```cpp
void solve(vector<vector<char>>& board) {
    int m = board.size(), n = board[0].size();
    
    // Step 1: DFS from all border 'O's — mark as safe '#'
    for (int i = 0; i < m; i++) {
        if (board[i][0] == 'O') dfs(board, i, 0);
        if (board[i][n-1] == 'O') dfs(board, i, n-1);
    }
    for (int j = 0; j < n; j++) {
        if (board[0][j] == 'O') dfs(board, 0, j);
        if (board[m-1][j] == 'O') dfs(board, m-1, j);
    }
    
    // Step 2: Capture remaining 'O's, restore safe cells
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            if (board[i][j] == 'O') board[i][j] = 'X';       // Captured
            else if (board[i][j] == '#') board[i][j] = 'O';  // Restore safe
        }
    }
}

void dfs(vector<vector<char>>& board, int r, int c) {
    if (r < 0 || r >= board.size() || c < 0 || c >= board[0].size()) return;
    if (board[r][c] != 'O') return;
    
    board[r][c] = '#';  // Mark safe
    dfs(board, r+1, c);
    dfs(board, r-1, c);
    dfs(board, r, c+1);
    dfs(board, r, c-1);
}
```

---

## Complexity

| Approach | Time | Space |
|----------|------|-------|
| Boundary DFS | O(M×N) | O(M×N) recursion stack |

---

## Similar Problems
- [Number of Islands (LC #200)](https://leetcode.com/problems/number-of-islands/)
- [Number of Enclaves (LC #1020)](https://leetcode.com/problems/number-of-enclaves/)
- [Pacific Atlantic Water Flow (LC #417)](https://leetcode.com/problems/pacific-atlantic-water-flow/)

## Related Patterns
- [Graph BFS/DFS](../../Patterns/19_Graph_BFS_DFS.md)

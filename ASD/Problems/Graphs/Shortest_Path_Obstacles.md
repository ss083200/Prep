# Shortest Path with Obstacles Elimination — LC #1293

**Pattern:** BFS + State  
**Difficulty:** Hard  
**Companies:** Google, Amazon  
**Link:** [LeetCode #1293](https://leetcode.com/problems/shortest-path-in-a-grid-with-obstacles-elimination/)

---

## Problem Statement

Given an `m x n` grid with obstacles (0=empty, 1=obstacle), find the shortest path from (0,0) to (m-1,n-1) with at most `k` obstacle eliminations.

### Examples

```
Input: grid = [[0,0,0],[1,1,0],[0,0,0],[0,1,1],[0,0,0]], k = 1
Output: 6
```

---

## Intuition

> **🔑 Hook: "BFS with state = (row, col, eliminations_remaining). Standard BFS gives shortest path; extra state dimension handles the k constraint."**

Regular BFS finds shortest path, but here our "state" isn't just position — it also includes how many eliminations we've used. Same cell with different remaining eliminations = different states.

---

## Optimal — BFS with (r, c, remaining_k)

```cpp
int shortestPath(vector<vector<int>>& grid, int k) {
    int m = grid.size(), n = grid[0].size();
    
    // Optimization: if k >= m+n-3, we can go straight through
    if (k >= m + n - 3) return m + n - 2;
    
    // visited[r][c][remaining_k]
    vector<vector<vector<bool>>> visited(m, vector<vector<bool>>(n, vector<bool>(k + 1, false)));
    
    queue<tuple<int,int,int,int>> q;  // (row, col, remaining_k, steps)
    q.push({0, 0, k, 0});
    visited[0][0][k] = true;
    
    int dirs[4][2] = {{0,1},{0,-1},{1,0},{-1,0}};
    
    while (!q.empty()) {
        auto [r, c, rem, steps] = q.front(); q.pop();
        
        if (r == m-1 && c == n-1) return steps;
        
        for (auto& d : dirs) {
            int nr = r + d[0], nc = c + d[1];
            if (nr < 0 || nr >= m || nc < 0 || nc >= n) continue;
            
            int newRem = rem - grid[nr][nc];  // Use elimination if obstacle
            if (newRem >= 0 && !visited[nr][nc][newRem]) {
                visited[nr][nc][newRem] = true;
                q.push({nr, nc, newRem, steps + 1});
            }
        }
    }
    
    return -1;
}
```

---

## Complexity

| Approach | Time | Space |
|----------|------|-------|
| BFS + state | O(M × N × K) | O(M × N × K) |

---

## Similar Problems
- [Swim in Rising Water (LC #778)](https://leetcode.com/problems/swim-in-rising-water/)
- [Shortest Path in Binary Matrix (LC #1091)](https://leetcode.com/problems/shortest-path-in-binary-matrix/)

## Related Patterns
- [Graph BFS/DFS](../../Patterns/19_Graph_BFS_DFS.md)

# 01 Matrix — LC #542

**Pattern:** Multi-source BFS  
**Difficulty:** Medium  
**Companies:** Amazon, Google  
**Link:** [LeetCode #542](https://leetcode.com/problems/01-matrix/)

---

## Problem Statement

Given an `m x n` binary matrix `mat`, return the distance of the nearest `0` for each cell.

### Examples

```
Input:  [[0,0,0],[0,1,0],[0,0,0]]
Output: [[0,0,0],[0,1,0],[0,0,0]]

Input:  [[0,0,0],[0,1,0],[1,1,1]]
Output: [[0,0,0],[0,1,0],[1,2,1]]
```

---

## Intuition

> **🔑 Hook: "Multi-source BFS from ALL zeros simultaneously. Each BFS level = distance+1. Like Rotting Oranges but with zeros as sources."**

Instead of BFS from each 1 (expensive), start BFS from ALL 0s simultaneously. First time we reach a 1 = its minimum distance.

---

## Optimal — Multi-source BFS

```cpp
vector<vector<int>> updateMatrix(vector<vector<int>>& mat) {
    int m = mat.size(), n = mat[0].size();
    vector<vector<int>> dist(m, vector<int>(n, INT_MAX));
    queue<pair<int,int>> q;
    
    // Add all 0s as sources
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++)
            if (mat[i][j] == 0) {
                dist[i][j] = 0;
                q.push({i, j});
            }
    
    int dirs[4][2] = {{0,1},{0,-1},{1,0},{-1,0}};
    
    while (!q.empty()) {
        auto [r, c] = q.front(); q.pop();
        for (auto& d : dirs) {
            int nr = r + d[0], nc = c + d[1];
            if (nr >= 0 && nr < m && nc >= 0 && nc < n 
                && dist[nr][nc] > dist[r][c] + 1) {
                dist[nr][nc] = dist[r][c] + 1;
                q.push({nr, nc});
            }
        }
    }
    
    return dist;
}
```

---

## Complexity

| Approach | Time | Space |
|----------|------|-------|
| Multi-source BFS | O(M×N) | O(M×N) |

---

## Similar Problems
- [Rotting Oranges (LC #994)](https://leetcode.com/problems/rotting-oranges/)
- [Walls and Gates (LC #286)](https://leetcode.com/problems/walls-and-gates/)

## Related Patterns
- [Graph BFS/DFS](../../Patterns/19_Graph_BFS_DFS.md)

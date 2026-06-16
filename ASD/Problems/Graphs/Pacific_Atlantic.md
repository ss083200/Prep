# Pacific Atlantic Water Flow — LC #417

**Pattern:** Multi-source DFS/BFS  
**Difficulty:** Medium  
**Companies:** Google, Amazon  
**Link:** [LeetCode #417](https://leetcode.com/problems/pacific-atlantic-water-flow/)

---

## Problem Statement

Given an `m x n` matrix of heights, find all cells that can reach both the Pacific ocean (top/left borders) and the Atlantic ocean (bottom/right borders). Water flows from a cell to adjacent cells with equal or lower height.

### Examples

```
Input: heights = [[1,2,2,3,5],[3,2,3,4,4],[2,4,5,3,1],[6,7,1,4,5],[5,1,1,2,4]]
Output: [[0,4],[1,3],[1,4],[2,2],[3,0],[3,1],[4,0]]
```

---

## Intuition

> **🔑 Hook: "Reverse the flow! BFS from ocean borders UPHILL. Cells reachable from BOTH oceans = answer."**

Instead of checking where water from each cell flows (expensive), reverse: start from each ocean and BFS uphill. Cells reached by BOTH = answer.

---

## Optimal — Two Multi-source DFS/BFS

```cpp
vector<vector<int>> pacificAtlantic(vector<vector<int>>& heights) {
    int m = heights.size(), n = heights[0].size();
    vector<vector<bool>> pacific(m, vector<bool>(n, false));
    vector<vector<bool>> atlantic(m, vector<bool>(n, false));
    
    // DFS from Pacific borders (top row + left col)
    for (int i = 0; i < m; i++) dfs(heights, pacific, i, 0);
    for (int j = 0; j < n; j++) dfs(heights, pacific, 0, j);
    
    // DFS from Atlantic borders (bottom row + right col)
    for (int i = 0; i < m; i++) dfs(heights, atlantic, i, n-1);
    for (int j = 0; j < n; j++) dfs(heights, atlantic, m-1, j);
    
    // Intersection
    vector<vector<int>> result;
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++)
            if (pacific[i][j] && atlantic[i][j])
                result.push_back({i, j});
    
    return result;
}

void dfs(vector<vector<int>>& heights, vector<vector<bool>>& visited, int r, int c) {
    visited[r][c] = true;
    int dirs[4][2] = {{0,1},{0,-1},{1,0},{-1,0}};
    
    for (auto& d : dirs) {
        int nr = r + d[0], nc = c + d[1];
        if (nr >= 0 && nr < heights.size() && nc >= 0 && nc < heights[0].size()
            && !visited[nr][nc] && heights[nr][nc] >= heights[r][c]) {  // Flow UPHILL
            dfs(heights, visited, nr, nc);
        }
    }
}
```

---

## Complexity

| Approach | Time | Space |
|----------|------|-------|
| Two DFS/BFS | O(M×N) | O(M×N) |

---

## Similar Problems
- [Surrounded Regions (LC #130)](https://leetcode.com/problems/surrounded-regions/)
- [Number of Enclaves (LC #1020)](https://leetcode.com/problems/number-of-enclaves/)

## Related Patterns
- [Graph BFS/DFS](../../Patterns/19_Graph_BFS_DFS.md)

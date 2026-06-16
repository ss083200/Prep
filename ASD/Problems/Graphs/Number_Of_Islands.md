# Number of Islands — LC #200

**Pattern:** BFS / DFS / DSU  
**Difficulty:** Medium  
**Companies:** Amazon, Google, Meta, Microsoft, Apple  
**Link:** [LeetCode #200](https://leetcode.com/problems/number-of-islands/)

---

## Problem Statement

Given an `m x n` 2D binary grid `grid` which represents a map of `'1'`s (land) and `'0'`s (water), return the number of islands.

An island is surrounded by water and is formed by connecting adjacent lands horizontally or vertically. You may assume all four edges of the grid are surrounded by water.

### Examples

**Example 1:**
```
Input: grid = [
  ["1","1","1","1","0"],
  ["1","1","0","1","0"],
  ["1","1","0","0","0"],
  ["0","0","0","0","0"]
]
Output: 1
```

**Example 2:**
```
Input: grid = [
  ["1","1","0","0","0"],
  ["1","1","0","0","0"],
  ["0","0","1","0","0"],
  ["0","0","0","1","1"]
]
Output: 3
```

### Constraints
- `m == grid.length`, `n == grid[i].length`
- `1 <= m, n <= 300`
- `grid[i][j]` is `'0'` or `'1'`

---

## Intuition

> **🔑 Hook: "Scan grid → find unvisited '1' → flood-fill the entire island (BFS/DFS) → increment count. Repeat."**

Each connected component of `'1'`s = one island. Count them by:
1. Scan every cell
2. When we find an unvisited `'1'`, it's a new island
3. Flood-fill (mark all connected `'1'`s as visited)
4. Increment counter

```
╔═══════════════════════════════════════════════════════════════════╗
║  VISUAL: FLOOD FILL FINDS ISLANDS                                 ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  Grid:  1 1 0 0 0          After processing:                    ║
║         1 1 0 0 0          A A 0 0 0   ← Island A (count=1)    ║
║         0 0 1 0 0          A A 0 0 0                            ║
║         0 0 0 1 1          0 0 B 0 0   ← Island B (count=2)    ║
║                             0 0 0 C C   ← Island C (count=3)    ║
║                                                                   ║
║  Algorithm:                                                       ║
║  - Scan (0,0) = '1' → BFS/DFS marks all connected → count=1    ║
║  - Scan continues... (0,2),(0,3) etc = '0', skip                ║
║  - Scan (2,2) = '1' → BFS/DFS marks it → count=2               ║
║  - Scan (3,3) = '1' → BFS/DFS marks (3,3),(3,4) → count=3     ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — DFS (Most common in interviews)

```cpp
class Solution {
    int m, n;
    
    void dfs(vector<vector<char>>& grid, int r, int c) {
        // Boundary check + water/visited check
        if (r < 0 || r >= m || c < 0 || c >= n || grid[r][c] == '0')
            return;
        
        grid[r][c] = '0';  // Mark visited by sinking the land
        
        // Explore all 4 directions
        dfs(grid, r+1, c);
        dfs(grid, r-1, c);
        dfs(grid, r, c+1);
        dfs(grid, r, c-1);
    }
    
public:
    int numIslands(vector<vector<char>>& grid) {
        m = grid.size();
        n = grid[0].size();
        int count = 0;
        
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (grid[i][j] == '1') {
                    count++;          // Found a new island
                    dfs(grid, i, j);  // Sink the entire island
                }
            }
        }
        
        return count;
    }
};
```

## Approach 2 — BFS (Avoids stack overflow on large grids)

```cpp
int numIslands(vector<vector<char>>& grid) {
    int m = grid.size(), n = grid[0].size();
    int count = 0;
    int dirs[4][2] = {{0,1},{0,-1},{1,0},{-1,0}};
    
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            if (grid[i][j] == '1') {
                count++;
                grid[i][j] = '0';
                
                queue<pair<int,int>> q;
                q.push({i, j});
                
                while (!q.empty()) {
                    auto [r, c] = q.front(); q.pop();
                    for (auto& d : dirs) {
                        int nr = r + d[0], nc = c + d[1];
                        if (nr >= 0 && nr < m && nc >= 0 && nc < n && grid[nr][nc] == '1') {
                            grid[nr][nc] = '0';  // Mark BEFORE pushing (prevents duplicates)
                            q.push({nr, nc});
                        }
                    }
                }
            }
        }
    }
    
    return count;
}
```

## Approach 3 — Union Find (DSU)

```cpp
class DSU {
    vector<int> parent, rank_;
    int components;
public:
    DSU(int n) : parent(n), rank_(n, 0), components(0) {
        iota(parent.begin(), parent.end(), 0);
    }
    
    void addComponent() { components++; }
    
    int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]);
        return parent[x];
    }
    
    void unite(int x, int y) {
        int px = find(x), py = find(y);
        if (px == py) return;
        if (rank_[px] < rank_[py]) swap(px, py);
        parent[py] = px;
        if (rank_[px] == rank_[py]) rank_[px]++;
        components--;
    }
    
    int getCount() { return components; }
};

int numIslands(vector<vector<char>>& grid) {
    int m = grid.size(), n = grid[0].size();
    DSU dsu(m * n);
    
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            if (grid[i][j] == '1') {
                dsu.addComponent();
                // Union with right and down neighbors (avoid double-counting)
                if (j + 1 < n && grid[i][j+1] == '1')
                    dsu.unite(i*n+j, i*n+j+1);
                if (i + 1 < m && grid[i+1][j] == '1')
                    dsu.unite(i*n+j, (i+1)*n+j);
            }
        }
    }
    
    return dsu.getCount();
}
```

---

## Dry Run — DFS

```
Grid:
  1 1 0
  0 1 0
  0 0 1

┌────────────────────────────────────────────────────────────────┐
│ (0,0) = '1' → count=1, DFS flood-fill:                        │
│   (0,0)→'0', explore neighbors:                                │
│     (0,1)='1'→'0', explore:                                    │
│       (0,2)='0' skip                                           │
│       (1,1)='1'→'0', explore:                                  │
│         (1,0)='0' skip, (1,2)='0' skip                         │
│         (2,1)='0' skip, (0,1)='0' skip                         │
│       (0,0)='0' skip                                           │
│     (1,0)='0' skip                                             │
│                                                                  │
│ Scan continues... (0,1)='0', (0,2)='0', (1,0)='0', ...        │
│                                                                  │
│ (2,2) = '1' → count=2, DFS flood-fill:                        │
│   (2,2)→'0', all neighbors = '0' or out of bounds             │
│                                                                  │
│ Result: count = 2 ✓                                             │
└────────────────────────────────────────────────────────────────┘
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| DFS | O(M×N) | O(M×N) | Recursion stack in worst case |
| BFS | O(M×N) | O(min(M,N)) | Queue size bounded by shorter dimension |
| DSU | O(M×N × α) | O(M×N) | α = inverse Ackermann ≈ O(1) |

---

## Similar Problems
- [Number of Islands II (LC #305)](https://leetcode.com/problems/number-of-islands-ii/) — dynamic, use DSU
- [Surrounded Regions (LC #130)](https://leetcode.com/problems/surrounded-regions/)
- [Max Area of Island (LC #695)](https://leetcode.com/problems/max-area-of-island/)
- [Number of Provinces (LC #547)](https://leetcode.com/problems/number-of-provinces/)

## Related Patterns
- [Graph BFS/DFS](../../Patterns/19_Graph_BFS_DFS.md)
- [Union Find / DSU](../../Patterns/21_Union_Find_DSU.md)

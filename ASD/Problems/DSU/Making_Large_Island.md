# Making a Large Island — LC #827

**Pattern:** Union Find + Grid  
**Difficulty:** Hard  
**Companies:** Google, Amazon, Meta  
**Link:** [LeetCode #827](https://leetcode.com/problems/making-a-large-island/)

---

## Problem Statement

Given n×n binary grid, you may change at most one 0 to 1. Return size of largest island.

---

## 🔑 Hook
> "Label each island with unique ID and store its size. For each 0 cell, check adjacent island IDs (deduplicate) and sum their sizes + 1."

---

## Approach 1 — Brute Force: Flip each 0, BFS — O(N⁴)

For each 0, flip it, BFS to find island size, restore. TLE for large grids.

---

## Approach 2 — DFS Island Labeling — O(N²) ⭐

```cpp
int largestIsland(vector<vector<int>>& grid) {
    int n = grid.size();
    vector<vector<int>> id(n, vector<int>(n, 0));
    unordered_map<int, int> size;  // island_id → size
    int label = 2;  // Start from 2 (0=water, 1=land)
    int dirs[] = {0,1,0,-1,0};
    
    // Step 1: Label all islands and record sizes
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            if (grid[i][j] == 1 && id[i][j] == 0) {
                int area = 0;
                queue<pair<int,int>> q;
                q.push({i, j});
                id[i][j] = label;
                while (!q.empty()) {
                    auto [r, c] = q.front(); q.pop();
                    area++;
                    for (int d = 0; d < 4; d++) {
                        int nr = r+dirs[d], nc = c+dirs[d+1];
                        if (nr>=0 && nr<n && nc>=0 && nc<n && grid[nr][nc]==1 && id[nr][nc]==0) {
                            id[nr][nc] = label;
                            q.push({nr, nc});
                        }
                    }
                }
                size[label] = area;
                label++;
            }
        }
    }
    
    // Step 2: For each 0 cell, check what happens if we flip it
    int maxArea = 0;
    for (auto& [_, s] : size) maxArea = max(maxArea, s);  // Case: all 1s
    
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            if (grid[i][j] == 0) {
                unordered_set<int> neighbors;
                int area = 1;  // The flipped cell
                for (int d = 0; d < 4; d++) {
                    int nr = i+dirs[d], nc = j+dirs[d+1];
                    if (nr>=0 && nr<n && nc>=0 && nc<n && id[nr][nc] > 0) {
                        neighbors.insert(id[nr][nc]);
                    }
                }
                for (int nid : neighbors) area += size[nid];
                maxArea = max(maxArea, area);
            }
        }
    }
    
    return maxArea;
}
```

| Time | Space |
|------|-------|
| O(N²) | O(N²) |

---

## Approach 3 — Union Find — O(N²)

```cpp
int largestIsland(vector<vector<int>>& grid) {
    int n = grid.size();
    vector<int> parent(n*n), rank_(n*n, 0), sz(n*n, 1);
    iota(parent.begin(), parent.end(), 0);
    int dirs[] = {0,1,0,-1,0};
    
    function<int(int)> find = [&](int x) {
        return parent[x] == x ? x : parent[x] = find(parent[x]);
    };
    
    auto unite = [&](int a, int b) {
        int pa = find(a), pb = find(b);
        if (pa == pb) return;
        if (rank_[pa] < rank_[pb]) swap(pa, pb);
        parent[pb] = pa;
        sz[pa] += sz[pb];
        if (rank_[pa] == rank_[pb]) rank_[pa]++;
    };
    
    // Union adjacent land cells
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++)
            if (grid[i][j] == 1) {
                if (j+1 < n && grid[i][j+1] == 1) unite(i*n+j, i*n+j+1);
                if (i+1 < n && grid[i+1][j] == 1) unite(i*n+j, (i+1)*n+j);
            }
    
    int maxArea = 0;
    for (int i = 0; i < n*n; i++)
        if (grid[i/n][i%n] == 1) maxArea = max(maxArea, sz[find(i)]);
    
    // Try flipping each 0
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++)
            if (grid[i][j] == 0) {
                unordered_set<int> roots;
                int area = 1;
                for (int d = 0; d < 4; d++) {
                    int nr = i+dirs[d], nc = j+dirs[d+1];
                    if (nr>=0 && nr<n && nc>=0 && nc<n && grid[nr][nc]==1)
                        roots.insert(find(nr*n+nc));
                }
                for (int r : roots) area += sz[r];
                maxArea = max(maxArea, area);
            }
    
    return maxArea;
}
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute force | O(N⁴) | O(N²) | TLE |
| Island labeling (BFS) | O(N²) | O(N²) | Clean optimal |
| DSU | O(N²) | O(N²) | Alternative optimal |

## Related Patterns
- [Union Find / DSU](../../Patterns/21_Union_Find_DSU.md)
- [Graph BFS/DFS](../../Patterns/19_Graph_BFS.md)

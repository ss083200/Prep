# Swim in Rising Water — LC #778

**Pattern:** Binary Search + DSU / BFS  
**Difficulty:** Hard  
**Companies:** Google, Amazon  
**Link:** [LeetCode #778](https://leetcode.com/problems/swim-in-rising-water/)

---

## Problem Statement

N×N grid of elevations. At time t, you can swim to cells with elevation ≤ t. Find minimum time to reach (N-1, N-1) from (0,0).

---

## 🔑 Hook
> "Three views: (1) Binary search on answer + BFS/DFS to validate. (2) Dijkstra/Prim: min-cost path where cost = max elevation on path. (3) DSU: add cells in elevation order until (0,0) connects to (N-1,N-1)."

---

## Approach 1 — Binary Search + BFS — O(N² log N)

```cpp
int swimInWater(vector<vector<int>>& grid) {
    int n = grid.size();
    int lo = grid[0][0], hi = n * n - 1;
    
    while (lo < hi) {
        int mid = (lo + hi) / 2;
        if (canReach(grid, mid)) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}

bool canReach(vector<vector<int>>& grid, int t) {
    int n = grid.size();
    if (grid[0][0] > t) return false;
    vector<vector<bool>> vis(n, vector<bool>(n, false));
    queue<pair<int,int>> q;
    q.push({0, 0}); vis[0][0] = true;
    int dirs[] = {0,1,0,-1,0};
    
    while (!q.empty()) {
        auto [r, c] = q.front(); q.pop();
        if (r == n-1 && c == n-1) return true;
        for (int d = 0; d < 4; d++) {
            int nr = r+dirs[d], nc = c+dirs[d+1];
            if (nr>=0 && nr<n && nc>=0 && nc<n && !vis[nr][nc] && grid[nr][nc] <= t) {
                vis[nr][nc] = true;
                q.push({nr, nc});
            }
        }
    }
    return false;
}
```

| Time | Space |
|------|-------|
| O(N² log N) | O(N²) |

---

## Approach 2 — Dijkstra (Min-Max Path) — O(N² log N) ⭐

```cpp
int swimInWater(vector<vector<int>>& grid) {
    int n = grid.size();
    vector<vector<int>> dist(n, vector<int>(n, INT_MAX));
    priority_queue<array<int,3>, vector<array<int,3>>, greater<>> pq;
    
    dist[0][0] = grid[0][0];
    pq.push({grid[0][0], 0, 0});
    int dirs[] = {0,1,0,-1,0};
    
    while (!pq.empty()) {
        auto [t, r, c] = pq.top(); pq.pop();
        if (r == n-1 && c == n-1) return t;
        if (t > dist[r][c]) continue;
        
        for (int d = 0; d < 4; d++) {
            int nr = r+dirs[d], nc = c+dirs[d+1];
            if (nr>=0 && nr<n && nc>=0 && nc<n) {
                int newT = max(t, grid[nr][nc]);
                if (newT < dist[nr][nc]) {
                    dist[nr][nc] = newT;
                    pq.push({newT, nr, nc});
                }
            }
        }
    }
    return -1;
}
```

| Time | Space |
|------|-------|
| O(N² log N) | O(N²) |

---

## Approach 3 — DSU (Sort cells by elevation) — O(N² log N²)

```cpp
int swimInWater(vector<vector<int>>& grid) {
    int n = grid.size();
    vector<int> parent(n * n), rank_(n * n, 0);
    iota(parent.begin(), parent.end(), 0);
    
    function<int(int)> find = [&](int x) {
        return parent[x] == x ? x : parent[x] = find(parent[x]);
    };
    
    // Sort cells by elevation
    vector<pair<int,int>> cells;  // {elevation, cell_id}
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++)
            cells.push_back({grid[i][j], i * n + j});
    sort(cells.begin(), cells.end());
    
    vector<bool> active(n * n, false);
    int dirs[] = {0,1,0,-1,0};
    
    for (auto& [elev, id] : cells) {
        active[id] = true;
        int r = id / n, c = id % n;
        
        for (int d = 0; d < 4; d++) {
            int nr = r+dirs[d], nc = c+dirs[d+1];
            int nid = nr * n + nc;
            if (nr>=0 && nr<n && nc>=0 && nc<n && active[nid]) {
                int px = find(id), py = find(nid);
                if (px != py) {
                    if (rank_[px] < rank_[py]) swap(px, py);
                    parent[py] = px;
                    if (rank_[px] == rank_[py]) rank_[px]++;
                }
            }
        }
        
        // Check if (0,0) connects to (n-1,n-1)
        if (find(0) == find(n * n - 1)) return elev;
    }
    return -1;
}
```

| Time | Space |
|------|-------|
| O(N² log N) | O(N²) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Binary Search + BFS | O(N² log N) | O(N²) | Intuitive |
| Dijkstra (min-max) | O(N² log N) | O(N²) | Standard shortest path variant |
| DSU | O(N² log N) | O(N²) | Process cells in elevation order |

## Related Patterns
- [Union Find / DSU](../../Patterns/21_Union_Find_DSU.md)
- [Binary Search on Answer](../../Patterns/04_Binary_Search.md)

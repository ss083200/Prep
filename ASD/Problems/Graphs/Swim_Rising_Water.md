# Swim in Rising Water — LC #778

**Pattern:** Dijkstra / Binary Search + BFS  
**Difficulty:** Hard  
**Companies:** Google, Amazon  
**Link:** [LeetCode #778](https://leetcode.com/problems/swim-in-rising-water/)

---

## Problem Statement

Given an `n x n` integer grid where `grid[i][j]` represents elevation, at time `t` you can swim to adjacent cells with elevation ≤ `t`. Find the minimum time to swim from `(0,0)` to `(n-1,n-1)`.

### Examples

```
Input: grid = [[0,2],[1,3]]     Output: 3
Input: grid = [[0,1,2,3,4],[24,23,22,21,5],[12,13,14,15,16],[11,17,18,19,20],[10,9,8,7,6]]
Output: 16
```

---

## Intuition

> **🔑 Hook: "Modified Dijkstra — edge weight = max elevation on the path. Minimize the maximum elevation encountered."**

The answer is the minimum `t` such that there exists a path from (0,0) to (n-1,n-1) where all cells have elevation ≤ `t`. This is equivalent to finding the path that minimizes the maximum cell value (minimax path).

---

## Approach 1 — Modified Dijkstra (Min-Heap)

```cpp
int swimInWater(vector<vector<int>>& grid) {
    int n = grid.size();
    vector<vector<int>> dist(n, vector<int>(n, INT_MAX));
    priority_queue<tuple<int,int,int>, vector<tuple<int,int,int>>, greater<>> pq;
    
    dist[0][0] = grid[0][0];
    pq.push({grid[0][0], 0, 0});
    int dirs[4][2] = {{0,1},{0,-1},{1,0},{-1,0}};
    
    while (!pq.empty()) {
        auto [t, r, c] = pq.top(); pq.pop();
        
        if (r == n-1 && c == n-1) return t;
        if (t > dist[r][c]) continue;
        
        for (auto& d : dirs) {
            int nr = r + d[0], nc = c + d[1];
            if (nr >= 0 && nr < n && nc >= 0 && nc < n) {
                int newDist = max(t, grid[nr][nc]);  // Max elevation on path
                if (newDist < dist[nr][nc]) {
                    dist[nr][nc] = newDist;
                    pq.push({newDist, nr, nc});
                }
            }
        }
    }
    
    return -1;
}
```

## Approach 2 — Binary Search + BFS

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
    
    vector<vector<bool>> visited(n, vector<bool>(n, false));
    queue<pair<int,int>> q;
    q.push({0,0});
    visited[0][0] = true;
    int dirs[4][2] = {{0,1},{0,-1},{1,0},{-1,0}};
    
    while (!q.empty()) {
        auto [r, c] = q.front(); q.pop();
        if (r == n-1 && c == n-1) return true;
        for (auto& d : dirs) {
            int nr = r + d[0], nc = c + d[1];
            if (nr >= 0 && nr < n && nc >= 0 && nc < n 
                && !visited[nr][nc] && grid[nr][nc] <= t) {
                visited[nr][nc] = true;
                q.push({nr, nc});
            }
        }
    }
    return false;
}
```

---

## Complexity

| Approach | Time | Space |
|----------|------|-------|
| Dijkstra | O(N² log N) | O(N²) |
| BS + BFS | O(N² log N) | O(N²) |

---

## Similar Problems
- [Path With Minimum Effort (LC #1631)](https://leetcode.com/problems/path-with-minimum-effort/)
- [Shortest Path Obstacles (LC #1293)](https://leetcode.com/problems/shortest-path-in-a-grid-with-obstacles-elimination/)

## Related Patterns
- [Graph BFS/DFS](../../Patterns/19_Graph_BFS_DFS.md)

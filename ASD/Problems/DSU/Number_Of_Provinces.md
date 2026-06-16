# Number of Provinces — LC #547

**Pattern:** Union Find / DFS  
**Difficulty:** Medium  
**Companies:** Amazon, Google, Meta  
**Link:** [LeetCode #547](https://leetcode.com/problems/number-of-provinces/)

---

## Problem Statement

Given `n` cities and an `n×n` adjacency matrix `isConnected` where `isConnected[i][j] = 1` means cities i and j are directly connected. Return the number of provinces (connected components).

### Examples

```
Input: isConnected = [[1,1,0],[1,1,0],[0,0,1]]
Output: 2  (cities 0,1 form one province; city 2 is alone)
```

---

## 🔑 Hook
> "Count connected components. DFS/BFS: start from unvisited, flood fill, count starts. DSU: union connected cities, count distinct parents."

---

## Approach 1 — DFS — O(N²)

```cpp
int findCircleNum(vector<vector<int>>& isConnected) {
    int n = isConnected.size(), provinces = 0;
    vector<bool> visited(n, false);
    
    for (int i = 0; i < n; i++) {
        if (!visited[i]) {
            provinces++;
            dfs(i, isConnected, visited);
        }
    }
    return provinces;
}

void dfs(int city, vector<vector<int>>& g, vector<bool>& vis) {
    vis[city] = true;
    for (int j = 0; j < g.size(); j++) {
        if (g[city][j] == 1 && !vis[j])
            dfs(j, g, vis);
    }
}
```

| Time | Space |
|------|-------|
| O(N²) | O(N) |

---

## Approach 2 — BFS — O(N²)

```cpp
int findCircleNum(vector<vector<int>>& isConnected) {
    int n = isConnected.size(), provinces = 0;
    vector<bool> visited(n, false);
    
    for (int i = 0; i < n; i++) {
        if (!visited[i]) {
            provinces++;
            queue<int> q;
            q.push(i);
            visited[i] = true;
            while (!q.empty()) {
                int city = q.front(); q.pop();
                for (int j = 0; j < n; j++) {
                    if (isConnected[city][j] == 1 && !visited[j]) {
                        visited[j] = true;
                        q.push(j);
                    }
                }
            }
        }
    }
    return provinces;
}
```

---

## Approach 3 — Union Find (DSU) — O(N² × α(N)) ⭐

```cpp
class DSU {
    vector<int> parent, rank_;
public:
    int components;
    
    DSU(int n) : parent(n), rank_(n, 0), components(n) {
        iota(parent.begin(), parent.end(), 0);
    }
    
    int find(int x) {
        return parent[x] == x ? x : parent[x] = find(parent[x]);
    }
    
    void unite(int x, int y) {
        int px = find(x), py = find(y);
        if (px == py) return;
        components--;
        if (rank_[px] < rank_[py]) swap(px, py);
        parent[py] = px;
        if (rank_[px] == rank_[py]) rank_[px]++;
    }
};

int findCircleNum(vector<vector<int>>& isConnected) {
    int n = isConnected.size();
    DSU dsu(n);
    
    for (int i = 0; i < n; i++)
        for (int j = i + 1; j < n; j++)
            if (isConnected[i][j])
                dsu.unite(i, j);
    
    return dsu.components;
}
```

| Time | Space |
|------|-------|
| O(N² × α(N)) ≈ O(N²) | O(N) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| DFS | O(N²) | O(N) | Simple |
| BFS | O(N²) | O(N) | Iterative |
| DSU | O(N²) | O(N) | Best for dynamic connectivity |

## Related Patterns
- [Union Find / DSU](../../Patterns/21_Union_Find_DSU.md)
- [Graph BFS/DFS](../../Patterns/19_Graph_BFS.md)

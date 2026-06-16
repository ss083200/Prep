# Redundant Connection — LC #684

**Pattern:** Union Find  
**Difficulty:** Medium  
**Companies:** Google, Amazon  
**Link:** [LeetCode #684](https://leetcode.com/problems/redundant-connection/)

---

## Problem Statement

Given a graph that started as a tree with one extra edge added, find that extra edge. If multiple answers, return the one appearing last in the input.

### Examples

```
Input: edges = [[1,2],[1,3],[2,3]]
Output: [2,3]  (removing [2,3] restores tree)
```

---

## 🔑 Hook
> "Process edges one by one. The first edge that connects two already-connected nodes creates a cycle — that's the redundant edge. Classic DSU use case."

---

## Approach 1 — DFS Cycle Detection — O(N²)

For each edge, check if there's already a path between the two nodes (DFS). If yes, that's the answer.

```cpp
vector<int> findRedundantConnection(vector<vector<int>>& edges) {
    int n = edges.size();
    vector<vector<int>> adj(n + 1);
    
    for (auto& e : edges) {
        // Check if path exists from e[0] to e[1]
        vector<bool> visited(n + 1, false);
        if (!adj[e[0]].empty() && !adj[e[1]].empty() && hasPath(e[0], e[1], adj, visited))
            return e;
        adj[e[0]].push_back(e[1]);
        adj[e[1]].push_back(e[0]);
    }
    return {};
}

bool hasPath(int src, int dst, vector<vector<int>>& adj, vector<bool>& vis) {
    if (src == dst) return true;
    vis[src] = true;
    for (int nei : adj[src])
        if (!vis[nei] && hasPath(nei, dst, adj, vis)) return true;
    return false;
}
```

| Time | Space |
|------|-------|
| O(N²) | O(N) |

---

## Approach 2 — Union Find — O(N × α(N)) ⭐ OPTIMAL

```cpp
vector<int> parent, rank_;

int find(int x) {
    return parent[x] == x ? x : parent[x] = find(parent[x]);
}

bool unite(int x, int y) {
    int px = find(x), py = find(y);
    if (px == py) return false;  // Already connected → cycle!
    if (rank_[px] < rank_[py]) swap(px, py);
    parent[py] = px;
    if (rank_[px] == rank_[py]) rank_[px]++;
    return true;
}

vector<int> findRedundantConnection(vector<vector<int>>& edges) {
    int n = edges.size();
    parent.resize(n + 1);
    rank_.assign(n + 1, 0);
    iota(parent.begin(), parent.end(), 0);
    
    for (auto& e : edges) {
        if (!unite(e[0], e[1]))  // Can't union → they're already connected
            return e;
    }
    return {};
}
```

| Time | Space |
|------|-------|
| O(N × α(N)) ≈ O(N) | O(N) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| DFS per edge | O(N²) | O(N) | Brute force |
| Union Find | O(N) | O(N) | Optimal |

## Related Patterns
- [Union Find / DSU](../../Patterns/21_Union_Find_DSU.md)

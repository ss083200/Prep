# Find if Path Exists — LC #1971

**Pattern:** BFS / DFS / DSU  
**Difficulty:** Easy  
**Companies:** Amazon  
**Link:** [LeetCode #1971](https://leetcode.com/problems/find-if-path-exists-in-graph/)

---

## Problem Statement

Given an undirected graph with `n` vertices and edges, determine if there's a valid path from `source` to `destination`.

### Examples

```
Input: n=3, edges=[[0,1],[1,2],[2,0]], source=0, destination=2
Output: true
```

---

## Intuition

> **🔑 Hook: "Simple graph reachability — BFS/DFS from source, check if destination is visited. Or DSU: are they in the same component?"**

---

## Solutions

**BFS:**
```cpp
bool validPath(int n, vector<vector<int>>& edges, int src, int dst) {
    vector<vector<int>> adj(n);
    for (auto& e : edges) {
        adj[e[0]].push_back(e[1]);
        adj[e[1]].push_back(e[0]);
    }
    
    vector<bool> visited(n, false);
    queue<int> q;
    q.push(src);
    visited[src] = true;
    
    while (!q.empty()) {
        int node = q.front(); q.pop();
        if (node == dst) return true;
        for (int nb : adj[node]) {
            if (!visited[nb]) {
                visited[nb] = true;
                q.push(nb);
            }
        }
    }
    return false;
}
```

**DSU:**
```cpp
bool validPath(int n, vector<vector<int>>& edges, int src, int dst) {
    vector<int> parent(n);
    iota(parent.begin(), parent.end(), 0);
    
    function<int(int)> find = [&](int x) {
        return parent[x] == x ? x : parent[x] = find(parent[x]);
    };
    
    for (auto& e : edges) parent[find(e[0])] = find(e[1]);
    return find(src) == find(dst);
}
```

---

## Complexity

| Approach | Time | Space |
|----------|------|-------|
| BFS/DFS | O(V + E) | O(V + E) |
| DSU | O(E × α(V)) | O(V) |

## Related Patterns
- [Graph BFS/DFS](../../Patterns/19_Graph_BFS_DFS.md)
- [Union Find / DSU](../../Patterns/21_Union_Find_DSU.md)

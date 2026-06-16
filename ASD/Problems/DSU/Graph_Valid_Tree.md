# Graph Valid Tree — LC #261

**Pattern:** Union Find / DFS  
**Difficulty:** Medium  
**Companies:** Google, Amazon  
**Link:** [LeetCode #261](https://leetcode.com/problems/graph-valid-tree/)

---

## Problem Statement

Given n nodes (0 to n-1) and list of edges, determine if they form a valid tree (connected + no cycles).

### Key Insight
A valid tree with n nodes has exactly n-1 edges, is connected, and has no cycles.

---

## 🔑 Hook
> "Tree = connected + no cycles. Check: edges == n-1 AND all nodes reachable from any node (BFS/DFS). Or: DSU — no edge should connect same-component nodes."

---

## Approach 1 — DFS/BFS — O(N + E)

```cpp
bool validTree(int n, vector<vector<int>>& edges) {
    if (edges.size() != n - 1) return false;  // Quick check
    
    vector<vector<int>> adj(n);
    for (auto& e : edges) {
        adj[e[0]].push_back(e[1]);
        adj[e[1]].push_back(e[0]);
    }
    
    // BFS to check connectivity
    vector<bool> visited(n, false);
    queue<int> q;
    q.push(0);
    visited[0] = true;
    int count = 0;
    
    while (!q.empty()) {
        int node = q.front(); q.pop();
        count++;
        for (int nei : adj[node]) {
            if (!visited[nei]) {
                visited[nei] = true;
                q.push(nei);
            }
        }
    }
    
    return count == n;  // All nodes reachable
}
```

| Time | Space |
|------|-------|
| O(N + E) | O(N + E) |

---

## Approach 2 — Union Find — O(N × α(N)) ⭐

```cpp
bool validTree(int n, vector<vector<int>>& edges) {
    if (edges.size() != n - 1) return false;
    
    vector<int> parent(n), rank_(n, 0);
    iota(parent.begin(), parent.end(), 0);
    
    function<int(int)> find = [&](int x) {
        return parent[x] == x ? x : parent[x] = find(parent[x]);
    };
    
    for (auto& e : edges) {
        int px = find(e[0]), py = find(e[1]);
        if (px == py) return false;  // Cycle detected
        if (rank_[px] < rank_[py]) swap(px, py);
        parent[py] = px;
        if (rank_[px] == rank_[py]) rank_[px]++;
    }
    
    return true;  // n-1 edges + no cycle → connected tree
}
```

| Time | Space |
|------|-------|
| O(N × α(N)) | O(N) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| BFS/DFS | O(N + E) | O(N + E) | Build adj list |
| DSU | O(N) | O(N) | No adj list needed |

## Related Patterns
- [Union Find / DSU](../../Patterns/21_Union_Find_DSU.md)

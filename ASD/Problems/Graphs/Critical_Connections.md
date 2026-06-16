# Critical Connections (Bridges) — LC #1192

**Pattern:** Tarjan's Algorithm  
**Difficulty:** Hard  
**Companies:** Amazon, Google  
**Link:** [LeetCode #1192](https://leetcode.com/problems/critical-connections-in-a-network/)

---

## Problem Statement

Given `n` servers numbered `0` to `n-1` connected by undirected edges (connections), find all **critical connections** — edges whose removal disconnects the graph (bridges).

### Examples

```
Input:  n = 4, connections = [[0,1],[1,2],[2,0],[1,3]]
Output: [[1,3]]
```

```
    0 ── 1 ── 3
     \  /
      2
      
Edge [1,3] is a bridge. Removing it disconnects node 3.
Edges [0,1], [1,2], [2,0] form a cycle → not bridges.
```

### Constraints
- `2 <= n <= 10^5`
- `n - 1 <= connections.length <= 10^5`

---

## Intuition

> **🔑 Hook: "Tarjan's — track discovery time and lowest reachable ancestor. Edge (u,v) is a bridge if low[v] > disc[u] (v can't reach u or above without this edge)."**

```
╔═══════════════════════════════════════════════════════════════════╗
║  TARJAN'S BRIDGE-FINDING                                          ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  disc[u] = when u was first discovered (DFS order)               ║
║  low[u]  = earliest discovery time reachable from u's subtree   ║
║                                                                   ║
║  Edge (u → v) is a BRIDGE if:                                    ║
║    low[v] > disc[u]                                              ║
║    Meaning: v (and its subtree) CANNOT reach u or anything       ║
║    discovered before u, except through edge (u,v)                ║
║                                                                   ║
║  Example: 0─1─3                                                  ║
║            \ /                                                    ║
║             2                                                     ║
║                                                                   ║
║  DFS from 0:                                                     ║
║    disc: [0, 1, 2, 3]                                            ║
║    low:  [0, 0, 0, 3]                                            ║
║                                                                   ║
║  Edge (1,3): low[3]=3 > disc[1]=1 → BRIDGE ✓                   ║
║  Edge (1,2): low[2]=0 ≤ disc[1]=1 → NOT bridge (cycle exists)  ║
║  Edge (0,1): low[1]=0 ≤ disc[0]=0 → NOT bridge                 ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Optimal — Tarjan's Algorithm — O(V + E)

```cpp
class Solution {
    int timer = 0;
    vector<int> disc, low;
    vector<vector<int>> adj, result;
    
    void dfs(int u, int parent) {
        disc[u] = low[u] = timer++;
        
        for (int v : adj[u]) {
            if (v == parent) continue;  // Skip the edge we came from
            
            if (disc[v] == -1) {
                // Tree edge — v not yet visited
                dfs(v, u);
                low[u] = min(low[u], low[v]);  // Update from child's subtree
                
                // Bridge condition: v can't reach u or above
                if (low[v] > disc[u]) {
                    result.push_back({u, v});
                }
            } else {
                // Back edge — v already visited (ancestor)
                low[u] = min(low[u], disc[v]);  // Can reach this ancestor
            }
        }
    }
    
public:
    vector<vector<int>> criticalConnections(int n, vector<vector<int>>& connections) {
        adj.resize(n);
        disc.assign(n, -1);
        low.assign(n, -1);
        
        for (auto& c : connections) {
            adj[c[0]].push_back(c[1]);
            adj[c[1]].push_back(c[0]);
        }
        
        dfs(0, -1);
        return result;
    }
};
```

---

## Dry Run

```
n=4, connections=[[0,1],[1,2],[2,0],[1,3]]

┌────────────────────────────────────────────────────────────┐
│ dfs(0, -1): disc[0]=0, low[0]=0                            │
│   → dfs(1, 0): disc[1]=1, low[1]=1                        │
│       → dfs(2, 1): disc[2]=2, low[2]=2                    │
│           → neighbor 0: visited, back edge                 │
│             low[2] = min(2, disc[0]) = min(2,0) = 0       │
│         Return. low[1] = min(1, low[2]) = min(1,0) = 0    │
│         Bridge? low[2]=0 > disc[1]=1? NO                   │
│       → dfs(3, 1): disc[3]=3, low[3]=3                    │
│           No unvisited neighbors.                           │
│         Return. low[1] = min(0, low[3]) = min(0,3) = 0    │
│         Bridge? low[3]=3 > disc[1]=1? YES! → [1,3]        │
│     Return. low[0] = min(0, low[1]) = min(0,0) = 0        │
│     Bridge? low[1]=0 > disc[0]=0? NO                       │
│                                                              │
│ Result: [[1,3]] ✓                                           │
└────────────────────────────────────────────────────────────┘
```

---

## Complexity

| Approach | Time | Space |
|----------|------|-------|
| Tarjan's | O(V + E) | O(V + E) |

---

## Similar Problems
- [Articulation Points](https://www.geeksforgeeks.org/problems/articulation-point-1/1) — nodes whose removal disconnects
- [Biconnected Components](https://www.geeksforgeeks.org/biconnected-components/)

## Related Patterns
- [Graph BFS/DFS](../../Patterns/19_Graph_BFS_DFS.md)

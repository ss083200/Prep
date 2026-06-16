# Problem 12: Maximum Bipartite Matching (Hopcroft-Karp)

## Problem Statement
Given a bipartite graph with N nodes on the left, M nodes on the right, and E edges, find the maximum number of edges such that no two selected edges share an endpoint.

**Constraints:** N, M ≤ 5×10⁴, E ≤ 5×10⁵

---

## Why Hopcroft-Karp?
Simple augmenting-path (Kuhn's algorithm) is O(V×E). Hopcroft-Karp finds **multiple shortest augmenting paths** simultaneously via BFS, achieving O(E√V).

---

## Approach

```
╔══════════════════════════════════════════════════════════════════╗
║  HOPCROFT-KARP ALGORITHM:                                       ║
║                                                                  ║
║  Repeat until no augmenting paths exist:                        ║
║    1. BFS: Find ALL shortest augmenting paths (layered graph)  ║
║    2. DFS: Find a MAXIMAL SET of vertex-disjoint augmenting    ║
║            paths in the layered graph                           ║
║    3. Augment all found paths simultaneously                   ║
║                                                                  ║
║  Key insight: each phase increases matching by at least 1,     ║
║  and after O(√V) phases, the matching is maximum.              ║
║  Each phase takes O(E), so total = O(E√V).                    ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Visualization

```
Left:  [1, 2, 3, 4]
Right: [A, B, C, D]
Edges: 1-A, 1-B, 2-A, 2-C, 3-B, 3-D, 4-C, 4-D

Phase 1 - BFS finds shortest augmenting paths (length 1):
  Free left nodes: {1, 2, 3, 4}
  1→A (free) → augmenting path!
  2→C (free) → augmenting path!
  3→B (free) → augmenting path!
  4→D (free) → augmenting path!
  
  Augment all: match = {1-A, 2-C, 3-B, 4-D}
  Matching size = 4 (maximum!)

Different example with conflicts:
  Edges: 1-A, 1-B, 2-A, 3-B

  Phase 1 - BFS (length 1 augmenting paths):
    1→A → augmenting. Augment: match 1-A
    2→A → A is matched! Go to layer 2...
    3→B → augmenting. Augment: match 3-B
    Current matching: {1-A, 3-B}, size=2
  
  Phase 2 - BFS finds length-3 augmenting path:
    Free left: {2}
    2→A (matched to 1) → 1→B (matched to 3)? No, B matched to 3
    2→A (matched to 1) → 1→B (free!) → augmenting path: 2-A-1-B
    Augment: match 2-A, match 1-B, unmatch 1-A
    New matching: {2-A, 1-B, 3-B}? Wait, B can't be matched twice.
    
  Let me redo: Edges: 1-A, 1-B, 2-A, 3-B
    Phase 1: match 1-A, 3-B (size 2)
    Phase 2: augmenting path for node 2:
      2→A→1→B (B is matched to 3)→... 
      Actually: 2→A (matched to 1)→1→B (matched to 3)→3 has no other edges → fail
      Try: 2→A→1→B→3→(no other edges) → no augmenting path
    Maximum matching = 2.
```

---

## Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

struct HopcroftKarp {
    int n, m;  // left size, right size
    vector<vector<int>> adj;  // adj[left_node] = list of right nodes
    vector<int> matchL, matchR;  // matching partners (-1 if unmatched)
    vector<int> dist;  // BFS layers for left nodes
    
    HopcroftKarp(int n, int m) : n(n), m(m), adj(n), matchL(n, -1), matchR(m, -1), dist(n) {}
    
    void addEdge(int u, int v) {
        adj[u].push_back(v);  // u in left, v in right
    }
    
    // BFS: build layered graph of shortest augmenting paths
    bool bfs() {
        queue<int> q;
        for (int u = 0; u < n; u++) {
            if (matchL[u] == -1) {
                dist[u] = 0;
                q.push(u);
            } else {
                dist[u] = INT_MAX;
            }
        }
        
        bool found = false;
        while (!q.empty()) {
            int u = q.front(); q.pop();
            for (int v : adj[u]) {
                int next = matchR[v];  // partner of v on right side
                if (next == -1) {
                    found = true;  // found augmenting path end
                } else if (dist[next] == INT_MAX) {
                    dist[next] = dist[u] + 1;
                    q.push(next);
                }
            }
        }
        return found;
    }
    
    // DFS: find augmenting path from u in the layered graph
    bool dfs(int u) {
        for (int v : adj[u]) {
            int next = matchR[v];
            if (next == -1 || (dist[next] == dist[u] + 1 && dfs(next))) {
                matchL[u] = v;
                matchR[v] = u;
                return true;
            }
        }
        dist[u] = INT_MAX;  // remove u from layered graph (optimization)
        return false;
    }
    
    int maxMatching() {
        int matching = 0;
        while (bfs()) {
            for (int u = 0; u < n; u++) {
                if (matchL[u] == -1) {
                    if (dfs(u)) matching++;
                }
            }
        }
        return matching;
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int n, m, e;
    cin >> n >> m >> e;
    
    HopcroftKarp hk(n, m);
    
    for (int i = 0; i < e; i++) {
        int u, v;
        cin >> u >> v;
        u--; v--;  // 0-indexed
        hk.addEdge(u, v);
    }
    
    cout << hk.maxMatching() << "\n";
    
    return 0;
}
```

---

## Complexity
| Algorithm | Time |
|-----------|------|
| Kuhn's (simple) | O(V × E) |
| **Hopcroft-Karp** | **O(E × √V)** |
| Hungarian (weighted) | O(N³) |

Space: O(V + E)

---

## Key Takeaways
- BFS finds the shortest augmenting path length, then DFS finds multiple disjoint paths of that length
- The `dist[u] = INT_MAX` trick in DFS prunes explored dead-ends (critical for performance)
- After O(√V) BFS phases, matching is guaranteed maximum
- For **weighted** bipartite matching → use Hungarian algorithm (Problem 14)

## Related
- [Bipartite Matching Concept](../Concepts/Bipartite_Matching_Hungarian.md)
- [Problem 13: Min Cut Network](13_Min_Cut_Network.md)
- [Problem 14: Assignment Problem](14_Assignment_Problem.md)

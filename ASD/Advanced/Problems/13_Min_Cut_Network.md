# Problem 13: Min Cut in Network (Dinic's Algorithm)

## Problem Statement
Given a directed graph with N nodes, M edges with capacities, source S and sink T, find the **maximum flow** from S to T (equivalently, the **minimum cut** separating S from T).

**Constraints:** N ≤ 500, M ≤ 5000, capacities ≤ 10⁹

---

## Why Dinic's?
Ford-Fulkerson with BFS (Edmonds-Karp) is O(VE²). Dinic's algorithm is faster: O(V²E) in general, O(E√V) for unit-capacity graphs, and excellent in practice.

---

## Approach

```
╔══════════════════════════════════════════════════════════════════╗
║  DINIC'S ALGORITHM:                                             ║
║                                                                  ║
║  Repeat until no s→t path exists in residual graph:            ║
║    1. BFS from S: build LEVEL GRAPH (assign levels/depths)     ║
║       Level[u] = shortest distance from S to u in residual     ║
║    2. DFS from S: find BLOCKING FLOW in level graph            ║
║       Only traverse edges going to next level (level[v]=level[u]+1)║
║       "Block" = no more s→t path in level graph               ║
║    3. Add blocking flow to total flow                          ║
║                                                                  ║
║  Key insight: each phase increases shortest path length by ≥1 ║
║  → At most O(V) phases. Each phase: O(VE). Total: O(V²E).    ║
║                                                                  ║
║  MAX-FLOW MIN-CUT THEOREM:                                      ║
║  max flow = min cut = minimum total capacity of edges whose    ║
║  removal disconnects S from T.                                  ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Visualization

```
Network:
    S ──10──→ A ──8──→ T
    |         ↑  \      ↑
    5         2   4     6
    ↓         |    ↓    |
    B ──3───→ C ──7──→ D

Phase 1 - BFS levels: S=0, A=1, B=1, C=2, D=2, T=2
Level graph edges (only forward in levels):
  S→A(10), S→B(5), A→T(8), A→D(4), B→C(3), C→D(7), D→T(6)

DFS blocking flow:
  S→A→T: push 8 (limited by A→T capacity 8)
  S→A→D→T: push 2 (limited by remaining S→A: 10-8=2)
  S→B→C→D→T: push 3 (limited by B→C: 3, remaining D→T: 6-2=4)
  Blocking flow = 8+2+3 = 13

Phase 2 - BFS on residual: new levels...
  S→B has remaining 2, B→C saturated, look for other paths...
  If no S→T path exists in residual → done!

Max flow = 13 (example simplified)

MIN CUT: The set of edges crossing from S-reachable to T-reachable
after the final BFS (where level[v] is undefined for T-side nodes).
```

---

## Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Dinic {
    struct Edge {
        int to, rev;
        long long cap;
    };
    
    int n;
    vector<vector<Edge>> graph;
    vector<int> level, iter;
    
    Dinic(int n) : n(n), graph(n), level(n), iter(n) {}
    
    void addEdge(int from, int to, long long cap) {
        graph[from].push_back({to, (int)graph[to].size(), cap});
        graph[to].push_back({from, (int)graph[from].size() - 1, 0});  // reverse edge
    }
    
    // BFS: build level graph
    bool bfs(int s, int t) {
        fill(level.begin(), level.end(), -1);
        queue<int> q;
        level[s] = 0;
        q.push(s);
        
        while (!q.empty()) {
            int v = q.front(); q.pop();
            for (auto& e : graph[v]) {
                if (e.cap > 0 && level[e.to] < 0) {
                    level[e.to] = level[v] + 1;
                    q.push(e.to);
                }
            }
        }
        return level[t] >= 0;
    }
    
    // DFS: find blocking flow
    long long dfs(int v, int t, long long f) {
        if (v == t) return f;
        for (int& i = iter[v]; i < (int)graph[v].size(); i++) {
            Edge& e = graph[v][i];
            if (e.cap > 0 && level[v] < level[e.to]) {
                long long d = dfs(e.to, t, min(f, e.cap));
                if (d > 0) {
                    e.cap -= d;
                    graph[e.to][e.rev].cap += d;
                    return d;
                }
            }
        }
        return 0;
    }
    
    long long maxflow(int s, int t) {
        long long flow = 0;
        while (bfs(s, t)) {
            fill(iter.begin(), iter.end(), 0);
            long long d;
            while ((d = dfs(s, t, LLONG_MAX)) > 0)
                flow += d;
        }
        return flow;
    }
    
    // Find min cut: after maxflow, nodes with level[u]>=0 are S-side
    vector<pair<int,int>> minCut(int s) {
        vector<pair<int,int>> cutEdges;
        for (int u = 0; u < n; u++) {
            if (level[u] < 0) continue;  // not reachable from S
            for (auto& e : graph[u]) {
                if (level[e.to] < 0 && e.cap == 0) {
                    // This edge crosses the cut (was saturated)
                    cutEdges.push_back({u, e.to});
                }
            }
        }
        return cutEdges;
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int n, m, s, t;
    cin >> n >> m >> s >> t;
    s--; t--;
    
    Dinic dinic(n);
    
    for (int i = 0; i < m; i++) {
        int u, v;
        long long c;
        cin >> u >> v >> c;
        u--; v--;
        dinic.addEdge(u, v, c);
    }
    
    cout << dinic.maxflow(s, t) << "\n";
    
    return 0;
}
```

---

## Finding the Min Cut

```
After computing max flow, run one more BFS from S on residual graph.
  - Nodes reachable from S = "S-side" of cut
  - Nodes NOT reachable from S = "T-side" of cut
  - Cut edges = original edges from S-side to T-side

The capacity of the min cut = max flow (by max-flow min-cut theorem).
```

---

## Complexity
| Property | Value |
|----------|-------|
| Time (general) | O(V²E) |
| Time (unit capacity) | O(E√V) |
| Time (practice) | Much better than worst case |
| Space | O(V + E) |

---

## Key Takeaways
- Dinic's = BFS level graph + DFS blocking flow, repeat
- The `iter[]` array (current-arc optimization) avoids re-exploring dead-end edges → essential for speed
- Reverse edges with cap=0 allow "undoing" flow (residual graph)
- Min-cut = partition reachable/unreachable nodes after final BFS
- Many problems reduce to max-flow: bipartite matching, minimum vertex cover, project selection

## Related
- [Network Flow Concept](../Concepts/Network_Flow_Dinics.md)
- [Problem 12: Bipartite Matching](12_Max_Bipartite_Matching.md)

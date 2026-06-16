# Network Flow — Dinic's Algorithm

> **When to use:** Find the **maximum flow** from source to sink in a directed graph. Dinic's runs in O(V²E) general, but O(E√V) on unit-capacity graphs and O(V²E) on general graphs — much faster than Ford-Fulkerson/Edmonds-Karp in practice.

---

## 1. The Maximum Flow Problem

Given a directed graph with edge capacities, find the maximum amount of "flow" that can be sent from source `s` to sink `t`, respecting capacity constraints.

```
╔══════════════════════════════════════════════════════════════════╗
║  FLOW CONSTRAINTS:                                               ║
║  1. Capacity: flow(u,v) ≤ capacity(u,v) for every edge         ║
║  2. Conservation: for every node (except s,t):                  ║
║     flow_in = flow_out                                           ║
║  3. Skew symmetry: flow(u,v) = -flow(v,u)                      ║
║                                                                  ║
║  MAX-FLOW MIN-CUT THEOREM:                                      ║
║  Maximum flow = Minimum cut capacity                             ║
║  (The minimum total capacity of edges you'd need to remove      ║
║  to disconnect s from t)                                         ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 2. Why Dinic's Over Simpler Algorithms?

| Algorithm | Time | Notes |
|-----------|------|-------|
| Ford-Fulkerson (DFS) | O(E × maxflow) | Can be infinite for irrational capacities |
| Edmonds-Karp (BFS) | O(VE²) | Always terminates |
| **Dinic's** | **O(V²E)** | Uses BFS layering + blocking flows |
| Push-Relabel | O(V²E) or O(V³) | Better for dense graphs |

Dinic's is the standard choice for competitive programming due to good practical performance and simplicity.

---

## 3. Key Concepts in Dinic's Algorithm

### Residual Graph
After sending flow, each edge has **residual capacity** = capacity - flow. We also add **reverse edges** to allow "undoing" flow.

```
Original:     A ──(cap=10)──→ B
After flow=6: A ──(residual=4)──→ B    (can send 4 more)
              A ←──(residual=6)──  B    (can "undo" up to 6)
```

### Level Graph (BFS Layering)
BFS from source assigns levels. Only edges going to the NEXT level are kept. This prevents cycles and ensures progress.

```
Original graph:          Level graph (BFS from s):
  s → A → B → t           Level 0: s
  s → C → B               Level 1: A, C
  A → C                   Level 2: B
                           Level 3: t

Only edges that go from level i to level i+1 are used.
Edge A→C (same level) is EXCLUDED.
Edge B→A (backwards) is EXCLUDED.
```

### Blocking Flow
A flow in the level graph that saturates at least one edge on every s→t path in the level graph. Found using DFS with pruning.

---

## 4. Dinic's Algorithm — Overview

```
repeat:
  1. BFS from s → build level graph (assign levels to nodes)
     If t is unreachable → DONE (current flow is maximum)
  2. Find a BLOCKING FLOW in the level graph using DFS
     Add this blocking flow to the total flow
  3. Go back to step 1 (rebuild level graph with new residual capacities)

Number of iterations (phases): at most O(V)
  (because each phase increases the shortest s→t path length by ≥ 1)
```

---

## 5. Visual Walkthrough

```
Graph:
       10       10
  s ──────→ A ──────→ t
  |         ↑         ↑
  |10       |4        |10
  ↓         |         |
  B ──────→ C ──────→ D
       10       10

Capacities on edges as shown.

═══ PHASE 1 ═══
BFS from s: level[s]=0, level[A]=1, level[B]=1, level[C]=2, level[D]=2, level[t]=2

Level graph (edges from level i to i+1 only):
  s→A (0→1), s→B (0→1)
  A→t (1→2), B→C (1→2)
  
Wait, t is level 2 and D is level 2. C→D goes from 2→2 (same level, excluded).
C→t? Not in original. D→t goes from 2→2? Let me redo.

Actually let me re-examine edges:
  s→A(10), A→t(10), s→B(10), B→C(10), C→A(4), C→D(10), D→t(10)

BFS from s:
  Level 0: s
  Level 1: A (via s→A), B (via s→B)
  Level 2: t (via A→t), C (via B→C)
  Level 3: D (via C→D)   ← wait, C→A goes backwards (2→1)
  Level 4: nothing useful

Level graph edges (level i → level i+1):
  s→A(10): 0→1 ✓
  s→B(10): 0→1 ✓
  A→t(10): 1→2 ✓
  B→C(10): 1→2 ✓

Blocking flow in level graph:
  DFS: s→A→t: push 10 (saturates s→A and A→t)
  DFS: s→B→C→... C has no level-3 neighbor reaching t → dead end
  
  Hmm, t is at level 2. B→C is level 1→2. C→D is level 2→3 (t is level 2, D is level 3).
  So from C we can't reach t in this level graph.
  
  Blocking flow = 10 (just s→A→t)

Total flow so far: 10

═══ PHASE 2 ═══
Rebuild level graph with residual capacities:
  s→A: residual 0 (saturated)
  s→B: residual 10
  B→C: residual 10
  C→D: residual 10
  D→t: residual 10
  C→A: residual 4
  A→t: residual 0 (saturated)
  A→s: residual 10 (reverse edge)

BFS from s:
  Level 0: s
  Level 1: B (via s→B)
  Level 2: C (via B→C)
  Level 3: A (via C→A), D (via C→D)
  Level 4: t (via D→t)

Level graph:
  s→B(10): 0→1
  B→C(10): 1→2
  C→D(10): 2→3
  C→A(4): 2→3
  D→t(10): 3→4

Blocking flow:
  DFS: s→B→C→D→t: push min(10,10,10,10) = 10
  DFS: s→B→C→A→... A→t has 0 residual, dead end (but wait, original A→t=0)
  
  Actually C→A(4) at level 2→3, but from A there's no edge at level 3→4 
  (A→t residual is 0).
  
  Blocking flow = 10

Total flow: 20

═══ PHASE 3 ═══
BFS: t unreachable from s → DONE

Maximum flow = 20
```

---

## 6. Complete Implementation

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Dinic {
    struct Edge {
        int to, rev;     // destination, index of reverse edge
        long long cap;   // residual capacity
    };
    
    int n;
    vector<vector<Edge>> graph;
    vector<int> level, iter;  // BFS level, DFS iterator
    
    Dinic(int n) : n(n), graph(n), level(n), iter(n) {}
    
    // Add edge from u to v with capacity cap
    void addEdge(int from, int to, long long cap) {
        graph[from].push_back({to, (int)graph[to].size(), cap});
        graph[to].push_back({from, (int)graph[from].size() - 1, 0}); // reverse edge
    }
    
    // ─── BFS: Build level graph ──────────────────────────────────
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
        
        return level[t] >= 0;  // t is reachable
    }
    
    // ─── DFS: Find blocking flow ────────────────────────────────
    long long dfs(int v, int t, long long f) {
        if (v == t) return f;
        
        // iter[v] remembers which edges we've already tried (avoids re-exploring)
        for (int& i = iter[v]; i < (int)graph[v].size(); i++) {
            Edge& e = graph[v][i];
            if (e.cap > 0 && level[v] < level[e.to]) {
                long long d = dfs(e.to, t, min(f, e.cap));
                if (d > 0) {
                    e.cap -= d;                    // reduce forward capacity
                    graph[e.to][e.rev].cap += d;   // increase reverse capacity
                    return d;
                }
            }
        }
        
        return 0;
    }
    
    // ─── Main: Compute max flow ──────────────────────────────────
    long long maxflow(int s, int t) {
        long long flow = 0;
        
        while (bfs(s, t)) {           // Phase: build level graph
            fill(iter.begin(), iter.end(), 0);
            long long d;
            while ((d = dfs(s, t, LLONG_MAX)) > 0)  // Find blocking flows
                flow += d;
        }
        
        return flow;
    }
};
```

---

## 7. Finding the Minimum Cut

After max flow, the min cut is the set of edges crossing from "reachable from s in residual graph" to "unreachable":

```cpp
// After running maxflow(s, t):
vector<bool> visited(n, false);
// BFS/DFS from s in residual graph
queue<int> q;
q.push(s); visited[s] = true;
while (!q.empty()) {
    int v = q.front(); q.pop();
    for (auto& e : graph[v]) {
        if (e.cap > 0 && !visited[e.to]) {
            visited[e.to] = true;
            q.push(e.to);
        }
    }
}
// Min cut edges: edges (u,v) where visited[u]=true, visited[v]=false, 
// and original capacity > 0
```

---

## 8. Common Modeling Tricks

### Node capacity: Split node into two
```
Node v with capacity c:
  v_in ──(cap=c)──→ v_out
  All incoming edges go to v_in
  All outgoing edges leave from v_out
```

### Undirected edge: Add both directions
```
u ←→ v with capacity c:
  addEdge(u, v, c)
  addEdge(v, u, c)
```

### Multiple sources/sinks: Add super-source/super-sink
```
Super_s → s1 (cap=∞)
Super_s → s2 (cap=∞)
t1 → Super_t (cap=∞)
t2 → Super_t (cap=∞)
Max flow from Super_s to Super_t
```

---

## 9. Classic Applications

| Problem | Modeling |
|---------|---------|
| Bipartite matching | Source → left nodes (cap 1) → right nodes (cap 1) → sink |
| Min vertex cover (bipartite) | = Max matching (König's theorem) |
| Maximum independent set | = N - max matching (bipartite) |
| Min edge-disjoint paths | Each edge cap = 1, max flow = paths |
| Min node-disjoint paths | Node splitting + cap 1 |
| Image segmentation | Source = foreground, Sink = background, pixel edges |
| Project selection | Source/sink modeling with profits/costs |

---

## 10. Bipartite Matching via Max Flow

```
Left nodes: {L1, L2, L3}
Right nodes: {R1, R2, R3}
Edges: L1-R1, L1-R2, L2-R2, L3-R3

Model as flow network:
         ┌──→ L1 ──→ R1 ──┐
    S ───┼──→ L2 ──→ R2 ──┼──→ T
         └──→ L3 ──→ R3 ──┘
         
  S→Li: cap=1 (each left node matched once)
  Li→Rj: cap=1 (each edge used once)  
  Rj→T: cap=1 (each right node matched once)
  
Max flow = maximum matching size
```

---

## 11. Complexity Analysis

```
╔══════════════════════════════════════════════════════════════════╗
║  WHY O(V²E)?                                                    ║
║                                                                  ║
║  - Number of phases ≤ V (shortest path increases each phase)   ║
║  - Each phase: blocking flow takes O(VE) with DFS + iter[]     ║
║  - Total: O(V) × O(VE) = O(V²E)                               ║
║                                                                  ║
║  SPECIAL CASES (much faster):                                    ║
║  - Unit capacity graphs: O(E√V) — because only O(√V) phases   ║
║  - Bipartite matching: O(E√V) — direct consequence             ║
║  - In practice: often much faster than worst case              ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 12. Common Mistakes

1. **Forgetting reverse edges** — Every forward edge needs a reverse edge with capacity 0. This allows "undoing" flow.

2. **Not resetting iter[] each phase** — The `iter` array must be reset to 0 at the start of each BFS phase.

3. **Integer overflow** — Use `long long` for capacities when they can be large.

4. **Wrong reverse edge index** — When adding edge u→v, the reverse edge index is `graph[to].size()` BEFORE adding the reverse edge.

5. **Directed vs undirected** — For undirected edges, add two directed edges each with the full capacity (not half).

---

## 13. Decision Guide

```
╔══════════════════════════════════════════════════════════════════╗
║  WHICH FLOW ALGORITHM?                                          ║
║                                                                  ║
║  General max flow (competitive programming):                     ║
║    → Dinic's O(V²E) — best all-around choice ✓                ║
║                                                                  ║
║  Very dense graphs:                                              ║
║    → Push-Relabel O(V³) or O(V²√E)                            ║
║                                                                  ║
║  Min-cost max flow:                                              ║
║    → SPFA-based augmentation or Cost-scaling                    ║
║                                                                  ║
║  Simple bipartite matching:                                      ║
║    → Hopcroft-Karp O(E√V) or Hungarian O(V³)                  ║
║    → Or just use Dinic's (same complexity on bipartite)         ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Related Problems
- [SPOJ FASTFLOW](https://www.spoj.com/problems/FASTFLOW/) — Template max flow
- [CF 653D — Delivery Bears](https://codeforces.com/contest/653/problem/D) — Binary search + flow
- [POJ 1273 — Drainage Ditches](http://poj.org/problem?id=1273) — Classic max flow
- [CF 808F — Card Game](https://codeforces.com/contest/808/problem/F) — Flow modeling

## Related Files
- [Bipartite Matching & Hungarian](Bipartite_Matching_Hungarian.md) — Specialized matching
- [2-SAT](Two_SAT.md) — Another graph modeling technique

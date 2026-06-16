# Graph Theory — Mathematical Foundations for CP

> **Goal:** Master the mathematical theorems and properties of graphs that enable elegant solutions in competitive programming — degree sequences, Euler/Hamiltonian paths, coloring, matching, planarity, and flow theorems. This complements your algorithmic graph knowledge with the *theory* that tells you when solutions exist.

---

## 0. What Is This & Why Should You Care?

**What is Graph Theory (the math side)?**

You probably already know graph ALGORITHMS (BFS, DFS, Dijkstra, etc.) — the "how to traverse and compute." This file covers graph THEORY — the mathematical properties and theorems that tell you:
- Does a solution EXIST before you even try to find it?
- What are the BOUNDS on what's possible?
- What STRUCTURE does the graph have that you can exploit?

For example, before searching for an Euler path, theory tells you it exists IF AND ONLY IF there are 0 or 2 odd-degree vertices. No need to search — just count degrees.

**Why does this matter for CP/DSA?**

1. **Existence conditions save you from impossible tasks.** Problems often ask "can you do X?" The answer comes from a theorem (Euler's theorem, Hall's theorem, Dirac's theorem), not from running an algorithm.

2. **Matching & covering problems** appear in real interviews and CP. König's theorem (max matching = min vertex cover in bipartite) turns an NP-hard general problem into a polynomial bipartite one.

3. **Coloring problems** ("assign labels so no neighbors match") appear in scheduling, register allocation, and frequency assignment problems.

4. **Flow-matching duality:** Many CP problems reduce to maximum flow, and flow theorems (max-flow = min-cut) give you both the algorithm AND the proof of correctness.

5. **Counting structures:** "How many labeled trees on n vertices?" (Cayley: n^(n-2)). "How many spanning trees of this graph?" (Kirchhoff's matrix-tree theorem). These appear in combinatorial CP problems.

**When will you use this?**

- **"Can you traverse all edges exactly once?"** → Euler path/circuit existence (check degree conditions)
- **"Can you visit all vertices exactly once?"** → Hamiltonian (NP-hard, but Dirac/Ore give sufficient conditions)
- **"Minimum colors for a graph"** → Chromatic number (bipartite check, Brook's theorem)
- **"Maximum matching in bipartite graph"** → Hopcroft-Karp, and König's theorem relates it to min cover
- **"Does a perfect matching exist?"** → Hall's marriage theorem (check |N(S)| ≥ |S|)
- **"Count labeled trees on n vertices"** → Cayley's formula n^(n-2)
- **"Is the graph planar?"** → Check E ≤ 3V-6, no K₅ or K₃,₃ subdivision
- **"Max flow = min cut?"** → Yes, always (max-flow min-cut theorem)
- **"Minimum path cover of DAG"** → Dilworth's theorem + bipartite matching

**The relationship to your other graph notes:** Your `Concepts/Graphs.md` covers the ALGORITHMS (how to run BFS, DFS, Dijkstra, etc.). This file covers the THEOREMS (when solutions exist, structural properties, counting). They complement each other.

---

## 1. Graph Fundamentals — Definitions & Properties

```
┌───────────────────────────────────────────────────────────────┐
│ GRAPH G = (V, E)                                               │
│   V = set of vertices (nodes), |V| = n                        │
│   E = set of edges, |E| = m                                   │
│                                                                │
│ Types:                                                         │
│   Undirected: edge {u,v} = {v,u}                             │
│   Directed:   edge (u,v) ≠ (v,u) (has direction)            │
│   Weighted:   edges have values                               │
│   Simple:     no self-loops, no multi-edges                   │
│   Complete:   edge between every pair: m = C(n,2) = n(n-1)/2 │
│   Bipartite:  V splits into two sets, edges only between them │
│   Tree:       connected + n-1 edges + no cycles              │
│   DAG:        directed + no cycles                            │
│   Planar:     can be drawn without edge crossings            │
└───────────────────────────────────────────────────────────────┘
```

---

## 2. Handshaking Lemma & Degree Sequences

```
HANDSHAKING LEMMA:
  Σ deg(v) = 2|E|    (each edge contributes 2 to total degree)

Consequences:
  • Sum of all degrees is ALWAYS even
  • Number of odd-degree vertices is ALWAYS even
  • Average degree = 2m/n

For directed graphs:
  Σ in-deg(v) = Σ out-deg(v) = |E|
```

### Erdős–Gallai Theorem (Is a degree sequence valid?)

```
A sequence d₁ ≥ d₂ ≥ ... ≥ dₙ is a valid simple graph degree sequence iff:
  1. Σ dᵢ is even
  2. For each k = 1..n:
     Σᵢ₌₁ᵏ dᵢ ≤ k(k-1) + Σᵢ₌ₖ₊₁ⁿ min(dᵢ, k)
```

---

## 3. Trees — Key Properties

```
EQUIVALENT definitions of a TREE (all equivalent for connected graphs):
  1. Connected graph with n-1 edges
  2. Connected graph with no cycles
  3. Acyclic graph where adding any edge creates exactly one cycle
  4. Unique path between every pair of vertices
  5. Connected, removing any edge disconnects it

Key tree facts:
  • n vertices → n-1 edges (ALWAYS)
  • A forest (disjoint trees) with k components: n-k edges
  • Number of labeled trees on n vertices = n^(n-2) (Cayley's formula!)
  • Number of edges in complete graph needed to guarantee a spanning tree:
    need at least n-1 edges, but connectivity requires more knowledge
```

### Cayley's Formula

```
The number of LABELED trees on n vertices = n^(n-2)

n=1: 1 tree
n=2: 1 tree (just an edge)
n=3: 3 trees (3^1 = 3, each vertex can be the center)
n=4: 16 trees (4^2 = 16)

Application in CP: counting spanning trees, Kirchhoff's theorem.
```

### Prüfer Sequence (Bijection with labeled trees)

```
Every labeled tree on n vertices ↔ unique sequence of n-2 integers from {1..n}

Encoding (tree → sequence):
  Repeatedly remove the leaf with smallest label, record its neighbor.
  
Decoding (sequence → tree):
  Reconstruct edges from the sequence using a set of available labels.
  
This PROVES Cayley's formula: n^(n-2) possible Prüfer sequences.
```

```cpp
// Encode tree to Prüfer sequence
vector<int> treeToPrufer(vector<vector<int>>& adj, int n) {
    vector<int> degree(n + 1, 0), prufer;
    for (int i = 1; i <= n; i++) degree[i] = adj[i].size();
    
    int leaf = -1;
    for (int i = 1; i <= n; i++)
        if (degree[i] == 1) { leaf = i; break; }
    
    int ptr = leaf;
    for (int iter = 0; iter < n - 2; iter++) {
        int next = -1;
        for (int v : adj[ptr])
            if (degree[v] > 0) { next = v; break; }
        prufer.push_back(next);
        degree[ptr] = 0;
        degree[next]--;
        if (degree[next] == 1 && next < ptr) {
            ptr = next;  // next leaf is smaller, use it directly
        } else {
            ptr = -1;
            for (int i = leaf; i <= n; i++)
                if (degree[i] == 1) { ptr = i; leaf = i; break; }
        }
    }
    return prufer;
}
```

---

## 4. Eulerian Paths & Circuits

```
EULERIAN CIRCUIT: traverse every EDGE exactly once, return to start
EULERIAN PATH:    traverse every EDGE exactly once (start ≠ end)

┌───────────────────────────────────────────────────────────────┐
│ EXISTENCE CONDITIONS:                                          │
│                                                                │
│ Undirected graph:                                             │
│   Euler CIRCUIT exists ⟺ connected + ALL vertices even degree│
│   Euler PATH exists   ⟺ connected + EXACTLY 2 odd-degree    │
│                         (those 2 are the endpoints)          │
│                                                                │
│ Directed graph:                                               │
│   Euler CIRCUIT exists ⟺ strongly connected +                │
│                          in-deg = out-deg for ALL vertices   │
│   Euler PATH exists   ⟺ weakly connected +                  │
│     in-deg = out-deg for all except 2 vertices:             │
│     start: out-deg = in-deg + 1                             │
│     end:   in-deg = out-deg + 1                             │
└───────────────────────────────────────────────────────────────┘
```

```cpp
// Hierholzer's algorithm — find Eulerian circuit/path in O(V+E)
vector<int> eulerPath(vector<vector<pair<int,int>>>& adj, int start) {
    // adj[u] = {(v, edge_id), ...}
    int m = 0; // total edges
    for (auto& a : adj) m += a.size();
    m /= 2;  // undirected
    
    vector<bool> usedEdge(m, false);
    vector<int> path;
    stack<int> st;
    st.push(start);
    vector<int> ptr(adj.size(), 0);  // current edge pointer for each vertex
    
    while (!st.empty()) {
        int v = st.top();
        bool found = false;
        while (ptr[v] < adj[v].size()) {
            auto [u, eid] = adj[v][ptr[v]];
            ptr[v]++;
            if (!usedEdge[eid]) {
                usedEdge[eid] = true;
                st.push(u);
                found = true;
                break;
            }
        }
        if (!found) {
            path.push_back(v);
            st.pop();
        }
    }
    reverse(path.begin(), path.end());
    return path;
}
```

---

## 5. Hamiltonian Paths & Cycles

```
HAMILTONIAN CYCLE: visit every VERTEX exactly once, return to start
HAMILTONIAN PATH:  visit every VERTEX exactly once

⚠️ Unlike Euler, there is NO simple necessary-and-sufficient condition!
   Hamiltonian cycle detection is NP-complete.

SUFFICIENT conditions (if satisfied → Hamiltonian exists):
  • Dirac's theorem: if deg(v) ≥ n/2 for all v → Hamiltonian cycle exists
  • Ore's theorem: if deg(u)+deg(v) ≥ n for all non-adjacent u,v → Ham. cycle
  • Complete graph Kₙ (n≥3): always has Hamiltonian cycle

In CP: usually solved with bitmask DP O(2ⁿ × n²) for small n ≤ 20
```

```cpp
// Hamiltonian path using bitmask DP — O(2^n × n²)
// dp[mask][i] = can we visit exactly the vertices in mask, ending at i?
bool hamiltonianPath(vector<vector<int>>& adj, int n) {
    vector<vector<bool>> dp(1 << n, vector<bool>(n, false));
    for (int i = 0; i < n; i++) dp[1 << i][i] = true;
    
    for (int mask = 1; mask < (1 << n); mask++) {
        for (int u = 0; u < n; u++) {
            if (!(mask & (1 << u)) || !dp[mask][u]) continue;
            for (int v : adj[u]) {
                if (!(mask & (1 << v))) {
                    dp[mask | (1 << v)][v] = true;
                }
            }
        }
    }
    int full = (1 << n) - 1;
    for (int i = 0; i < n; i++)
        if (dp[full][i]) return true;
    return false;
}
```

---

## 6. Graph Coloring

```
CHROMATIC NUMBER χ(G) = minimum colors to color vertices such that
  no two adjacent vertices share a color.

Key results:
  • χ(complete graph Kₙ) = n
  • χ(cycle Cₙ) = 2 if n even, 3 if n odd
  • χ(tree) = 2 (all trees are bipartite!)
  • χ(bipartite graph) = 2 (by definition, if non-empty)
  • χ(planar graph) ≤ 4 (Four Color Theorem!)
  • χ(G) ≤ Δ(G) + 1 where Δ = max degree (Brook's theorem)
  • χ(G) ≤ Δ(G) unless G is complete or odd cycle (Brooks)

BIPARTITE ⟺ χ(G) ≤ 2 ⟺ no odd-length cycle
  → Check with BFS/DFS 2-coloring in O(V+E)
```

### Edge Coloring (Chromatic Index)

```
χ'(G) = minimum colors to color EDGES such that no two edges
  sharing a vertex have the same color.

Vizing's Theorem: Δ ≤ χ'(G) ≤ Δ + 1
  (chromatic index is either Δ or Δ+1, nothing else!)

For bipartite graphs: χ'(G) = Δ (König's theorem corollary)
```

---

## 7. Matching Theory

```
MATCHING: set of edges with no shared endpoints
MAXIMUM MATCHING: matching with maximum number of edges
PERFECT MATCHING: every vertex is matched (exists only if n is even)

┌───────────────────────────────────────────────────────────────┐
│ KÖNIG'S THEOREM (bipartite graphs only):                       │
│                                                                │
│   Max matching = Min vertex cover                             │
│                                                                │
│ Also: Max independent set = n - Max matching (bipartite)     │
│                                                                │
│ HALL'S THEOREM (perfect matching in bipartite):              │
│   A perfect matching from A to B exists ⟺                   │
│   For every subset S ⊆ A: |N(S)| ≥ |S|                     │
│   (every subset has enough neighbors)                        │
└───────────────────────────────────────────────────────────────┘
```

### Algorithms

```
Bipartite matching:
  • Hopcroft-Karp: O(E√V) — fastest for bipartite
  • Hungarian algorithm: O(V³) — also gives minimum weight matching
  • Kuhn's algorithm: O(VE) — simpler augmenting paths

General matching:
  • Edmonds' blossom algorithm: O(V³)
```

```cpp
// Kuhn's algorithm for maximum bipartite matching — O(V×E)
vector<vector<int>> adj;  // adj[u] = neighbors in right partition
vector<int> match_right;  // match_right[v] = matched vertex in left (-1 if none)
vector<bool> visited;

bool dfs(int u) {
    for (int v : adj[u]) {
        if (!visited[v]) {
            visited[v] = true;
            if (match_right[v] == -1 || dfs(match_right[v])) {
                match_right[v] = u;
                return true;
            }
        }
    }
    return false;
}

int maxMatching(int n_left, int n_right) {
    match_right.assign(n_right, -1);
    int result = 0;
    for (int u = 0; u < n_left; u++) {
        visited.assign(n_right, false);
        if (dfs(u)) result++;
    }
    return result;
}
```

---

## 8. Planar Graphs & Euler's Formula

```
EULER'S FORMULA for connected planar graphs:
  V - E + F = 2
  
  V = vertices, E = edges, F = faces (including outer face)

Consequences:
  • For simple planar graphs: E ≤ 3V - 6 (when V ≥ 3)
  • For bipartite planar graphs: E ≤ 2V - 4
  • K₅ and K₃,₃ are NOT planar (Kuratowski's theorem)
  • Every planar graph is 4-colorable (Four Color Theorem)
  • Every planar graph has a vertex with degree ≤ 5
```

---

## 9. Network Flow Theorems

```
┌───────────────────────────────────────────────────────────────┐
│ MAX-FLOW MIN-CUT THEOREM:                                      │
│   Maximum flow from s to t = Minimum cut capacity (s,t)       │
│                                                                │
│ MENGER'S THEOREM:                                             │
│   Max number of edge-disjoint s-t paths = min edge cut        │
│   Max number of vertex-disjoint s-t paths = min vertex cut    │
│                                                                │
│ DILWORTH'S THEOREM:                                           │
│   In a DAG: min path cover = max antichain                   │
│   (solvable via bipartite matching)                          │
└───────────────────────────────────────────────────────────────┘

Flow-matching connection:
  Maximum bipartite matching = max flow in unit-capacity network
  → Build: source→left, left→right (edges), right→sink, all capacity 1
```

---

## 10. Strongly Connected Components & Condensation

```
SCC properties:
  • Condensation graph (contract each SCC to a node) is always a DAG
  • A directed graph is strongly connected ⟺ has an Euler circuit 
    (when in-deg = out-deg for all)
  • Minimum edges to make graph strongly connected:
    max(sources, sinks) in condensation DAG
    (source = node with in-degree 0, sink = out-degree 0)
```

---

## 11. Special Graph Properties for CP

### Bipartite Graph Detection & Properties
```
G is bipartite ⟺ contains no odd cycle
  → Check: BFS/DFS 2-coloring

Key property for bipartite:
  König: max matching = min vertex cover
  Independent set = n - matching
```

### Functional Graphs (each node has out-degree exactly 1)
```
Structure: disjoint "rho" (ρ) shapes — tails leading to cycles.
Every connected component has exactly one cycle.
Used in: permutation cycles, iterated function problems.
```

### Cactus Graphs (each edge belongs to at most one cycle)
```
Properties:
  • m ≤ 2(n-1) edges maximum
  • Tree is a special cactus (0 cycles)
  • Each biconnected component is either an edge or a simple cycle
```

### Tournament (complete directed graph)
```
Every pair of vertices has exactly one directed edge between them.
Properties:
  • Always has a Hamiltonian path
  • Has a Hamiltonian cycle iff strongly connected
  • King of tournament: vertex that can reach all others in ≤ 2 steps
    (vertex with max out-degree is always a king)
```

---

## 12. Important Counting on Graphs

| What to count | Formula/Method |
|---|---|
| Labeled trees on n vertices | n^(n-2) (Cayley) |
| Spanning trees of graph G | Kirchhoff's theorem (det of Laplacian) |
| Eulerian circuits | BEST theorem |
| Paths of length k | Adjacency matrix^k |
| Connected subgraphs | Exponential generating functions |
| Colorings with k colors | Chromatic polynomial |
| Independent sets | Exponential in general (hard) |

---

## 13. Summary — Existence Conditions Cheat Sheet

```
┌───────────────────────────────────────────────────────────────────┐
│ WHAT                        │ EXISTS WHEN                         │
├───────────────────────────────────────────────────────────────────┤
│ Euler circuit (undirected)  │ Connected + all even degree         │
│ Euler path (undirected)     │ Connected + exactly 2 odd degree   │
│ Euler circuit (directed)    │ Strongly connected + in=out deg    │
│ Hamiltonian cycle           │ No easy condition (NP-hard)        │
│ Bipartite                   │ No odd cycle                       │
│ Perfect matching (bipartite)│ Hall's condition |N(S)|≥|S|       │
│ k-colorable                 │ No (k+1)-clique (necessary only)  │
│ Planar                      │ No K₅ or K₃,₃ subdivision         │
│ Tree                        │ Connected + n-1 edges + no cycle   │
│ Strongly connected          │ Every vertex reachable from every  │
└───────────────────────────────────────────────────────────────────┘
```

---

## Related Topics

- [Combinatorics](./Combinatorics.md) — counting on graphs, Cayley's formula
- [Disjoint Set Union](./Disjoint_Set_Union.md) — connectivity, Kruskal's MST
- [Number Theory](./Number_Theory.md) — degree sequences, graph coloring mod
- [Probability & Expected Value](./Probability_Expected_Value.md) — random walks on graphs

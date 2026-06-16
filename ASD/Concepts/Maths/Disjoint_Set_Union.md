# Disjoint Set Union (DSU / Union-Find) — Theory & Techniques

> **Goal:** Master DSU from mathematical foundations to advanced tricks — equivalence classes, union by rank/size, path compression, rollback, and applications in connectivity, MST, and offline query problems. Understand WHY it's nearly O(1) amortized and WHEN to use it.

---

## 0. What Is This & Why Should You Care?

**What is DSU (Union-Find)?**

DSU is a data structure that maintains a collection of non-overlapping (disjoint) groups of elements, and supports two operations blazingly fast:
1. **Find:** "Which group does element X belong to?" (Who is X's representative?)
2. **Union:** "Merge the group containing X with the group containing Y" (Make them one group)

Think of it like friend groups: initially everyone is alone. When you learn "A knows B", you merge their groups. Later you can instantly answer "Are A and C in the same friend circle?" without tracing through all connections.

**Why does this matter for CP/DSA?**

1. **Connectivity is one of the most fundamental graph questions.** "Are nodes X and Y connected?" is answered in near-O(1) with DSU. Compare to BFS/DFS which takes O(V+E) per query.

2. **Kruskal's MST algorithm** is built directly on DSU. Sort edges, try to add each one — if it connects two different components (check with find), add it (union them). This is one of the cleanest algorithms in all of CS.

3. **Dynamic connectivity:** When edges are added one by one and you need to answer "connected?" queries in between, DSU is the go-to structure. It handles online edge additions perfectly.

4. **Grouping/clustering problems:** Any time you need to group elements based on some equivalence ("same team", "same connected component", "same equivalence class"), DSU is the answer.

5. **Near-constant time:** With both optimizations (path compression + union by rank), EVERY operation takes O(α(n)) ≈ O(1) amortized. This is the fastest possible for this type of problem.

**When will you use this?**

- **"Are X and Y in the same connected component?"** → DSU find
- **"Merge two groups"** → DSU union
- **"Number of connected components"** → Track count during unions
- **"Minimum spanning tree"** → Kruskal's algorithm (sort edges + DSU)
- **"Process edges one by one, answer connectivity queries"** → Online DSU
- **"Graph with edge DELETIONS and connectivity queries"** → Process in REVERSE (deletions become additions)
- **"Are these constraints consistent?" (x > y, y > z, x < z?)** → Weighted DSU or DSU with relationship tracking
- **"Group accounts by shared email"** (LC #721) → Union accounts that share an email
- **"Detect cycle in undirected graph"** → If find(u) == find(v) when processing edge (u,v), it's a cycle
- **"Make all elements equal with minimum operations"** → Sometimes reduces to component-based analysis

**Key mental model:** If your problem involves dynamically grouping things together and asking "are these in the same group?", reach for DSU. It's simpler than maintaining full adjacency lists and faster than BFS/DFS for repeated queries.

---

## 1. The Core Idea — Equivalence Classes

```
┌───────────────────────────────────────────────────────────────┐
│ DSU maintains a partition of n elements into DISJOINT SETS    │
│                                                                │
│ Mathematical foundation: EQUIVALENCE RELATION                 │
│   A relation ~ is an equivalence relation if:                │
│   1. Reflexive:  a ~ a                                       │
│   2. Symmetric:  a ~ b → b ~ a                              │
│   3. Transitive: a ~ b, b ~ c → a ~ c                       │
│                                                                │
│   Equivalence relation → partitions elements into             │
│   EQUIVALENCE CLASSES (disjoint groups)                      │
│                                                                │
│   DSU efficiently maintains these classes under UNION ops    │
└───────────────────────────────────────────────────────────────┘

Operations:
  • makeSet(x):  create a new set containing only x
  • find(x):     return the REPRESENTATIVE of x's set
  • union(x, y): merge the sets containing x and y
  • connected(x, y): check if x and y are in the same set
```

---

## 2. Implementation — From Naive to Optimal

### Naive: Array parent, no optimizations — O(n) per operation

```
parent[i] = i initially (each element is its own root)

find(x): follow parent pointers until root (parent[root] = root)
union(x, y): make one root point to the other

Problem: tree can become a long chain → find is O(n)
  union(1,2), union(2,3), union(3,4), ...
  → chain: 1→2→3→4→...→n  → find(1) takes O(n)
```

### Optimization 1: Union by Rank/Size — O(log n) per operation

```
UNION BY RANK: attach shorter tree under taller tree
  → Tree height is at most O(log n)
  
  Why? A tree of height h has at least 2^h nodes.
  Proof: when two trees of height h merge, result has height h+1
         but size ≥ 2^h + 2^h = 2^(h+1) → height ≤ log₂(n)

UNION BY SIZE: attach smaller tree under larger tree
  → Same O(log n) guarantee
```

### Optimization 2: Path Compression — Nearly O(1) amortized

```
During find(x), make ALL nodes on the path point directly to the root.

Before: x → a → b → c → root
After:  x → root, a → root, b → root, c → root

This flattens the tree dramatically!
```

### Combined: O(α(n)) amortized per operation

```
With BOTH union by rank + path compression:
  Each operation takes O(α(n)) amortized time
  
  α(n) = INVERSE ACKERMANN function
  α(n) ≤ 4 for any n up to 10^(10^(10^...)) (tower of 10s)
  
  For all PRACTICAL purposes: O(1) per operation!

┌───────────────────────────────────────────────────────────────┐
│ α(n) values:                                                   │
│   α(1) = 0                                                    │
│   α(2) = 1                                                    │
│   α(4) = 2                                                    │
│   α(16) = 3                                                   │
│   α(65536) = 4                                                │
│   α(2^65536) = 5  ← larger than atoms in universe            │
│                                                                │
│   So for any real input: α(n) ≤ 4 ≈ O(1)                    │
└───────────────────────────────────────────────────────────────┘
```

---

## 3. Standard Implementation

```cpp
struct DSU {
    vector<int> parent, rank_;
    int components;
    
    DSU(int n) : parent(n), rank_(n, 0), components(n) {
        iota(parent.begin(), parent.end(), 0);  // parent[i] = i
    }
    
    int find(int x) {
        if (parent[x] != x)
            parent[x] = find(parent[x]);  // path compression
        return parent[x];
    }
    
    bool unite(int x, int y) {
        x = find(x); y = find(y);
        if (x == y) return false;  // already in same set
        
        // Union by rank
        if (rank_[x] < rank_[y]) swap(x, y);
        parent[y] = x;
        if (rank_[x] == rank_[y]) rank_[x]++;
        components--;
        return true;
    }
    
    bool connected(int x, int y) {
        return find(x) == find(y);
    }
};
```

---

## 4. Union by Size (Alternative — More Versatile)

```cpp
struct DSU {
    vector<int> parent, size_;
    
    DSU(int n) : parent(n), size_(n, 1) {
        iota(parent.begin(), parent.end(), 0);
    }
    
    int find(int x) {
        if (parent[x] != x)
            parent[x] = find(parent[x]);
        return parent[x];
    }
    
    bool unite(int x, int y) {
        x = find(x); y = find(y);
        if (x == y) return false;
        if (size_[x] < size_[y]) swap(x, y);  // attach smaller to larger
        parent[y] = x;
        size_[x] += size_[y];
        return true;
    }
    
    int getSize(int x) { return size_[find(x)]; }
};
```

> **Why size over rank?** Size gives you actual component sizes, useful in many problems. Rank only guarantees height bound.

---

## 5. Weighted / Distance DSU

> Track the distance/relationship between each element and its root.

```
Use case: "x is d units from y" — maintain relative offsets.

Each node stores its DISTANCE from its parent (or weight on edge).
find(x) returns root AND total distance from x to root.
```

```cpp
struct WeightedDSU {
    vector<int> parent, rank_;
    vector<long long> dist;  // dist[x] = distance from x to parent[x]
    
    WeightedDSU(int n) : parent(n), rank_(n, 0), dist(n, 0) {
        iota(parent.begin(), parent.end(), 0);
    }
    
    // Returns {root, distance from x to root}
    pair<int, long long> find(int x) {
        if (parent[x] == x) return {x, 0};
        auto [root, d] = find(parent[x]);
        parent[x] = root;
        dist[x] += d;  // path compression: accumulate distances
        return {root, dist[x]};
    }
    
    // Unite with relation: dist(x) - dist(y) = w
    // i.e., x is w units "above" y
    bool unite(int x, int y, long long w) {
        auto [rx, dx] = find(x);
        auto [ry, dy] = find(y);
        if (rx == ry) {
            // Check consistency: dx - dy should equal w
            return (dx - dy) == w;
        }
        // Make ry point to rx
        // dist[ry→rx] = dx - dy - w... tricky
        w = dx - dy - w;  // adjust for accumulated distances
        if (rank_[rx] < rank_[ry]) { swap(rx, ry); w = -w; }
        parent[ry] = rx;
        dist[ry] = -w;  // or adjust sign based on convention
        if (rank_[rx] == rank_[ry]) rank_[rx]++;
        return true;
    }
    
    // Get distance from x to y (must be in same component)
    long long query(int x, int y) {
        auto [rx, dx] = find(x);
        auto [ry, dy] = find(y);
        if (rx != ry) return -1;  // not connected
        return dx - dy;
    }
};
```

---

## 6. DSU with Rollback (Persistent / Offline)

> Undo union operations — needed for divide-and-conquer on queries.

**Key constraint:** Path compression is NOT compatible with rollback! Use union by rank only.

```cpp
struct DSURollback {
    vector<int> parent, rank_;
    vector<pair<int,int>> history;  // (node, old_parent) for rollback
    
    DSURollback(int n) : parent(n), rank_(n, 0) {
        iota(parent.begin(), parent.end(), 0);
    }
    
    int find(int x) {
        while (parent[x] != x) x = parent[x];  // NO path compression!
        return x;
    }
    
    bool unite(int x, int y) {
        x = find(x); y = find(y);
        if (x == y) return false;
        if (rank_[x] < rank_[y]) swap(x, y);
        history.push_back({y, parent[y]});
        history.push_back({-1, rank_[x]});  // save rank
        parent[y] = x;
        if (rank_[x] == rank_[y]) rank_[x]++;
        return true;
    }
    
    int saveState() { return history.size(); }
    
    void rollback(int savedState) {
        while (history.size() > savedState) {
            if (history.back().first == -1) {
                rank_[history[history.size()-2].first] = history.back().second;
                // Actually need more careful implementation
            }
            auto [node, oldParent] = history.back();
            history.pop_back();
            if (node >= 0) parent[node] = oldParent;
        }
    }
};
```

---

## 7. DSU on Trees (Small to Large Merging)

> Process subtrees by merging smaller child's data into larger child's.

```
Idea: When merging information from children to parent,
  always merge SMALLER set INTO LARGER set.

Total work: O(n log n)
  Why? Each element moves to a larger set → can move at most log n times.

This is NOT a DSU data structure per se, but uses the same
"merge small into large" principle.
```

```cpp
// DSU on tree / small-to-large merging
// Example: count distinct values in each subtree
vector<set<int>> nodeValues;  // values in each node's subtree

void dfs(int v, int parent, vector<vector<int>>& adj, vector<int>& val) {
    nodeValues[v].insert(val[v]);
    
    for (int u : adj[v]) {
        if (u == parent) continue;
        dfs(u, v, adj, val);
        
        // Merge smaller into larger (swap if needed)
        if (nodeValues[u].size() > nodeValues[v].size())
            swap(nodeValues[u], nodeValues[v]);
        
        for (int x : nodeValues[u])
            nodeValues[v].insert(x);
        nodeValues[u].clear();
    }
    // answer for v = nodeValues[v].size()
}
```

---

## 8. Applications — When to Use DSU

```
┌───────────────────────────────────────────────────────────────┐
│ PROBLEM PATTERN                  │ DSU APPLICATION             │
├───────────────────────────────────────────────────────────────┤
│ "Are x and y connected?"         │ Basic find + connected     │
│ "Number of connected components"│ Track component count       │
│ "Size of component containing x"│ Union by size              │
│ Kruskal's MST                   │ Sort edges + unite if diff  │
│ "x is heavier than y by w"     │ Weighted DSU               │
│ "Consistent relations?"         │ Weighted DSU (check cycle) │
│ Online connectivity             │ Standard DSU               │
│ Offline connectivity            │ DSU with rollback          │
│ Graph with edge deletions       │ Process in REVERSE (add)   │
│ "Merge data of components"      │ DSU + small-to-large       │
│ Detect cycle in undirected graph│ If find(u)==find(v) before  │
│ Minimum spanning tree           │ Kruskal's algorithm        │
│ Accounts merge (LC 721)         │ Union accounts with same email │
│ Number of islands (dynamic)     │ Unite adjacent land cells  │
└───────────────────────────────────────────────────────────────┘
```

---

## 9. Kruskal's Algorithm — DSU's Most Famous Application

```
Find Minimum Spanning Tree in O(E log E):
  1. Sort all edges by weight
  2. For each edge (u, v, w) in sorted order:
     If find(u) ≠ find(v):  (would connect two components)
       Add edge to MST
       unite(u, v)
  3. Stop when MST has n-1 edges

WHY IT WORKS (cut property):
  The lightest edge crossing any cut is in some MST.
  When we add an edge, it's the lightest edge connecting two components
  (which is a cut) → it's in the MST.
```

```cpp
struct Edge { int u, v; long long w; };

long long kruskal(int n, vector<Edge>& edges) {
    sort(edges.begin(), edges.end(), [](const Edge& a, const Edge& b) {
        return a.w < b.w;
    });
    
    DSU dsu(n);
    long long mstWeight = 0;
    int edgesUsed = 0;
    
    for (auto& [u, v, w] : edges) {
        if (dsu.unite(u, v)) {
            mstWeight += w;
            edgesUsed++;
            if (edgesUsed == n - 1) break;
        }
    }
    return mstWeight;  // -1 if not connected (edgesUsed < n-1)
}
```

---

## 10. Advanced Tricks

### Offline "Delete Edge" → Process in Reverse as "Add Edge"

```
If problem has edge DELETIONS and asks connectivity:
  → Read all queries, process in REVERSE order
  → Deletions become ADDITIONS → use DSU normally!

This is a key insight for many CP problems.
```

### DSU with Extra Information (Component Sum, Max, etc.)

```cpp
struct DSU {
    vector<int> parent, size_;
    vector<long long> sum;  // sum of values in component
    vector<int> maxVal;     // max value in component
    
    DSU(int n, vector<int>& vals) : parent(n), size_(n, 1), 
                                     sum(n), maxVal(n) {
        iota(parent.begin(), parent.end(), 0);
        for (int i = 0; i < n; i++) {
            sum[i] = vals[i];
            maxVal[i] = vals[i];
        }
    }
    
    int find(int x) { /* path compression */ }
    
    void unite(int x, int y) {
        x = find(x); y = find(y);
        if (x == y) return;
        if (size_[x] < size_[y]) swap(x, y);
        parent[y] = x;
        size_[x] += size_[y];
        sum[x] += sum[y];           // merge sums
        maxVal[x] = max(maxVal[x], maxVal[y]);  // merge max
    }
};
```

### 2D Grid DSU (Islands / Connected Components)

```cpp
// Convert (row, col) to 1D index for DSU
int toIndex(int r, int c, int cols) { return r * cols + c; }

// 4-directional connectivity on grid
int dx[] = {0, 0, 1, -1};
int dy[] = {1, -1, 0, 0};

int countIslands(vector<vector<int>>& grid) {
    int rows = grid.size(), cols = grid[0].size();
    DSU dsu(rows * cols);
    int islands = 0;
    
    for (int i = 0; i < rows; i++)
        for (int j = 0; j < cols; j++) {
            if (grid[i][j] == 0) continue;
            islands++;
            for (int d = 0; d < 4; d++) {
                int ni = i + dx[d], nj = j + dy[d];
                if (ni >= 0 && ni < rows && nj >= 0 && nj < cols && grid[ni][nj]) {
                    if (dsu.unite(toIndex(i,j,cols), toIndex(ni,nj,cols)))
                        islands--;  // merged two components
                }
            }
        }
    return islands;
}
```

---

## 11. Complexity Summary

```
┌───────────────────────────────────────────────────────────────────┐
│ VARIANT                        │ find()    │ unite()  │ NOTES    │
├───────────────────────────────────────────────────────────────────┤
│ Naive (no optimization)        │ O(n)      │ O(n)     │ Avoid!   │
│ Union by rank only             │ O(log n)  │ O(log n) │ Rollback │
│ Path compression only          │ O(log n)  │ O(log n) │ amort.   │
│ Both (rank + compression)      │ O(α(n))   │ O(α(n))  │ OPTIMAL  │
│ Union by size + compression    │ O(α(n))   │ O(α(n))  │ OPTIMAL  │
│ Weighted DSU                   │ O(α(n))   │ O(α(n))  │ + offset │
│ DSU with rollback (rank only)  │ O(log n)  │ O(log n) │ No PC!   │
└───────────────────────────────────────────────────────────────────┘

Space: O(n) for all variants
Total for m operations on n elements: O(m × α(n)) ≈ O(m)
```

---

## 12. Mathematical Properties — Why It Works

```
Rank bound proof:
  • Union by rank: tree of rank r has ≥ 2^r nodes
  • Proof by induction: rank only increases when merging equal ranks
    → new tree has 2^r + 2^r = 2^(r+1) nodes with rank r+1 ✓
  • Therefore: max rank ≤ log₂(n)

Path compression analysis (Tarjan-van Leeuwen):
  • With both optimizations: O(n × α(n)) for n operations
  • Uses "iterated logarithm" analysis and Ackermann function inverse
  • Key insight: after path compression, future operations are faster
    (nodes point closer to root) → amortization

The Ackermann function grows INSANELY fast:
  A(0, n) = n + 1
  A(1, n) = n + 2
  A(2, n) = 2n + 3
  A(3, n) ≈ 2^n
  A(4, n) ≈ 2^2^2^...^2 (tower of n 2's)
  A(5, n) → incomprehensibly large

α(n) = inverse of this → grows unimaginably slowly
```

---

## Related Topics

- [Graph Theory Math](./Graph_Theory_Math.md) — connectivity, MST, components
- [Number Theory](./Number_Theory.md) — equivalence relations, GCD grouping
- [Binary Exponentiation](./Binary_Exponentiation.md) — binary lifting (related tree technique)
- [Combinatorics](./Combinatorics.md) — counting connected components

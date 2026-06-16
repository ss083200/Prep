# Union-Find (Disjoint Set Union) — C++ Internals

> **Goal:** Master the DSU data structure — union by rank/size + path compression — that answers "are these two elements connected?" in near-constant time. It powers Kruskal's MST, cycle detection, and dynamic connectivity.

---

## 1. The Problem It Solves

Given elements partitioned into disjoint groups, support two operations efficiently:
- **`find(x)`** — which group does x belong to? (returns a representative/root)
- **`union(x, y)`** — merge the groups containing x and y.

```mermaid
flowchart LR
    subgraph Before
    a1["{1,2}"]; b1["{3}"]; c1["{4,5}"]
    end
    subgraph After["After union(2,3)"]
    a2["{1,2,3}"]; c2["{4,5}"]
    end
    Before -->|"union(2,3)"| After
```

Each set is represented as a **tree**; the root is the set's canonical "name". Two elements are connected ⇔ they share the same root.

---

## 2. Naïve Version & Why It's Slow

```cpp
vector<int> parent;
int find(int x) {                    // follow parents to the root
    while (parent[x] != x) x = parent[x];
    return x;
}
void unite(int a, int b) {
    parent[find(a)] = find(b);       // attach one root under the other
}
```

Without balancing, repeated unions can build a **linear chain** → `find` becomes O(n). Two optimizations fix this.

---

## 3. Optimization 1 — Union by Rank / Size

Always attach the **shorter** tree under the **taller** one, keeping trees shallow.

```mermaid
flowchart TD
    subgraph BadUnion["Attach tall under short → deep"]
    A1["root"] --> A2 --> A3 --> A4
    end
    subgraph GoodUnion["Union by rank → shallow"]
    B1["root"] --> B2
    B1 --> B3
    B1 --> B4
    end
```

```cpp
vector<int> parent, rank;
void make(int n) {
    parent.resize(n); rank.assign(n, 0);
    iota(parent.begin(), parent.end(), 0);  // each node is its own root
}
void unite(int a, int b) {
    a = find(a); b = find(b);
    if (a == b) return;

    // Union by rank: attach the SHORTER tree under the TALLER tree
    // rank[x] = upper bound on the height of x's tree (NOT node count)
    if (rank[a] < rank[b]) {
        swap(a, b);  // ensure 'a' is the root with greater or equal rank
    }
    parent[b] = a;  // b goes under a

    // WHY rank increases only on tie:
    //   - If rank[a] > rank[b]: putting a short tree under a tall tree
    //     doesn't make the tall tree any taller → rank stays the same.
    //   - If rank[a] == rank[b]: two trees of same height merge,
    //     the result is one level deeper → rank grows by 1.
    if (rank[a] == rank[b]) {
        rank[a]++;
    }
}
```

**Example walkthrough:**
```
Initial: nodes 0,1,2,3 all rank 0

unite(0, 1): rank[0]==rank[1]==0 → attach 1 under 0, rank[0] becomes 1
    Tree:  0(rank=1) → 1

unite(2, 3): rank[2]==rank[3]==0 → attach 3 under 2, rank[2] becomes 1
    Tree:  2(rank=1) → 3

unite(0, 2): rank[0]==rank[2]==1 → attach 2 under 0, rank[0] becomes 2
    Tree:  0(rank=2) → 1, 2→3

unite(0, 4): rank[0]=2, rank[4]=0 → attach 4 under 0, rank stays 2
    (adding a short tree under a tall tree doesn't increase height)
```

**Union by size** is an alternative (attach smaller-count tree under larger); useful when you also need each component's size.

---

## 4. Optimization 2 — Path Compression

During `find`, **re-point every node on the path directly to the root**, flattening the tree for future queries.

```mermaid
flowchart LR
    subgraph Before["find(4) walks 4→3→2→1"]
    n4["4"] --> n3["3"] --> n2["2"] --> n1["1 root"]
    end
    subgraph After["After compression"]
    m4["4"] --> m1["1 root"]
    m3["3"] --> m1
    m2["2"] --> m1
    end
```

```cpp
int find(int x) {
    if (parent[x] != x)
        parent[x] = find(parent[x]);     // compress: point straight to root
    return parent[x];
}
```

> **Combined effect:** union by rank + path compression gives **O(α(n))** amortized per operation, where α is the inverse Ackermann function — effectively a small constant (≤ 4) for any realistic n.

---

## 5. Complete DSU Class

```cpp
struct DSU {
    vector<int> parent, rank, sz;
    int components;

    // rank[i] = upper bound on height of subtree at i (controls tree shape)
    // sz[i]   = number of nodes in component rooted at i (useful for queries)

    DSU(int n) : parent(n), rank(n, 0), sz(n, 1), components(n) {
        iota(parent.begin(), parent.end(), 0);
    }

    int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]);  // path compression
        return parent[x];
    }

    bool unite(int a, int b) {
        a = find(a); b = find(b);
        if (a == b) return false;  // already in same component

        // Attach shorter tree under taller tree (union by rank)
        if (rank[a] < rank[b]) swap(a, b);
        parent[b] = a;
        sz[a] += sz[b];  // accumulate total nodes in the merged component

        // Rank only grows when two equal-height trees merge
        if (rank[a] == rank[b]) rank[a]++;

        components--;
        return true;
    }

    bool connected(int a, int b) { return find(a) == find(b); }
    int size(int x) { return sz[find(x)]; }
};
```

> **`unite` returning false = the edge connects two already-joined nodes = a cycle.** This one fact drives Kruskal's MST (skip such edges) and undirected cycle detection.

---

## 6. Canonical Uses

```mermaid
flowchart TD
    DSU["DSU"] --> K["Kruskal's MST<br/>(sort edges, union if no cycle)"]
    DSU --> Cyc["Cycle detection<br/>(union returns false)"]
    DSU --> CC["Count connected components<br/>(track 'components')"]
    DSU --> Acc["Accounts merge / friend circles"]
    DSU --> Grid["Number of Islands II<br/>(dynamic union)"]
```

### Example: count components after adding edges

```cpp
int countComponents(int n, vector<vector<int>>& edges) {
    DSU dsu(n);
    for (auto& e : edges) dsu.unite(e[0], e[1]);
    return dsu.components;          // maintained incrementally
}
```

---

## 7. Weighted / Bipartite DSU (Advanced)

A **weighted DSU** stores the relationship of each node to its parent (e.g. a distance or a parity), enabling problems like "are these nodes in the same/opposite group?" (bipartite checking) or "evaluate division" (LC #399).

```cpp
// Parity DSU: track whether x is "same" or "different" group vs its root.
vector<int> parent, rank_;
vector<int> rel;                   // rel[x] = parity relative to parent (0 or 1)

int find(int x) {
    if (parent[x] == x) return x;
    int root = find(parent[x]);
    rel[x] ^= rel[parent[x]];      // accumulate parity during compression
    parent[x] = root;
    return root;
}
// unite with a required relation r (0 same, 1 different)
bool unite(int a, int b, int r) {
    int ra = find(a), rb = find(b);
    if (ra == rb) return (rel[a] ^ rel[b]) == r;   // consistency check
    parent[ra] = rb;
    rel[ra] = rel[a] ^ rel[b] ^ r;
    return true;
}
```

Used for: bipartite detection, "satisfiability of equality equations" (LC #990), and detecting contradictory constraints.

---

## 8. Complexity Recap

| Operation | With both optimizations |
|---|---|
| find | O(α(n)) amortized |
| union | O(α(n)) amortized |
| connected | O(α(n)) amortized |
| Space | O(n) |

α(n) ≤ 4 for all practical inputs → treat DSU ops as effectively O(1).

> **Gotcha:** DSU supports **union** but **not split** — you cannot efficiently disconnect a previously merged set. For deletion-heavy connectivity, process queries **offline in reverse** (turn deletions into additions).

---

## Related Files
- Patterns: [Union-Find / DSU](../Patterns/21_Union_Find_DSU.md), [Minimum Spanning Tree](../Patterns/22_Minimum_Spanning_Tree.md)
- Concepts: [Graphs](Graphs.md)
- Problems: [DSU](../Problems/DSU/README.md)

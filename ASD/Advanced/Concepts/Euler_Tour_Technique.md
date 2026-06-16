# Euler Tour Technique

> **When to use:** Flatten a tree into a linear array so that **subtree operations** become **range operations** on a segment tree. The fundamental bridge between tree problems and array-based data structures.

---

## 1. The Problem It Solves

Tree structure is inherently 2D (branching). Data structures like segment trees work on linear arrays. How do we use a segment tree on a tree?

**Answer:** Flatten the tree with an Euler Tour. Each node's subtree becomes a **contiguous range** in the flattened array!

```
╔══════════════════════════════════════════════════════════════════╗
║  EULER TOUR PROPERTY:                                           ║
║                                                                  ║
║  If we record nodes in DFS order (entry time and exit time):    ║
║  - Subtree of node v = all nodes with entry time in            ║
║    [tin[v], tout[v]]                                            ║
║  - This is a CONTIGUOUS RANGE → use segment tree/BIT!          ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 2. The Three Types of Euler Tours

### Type 1: Entry-Exit Tour (Most Common)

Record each node TWICE: once when entering, once when leaving.

```
Tree:        1
           / | \
          2  3  4
         / \
        5   6

DFS traversal: enter 1, enter 2, enter 5, leave 5, enter 6, leave 6, 
               leave 2, enter 3, leave 3, enter 4, leave 4, leave 1

Euler Tour: [1, 2, 5, 5, 6, 6, 2, 3, 3, 4, 4, 1]
             ↑enter      ↑leave

tin[1]=0  tout[1]=11
tin[2]=1  tout[2]=6
tin[5]=2  tout[5]=3
tin[6]=4  tout[6]=5
tin[3]=7  tout[3]=8
tin[4]=9  tout[4]=10
```

### Type 2: Entry-Only Tour (Simpler, Most Practical)

Record each node ONCE at entry time. This is what we typically use:

```
Tree:        1
           / | \
          2  3  4
         / \
        5   6

DFS entry order: 1, 2, 5, 6, 3, 4

Position array:
  pos[1]=0, pos[2]=1, pos[5]=2, pos[6]=3, pos[3]=4, pos[4]=5
  
Subtree sizes: sz[1]=6, sz[2]=3, sz[5]=1, sz[6]=1, sz[3]=1, sz[4]=1

Subtree of node 2 = positions [pos[2], pos[2]+sz[2]-1] = [1, 3]
  → nodes at positions 1,2,3 = {2, 5, 6} ✓

Subtree of node 1 = positions [0, 5] = entire array ✓
Subtree of node 5 = positions [2, 2] = just node 5 ✓
```

### Type 3: Edge Tour (For LCA via RMQ)

Record node at every step (entering children and backtracking). Has 2N-1 entries:

```
Tree:     1
         / \
        2   3
       / \
      4   5

Edge tour: [1, 2, 4, 2, 5, 2, 1, 3, 1]
Depths:    [0, 1, 2, 1, 2, 1, 0, 1, 0]

LCA(4,5) = node with minimum depth between first(4) and first(5)
         = min depth in tour[2..4] = depth 1 at position 3 → node 2 ✓

LCA(4,3) = min depth in tour[2..7] = depth 0 at position 6 → node 1 ✓
```

---

## 3. Visual: Why Subtrees Are Contiguous

```
Tree:           1
             /  |  \
            2   3   4
           /|\      |
          5 6 7     8

DFS order (children left to right):
  1 → 2 → 5 → 6 → 7 → 3 → 4 → 8

Flat array by DFS entry time:
  pos: 0  1  2  3  4  5  6  7
  node: 1  2  5  6  7  3  4  8
       [──── subtree(1) ─────────]
          [─ subtree(2) ─]
                            [sub(4)]
                               
  subtree(2) = positions [1,4] = {2,5,6,7} ✓
  subtree(4) = positions [6,7] = {4,8} ✓
  subtree(3) = positions [5,5] = {3} ✓

WHY contiguous? In DFS, we completely finish a subtree before moving
to the next sibling. So all descendants of v are visited between
entering v and leaving v → consecutive positions!
```

---

## 4. Implementation

```cpp
struct EulerTour {
    int n, timer = 0;
    vector<vector<int>> adj;
    vector<int> tin, tout, order, depth, parent, subsize;
    // tin[v] = entry time = position in flat array
    // tout[v] = exit time (last descendant's position)
    // order[i] = which node is at position i
    
    EulerTour(int n) : n(n), adj(n), tin(n), tout(n), 
                       depth(n), parent(n, -1), subsize(n) {}
    
    void addEdge(int u, int v) {
        adj[u].push_back(v);
        adj[v].push_back(u);
    }
    
    void dfs(int v, int p, int d) {
        parent[v] = p;
        depth[v] = d;
        tin[v] = timer;
        order.push_back(v);
        timer++;
        subsize[v] = 1;
        
        for (int u : adj[v]) {
            if (u == p) continue;
            dfs(u, v, d + 1);
            subsize[v] += subsize[u];
        }
        
        tout[v] = timer - 1;  // last position in subtree
    }
    
    void build(int root = 0) {
        timer = 0;
        order.clear();
        dfs(root, -1, 0);
    }
    
    // Subtree of v = flat array positions [tin[v], tout[v]]
    // = positions [tin[v], tin[v] + subsize[v] - 1]
    pair<int,int> subtreeRange(int v) {
        return {tin[v], tout[v]};
    }
    
    // Is u an ancestor of v?
    bool isAncestor(int u, int v) {
        return tin[u] <= tin[v] && tout[v] <= tout[u];
    }
};
```

---

## 5. Applications with Segment Tree

### Application 1: Subtree Sum Query + Point Update

```cpp
// After Euler Tour, subtree(v) = [tin[v], tout[v]] in flat array
// Use segment tree on the flat array!

struct SubtreeQueries {
    EulerTour et;
    vector<long long> seg;  // segment tree
    vector<int> val;        // node values
    
    // Point update: change value of node v
    void update(int v, int newVal) {
        // Update position tin[v] in segment tree
        segUpdate(1, 0, n-1, et.tin[v], newVal);
    }
    
    // Subtree sum query
    long long subtreeSum(int v) {
        return segQuery(1, 0, n-1, et.tin[v], et.tout[v]);
    }
};
```

### Application 2: Subtree Update + Point Query (Lazy Seg Tree)

```cpp
// "Add val to all nodes in subtree of v" = range update [tin[v], tout[v]]
// "Query value of node u" = point query at tin[u]
// → Use lazy segment tree with range add + point query
```

### Application 3: Path Sum via Subtree (with BIT)

```cpp
// "Add val to all nodes on path from v to root"
// Trick: equivalent to "add val at tin[v], subtract val at tout[v]+1"
// Then subtree sum = prefix sum!
```

---

## 6. LCA via Euler Tour + Sparse Table (O(1) LCA)

```
Build the EDGE euler tour (Type 3):
- tour[] has 2N-1 entries
- depth[] records depth at each position
- first[v] = first occurrence of v in tour

LCA(u, v) = tour node at position of minimum depth in 
            tour[first[u] .. first[v]]

Use Sparse Table for O(1) RMQ → O(1) LCA!
```

```cpp
struct LCA_EulerTour {
    int n;
    vector<vector<int>> adj;
    vector<int> euler, depth_arr, first;
    // Sparse table for RMQ
    vector<vector<int>> sparse;
    vector<int> logTable;
    
    void dfs(int v, int p, int d) {
        first[v] = euler.size();
        euler.push_back(v);
        depth_arr.push_back(d);
        
        for (int u : adj[v]) {
            if (u == p) continue;
            dfs(u, v, d + 1);
            euler.push_back(v);      // record when backtracking
            depth_arr.push_back(d);
        }
    }
    
    void build(int root = 0) {
        first.assign(n, 0);
        dfs(root, -1, 0);
        
        // Build sparse table on depth_arr for RMQ
        int m = depth_arr.size();
        int LOG = __lg(m) + 1;
        sparse.assign(LOG, vector<int>(m));
        
        // sparse[k][i] = index of minimum depth in range of size 2^k starting at i
        for (int i = 0; i < m; i++) sparse[0][i] = i;
        for (int k = 1; k < LOG; k++)
            for (int i = 0; i + (1 << k) - 1 < m; i++) {
                int l = sparse[k-1][i];
                int r = sparse[k-1][i + (1 << (k-1))];
                sparse[k][i] = (depth_arr[l] <= depth_arr[r]) ? l : r;
            }
        
        logTable.assign(m + 1, 0);
        for (int i = 2; i <= m; i++) logTable[i] = logTable[i/2] + 1;
    }
    
    int lca(int u, int v) {
        int l = first[u], r = first[v];
        if (l > r) swap(l, r);
        int k = logTable[r - l + 1];
        int pos1 = sparse[k][l];
        int pos2 = sparse[k][r - (1 << k) + 1];
        int minPos = (depth_arr[pos1] <= depth_arr[pos2]) ? pos1 : pos2;
        return euler[minPos];
    }
};
```

---

## 7. Walkthrough: Subtree Queries

```
Tree:       1 (val=10)
          / | \
    (20) 2  3 (30)  4 (40)
        / \
  (50) 5   6 (60)

Euler Tour (entry-only, DFS order):
  Position: 0    1    2    3    4    5
  Node:     1    2    5    6    3    4
  Value:    10   20   50   60   30   40

  tin[1]=0, tout[1]=5, subsize[1]=6
  tin[2]=1, tout[2]=3, subsize[2]=3
  tin[5]=2, tout[5]=2, subsize[5]=1
  tin[6]=3, tout[6]=3, subsize[6]=1
  tin[3]=4, tout[3]=4, subsize[3]=1
  tin[4]=5, tout[4]=5, subsize[4]=1

Segment tree on [10, 20, 50, 60, 30, 40]:

Query: subtreeSum(2)?
  Range = [tin[2], tout[2]] = [1, 3]
  = values at positions 1,2,3 = 20 + 50 + 60 = 130 ✓
  (Subtree of 2 = {2,5,6}, sum = 20+50+60 = 130 ✓)

Query: subtreeSum(1)?
  Range = [0, 5] = 10+20+50+60+30+40 = 210 ✓

Update: change value of node 5 to 100
  Update position tin[5] = 2 in segment tree
  
Query: subtreeSum(2) after update?
  Range [1,3] = 20 + 100 + 60 = 180 ✓
```

---

## 8. DFS Order Properties Summary

```
╔══════════════════════════════════════════════════════════════════╗
║  Key properties of the Euler Tour flat array:                   ║
║                                                                  ║
║  1. Subtree(v) = contiguous range [tin[v], tout[v]]            ║
║                                                                  ║
║  2. u is ancestor of v  ⟺  tin[u] ≤ tin[v] ≤ tout[v] ≤ tout[u]║
║                                                                  ║
║  3. u and v in same subtree of w ⟺                             ║
║     tin[w] ≤ tin[u],tin[v] ≤ tout[w]                           ║
║                                                                  ║
║  4. Path(root, v) = all ancestors of v                          ║
║     = nodes u where tin[u] ≤ tin[v] AND tout[u] ≥ tout[v]      ║
║                                                                  ║
║  5. Nodes at same depth form an interval ONLY if tree is a     ║
║     path. In general, they're scattered.                        ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 9. Euler Tour + BIT for Path Updates

A clever trick: to update all nodes on path from v to root:

```cpp
// "Add val to path(v, root)" for all v, then "query subtree sum"
// 
// Observation: subtreeSum(u) = sum of all path-updates where v is in subtree(u)
// This equals: sum of values at positions [tin[u], tout[u]] if we place
//              each path-update value at position tin[v].
//
// But "add val to all ancestors of v" can be modeled as:
//   BIT.add(tin[v], +val)
//   BIT.add(tout[v]+1, -val)
// Then subtreeSum(u) = BIT.prefixSum(tin[u])... 
// (This is the "difference on DFS order" technique)
```

---

## 10. Complexity

| Operation | Time | 
|-----------|------|
| Build Euler Tour | O(N) |
| Subtree query (with seg tree) | O(log N) |
| Subtree update (with lazy seg tree) | O(log N) |
| LCA (with sparse table) | O(1) per query, O(N log N) build |
| isAncestor check | O(1) |

---

## 11. Common Mistakes

1. **Forgetting to visit all children in DFS** — Make sure to handle multi-child nodes, not just binary trees.

2. **Confusing tin/tout for entry-only vs entry-exit tours** — For entry-only: `tout[v] = tin[v] + subsize[v] - 1`.

3. **Off-by-one in subtree range** — Subtree of v is `[tin[v], tin[v] + subsize[v] - 1]` inclusive.

4. **Not handling the root's parent** — Root has no parent; use -1 or handle it specially.

---

## 12. Decision Guide

```
╔══════════════════════════════════════════════════════════════════╗
║  Which Euler Tour type to use?                                   ║
║                                                                  ║
║  Subtree queries/updates → Entry-only tour (Type 2) ✓          ║
║  LCA in O(1)            → Edge tour + Sparse Table (Type 3) ✓ ║
║  Path sums              → Combine with HLD or difference trick  ║
║                                                                  ║
║  Euler Tour ALONE handles:                                       ║
║  ✓ Subtree queries/updates                                      ║
║  ✓ Ancestor checks in O(1)                                     ║
║  ✓ LCA in O(1)                                                  ║
║                                                                  ║
║  Euler Tour CANNOT handle (needs HLD):                          ║
║  ✗ Arbitrary path queries (u to v, not subtree)                ║
║  ✗ Path updates on arbitrary u→v paths                          ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Related Problems
- [CSES — Subtree Queries](https://cses.fi/problemset/task/1137) — Classic Euler Tour + BIT
- [CSES — Path Queries](https://cses.fi/problemset/task/1138) — Euler Tour with difference trick
- [CF 620E — New Year Tree](https://codeforces.com/contest/620/problem/E) — Subtree color with bitmask
- [CF 246E — Blood Cousins](https://codeforces.com/contest/246/problem/E) — Euler Tour + binary search

## Related Files
- [Heavy-Light Decomposition](Heavy_Light_Decomposition.md) — For path queries
- [Sparse Table](Sparse_Table_RMQ.md) — For O(1) LCA with Euler Tour
- [Centroid Decomposition](Centroid_Decomposition.md) — Alternative tree technique

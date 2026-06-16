# Heavy-Light Decomposition (HLD)

> **When to use:** Answer **path queries** and **path updates** on a tree in O(log²N) per operation. Reduces tree path problems to segment tree problems on a flat array.

---

## 1. The Problem HLD Solves

Given a tree with N nodes, each with a value, handle:
- **Path query**: What's the sum/max/min on the path from node `u` to node `v`?
- **Path update**: Add a value to all nodes on path from `u` to `v`.
- **Subtree query/update**: What's the sum of all values in the subtree of node `u`?

Naive approach: Walk the path → O(N) per query. With N queries → O(N²).

```
╔══════════════════════════════════════════════════════════════════╗
║  HLD INSIGHT:                                                    ║
║                                                                  ║
║  Decompose the tree into "heavy chains" — contiguous segments   ║
║  of a flat array. Any path from root to leaf crosses at most    ║
║  O(log N) chains. Each chain is a contiguous range in a         ║
║  segment tree → path query = O(log N) segment tree queries     ║
║  → Total: O(log²N) per path operation.                         ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 2. Heavy vs Light Edges — The Decomposition

For each node, its **heavy child** is the child with the largest subtree. All other children are **light children**.

```
Tree with subtree sizes:
              1 (size=11)
            / | \
         2(6) 3(3) 4(1)
        / \      \
      5(3) 6(2)   7(2)
      /    |      / \
    8(2)   9(1) 10(1) 11(1)
    |
   12(1)

Heavy edges (→ to heavy child — largest subtree):
  1 → 2 (size 6 > 3, 1)
  2 → 5 (size 3 > 2)
  5 → 8 (size 2)
  8 → 12 (size 1, only child)
  3 → 7 (size 2 > skip, single child technically)
  6 → 9 (only child)

Heavy chains formed:
  Chain 1: [1, 2, 5, 8, 12]   ← longest chain (root to leaf)
  Chain 2: [6, 9]
  Chain 3: [3, 7, 10]  or [3, 7, 11]
  Chain 4: [4]                 ← single node
```

### Visual of chains:
```
         ╔═1═╗                Heavy edges: ══
         ║   ║                Light edges: ──
         ╔═2═╗──3──4
         ║     / \  
         ╔═5═╗  6   7
         ║   │  |  / \
         ╔═8═╗  9 10  11
         ║
         ╔12═╗

Chain A: 1→2→5→8→12  (heavy path from root)
Chain B: 3→7→10 (or 11)
Chain C: 6→9
Chain D: 4 (alone)
```

---

## 3. Key Property: O(log N) Chain Crossings

```
╔══════════════════════════════════════════════════════════════════╗
║  THEOREM: Any path from a node to the root crosses at most     ║
║  O(log N) light edges (= chain boundaries).                    ║
║                                                                  ║
║  WHY? When you traverse a light edge upward, the subtree size  ║
║  at least DOUBLES (because the heavy child had ≥ half the      ║
║  subtree). So you can double at most log(N) times.             ║
║                                                                  ║
║  Consequence: path(u, v) crosses O(log N) chains.              ║
║  Each chain query is O(log N) with segment tree.               ║
║  Total: O(log²N) per path query.                               ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 4. Flattening Chains into a Segment Tree

After HLD, we assign a **position** to each node in a flat array such that:
1. Nodes in the same chain get **consecutive positions**
2. Subtree of any node gets **consecutive positions**

This lets us use a single segment tree for both path and subtree operations!

```
DFS order (heavy child first):
  Visit: 1, 2, 5, 8, 12, 6, 9, 3, 7, 10, 11, 4

Segment Tree Array (by position):
pos:    0    1    2    3    4    5    6    7    8    9    10   11
node:   1    2    5    8    12   6    9    3    7    10   11   4

Chain A: positions 0-4  (1,2,5,8,12) → contiguous ✓
Chain B: positions 7-9  (3,7,10) → contiguous ✓  
Chain C: positions 5-6  (6,9) → contiguous ✓
Node 4:  position 11
Node 11: position 10

Subtree of node 2: positions 1-6 (nodes 2,5,8,12,6,9) → contiguous ✓
Subtree of node 3: positions 7-10 (nodes 3,7,10,11) → contiguous ✓
```

---

## 5. Path Query — How It Works

To query path(u, v):
1. While u and v are on different chains:
   - Query the segment tree for the range [head_of_chain, deeper_node]
   - Move that node up to parent of chain head
2. When on same chain: query the segment tree for [higher_pos, lower_pos]

```
Query: sum on path(12, 9)

         ╔═1═╗
         ║   
         ╔═2═╗
         ║     \  
         ╔═5═╗  6
         ║      |
         ╔═8═╗  9  ← target
         ║
         ╔12═╗ ← target

Step 1: node 12 is on Chain A (head=1), node 9 is on Chain C (head=6)
  - Chain C is deeper: query seg_tree[pos(6)..pos(9)] = sum of {6, 9}
  - Move 9 up to parent(head=6) = parent(6) = 2

Step 2: node 12 is on Chain A (head=1), node 2 is on Chain A (head=1)
  - SAME CHAIN! Query seg_tree[pos(2)..pos(12)] = sum of {2, 5, 8, 12}

Total answer = sum{6, 9} + sum{2, 5, 8, 12}
Only 2 segment tree queries! (O(log N) chains × O(log N) per query)
```

---

## 6. Complete Implementation

```cpp
#include <bits/stdc++.h>
using namespace std;

struct HLD {
    int n;
    vector<vector<int>> adj;
    vector<int> parent, depth, heavy, head, pos, subsize;
    int curPos;
    
    // Segment tree for path/subtree queries
    vector<long long> seg;
    vector<int> nodeVal;
    
    HLD(int n) : n(n), adj(n), parent(n), depth(n), heavy(n, -1),
                 head(n), pos(n), subsize(n), seg(4*n, 0), nodeVal(n, 0) {}
    
    void addEdge(int u, int v) {
        adj[u].push_back(v);
        adj[v].push_back(u);
    }
    
    // ─── STEP 1: DFS to compute subtree sizes and heavy children ───
    void dfs(int v, int p, int d) {
        parent[v] = p;
        depth[v] = d;
        subsize[v] = 1;
        int maxChildSize = 0;
        
        for (int u : adj[v]) {
            if (u == p) continue;
            dfs(u, v, d + 1);
            subsize[v] += subsize[u];
            if (subsize[u] > maxChildSize) {
                maxChildSize = subsize[u];
                heavy[v] = u;  // heavy child = largest subtree
            }
        }
    }
    
    // ─── STEP 2: Decompose into chains, assign positions ──────────
    void decompose(int v, int h) {
        head[v] = h;       // head of this node's chain
        pos[v] = curPos++; // position in segment tree array
        
        // Visit heavy child FIRST (keeps chain contiguous)
        if (heavy[v] != -1)
            decompose(heavy[v], h);  // same chain head
        
        // Visit light children (each starts a new chain)
        for (int u : adj[v]) {
            if (u == parent[v] || u == heavy[v]) continue;
            decompose(u, u);  // new chain starts at u
        }
    }
    
    // ─── SEGMENT TREE (basic range sum) ───────────────────────────
    void segUpdate(int node, int start, int end, int idx, int val) {
        if (start == end) { seg[node] = val; return; }
        int mid = (start + end) / 2;
        if (idx <= mid) segUpdate(2*node, start, mid, idx, val);
        else segUpdate(2*node+1, mid+1, end, idx, val);
        seg[node] = seg[2*node] + seg[2*node+1];
    }
    
    long long segQuery(int node, int start, int end, int l, int r) {
        if (r < start || end < l) return 0;
        if (l <= start && end <= r) return seg[node];
        int mid = (start + end) / 2;
        return segQuery(2*node, start, mid, l, r) +
               segQuery(2*node+1, mid+1, end, l, r);
    }
    
    // ─── BUILD ────────────────────────────────────────────────────
    void build(int root = 0) {
        curPos = 0;
        dfs(root, -1, 0);
        decompose(root, root);
        // Place node values into segment tree positions
        for (int i = 0; i < n; i++)
            segUpdate(1, 0, n-1, pos[i], nodeVal[i]);
    }
    
    // ─── PATH QUERY: sum on path u→v ─────────────────────────────
    long long pathQuery(int u, int v) {
        long long result = 0;
        
        while (head[u] != head[v]) {
            // Move the deeper chain head up
            if (depth[head[u]] < depth[head[v]]) swap(u, v);
            // Query from head of u's chain to u
            result += segQuery(1, 0, n-1, pos[head[u]], pos[u]);
            // Jump to parent of chain head
            u = parent[head[u]];
        }
        
        // Now u and v are on the same chain
        if (depth[u] > depth[v]) swap(u, v);
        result += segQuery(1, 0, n-1, pos[u], pos[v]);
        
        return result;
    }
    
    // ─── PATH UPDATE: add val to all nodes on path u→v ───────────
    // (Use lazy segment tree for range updates)
    
    // ─── SUBTREE QUERY: sum of subtree rooted at u ───────────────
    long long subtreeQuery(int u) {
        return segQuery(1, 0, n-1, pos[u], pos[u] + subsize[u] - 1);
    }
    
    // ─── POINT UPDATE: set value of node u ───────────────────────
    void pointUpdate(int u, int val) {
        segUpdate(1, 0, n-1, pos[u], val);
    }
};
```

---

## 7. Step-by-Step Walkthrough

```
Tree:       0
          / | \
         1   2  3
        / \
       4   5

Values: [10, 20, 30, 40, 50, 60]

STEP 1: DFS from 0
  subsize: [6, 3, 1, 1, 1, 1]
  heavy:   [1, 4, -1, -1, -1, -1]
           (0's heavy child=1 (size 3), 1's heavy child=4 (size 1 each, first wins))

STEP 2: Decompose
  decompose(0, head=0):
    pos[0] = 0, head[0] = 0
    heavy child = 1: decompose(1, head=0)  ← SAME chain
      pos[1] = 1, head[1] = 0
      heavy child = 4: decompose(4, head=0)  ← SAME chain
        pos[4] = 2, head[4] = 0
      light child = 5: decompose(5, head=5)  ← NEW chain
        pos[5] = 3, head[5] = 5
    light child = 2: decompose(2, head=2)  ← NEW chain
      pos[2] = 4, head[2] = 2
    light child = 3: decompose(3, head=3)  ← NEW chain
      pos[3] = 5, head[3] = 3

Segment tree array (by position):
  pos:  0    1    2    3    4    5
  node: 0    1    4    5    2    3
  val:  10   20   50   60   30   40

Chain 0→1→4: positions [0, 1, 2] (contiguous ✓)
Chain 5:     position [3]
Chain 2:     position [4]
Chain 3:     position [5]

QUERY: pathQuery(4, 3)?
  u=4 (head=0, depth=2), v=3 (head=3, depth=1)
  
  head[4]=0, head[3]=3 → different chains!
  depth[head[4]]=0 < depth[head[3]]=1 → move v(=3) up
  Wait, depth[head[u]]=depth[0]=0, depth[head[v]]=depth[3]=1
  depth[head[u]] < depth[head[v]] → swap: u=3, v=4
  Query seg[pos[head[3]]..pos[3]] = seg[5..5] = 40
  u = parent[head[3]] = parent[3] = 0
  
  Now u=0 (head=0), v=4 (head=0) → SAME chain!
  depth[0]=0 < depth[4]=2 → don't swap
  Query seg[pos[0]..pos[4]] = seg[0..2] = 10+20+50 = 80
  
  Total = 40 + 80 = 120
  Path 4→1→0→3: values 50+20+10+40 = 120 ✓
```

---

## 8. Handling LCA with HLD

HLD naturally gives you LCA! When both nodes reach the same chain, the shallower one is the LCA.

```cpp
int lca(int u, int v) {
    while (head[u] != head[v]) {
        if (depth[head[u]] < depth[head[v]]) swap(u, v);
        u = parent[head[u]];
    }
    return depth[u] < depth[v] ? u : v;
}
```

---

## 9. Edge Queries vs Node Queries

If values are on **edges** (not nodes), assign each edge's value to the **child** node. Then skip the LCA node in path queries:

```cpp
// For edge values: after reaching same chain, exclude the top node
if (depth[u] > depth[v]) swap(u, v);
result += segQuery(1, 0, n-1, pos[u] + 1, pos[v]);  // +1 to skip LCA
```

---

## 10. Complexity

| Operation | Time |
|-----------|------|
| Build (DFS + decompose) | O(N) |
| Path query/update | O(log²N) |
| Subtree query/update | O(log N) |
| LCA | O(log N) |
| Space | O(N) |

The log²N comes from: O(log N) chains × O(log N) per segment tree query.

---

## 11. When To Use HLD vs Alternatives

```
╔══════════════════════════════════════════════════════════════════╗
║  PATH queries on tree?                                           ║
║                                                                  ║
║  Just LCA → Binary Lifting O(log N) is simpler                 ║
║  Path sum/max with updates → HLD + Segment Tree O(log²N) ✓    ║
║  Path sum/max static → Euler Tour + Sparse Table O(1)          ║
║                                                                  ║
║  SUBTREE queries on tree?                                        ║
║  Euler Tour + Segment Tree is enough (no need for full HLD)    ║
║                                                                  ║
║  Path queries + subtree queries + updates → HLD (handles all)  ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 12. Common Mistakes

1. **Not visiting heavy child first in decompose** — This is what makes the chain contiguous in the segment tree array.

2. **Confusing which node to move up** — Always move the one with the **deeper chain head** up (not the deeper node itself).

3. **Off-by-one in edge queries** — Remember to skip the LCA node when edges have values.

4. **Forgetting to build the segment tree after decompose** — The positions are assigned during decompose; the segment tree must be filled after.

---

## Related Problems
- [SPOJ QTREE](https://www.spoj.com/problems/QTREE/) — Path max query with edge updates (classic HLD)
- [CF 593D — Happy Tree Party](https://codeforces.com/contest/593/problem/D) — Path operations
- [CSES — Path Queries](https://cses.fi/problemset/task/1138) — Path sum + point updates
- [CSES — Path Queries II](https://cses.fi/problemset/task/2134) — Path max

## Related Files
- [Euler Tour Technique](Euler_Tour_Technique.md) — Subtree queries without full HLD
- [Centroid Decomposition](Centroid_Decomposition.md) — Alternative tree decomposition
- [Segment Tree Lazy](Segment_Tree_Lazy_Propagation.md) — For range updates on paths

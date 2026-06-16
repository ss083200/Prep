# Problem 6: Path Queries on Tree (HLD + Segment Tree)

## Problem Statement
Given a tree with N nodes, each node has a value. Process Q queries:
1. **Update(u, v):** Set value of node u to v
2. **Query(u, v):** Find the maximum value on the path from u to v

**Constraints:** N, Q ≤ 10⁵, values ≤ 10⁹

---

## Why HLD?
Path queries on trees are hard because paths aren't contiguous in memory. HLD **decomposes the tree into chains** so that any path touches O(log N) chains. Each chain is a contiguous segment in a flat array → use segment tree!

---

## Approach

```
╔══════════════════════════════════════════════════════════════════╗
║  HEAVY-LIGHT DECOMPOSITION:                                     ║
║                                                                  ║
║  1. Find heavy edges (edge to child with largest subtree)      ║
║  2. Heavy edges form chains; assign positions in DFS order     ║
║  3. Each chain = contiguous segment in flat array              ║
║  4. Path u→v: climb chains until same chain, query each chain  ║
║     (always climb the node whose chain-head is deeper)         ║
║  5. Each climb = one segment tree query on that chain          ║
║     Total: O(log N) chains × O(log N) per query = O(log²N)   ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Visualization

```
Tree:           1
              / | \
             2  3  4
            / \    |
           5   6   7
          /
         8

Subtree sizes: 1→8, 2→4, 3→1, 4→2, 5→2, 6→1, 7→1, 8→1
Heavy children: 1→2(heavy), 2→5(heavy), 5→8(heavy), 4→7(heavy)

Heavy chains:
  Chain 1: 1 → 2 → 5 → 8  (positions 1,2,3,4 in flat array)
  Chain 2: 4 → 7            (positions 5,6)
  Chain 3: 3                 (position 7)
  Chain 4: 6                 (position 8)

Flat array positions:
  pos: 1  2  3  4  5  6  7  8
  node: 1  2  5  8  4  7  3  6

Query path 8 → 7:
  8 is in chain [1,2,5,8], head=1
  7 is in chain [4,7], head=4
  
  Step 1: chain(7) head=4, depth(4)=2
          chain(8) head=1, depth(1)=1
          Climb 7's chain (deeper head): query seg[5..6], jump to parent(4)=1
  Step 2: Now both at chain with head=1
          8 is at pos 4, 1 is at pos 1
          Query seg[1..4] (path from 1 to 8 in the chain)
          Actually we need path from 8 up to LCA, so: query seg[pos[1]..pos[8]] = [1..4]
  
  Final answer: max of both segment tree queries
```

---

## Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

const int MAXN = 100005;
vector<int> adj[MAXN];
int parent[MAXN], depth[MAXN], sz[MAXN], heavy[MAXN];
int head[MAXN], pos[MAXN], curPos;
int val[MAXN];  // node values

// DFS 1: compute parent, depth, subtree size, heavy child
void dfs(int u, int p, int d) {
    parent[u] = p;
    depth[u] = d;
    sz[u] = 1;
    heavy[u] = -1;
    int maxSz = 0;
    for (int v : adj[u]) {
        if (v == p) continue;
        dfs(v, u, d + 1);
        sz[u] += sz[v];
        if (sz[v] > maxSz) {
            maxSz = sz[v];
            heavy[u] = v;
        }
    }
}

// DFS 2: assign positions (heavy child first for contiguous chains)
void decompose(int u, int h) {
    head[u] = h;
    pos[u] = ++curPos;
    if (heavy[u] != -1)
        decompose(heavy[u], h);  // continue same chain
    for (int v : adj[u]) {
        if (v == parent[u] || v == heavy[u]) continue;
        decompose(v, v);  // new chain starts at v
    }
}

// Segment tree for range max, point update
int tree[4 * MAXN];

void build(int node, int lo, int hi) {
    if (lo == hi) { tree[node] = 0; return; }
    int mid = (lo + hi) / 2;
    build(2*node, lo, mid);
    build(2*node+1, mid+1, hi);
    tree[node] = max(tree[2*node], tree[2*node+1]);
}

void update(int idx, int val, int node, int lo, int hi) {
    if (lo == hi) { tree[node] = val; return; }
    int mid = (lo + hi) / 2;
    if (idx <= mid) update(idx, val, 2*node, lo, mid);
    else update(idx, val, 2*node+1, mid+1, hi);
    tree[node] = max(tree[2*node], tree[2*node+1]);
}

int query(int l, int r, int node, int lo, int hi) {
    if (r < lo || hi < l) return 0;
    if (l <= lo && hi <= r) return tree[node];
    int mid = (lo + hi) / 2;
    return max(query(l, r, 2*node, lo, mid),
               query(l, r, 2*node+1, mid+1, hi));
}

// Path query: max on path u → v
int pathQuery(int u, int v, int n) {
    int result = 0;
    while (head[u] != head[v]) {
        // Climb the deeper chain head
        if (depth[head[u]] < depth[head[v]]) swap(u, v);
        result = max(result, query(pos[head[u]], pos[u], 1, 1, n));
        u = parent[head[u]];  // jump to parent of chain head
    }
    // Now u and v are on the same chain
    if (depth[u] > depth[v]) swap(u, v);
    result = max(result, query(pos[u], pos[v], 1, 1, n));
    return result;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int n, q;
    cin >> n >> q;
    
    for (int i = 1; i <= n; i++) cin >> val[i];
    
    for (int i = 0; i < n - 1; i++) {
        int u, v;
        cin >> u >> v;
        adj[u].push_back(v);
        adj[v].push_back(u);
    }
    
    curPos = 0;
    dfs(1, 0, 0);
    decompose(1, 1);
    
    build(1, 1, n);
    for (int i = 1; i <= n; i++)
        update(pos[i], val[i], 1, 1, n);
    
    while (q--) {
        int type;
        cin >> type;
        if (type == 1) {
            int u, v;
            cin >> u >> v;
            update(pos[u], v, 1, 1, n);
        } else {
            int u, v;
            cin >> u >> v;
            cout << pathQuery(u, v, n) << "\n";
        }
    }
    
    return 0;
}
```

---

## Complexity
| Operation | Time |
|-----------|------|
| Build HLD | O(N) |
| Point update | O(log N) |
| Path query | O(log²N) |
| **Total** | **O(N + Q log²N)** |

---

## Key Takeaways
- HLD ensures any path crosses O(log N) chains (because each light edge halves subtree size)
- Always climb the chain whose head is **deeper** to correctly converge at LCA
- The flat array ordering: heavy child is placed immediately after parent (contiguous chain)
- Can be used with any associative segment tree operation (sum, max, GCD, etc.)

## Related
- [HLD Concept](../Concepts/Heavy_Light_Decomposition.md)
- [Problem 8: Subtree Updates (Euler Tour)](08_Subtree_Updates_Queries.md)

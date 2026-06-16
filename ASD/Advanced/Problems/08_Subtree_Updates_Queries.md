# Problem 8: Subtree Updates and Queries (Euler Tour + BIT)

## Problem Statement
Given a rooted tree with N nodes, each node has a value. Process Q queries:
1. **Update(u, v):** Add value v to ALL nodes in the subtree of u
2. **Query(u):** Find the sum of values of all nodes in the subtree of u

**Constraints:** N, Q ≤ 2×10⁵

---

## Why Euler Tour?
The key insight: after an Euler tour, the **subtree of any node u** becomes a **contiguous range** in the flat array. This means subtree operations = range operations on an array → use BIT or segment tree!

---

## Approach

```
╔══════════════════════════════════════════════════════════════════╗
║  EULER TOUR FLATTENING:                                         ║
║                                                                  ║
║  DFS from root, record:                                        ║
║    tin[u] = time when we ENTER node u                          ║
║    tout[u] = time when we LEAVE node u                         ║
║                                                                  ║
║  Property: subtree(u) = all nodes v where tin[u] ≤ tin[v] ≤ tout[u]║
║  → Subtree of u = range [tin[u], tout[u]] in the flat array!  ║
║                                                                  ║
║  So:                                                            ║
║  - "Add v to subtree(u)" = range update [tin[u], tout[u]]     ║
║  - "Sum of subtree(u)" = range query [tin[u], tout[u]]        ║
║  → Use BIT with range update + range query!                    ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Visualization

```
Tree:       1
          / | \
         2  3  4
        / \    |
       5   6   7

DFS order (recording entry/exit times):
  Enter 1 (tin=1)
    Enter 2 (tin=2)
      Enter 5 (tin=3)
      Leave 5 (tout=3)
      Enter 6 (tin=4)
      Leave 6 (tout=4)
    Leave 2 (tout=4)
    Enter 3 (tin=5)
    Leave 3 (tout=5)
    Enter 4 (tin=6)
      Enter 7 (tin=7)
      Leave 7 (tout=7)
    Leave 4 (tout=7)
  Leave 1 (tout=7)

tin:  [_, 1, 2, 5, 6, 3, 4, 7]  (1-indexed by node)
tout: [_, 7, 4, 5, 7, 3, 4, 7]

Flat array positions:
  pos:  1   2   3   4   5   6   7
  node: 1   2   5   6   3   4   7

Subtree(1) = [tin[1], tout[1]] = [1, 7] → all nodes ✓
Subtree(2) = [tin[2], tout[2]] = [2, 4] → nodes 2,5,6 ✓
Subtree(4) = [tin[4], tout[4]] = [6, 7] → nodes 4,7 ✓
Subtree(5) = [tin[5], tout[5]] = [3, 3] → node 5 only ✓

"Add 3 to subtree(2)" → add 3 to range [2, 4] in BIT
"Query sum of subtree(4)" → query range [6, 7] in BIT
```

---

## Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

const int MAXN = 200005;
vector<int> adj[MAXN];
int tin[MAXN], tout[MAXN], timer_val = 0;
long long val[MAXN];  // initial node values

// Euler tour
void dfs(int u, int p) {
    tin[u] = ++timer_val;
    for (int v : adj[u]) {
        if (v == p) continue;
        dfs(v, u);
    }
    tout[u] = timer_val;
}

// BIT for range update, range query
// Uses the standard trick: two BITs (B1, B2) where
// prefix_sum(i) = B1[i] * i - B2[i]
struct BIT {
    int n;
    vector<long long> b1, b2;
    
    BIT(int n) : n(n), b1(n + 1, 0), b2(n + 1, 0) {}
    
    void add(int i, long long val) {
        long long v1 = val, v2 = val * (i - 1);
        for (; i <= n; i += i & (-i)) {
            b1[i] += v1;
            b2[i] += v2;
        }
    }
    
    void rangeAdd(int l, int r, long long val) {
        add(l, val);
        add(r + 1, -val);
    }
    
    long long prefixSum(int i) {
        long long s1 = 0, s2 = 0;
        long long idx = i;
        for (; i > 0; i -= i & (-i)) {
            s1 += b1[i];
            s2 += b2[i];
        }
        return s1 * idx - s2;
    }
    
    long long rangeSum(int l, int r) {
        return prefixSum(r) - prefixSum(l - 1);
    }
};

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
    
    dfs(1, 0);
    
    BIT bit(n);
    // Initialize: each node's value at its tin position
    for (int i = 1; i <= n; i++) {
        bit.rangeAdd(tin[i], tin[i], val[i]);
    }
    
    while (q--) {
        int type;
        cin >> type;
        if (type == 1) {
            int u;
            long long v;
            cin >> u >> v;
            // Add v to all nodes in subtree(u) = range [tin[u], tout[u]]
            bit.rangeAdd(tin[u], tout[u], v);
        } else {
            int u;
            cin >> u;
            // Sum of subtree(u) = range sum [tin[u], tout[u]]
            cout << bit.rangeSum(tin[u], tout[u]) << "\n";
        }
    }
    
    return 0;
}
```

---

## Complexity
| Operation | Time |
|-----------|------|
| Euler tour | O(N) |
| Subtree update | O(log N) |
| Subtree query | O(log N) |
| **Total** | **O(N + Q log N)** |

---

## Key Takeaways
- Euler tour converts subtree operations to range operations on a flat array
- `tin[u]` = start of subtree, `tout[u]` = end of subtree
- For range update + range query: use the "two BIT" trick or lazy segment tree
- This technique also handles: "add to single node, query ancestor path" (using in/out +1/-1 trick)

## Related
- [Euler Tour Concept](../Concepts/Euler_Tour_Technique.md)
- [Problem 6: Path Queries (HLD)](06_Path_Queries_Tree.md)

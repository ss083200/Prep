# Problem 2: Range Set, Range Min

## Problem Statement
Given an array `a[1..N]`, process Q queries:
1. **Update(l, r, v):** Set all elements in range [l, r] to value `v`
2. **Query(l, r):** Find the minimum element in range [l, r]

**Constraints:** N, Q ≤ 10⁵, |a[i]|, |v| ≤ 10⁹

---

## Why This Problem?
The "range assignment" lazy propagation is trickier than addition because a new assignment **overrides** all pending operations. You must handle the semantics correctly: a pending "set to 5" completely replaces any earlier lazy value.

---

## Approach

```
╔══════════════════════════════════════════════════════════════════╗
║  KEY DIFFERENCE from Range Add:                                 ║
║                                                                  ║
║  • Range Add: lazy values ACCUMULATE (add new to old)          ║
║  • Range Set: lazy values OVERRIDE (new replaces old)          ║
║                                                                  ║
║  We use a sentinel (e.g., LLONG_MAX) to mean "no pending set." ║
║  When pushing down:                                              ║
║    child.tree = parent.lazy  (the min of a uniform range = val)║
║    child.lazy = parent.lazy  (override child's pending)        ║
║                                                                  ║
║  When querying min: tree[node] stores min of node's range.     ║
║  When setting range to v: tree[node] = v, lazy[node] = v.     ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Visualization

```
Array: [5, 1, 4, 2, 8, 3, 7, 6]

Segment Tree (minimums):
                    [1..8] min=1
                   /              \
          [1..4] min=1         [5..8] min=3
          /        \            /        \
     [1..2]=1   [3..4]=2   [5..6]=3   [7..8]=6
      / \         / \        / \        / \
     5   1      4   2      8   3      7   6

Update: SET [3, 6] = 10

Step 1: At [1..8], partial overlap → push & recurse
Step 2: Left child [1..4]:
  [1..2]: no overlap with [3,6] → skip
  [3..4]: fully inside [3,6] → min=10, lazy=10
Step 3: Right child [5..8]:
  [5..6]: fully inside [3,6] → min=10, lazy=10
  [7..8]: no overlap → skip

After update:
                    [1..8] min=1
                   /              \
          [1..4] min=1         [5..8] min=6
          /        \            /        \
     [1..2]=1   [3..4]=10  [5..6]=10  [7..8]=6
                 lazy=10     lazy=10

Query: min([2, 7])
  [1..8]: partial → recurse
  [1..4]: partial → push & recurse
    [1..2]: partial → recurse
      [1]: no overlap → ∞
      [2]: inside → return 1
    [3..4]: fully inside, lazy=10 → return 10
  [5..8]: partial → recurse
    [5..6]: fully inside, lazy=10 → return 10
    [7..8]: partial → push & recurse
      [7]: inside → return 7
      [8]: no overlap → ∞
  Answer: min(1, 10, 10, 7) = 1
```

---

## Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

const long long NO_LAZY = LLONG_MAX;  // sentinel: no pending assignment

struct SegTree {
    int n;
    vector<long long> tree, lazy;
    
    SegTree(int n) : n(n), tree(4*n), lazy(4*n, NO_LAZY) {}
    
    void build(vector<int>& a, int node, int lo, int hi) {
        if (lo == hi) {
            tree[node] = a[lo];
            return;
        }
        int mid = (lo + hi) / 2;
        build(a, 2*node, lo, mid);
        build(a, 2*node+1, mid+1, hi);
        tree[node] = min(tree[2*node], tree[2*node+1]);
    }
    
    void pushDown(int node) {
        if (lazy[node] != NO_LAZY) {
            // Override children completely
            tree[2*node] = lazy[node];
            tree[2*node+1] = lazy[node];
            lazy[2*node] = lazy[node];
            lazy[2*node+1] = lazy[node];
            lazy[node] = NO_LAZY;
        }
    }
    
    void update(int l, int r, long long val, int node, int lo, int hi) {
        if (r < lo || hi < l) return;
        if (l <= lo && hi <= r) {
            tree[node] = val;
            lazy[node] = val;
            return;
        }
        pushDown(node);
        int mid = (lo + hi) / 2;
        update(l, r, val, 2*node, lo, mid);
        update(l, r, val, 2*node+1, mid+1, hi);
        tree[node] = min(tree[2*node], tree[2*node+1]);
    }
    
    long long query(int l, int r, int node, int lo, int hi) {
        if (r < lo || hi < l) return LLONG_MAX;
        if (l <= lo && hi <= r) return tree[node];
        pushDown(node);
        int mid = (lo + hi) / 2;
        return min(query(l, r, 2*node, lo, mid),
                   query(l, r, 2*node+1, mid+1, hi));
    }
    
    void build(vector<int>& a) { build(a, 1, 1, n); }
    void update(int l, int r, long long val) { update(l, r, val, 1, 1, n); }
    long long query(int l, int r) { return query(l, r, 1, 1, n); }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int n, q;
    cin >> n >> q;
    
    vector<int> a(n + 1);
    for (int i = 1; i <= n; i++) cin >> a[i];
    
    SegTree st(n);
    st.build(a);
    
    while (q--) {
        int type;
        cin >> type;
        if (type == 1) {
            int l, r;
            long long v;
            cin >> l >> r >> v;
            st.update(l, r, v);
        } else {
            int l, r;
            cin >> l >> r;
            cout << st.query(l, r) << "\n";
        }
    }
    
    return 0;
}
```

---

## Complexity
| Operation | Time | Space |
|-----------|------|-------|
| Build | O(N) | O(N) |
| Update (set) | O(log N) | - |
| Query (min) | O(log N) | - |

---

## Key Takeaways
- Assignment lazy **overrides** rather than accumulates
- Use a sentinel value (LLONG_MAX or -1 with a flag) to distinguish "no pending" from "pending value 0"
- pushDown sets both `tree` AND `lazy` of children
- Common extension: combine "range add" + "range set" requires careful ordering (set cancels add)

## Related
- [Segment Tree Lazy Propagation Concept](../Concepts/Segment_Tree_Lazy_Propagation.md)
- [Problem 1: Range Add Range Sum](01_Range_Add_Range_Sum.md)

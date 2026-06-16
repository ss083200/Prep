# Problem 1: Range Add, Range Sum

## Problem Statement
Given an array `a[1..N]`, process Q queries of two types:
1. **Update(l, r, v):** Add value `v` to all elements in range [l, r]
2. **Query(l, r):** Find the sum of elements in range [l, r]

**Constraints:** N, Q ≤ 10⁵, |a[i]|, |v| ≤ 10⁹

---

## Why This Problem?
This is the classic "range update + range query" that demands lazy propagation. Without lazy propagation, each update is O(N) making overall O(NQ). With lazy propagation, both operations become O(log N).

---

## Approach

```
╔══════════════════════════════════════════════════════════════════╗
║  KEY IDEA:                                                       ║
║  Each node stores the SUM of its range.                         ║
║  The "lazy" value stores a PENDING addition that hasn't been    ║
║  pushed to children yet.                                        ║
║                                                                  ║
║  When we add v to range [l,r]:                                  ║
║  - If node's range is fully inside [l,r]: add v×(range_len)    ║
║    to node sum, store v in lazy (DON'T go deeper)              ║
║  - Otherwise: push lazy down, recurse into children            ║
║                                                                  ║
║  When we query sum of [l,r]:                                    ║
║  - If node's range is fully inside [l,r]: return node sum      ║
║  - Otherwise: push lazy down, recurse into children            ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Visualization

```
Array: [1, 3, 5, 7, 9, 2, 4, 6]

Segment Tree (sums):
                    [1..8] sum=37
                   /              \
          [1..4] sum=16        [5..8] sum=21
          /        \            /        \
     [1..2]=4   [3..4]=12  [5..6]=11  [7..8]=10
      / \         / \        / \        / \
     1   3      5   7      9   2      4   6

Update: add 3 to [2, 6]

Step 1: At [1..8], range [2,6] partially overlaps → push & recurse
Step 2: At [1..4], range [2,4] partially overlaps → recurse
  At [1..2], range [2,2] partial → recurse
    At [1..1], no overlap → return
    At [2..2], fully inside → sum += 3×1 = 3+3=6 ✓
  At [3..4], fully inside [2,6] → sum += 3×2 = 12+6=18, lazy=3
Step 3: At [5..8], range [5,6] partially overlaps → recurse
  At [5..6], fully inside [2,6] → sum += 3×2 = 11+6=17, lazy=3
  At [7..8], no overlap → return

After update:
                    [1..8] sum=52
                   /              \
          [1..4] sum=21        [5..8] sum=31
          /        \            /        \
     [1..2]=7   [3..4]=18  [5..6]=17  [7..8]=10
                 lazy=3      lazy=3
      / \         
     1   6(was3)
```

---

## Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

struct SegTree {
    int n;
    vector<long long> tree, lazy;
    
    SegTree(int n) : n(n), tree(4*n, 0), lazy(4*n, 0) {}
    
    void build(vector<int>& a, int node, int lo, int hi) {
        if (lo == hi) {
            tree[node] = a[lo];
            return;
        }
        int mid = (lo + hi) / 2;
        build(a, 2*node, lo, mid);
        build(a, 2*node+1, mid+1, hi);
        tree[node] = tree[2*node] + tree[2*node+1];
    }
    
    void pushDown(int node, int lo, int hi) {
        if (lazy[node] != 0) {
            int mid = (lo + hi) / 2;
            // Push to left child
            tree[2*node] += lazy[node] * (mid - lo + 1);
            lazy[2*node] += lazy[node];
            // Push to right child
            tree[2*node+1] += lazy[node] * (hi - mid);
            lazy[2*node+1] += lazy[node];
            // Clear lazy
            lazy[node] = 0;
        }
    }
    
    void update(int l, int r, long long val, int node, int lo, int hi) {
        if (r < lo || hi < l) return;  // no overlap
        if (l <= lo && hi <= r) {       // fully inside
            tree[node] += val * (hi - lo + 1);
            lazy[node] += val;
            return;
        }
        pushDown(node, lo, hi);
        int mid = (lo + hi) / 2;
        update(l, r, val, 2*node, lo, mid);
        update(l, r, val, 2*node+1, mid+1, hi);
        tree[node] = tree[2*node] + tree[2*node+1];
    }
    
    long long query(int l, int r, int node, int lo, int hi) {
        if (r < lo || hi < l) return 0;
        if (l <= lo && hi <= r) return tree[node];
        pushDown(node, lo, hi);
        int mid = (lo + hi) / 2;
        return query(l, r, 2*node, lo, mid) + 
               query(l, r, 2*node+1, mid+1, hi);
    }
    
    // Public interface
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
| Update | O(log N) | - |
| Query | O(log N) | - |
| Total | O(N + Q log N) | O(N) |

---

## Key Takeaways
- Lazy propagation defers updates until needed (on query or deeper update)
- `pushDown` must happen BEFORE recursing into children
- The lazy value is **additive** — multiple lazy values accumulate
- Always update `tree[node]` after returning from children (pull-up)

## Related
- [Segment Tree Lazy Propagation Concept](../Concepts/Segment_Tree_Lazy_Propagation.md)
- [Problem 2: Range Set Range Min](02_Range_Set_Range_Min.md)

# Problem 17: K-th Smallest in Range (Persistent Segment Tree)

## Problem Statement
Given an array `a[1..N]`, answer Q queries: "What is the K-th smallest element in the subarray a[l..r]?"

**Constraints:** N, Q ≤ 2×10⁵, 1 ≤ a[i] ≤ 10⁹

---

## Why Persistent Segment Tree?
We build a segment tree over VALUE space (coordinate-compressed). We create N versions — version i includes elements a[1..i]. Then query [l, r] = difference between version r and version l-1. Walk down the tree comparing counts to find the K-th element in O(log N).

---

## Approach

```
╔══════════════════════════════════════════════════════════════════╗
║  PERSISTENT SEGMENT TREE ON VALUES:                             ║
║                                                                  ║
║  1. Coordinate compress values → range [1, M]                  ║
║  2. Build empty version 0 (all zeros)                          ║
║  3. For i=1..N: version[i] = version[i-1] with a[i] inserted  ║
║     (increment count at position rank(a[i]))                   ║
║     Each insertion creates O(log M) new nodes (path copying)   ║
║                                                                  ║
║  4. Query K-th in [l, r]:                                       ║
║     Compare left-child counts: version[r].left - version[l-1].left║
║     If count ≥ K: K-th is in left half (go left)              ║
║     Else: K-th is in right half, K -= left_count (go right)   ║
║                                                                  ║
║  This is "online" — no need to sort queries!                    ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Visualization

```
Array: a = [5, 1, 3, 2, 4]
Sorted unique: [1, 2, 3, 4, 5] → ranks 1..5

Building versions (segment tree on value range [1,5]):
  Version 0: [0,0,0,0,0]  (empty)
  Version 1: [0,0,0,0,1]  (inserted 5, rank=5)
  Version 2: [1,0,0,0,1]  (inserted 1, rank=1)
  Version 3: [1,0,1,0,1]  (inserted 3, rank=3)
  Version 4: [1,1,1,0,1]  (inserted 2, rank=2)
  Version 5: [1,1,1,1,1]  (inserted 4, rank=4)

Query: K=2 in range [2, 4] (elements: 1, 3, 2)
  Use: version[4] - version[1]  (elements added at positions 2,3,4)
  
  version[4] counts: [1,1,1,0,1]
  version[1] counts: [0,0,0,0,1]
  Difference:        [1,1,1,0,0]  ← 3 elements: ranks 1,2,3 → values 1,2,3

  Walk the tree for K=2:
    Root [1..5]: total=3
    Left [1..2]: count = version[4].left - version[1].left = 2
    Since K=2 ≤ 2: go left
    
    At [1..2]:
    Left [1..1]: count = 1
    Since K=2 > 1: go right, K = 2-1 = 1
    
    At [2..2]: found! rank=2 → value=2
    
  Answer: 2nd smallest in [2,4] is 2 ✓ (elements sorted: 1,2,3)
```

---

## Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Node {
    int left, right, count;
};

const int MAXNODES = 5000000;  // enough for N*log(M) nodes
Node tree[MAXNODES];
int nodeCount = 0;

int newNode() {
    tree[nodeCount] = {0, 0, 0};
    return nodeCount++;
}

int build(int lo, int hi) {
    int node = newNode();
    if (lo == hi) return node;
    int mid = (lo + hi) / 2;
    tree[node].left = build(lo, mid);
    tree[node].right = build(mid + 1, hi);
    return node;
}

// Insert: create new version with value at position pos incremented
int update(int prev, int lo, int hi, int pos) {
    int node = newNode();
    tree[node] = tree[prev];  // copy
    tree[node].count++;
    
    if (lo == hi) return node;
    
    int mid = (lo + hi) / 2;
    if (pos <= mid)
        tree[node].left = update(tree[prev].left, lo, mid, pos);
    else
        tree[node].right = update(tree[prev].right, mid + 1, hi, pos);
    
    return node;
}

// Query: K-th smallest in [l, r] using versions
int query(int vl, int vr, int lo, int hi, int k) {
    if (lo == hi) return lo;
    
    int mid = (lo + hi) / 2;
    int leftCount = tree[tree[vr].left].count - tree[tree[vl].left].count;
    
    if (k <= leftCount)
        return query(tree[vl].left, tree[vr].left, lo, mid, k);
    else
        return query(tree[vl].right, tree[vr].right, mid + 1, hi, k - leftCount);
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int n, q;
    cin >> n >> q;
    
    vector<int> a(n + 1);
    vector<int> sorted_vals;
    
    for (int i = 1; i <= n; i++) {
        cin >> a[i];
        sorted_vals.push_back(a[i]);
    }
    
    // Coordinate compression
    sort(sorted_vals.begin(), sorted_vals.end());
    sorted_vals.erase(unique(sorted_vals.begin(), sorted_vals.end()), sorted_vals.end());
    int m = sorted_vals.size();
    
    auto getRank = [&](int val) {
        return lower_bound(sorted_vals.begin(), sorted_vals.end(), val) - sorted_vals.begin() + 1;
    };
    
    // Build persistent segment tree
    vector<int> root(n + 1);
    root[0] = build(1, m);
    
    for (int i = 1; i <= n; i++) {
        int rank = getRank(a[i]);
        root[i] = update(root[i-1], 1, m, rank);
    }
    
    // Answer queries
    while (q--) {
        int l, r, k;
        cin >> l >> r >> k;
        int rank = query(root[l-1], root[r], 1, m, k);
        cout << sorted_vals[rank - 1] << "\n";
    }
    
    return 0;
}
```

---

## Complexity
| Operation | Time | Space |
|-----------|------|-------|
| Build | O(M) | O(M) |
| Each insertion (new version) | O(log M) | O(log M) new nodes |
| Each query | O(log M) | O(1) |
| **Total** | **O((N+Q) log M)** | **O(N log M)** |

Where M = number of distinct values (≤ N after compression).

---

## Key Takeaways
- Persistent segment tree = keep all previous versions by "path copying" (only O(log N) nodes change per update)
- The "subtraction trick": count in [l, r] = version[r] - version[l-1]
- Coordinate compression reduces value range to [1, N]
- This approach is **online** — can answer queries in any order (unlike Mo's or offline sort)
- Space is O(N log N) — preallocate a node pool to avoid dynamic allocation overhead

## Related
- [Persistent Segment Tree Concept](../Concepts/Persistent_Segment_Tree.md)
- [Problem 3: Distinct Values Queries](03_Distinct_Values_Queries.md)

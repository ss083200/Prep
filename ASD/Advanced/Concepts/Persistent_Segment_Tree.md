# Persistent Segment Tree

> **When to use:** Query historical versions of a segment tree without rebuilding. After each update, create a "new version" that shares most nodes with the previous version. Enables queries like "what was the k-th smallest element in the array at time T?" in O(log N) per query.

---

## 1. The Problem It Solves

Normal segment tree: after an update, the old state is lost.

What if you need:
- "What was the sum of range [L,R] **before** the 5th update?"
- "K-th smallest in subarray [L,R]" (using prefix versions)
- "Undo the last update" or "query any historical version"

Naive: store N copies of the segment tree → O(N² space). Too much!

```
╔══════════════════════════════════════════════════════════════════╗
║  PERSISTENT INSIGHT:                                            ║
║                                                                  ║
║  A point update only changes O(log N) nodes on the root-to-   ║
║  leaf path. Instead of copying the ENTIRE tree, only create    ║
║  new nodes for the changed path. Share all other nodes!        ║
║                                                                  ║
║  Each version: new root + O(log N) new nodes                    ║
║  Total space for M updates: O(N + M log N)                     ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 2. How Persistence Works — Visual

```
Version 0 (original):        Update index 2 → Version 1:
                             (only path to leaf 2 is new)

     [root₀]                      [root₁]         ← NEW
     /      \                     /      \
   [A]      [B]               [A']      [B]       ← A' is NEW, B is SHARED
   / \      / \               / \       / \
 [C] [D]  [E] [F]          [C] [D']  [E] [F]     ← D' is NEW, rest SHARED
                                 |
                               [new leaf]          ← NEW

Nodes created for Version 1: root₁, A', D', new_leaf = O(log N)
Shared from Version 0: B, C, E, F = most of the tree!

Both versions exist simultaneously:
  roots[0] → root₀ → original tree
  roots[1] → root₁ → new tree (shares nodes with v0)
```

---

## 3. Implementation — Point Update, Range Query

```cpp
struct PersistentSegTree {
    struct Node {
        long long val;
        int left, right;  // indices into node pool (not pointers)
    };
    
    vector<Node> tree;
    vector<int> roots;  // roots[version] = index of root node
    int n;
    
    PersistentSegTree(int n) : n(n) {
        tree.push_back({0, 0, 0});  // null node (index 0)
    }
    
    // Create a new node (copy of existing or fresh)
    int newNode(long long val = 0, int left = 0, int right = 0) {
        tree.push_back({val, left, right});
        return tree.size() - 1;
    }
    
    // ─── BUILD initial version ───────────────────────────────────
    int build(vector<int>& arr, int lo, int hi) {
        if (lo == hi) {
            return newNode(arr[lo], 0, 0);
        }
        int mid = (lo + hi) / 2;
        int left = build(arr, lo, mid);
        int right = build(arr, mid + 1, hi);
        return newNode(tree[left].val + tree[right].val, left, right);
    }
    
    void init(vector<int>& arr) {
        int root = build(arr, 0, n - 1);
        roots.push_back(root);
    }
    
    // ─── UPDATE: create new version with arr[idx] += val ─────────
    int update(int prev, int lo, int hi, int idx, long long val) {
        if (lo == hi) {
            return newNode(tree[prev].val + val, 0, 0);
        }
        int mid = (lo + hi) / 2;
        int newLeft = tree[prev].left;
        int newRight = tree[prev].right;
        
        if (idx <= mid)
            newLeft = update(tree[prev].left, lo, mid, idx, val);
        else
            newRight = update(tree[prev].right, mid + 1, hi, idx, val);
        
        return newNode(tree[newLeft].val + tree[newRight].val, newLeft, newRight);
    }
    
    // Create new version from version `ver` with update at idx
    void update(int ver, int idx, long long val) {
        int newRoot = update(roots[ver], 0, n - 1, idx, val);
        roots.push_back(newRoot);
    }
    
    // ─── QUERY on specific version ──────────────────────────────
    long long query(int node, int lo, int hi, int l, int r) {
        if (node == 0 || r < lo || hi < l) return 0;
        if (l <= lo && hi <= r) return tree[node].val;
        int mid = (lo + hi) / 2;
        return query(tree[node].left, lo, mid, l, r) +
               query(tree[node].right, mid + 1, hi, l, r);
    }
    
    long long query(int ver, int l, int r) {
        return query(roots[ver], 0, n - 1, l, r);
    }
};
```

---

## 4. Classic Application: K-th Smallest in Range [L, R]

The most famous use of persistent segment trees!

**Idea:** Build a segment tree on VALUE range [1, MAX_VAL] where each leaf stores "count of elements with this value." Create a persistent version after inserting each array element (left to right).

```
Array: [3, 1, 4, 1, 5]

Version 0: empty (all counts = 0)
Version 1: after inserting arr[0]=3 → count[3]++ 
Version 2: after inserting arr[1]=1 → count[1]++
Version 3: after inserting arr[2]=4 → count[4]++
Version 4: after inserting arr[3]=1 → count[1]++
Version 5: after inserting arr[4]=5 → count[5]++

To find k-th smallest in subarray [L, R]:
  Use version[R+1] - version[L] to get counts for elements in [L,R] only!
  Then walk down the tree: if left child count ≥ k → go left, else go right.
```

```
╔══════════════════════════════════════════════════════════════════╗
║  K-th smallest in [L,R]:                                        ║
║                                                                  ║
║  count_in_range(value, L, R) = version[R+1].count[value]       ║
║                               - version[L].count[value]         ║
║                                                                  ║
║  Walk from root: at each node, compute left_count.              ║
║  If left_count ≥ k → answer is in left half of value range     ║
║  Else → answer is in right half, k -= left_count               ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 5. K-th Smallest Implementation

```cpp
struct KthSmallest {
    struct Node {
        int cnt;        // count of elements in this value range
        int left, right;
    };
    
    vector<Node> tree;
    vector<int> roots;
    int n, maxVal;
    
    KthSmallest() { tree.push_back({0, 0, 0}); }
    
    int newNode(int cnt = 0, int left = 0, int right = 0) {
        tree.push_back({cnt, left, right});
        return tree.size() - 1;
    }
    
    // Insert value val into persistent tree rooted at prev
    int insert(int prev, int lo, int hi, int val) {
        int cur = newNode(tree[prev].cnt + 1, tree[prev].left, tree[prev].right);
        if (lo == hi) return cur;
        
        int mid = (lo + hi) / 2;
        if (val <= mid)
            tree[cur].left = insert(tree[prev].left, lo, mid, val);
        else
            tree[cur].right = insert(tree[prev].right, mid + 1, hi, val);
        
        return cur;
    }
    
    // Build: create version for each prefix of the array
    void build(vector<int>& arr, int maxV) {
        n = arr.size();
        maxVal = maxV;
        roots.push_back(0);  // version 0: empty tree
        
        for (int i = 0; i < n; i++) {
            int newRoot = insert(roots.back(), 0, maxVal, arr[i]);
            roots.push_back(newRoot);
        }
    }
    
    // Query: k-th smallest in arr[l..r] (0-indexed, 1-indexed k)
    int query(int l, int r, int k) {
        int lo = 0, hi = maxVal;
        int nodeL = roots[l];      // version before l
        int nodeR = roots[r + 1];  // version including r
        
        while (lo < hi) {
            int mid = (lo + hi) / 2;
            // Count of elements ≤ mid in range [l,r]
            int leftCount = tree[tree[nodeR].left].cnt - 
                           tree[tree[nodeL].left].cnt;
            
            if (leftCount >= k) {
                nodeR = tree[nodeR].left;
                nodeL = tree[nodeL].left;
                hi = mid;
            } else {
                nodeR = tree[nodeR].right;
                nodeL = tree[nodeL].right;
                k -= leftCount;
                lo = mid + 1;
            }
        }
        
        return lo;  // the k-th smallest value
    }
};
```

---

## 6. Walkthrough: K-th Smallest

```
Array: [5, 1, 3, 2, 4], maxVal = 5
Coordinate compress if needed: values are 1..5

Build persistent trees on value range [1, 5]:

Version 0: empty
       [0,0,0,0,0]

Version 1: insert arr[0]=5
       [0,0,0,0,1]  (count at value 5 = 1)

Version 2: insert arr[1]=1
       [1,0,0,0,1]  (count at value 1 = 1)

Version 3: insert arr[2]=3
       [1,0,1,0,1]  (count at value 3 = 1)

Version 4: insert arr[3]=2
       [1,1,1,0,1]  (count at value 2 = 1)

Version 5: insert arr[4]=4
       [1,1,1,1,1]

Query: 2nd smallest in arr[1..3] = subarray [1, 3, 2]
  Use versions: nodeR = roots[4], nodeL = roots[1]
  Counts in [1,3]: version[4] - version[1]
    = [1,1,1,0,1] - [0,0,0,0,1] = [1,1,1,0,0]
    (values 1,2,3 each appear once; values 4,5 don't appear)

  Walk down tree on value range [1,5]:
    Root: total in [1,5] = 3, left [1,3] has count = 3, right [4,5] has 0
    
    Left child [1,3]: leftCount (values [1,2]) = 2
    k=2: leftCount=2 ≥ k=2 → go left, hi=2
    
    Left child [1,2]: leftCount (value 1) = 1  
    k=2: leftCount=1 < k=2 → go right, k=2-1=1, lo=2
    
    Now lo=hi=2 → answer = 2 ✓
    
  Subarray [1,3,2] sorted = [1,2,3], 2nd smallest = 2 ✓
```

---

## 7. Space Complexity

```
╔══════════════════════════════════════════════════════════════════╗
║  SPACE ANALYSIS:                                                 ║
║                                                                  ║
║  Initial tree: O(N) nodes (or O(maxVal) for value-based)       ║
║  Each update: O(log N) new nodes                                ║
║  M updates total: O(N + M log N) nodes                          ║
║                                                                  ║
║  For K-th smallest: N insertions on range [0, maxVal]:          ║
║  Space = O(maxVal + N log maxVal)                               ║
║  With coordinate compression: O(N log N)                        ║
║                                                                  ║
║  IMPORTANT: Pre-allocate node pool! Dynamic allocation is slow. ║
║  Typical: vector<Node> tree; tree.reserve(N * 40);              ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 8. Complexity

| Operation | Time | Space per operation |
|-----------|------|-------------------|
| Build | O(N) | O(N) |
| Point update (new version) | O(log N) | O(log N) new nodes |
| Range query (any version) | O(log N) | — |
| K-th smallest | O(log N) | — |
| Total space (M operations) | — | O(N + M log N) |

---

## 9. Common Mistakes

1. **Not pre-allocating enough space** — Each update creates log(N) nodes. With N updates, need ~N×20 to N×40 nodes reserved.

2. **Using pointers instead of indices** — Node* causes memory allocation overhead. Use `vector<Node>` with integer indices.

3. **Confusing version indices** — For prefix versions, `roots[i]` represents the tree after processing the first `i` elements (versions are 0-indexed).

4. **Forgetting coordinate compression** — If values are up to 10⁹, compress to [0, N-1] first.

---

## 10. Decision Guide

```
╔══════════════════════════════════════════════════════════════════╗
║  WHEN TO USE PERSISTENT SEGMENT TREE:                           ║
║                                                                  ║
║  ✓ "K-th smallest in range [L,R]" — the classic application   ║
║  ✓ Version history (query any past state)                       ║
║  ✓ Online queries that need prefix-based differences            ║
║  ✓ Counting elements in value range within index range         ║
║                                                                  ║
║  ALTERNATIVES:                                                   ║
║  - Merge sort tree: O(log²N) per query, simpler code           ║
║  - Offline: Mo's algorithm (if queries are offline)             ║
║  - Wavelet tree: same complexity, different trade-offs          ║
║                                                                  ║
║  ✗ If you don't need version history → use normal seg tree     ║
║  ✗ If queries are offline → Mo's might be simpler              ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Related Problems
- [SPOJ MKTHNUM](https://www.spoj.com/problems/MKTHNUM/) — K-th smallest in range (classic!)
- [CF 813D — Team Training](https://codeforces.com/contest/813/problem/D) — Persistent seg tree
- [CSES — Range k-th Smallest](https://cses.fi/problemset/) — Direct application
- [POJ 2104 — K-th Number](http://poj.org/problem?id=2104) — Classic persistent seg tree

## Related Files
- [Segment Tree Lazy](Segment_Tree_Lazy_Propagation.md) — Non-persistent version
- [Treap/RBST](Treap_RBST.md) — Another persistent-friendly structure

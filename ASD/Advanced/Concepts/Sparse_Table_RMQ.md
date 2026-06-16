# Sparse Table & Range Minimum Query (RMQ)

> **When to use:** Static array (no updates), answer **range min/max/GCD** queries in O(1) after O(N log N) preprocessing. Faster than segment tree for static data!

---

## 1. The Problem It Solves

Given a **static** array (no modifications), answer thousands of queries:
- "What's the minimum in range [L, R]?"

| Approach | Preprocessing | Query | Updates? |
|----------|--------------|-------|----------|
| Naive (loop L..R) | O(1) | O(N) | ✓ |
| Prefix min | O(N) | — | Only works for [0,R], not arbitrary [L,R] |
| Segment Tree | O(N) | O(log N) | ✓ |
| **Sparse Table** | **O(N log N)** | **O(1)** | **✗ (static only)** |

```
╔══════════════════════════════════════════════════════════════════╗
║  KEY TRADE-OFF:                                                  ║
║  Sparse Table gives O(1) queries but CANNOT handle updates.    ║
║  If array changes → use Segment Tree instead.                   ║
║  If array is static → Sparse Table wins (constant-time query). ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 2. The Core Idea — Overlap-Friendly Functions

### What makes O(1) queries possible?

For **min/max/GCD** (idempotent operations): `min(a, a) = a`. Applying the operation twice to the same element doesn't change the result.

So we can **overlap** two precomputed ranges and take their combined answer:

```
Array: [3, 1, 4, 1, 5, 9, 2, 6]

Query: min(arr[2..6]) = ?

Instead of scanning 2,3,4,5,6 we use two precomputed blocks that COVER [2,6]:
  Block 1: min(arr[2..5]) = 1  (precomputed)
  Block 2: min(arr[3..6]) = 1  (precomputed)
  
  Answer = min(Block1, Block2) = min(1, 1) = 1 ✓

Blocks OVERLAP at indices 3,4,5 — but for min, that's fine!
(For sum, overlapping would double-count. Sum needs disjoint blocks.)
```

---

## 3. Precomputation — The Sparse Table

Build a table where `sparse[k][i]` = answer for range starting at index `i` with length `2^k`.

```
╔══════════════════════════════════════════════════════════════════╗
║  sparse[k][i] = min(arr[i], arr[i+1], ..., arr[i + 2^k - 1])  ║
║                                                                  ║
║  That is: the min of 2^k consecutive elements starting at i.   ║
║                                                                  ║
║  k=0: blocks of size 1  → sparse[0][i] = arr[i]               ║
║  k=1: blocks of size 2  → sparse[1][i] = min(arr[i], arr[i+1])║
║  k=2: blocks of size 4  → sparse[2][i] = min of arr[i..i+3]   ║
║  k=3: blocks of size 8  → ...                                  ║
╚══════════════════════════════════════════════════════════════════╝
```

### Building with DP:

A block of size `2^k` = two blocks of size `2^(k-1)`:

```
sparse[k][i] = min(sparse[k-1][i], sparse[k-1][i + 2^(k-1)])

    ┌──── 2^k elements ────┐
    │  first half  │ second half │
    sparse[k-1][i]  sparse[k-1][i + 2^(k-1)]
```

### Visual for arr = [3, 1, 4, 1, 5, 9, 2, 6]:

```
k=0 (size 1): [3] [1] [4] [1] [5] [9] [2] [6]
               3   1   4   1   5   9   2   6

k=1 (size 2): [3,1] [1,4] [4,1] [1,5] [5,9] [9,2] [2,6]
                1     1     1     1     5     2     2

k=2 (size 4): [3,1,4,1] [1,4,1,5] [4,1,5,9] [1,5,9,2] [5,9,2,6]
                 1         1         1         1         2

k=3 (size 8): [3,1,4,1,5,9,2,6]
                 1
```

---

## 4. Answering Queries in O(1)

For query `min(arr[L..R])`:
1. Find largest `k` where `2^k ≤ R - L + 1` (length of range)
2. Answer = `min(sparse[k][L], sparse[k][R - 2^k + 1])`

These two blocks of size `2^k` together cover [L, R] completely (with possible overlap in the middle, which is fine for min/max/GCD).

```
Query: min(arr[1..6])
Range length = 6
Largest k where 2^k ≤ 6: k=2 (2^2 = 4)

Block 1: sparse[2][1] = min(arr[1..4]) = 1
Block 2: sparse[2][6 - 4 + 1] = sparse[2][3] = min(arr[3..6]) = 1

Answer = min(1, 1) = 1 ✓

Visualization:
Index:   0  1  2  3  4  5  6  7
Array:   3  1  4  1  5  9  2  6
         
Block1:     [1  4  1  5]           ← sparse[2][1]
Block2:           [1  5  9  2]     ← sparse[2][3]
                   ↑overlap↑
Together:   [1  4  1  5  9  2]     ← covers [1..6] ✓
```

---

## 5. Complete Implementation

```cpp
struct SparseTable {
    vector<vector<int>> sparse;
    vector<int> logTable;  // precomputed floor(log2(i))
    int n;
    
    SparseTable(vector<int>& arr) {
        n = arr.size();
        int LOG = __lg(n) + 1;  // max power of 2 needed
        
        sparse.assign(LOG, vector<int>(n));
        
        // Precompute log values for O(1) lookup
        logTable.assign(n + 1, 0);
        for (int i = 2; i <= n; i++)
            logTable[i] = logTable[i / 2] + 1;
        
        // Base case: blocks of size 1
        for (int i = 0; i < n; i++)
            sparse[0][i] = arr[i];
        
        // Fill table: combine two halves
        for (int k = 1; k < LOG; k++)
            for (int i = 0; i + (1 << k) - 1 < n; i++)
                sparse[k][i] = min(sparse[k-1][i], 
                                   sparse[k-1][i + (1 << (k-1))]);
    }
    
    // O(1) range minimum query
    int query(int L, int R) {
        int k = logTable[R - L + 1];
        return min(sparse[k][L], sparse[k][R - (1 << k) + 1]);
    }
};
```

---

## 6. Why It Doesn't Work For Sum

```
╔══════════════════════════════════════════════════════════════════╗
║  IMPORTANT: Sparse Table gives O(1) only for IDEMPOTENT ops:   ║
║                                                                  ║
║  ✓ min(a, a) = a    → overlapping is safe                      ║
║  ✓ max(a, a) = a    → overlapping is safe                      ║
║  ✓ gcd(a, a) = a    → overlapping is safe                      ║
║  ✓ bitwise OR/AND   → overlapping is safe                      ║
║                                                                  ║
║  ✗ sum(a, a) = 2a ≠ a  → overlapping DOUBLE-COUNTS!           ║
║                                                                  ║
║  For SUM: you need disjoint coverage → Segment Tree O(log N)   ║
║  Or use Sparse Table with "disjoint sparse table" (complex).   ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 7. Sparse Table for GCD

Same structure, just replace `min` with `__gcd`:

```cpp
// Build
sparse[k][i] = __gcd(sparse[k-1][i], sparse[k-1][i + (1 << (k-1))]);

// Query (same O(1) logic — GCD is idempotent)
int query(int L, int R) {
    int k = logTable[R - L + 1];
    return __gcd(sparse[k][L], sparse[k][R - (1 << k) + 1]);
}
```

---

## 8. Comparison with Alternatives

| | Sparse Table | Segment Tree | Sqrt Decomp |
|---|---|---|---|
| Build | O(N log N) | O(N) | O(N) |
| Query | **O(1)** | O(log N) | O(√N) |
| Update | **Impossible** | O(log N) | O(√N) |
| Memory | O(N log N) | O(4N) | O(√N + N) |
| Best for | Static min/max/GCD | Dynamic ranges | Offline queries |

---

## 9. LCA with Sparse Table (Euler Tour + RMQ)

A powerful application: **Lowest Common Ancestor in O(1)** per query!

Idea: Flatten tree with Euler Tour → LCA(u,v) = node with minimum depth between first occurrences of u and v in the tour.

```
Tree:       1
          / | \
         2  3  4
        / \
       5   6

Euler Tour: [1, 2, 5, 2, 6, 2, 1, 3, 1, 4, 1]
Depths:     [0, 1, 2, 1, 2, 1, 0, 1, 0, 1, 0]

LCA(5, 6)?
  First occurrence of 5: index 2
  First occurrence of 6: index 4
  RMQ on depths[2..4] = min(2, 1, 2) = 1 at index 3 → node 2
  LCA(5, 6) = 2 ✓

LCA(5, 3)?
  First occ of 5: index 2, first occ of 3: index 7
  RMQ on depths[2..7] = min(2,1,2,1,0,1) = 0 at index 6 → node 1
  LCA(5, 3) = 1 ✓
```

---

## 10. Complexity Summary

| | Time | Space |
|---|---|---|
| Build | O(N log N) | O(N log N) |
| Query (min/max/GCD) | O(1) | — |
| Query (sum) | Not possible with overlap trick | — |

---

## Related Problems
- [SPOJ RMQSQ](https://www.spoj.com/problems/RMQSQ/) — Pure RMQ
- [CF 514D — R2D2 and Droid Army](https://codeforces.com/contest/514/problem/D) — Sparse table + binary search
- [LCA queries](https://cses.fi/problemset/task/1688) — Euler Tour + Sparse Table

## Related Files
- [Segment Trees (Concepts)](../../Concepts/Segment_Trees.md) — For dynamic data
- [Euler Tour Technique](Euler_Tour_Technique.md) — Flatten tree for RMQ-based LCA

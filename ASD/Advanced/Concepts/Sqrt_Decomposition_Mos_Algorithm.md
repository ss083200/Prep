# Sqrt Decomposition & Mo's Algorithm

> **When to use:** Sqrt Decomposition for range queries with O(√N) per query/update. Mo's Algorithm for answering **offline** range queries in O((N+Q)√N) — brilliant for problems where segment trees are hard to apply.

---

## 1. Sqrt Decomposition — The Idea

Divide array into blocks of size √N. Precompute answers for each block. For a query, handle:
- **Partial blocks** at the edges → iterate elements (at most 2√N)
- **Full blocks** in the middle → use precomputed value

```
Array (N=16, block_size=4):
┌──────────┬──────────┬──────────┬──────────┐
│ Block 0  │ Block 1  │ Block 2  │ Block 3  │
│ [0,1,2,3]│ [4,5,6,7]│[8,9,10,11]│[12,13,14,15]│
└──────────┴──────────┴──────────┴──────────┘
  sum=6       sum=22      sum=38      sum=54

Query: sum(3, 13)
  ┌─┐┌──────────┬──────────┐┌──┐
  │3││ Block 1  │ Block 2  ││12,13│
  └─┘└──────────┴──────────┘└──┘
  
  = arr[3] + block_sum[1] + block_sum[2] + arr[12] + arr[13]
  = 3      + 22           + 38           + 12      + 13
  = 88

  Touched: 2 partial elements + 2 full blocks = O(√N) work
```

---

## 2. Sqrt Decomposition — Implementation

```cpp
struct SqrtDecomp {
    vector<int> arr;
    vector<long long> blockSum;
    int n, blockSize;
    
    SqrtDecomp(vector<int>& a) {
        arr = a;
        n = a.size();
        blockSize = (int)sqrt(n) + 1;
        blockSum.assign(blockSize, 0);
        
        for (int i = 0; i < n; i++)
            blockSum[i / blockSize] += arr[i];
    }
    
    // Point update: O(1)
    void update(int idx, int val) {
        blockSum[idx / blockSize] += val - arr[idx];
        arr[idx] = val;
    }
    
    // Range sum query: O(√N)
    long long query(int l, int r) {
        long long sum = 0;
        int bl = l / blockSize, br = r / blockSize;
        
        if (bl == br) {
            // Same block — just iterate
            for (int i = l; i <= r; i++) sum += arr[i];
        } else {
            // Left partial block
            for (int i = l; i < (bl + 1) * blockSize; i++) sum += arr[i];
            // Full blocks in middle
            for (int b = bl + 1; b < br; b++) sum += blockSum[b];
            // Right partial block
            for (int i = br * blockSize; i <= r; i++) sum += arr[i];
        }
        return sum;
    }
};
```

---

## 3. Mo's Algorithm — The Motivation

Some problems are HARD to solve with segment trees:
- "Count distinct elements in [L, R]"
- "Count elements with frequency > K in [L, R]"
- "Sum of squares of frequencies in [L, R]"

Mo's Algorithm: Process queries **offline** in a special order. Maintain a "current window" [curL, curR] and expand/shrink it one element at a time.

```
╔══════════════════════════════════════════════════════════════════╗
║  MO'S INSIGHT:                                                   ║
║                                                                  ║
║  If we process queries in RANDOM order, each query could move   ║
║  our window by O(N) → total O(NQ) which is terrible.           ║
║                                                                  ║
║  But if we sort queries cleverly (by block of L, then by R),    ║
║  the total movement of both pointers is only O((N+Q)√N).        ║
║                                                                  ║
║  That's because:                                                 ║
║  - R moves at most O(N) within each block (sorted by R)        ║
║  - There are √N blocks → R moves O(N√N) total                  ║
║  - L moves at most √N between queries in same block            ║
║  - Q queries → L moves O(Q√N) total                            ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 4. Mo's Algorithm — Visual Walkthrough

```
Array: [1, 2, 1, 3, 1, 2, 1]   (N=7, block_size = √7 ≈ 2)

Queries: (L=1,R=5), (L=0,R=3), (L=2,R=6), (L=0,R=6), (L=3,R=5)
         Q0           Q1          Q2          Q3          Q4

STEP 1: Assign each query a block = L / block_size
  Q0: L=1, block=0    Q1: L=0, block=0    Q2: L=2, block=1
  Q3: L=0, block=0    Q4: L=3, block=1

STEP 2: Sort by (block, R):
  Block 0: Q1(L=0,R=3), Q0(L=1,R=5), Q3(L=0,R=6)  ← sorted by R
  Block 1: Q4(L=3,R=5), Q2(L=2,R=6)                 ← sorted by R

Processing order: Q1, Q0, Q3, Q4, Q2

STEP 3: Process (counting distinct elements):

Start: curL=0, curR=-1, answer=0, count={}

Process Q1 (L=0, R=3):
  Expand R to 3: add arr[0]=1, arr[1]=2, arr[2]=1, arr[3]=3
  count = {1:2, 2:1, 3:1}, distinct = 3
  Answer[Q1] = 3

Process Q0 (L=1, R=5):
  Shrink L to 1: remove arr[0]=1 → count={1:1, 2:1, 3:1}, distinct=3
  Expand R to 5: add arr[4]=1, arr[5]=2 → count={1:2, 2:2, 3:1}, distinct=3
  Answer[Q0] = 3

Process Q3 (L=0, R=6):
  Expand L to 0: add arr[0]=1 → count={1:3, 2:2, 3:1}, distinct=3
  Expand R to 6: add arr[6]=1 → count={1:4, 2:2, 3:1}, distinct=3
  Answer[Q3] = 3

Process Q4 (L=3, R=5):
  Shrink L to 3: remove arr[0]=1,arr[1]=2,arr[2]=1 → count={1:2, 2:1, 3:1}
  Shrink R to 5: remove arr[6]=1 → count={1:1, 2:1, 3:1}, distinct=3
  Answer[Q4] = 3

Process Q2 (L=2, R=6):
  Expand L to 2: remove arr[2] ... (adjust)
  ...
```

---

## 5. Mo's Algorithm — Complete Implementation

### Problem: Count distinct elements in range [L, R]

```cpp
#include <bits/stdc++.h>
using namespace std;

int blockSize;

struct Query {
    int l, r, idx;
};

// Mo's ordering: sort by block of L, then by R
// Optimization: alternate R direction for even/odd blocks
bool cmp(const Query& a, const Query& b) {
    int blockA = a.l / blockSize;
    int blockB = b.l / blockSize;
    if (blockA != blockB) return blockA < blockB;
    // Even block → R ascending, Odd block → R descending (optimization)
    return (blockA & 1) ? (a.r > b.r) : (a.r < b.r);
}

int main() {
    int n, q;
    cin >> n >> q;
    
    vector<int> arr(n);
    for (int& x : arr) cin >> x;
    
    blockSize = max(1, (int)sqrt(n));
    
    vector<Query> queries(q);
    for (int i = 0; i < q; i++) {
        cin >> queries[i].l >> queries[i].r;
        queries[i].idx = i;
    }
    
    sort(queries.begin(), queries.end(), cmp);
    
    // ─── Mo's state ───────────────────────────────────────────
    vector<int> cnt(1000001, 0);  // frequency of each value
    int distinct = 0;
    vector<int> answers(q);
    
    // Add element to current window
    auto add = [&](int idx) {
        if (cnt[arr[idx]] == 0) distinct++;
        cnt[arr[idx]]++;
    };
    
    // Remove element from current window
    auto remove = [&](int idx) {
        cnt[arr[idx]]--;
        if (cnt[arr[idx]] == 0) distinct--;
    };
    
    // ─── Process queries in Mo's order ────────────────────────
    int curL = 0, curR = -1;
    
    for (auto& query : queries) {
        int l = query.l, r = query.r;
        
        // Expand/shrink window to [l, r]
        while (curR < r) add(++curR);
        while (curL > l) add(--curL);
        while (curR > r) remove(curR--);
        while (curL < l) remove(curL++);
        
        answers[query.idx] = distinct;
    }
    
    for (int i = 0; i < q; i++)
        cout << answers[i] << "\n";
    
    return 0;
}
```

---

## 6. Why the Sort Order Works — Complexity Proof

```
╔══════════════════════════════════════════════════════════════════╗
║  BLOCK_SIZE = √N                                                ║
║                                                                  ║
║  Movement of L:                                                  ║
║  - Within same block: L changes by at most √N per query        ║
║  - Between blocks: at most 2√N jump                            ║
║  - Total L movement: O(Q√N)                                    ║
║                                                                  ║
║  Movement of R:                                                  ║
║  - Within same block: R is sorted → moves O(N) per block       ║
║  - There are √N blocks                                          ║
║  - Total R movement: O(N√N)                                    ║
║                                                                  ║
║  TOTAL: O((N+Q)√N) ≈ O(N^1.5) for Q ≈ N                      ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 7. Mo's with Updates (Mo's Algorithm with Time)

Standard Mo's is offline and handles static arrays. What if array has point updates?

**Extension:** Sort by `(block_of_L, block_of_R, time)` using block size ≈ N^(2/3).

```cpp
// Each "operation" is either a query or an update
// For queries: we track L, R, timestamp
// For updates: we track position, old_value, new_value

int blockSize = max(1, (int)cbrt((double)n * max(1, q)));

struct Query {
    int l, r, t, idx;  // t = number of updates before this query
};

bool cmp(const Query& a, const Query& b) {
    int ba = a.l / blockSize, bb = b.l / blockSize;
    if (ba != bb) return ba < bb;
    int ra = a.r / blockSize, rb = b.r / blockSize;
    if (ra != rb) return ra < rb;
    return a.t < b.t;
}
```

Complexity: O(N^(5/3)) — worse than basic Mo's but handles updates.

---

## 8. Typical Problems Solved by Mo's

| Problem | add() | remove() |
|---------|-------|----------|
| Count distinct in [L,R] | if(++cnt[x]==1) ans++ | if(--cnt[x]==0) ans-- |
| Sum of squares of freq | ans -= f²; f++; ans += f² | ans -= f²; f--; ans += f² |
| Count freq > K | if(++cnt[x]==K+1) ans++ | if(--cnt[x]==K) ans-- |
| Mode (most frequent) | cnt[x]++; max_freq = max(...) | cnt[x]--; (tricky to decrease) |
| XOR of distinct elements | if(++cnt[x]==1) ans^=x | if(--cnt[x]==0) ans^=x |

---

## 9. Implementation Tips & Optimizations

### Block size:
```cpp
// Standard: √N
int blockSize = max(1, (int)sqrt(n));

// Optimal (proven): N / √(2Q/3)
// But √N works well enough in practice
```

### Alternating R direction (Hilbert curve approximation):
```cpp
bool cmp(const Query& a, const Query& b) {
    int ba = a.l / blockSize, bb = b.l / blockSize;
    if (ba != bb) return ba < bb;
    return (ba & 1) ? (a.r > b.r) : (a.r < b.r);  // ← THIS
}
// Reduces constant factor by ~2x in practice
```

### The order of while loops matters:
```cpp
// CORRECT order (always expand before shrinking):
while (curR < r) add(++curR);    // expand R
while (curL > l) add(--curL);    // expand L
while (curR > r) remove(curR--); // shrink R
while (curL < l) remove(curL++); // shrink L

// This ensures window is never invalid (curL > curR)
```

---

## 10. Decision Guide

```
╔══════════════════════════════════════════════════════════════════╗
║  When to use WHAT:                                               ║
║                                                                  ║
║  Range queries on STATIC array:                                  ║
║    → Sparse Table O(1) if operation is idempotent               ║
║    → Prefix sums O(1) if operation is sum                       ║
║    → Mo's Algorithm if complex query (distinct, frequency...)   ║
║                                                                  ║
║  Range queries with POINT UPDATES:                              ║
║    → Segment Tree (standard choice)                             ║
║    → Sqrt Decomposition (simpler to code for some problems)    ║
║    → BIT/Fenwick Tree (if operation is reversible)             ║
║                                                                  ║
║  Range queries with RANGE UPDATES:                              ║
║    → Lazy Segment Tree                                          ║
║                                                                  ║
║  OFFLINE queries, hard to merge with segment tree:              ║
║    → Mo's Algorithm (the silver bullet)                         ║
║                                                                  ║
║  Constraints guideline (N, Q ≤ 10^5):                          ║
║    Mo's: (N+Q)√N ≈ 10^5 * 316 ≈ 3×10^7 → fits in 2-3s       ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 11. Common Mistakes

1. **Not sorting queries before processing** — Mo's REQUIRES offline sorted processing.

2. **Wrong while-loop order** — Always expand before shrinking to avoid invalid states.

3. **Forgetting to store original query index** — You process queries in Mo's order but output in original order.

4. **Block size of 0** — Always `max(1, (int)sqrt(n))`.

5. **Using Mo's when online is required** — Mo's is strictly offline (must see all queries first).

---

## 12. Complexity Summary

| Algorithm | Preprocess | Per Query | Constraint |
|-----------|-----------|-----------|------------|
| Sqrt Decomposition | O(N) | O(√N) | Online, with updates |
| Mo's Algorithm | O(Q log Q) sort | Amortized O(√N) | Offline, no updates |
| Mo's with Updates | O(Q log Q) sort | Amortized O(N^(2/3)) | Offline, point updates |

---

## Related Problems
- [SPOJ DQUERY](https://www.spoj.com/problems/DQUERY/) — Count distinct in range (classic Mo's)
- [CF 86D — Powerful Array](https://codeforces.com/contest/86/problem/D) — Sum of count²×value
- [CF 617E — XOR and Favorite Number](https://codeforces.com/contest/617/problem/E) — Mo's with XOR
- [CSES — Distinct Values Queries](https://cses.fi/problemset/task/1734) — Classic application

## Related Files
- [Segment Trees (Concepts)](../../Concepts/Segment_Trees.md)
- [Sparse Table](Sparse_Table_RMQ.md)
- [Segment Tree Lazy Propagation](Segment_Tree_Lazy_Propagation.md)

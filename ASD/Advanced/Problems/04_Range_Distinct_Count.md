# Problem 4: Range Distinct Count (Mo's Algorithm)

## Problem Statement
Given an array `a[1..N]` and Q queries, each asking: "How many **distinct** values are in [l, r]?"

Same as Problem 3, but solved using **Mo's Algorithm** (offline, no BIT needed).

**Constraints:** N, Q ≤ 10⁵, 1 ≤ a[i] ≤ 10⁶

---

## Why Mo's Algorithm Here?
Mo's algorithm is perfect when:
- Queries are offline (can reorder them)
- You can efficiently ADD/REMOVE a single element from the current window
- No "good" online data structure exists for the query type

Adding/removing an element to track distinct count is O(1) with a frequency array!

---

## Approach

```
╔══════════════════════════════════════════════════════════════════╗
║  MO'S ALGORITHM:                                                ║
║                                                                  ║
║  1. Set block size B = √N                                      ║
║  2. Sort queries by (l/B, r) — group by block of l, tiebreak r ║
║  3. Maintain a sliding window [curL, curR] and answer count    ║
║  4. For each query [ql, qr]:                                    ║
║     - Expand/shrink window one step at a time                  ║
║     - ADD element: freq[a[i]]++; if freq becomes 1 → distinct++║
║     - REMOVE element: freq[a[i]]--; if freq becomes 0 → distinct--║
║                                                                  ║
║  Total operations: O((N+Q)√N)                                  ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Visualization

```
Array: [1, 2, 1, 3, 2, 1], Block size B = √6 ≈ 2

Queries sorted by (l/B, r):
  [1,3] → block 0, r=3
  [1,5] → block 0, r=5
  [2,6] → block 1, r=6
  [3,5] → block 1, r=5   (sorted: r=5 before r=6? depends on l/B)

Processing query [1,3]:
  Start: curL=1, curR=0, distinct=0
  Add a[1]=1: freq[1]=1, distinct=1
  Add a[2]=2: freq[2]=1, distinct=2
  Add a[3]=1: freq[1]=2, distinct still 2
  Answer: 2

Processing query [1,5] (expand right):
  Add a[4]=3: freq[3]=1, distinct=3
  Add a[5]=2: freq[2]=2, distinct still 3
  Answer: 3

Processing query [2,6] (move left, expand right):
  Remove a[1]=1: freq[1]=1, distinct still 3
  Add a[6]=1: freq[1]=2, distinct still 3
  Answer: 3

Processing query [3,5]:
  Remove a[2]=2: freq[2]=1, distinct still 3
  Remove a[6]=1: freq[1]=1, distinct still 3
  curR shrinks from 6 to 5
  Answer: 3  (values in [3,5]: 1,3,2 → 3 distinct ✓)
```

---

## Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int n, q;
    cin >> n >> q;
    
    vector<int> a(n + 1);
    for (int i = 1; i <= n; i++) cin >> a[i];
    
    int block = max(1, (int)sqrt(n));
    
    // Store queries with their original index
    vector<array<int, 3>> queries(q);
    for (int i = 0; i < q; i++) {
        cin >> queries[i][0] >> queries[i][1];  // l, r
        queries[i][2] = i;  // original index
    }
    
    // Sort by Mo's ordering
    sort(queries.begin(), queries.end(), [&](auto& a, auto& b) {
        int blockA = a[0] / block, blockB = b[0] / block;
        if (blockA != blockB) return blockA < blockB;
        // Zigzag optimization: even blocks sort r ascending, odd descending
        return (blockA & 1) ? (a[1] > b[1]) : (a[1] < b[1]);
    });
    
    vector<int> freq(1000001, 0);
    vector<int> ans(q);
    int curL = 1, curR = 0, distinct = 0;
    
    auto add = [&](int idx) {
        freq[a[idx]]++;
        if (freq[a[idx]] == 1) distinct++;
    };
    
    auto remove = [&](int idx) {
        freq[a[idx]]--;
        if (freq[a[idx]] == 0) distinct--;
    };
    
    for (auto& query : queries) {
        int ql = query[0], qr = query[1], qi = query[2];
        
        // Expand/shrink to reach [ql, qr]
        while (curR < qr) add(++curR);
        while (curL > ql) add(--curL);
        while (curR > qr) remove(curR--);
        while (curL < ql) remove(curL++);
        
        ans[qi] = distinct;
    }
    
    for (int i = 0; i < q; i++)
        cout << ans[i] << "\n";
    
    return 0;
}
```

---

## Complexity
| Component | Time |
|-----------|------|
| Sort queries | O(Q log Q) |
| Right pointer moves | O(N√N) |
| Left pointer moves | O(N√N) |
| **Total** | **O((N+Q)√N)** |

Space: O(N + max_value) for frequency array

---

## Mo's vs Offline BIT (Problem 3)

```
╔══════════════════════════════════════════════════════════╗
║  Offline BIT: O((N+Q) log N) — faster!                 ║
║  Mo's: O((N+Q)√N) — slower but more flexible           ║
║                                                          ║
║  When to use Mo's over BIT:                             ║
║  • Query function is complex (mode, median, etc.)       ║
║  • Can't reduce to prefix sums / BIT operations        ║
║  • Add/remove is easy but no "combine" property exists ║
╚══════════════════════════════════════════════════════════╝
```

---

## Key Takeaways
- Mo's processes queries offline in O((N+Q)√N)
- The zigzag sort optimization (even/odd block) reduces constant factor ~2x
- Add/remove must be O(1) for overall O((N+Q)√N)
- Order of expansion matters: always expand before shrinking to avoid invalid states

## Related
- [Mo's Algorithm Concept](../Concepts/Sqrt_Decomposition_Mos_Algorithm.md)
- [Problem 5: Powerful Array](05_Powerful_Array.md)

# Problem 3: Distinct Values Queries (Offline)

## Problem Statement
Given an array `a[1..N]` and Q queries, each asking: "How many **distinct** values are in the range [l, r]?"

**Constraints:** N, Q ≤ 2×10⁵, 1 ≤ a[i] ≤ 10⁹

---

## Why This Problem?
Counting distinct values in a range isn't directly solvable with a standard segment tree (distinct count isn't decomposable). The classic approach is **offline processing**: sort queries by right endpoint, and use a BIT/segment tree to track "last occurrence" of each value.

---

## Approach

```
╔══════════════════════════════════════════════════════════════════╗
║  KEY INSIGHT:                                                    ║
║                                                                  ║
║  For each value, we only care about its RIGHTMOST occurrence   ║
║  within [l, r]. If a value appears at positions 2, 5, 8 and    ║
║  our range is [3, 10], only position 8 matters (it confirms    ║
║  the value exists in range).                                    ║
║                                                                  ║
║  ALGORITHM:                                                      ║
║  1. Sort queries by right endpoint r                            ║
║  2. Sweep from left to right (position 1 to N):                ║
║     - When we reach position i with value a[i]:                ║
║       • If a[i] appeared before (at position prev[a[i]]):      ║
║         Remove the mark at prev[a[i]] (set BIT[prev] -= 1)    ║
║       • Place a mark at position i (set BIT[i] += 1)          ║
║       • Update prev[a[i]] = i                                  ║
║     - Answer all queries with r == i:                          ║
║       distinct(l, r) = BIT.query(l, r) = sum of marks in [l,r]║
║                                                                  ║
║  Each position is marked 1 if it's the LAST occurrence of its ║
║  value so far. Query = count of 1s in [l, r].                  ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Visualization

```
Array: [1, 2, 1, 3, 2, 1]

Processing left to right:
i=1: a[1]=1, first occurrence → mark[1]=1
     BIT: [1, 0, 0, 0, 0, 0]

i=2: a[2]=2, first occurrence → mark[2]=1
     BIT: [1, 1, 0, 0, 0, 0]

i=3: a[3]=1, seen before at pos 1 → unmark[1], mark[3]
     BIT: [0, 1, 1, 0, 0, 0]

i=4: a[4]=3, first occurrence → mark[4]=1
     BIT: [0, 1, 1, 1, 0, 0]

i=5: a[5]=2, seen before at pos 2 → unmark[2], mark[5]
     BIT: [0, 0, 1, 1, 1, 0]

i=6: a[6]=1, seen before at pos 3 → unmark[3], mark[6]
     BIT: [0, 0, 0, 1, 1, 1]

Query [2, 5] (answered when i=5):
  At that moment: BIT: [0, 0, 1, 1, 1, 0]
  Sum(2,5) = 0+1+1+1 = 3
  Values in [2,5]: {2, 1, 3, 2} → distinct = {1,2,3} = 3 ✓

Query [1, 6] (answered when i=6):
  BIT: [0, 0, 0, 1, 1, 1]
  Sum(1,6) = 0+0+0+1+1+1 = 3
  Values: {1,2,1,3,2,1} → distinct = {1,2,3} = 3 ✓
```

---

## Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

struct BIT {
    int n;
    vector<int> tree;
    
    BIT(int n) : n(n), tree(n + 1, 0) {}
    
    void update(int i, int val) {
        for (; i <= n; i += i & (-i))
            tree[i] += val;
    }
    
    int query(int i) {
        int sum = 0;
        for (; i > 0; i -= i & (-i))
            sum += tree[i];
        return sum;
    }
    
    int query(int l, int r) {
        return query(r) - query(l - 1);
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int n, q;
    cin >> n >> q;
    
    vector<int> a(n + 1);
    for (int i = 1; i <= n; i++) cin >> a[i];
    
    // Read queries, sort by right endpoint
    vector<array<int, 3>> queries(q);  // {r, l, original_index}
    for (int i = 0; i < q; i++) {
        cin >> queries[i][1] >> queries[i][0];  // l, r
        queries[i][2] = i;
    }
    sort(queries.begin(), queries.end());  // sort by r (first element)
    
    // Track last occurrence of each value
    unordered_map<int, int> lastOccurrence;
    BIT bit(n);
    vector<int> ans(q);
    
    int qi = 0;  // query index
    for (int i = 1; i <= n && qi < q; i++) {
        // Update: move mark to current position
        if (lastOccurrence.count(a[i])) {
            bit.update(lastOccurrence[a[i]], -1);  // remove old mark
        }
        bit.update(i, +1);  // place new mark
        lastOccurrence[a[i]] = i;
        
        // Answer all queries with r == i
        while (qi < q && queries[qi][0] == i) {
            int l = queries[qi][1];
            int idx = queries[qi][2];
            ans[idx] = bit.query(l, i);
            qi++;
        }
    }
    
    for (int i = 0; i < q; i++)
        cout << ans[i] << "\n";
    
    return 0;
}
```

---

## Complexity
| Operation | Time | Space |
|-----------|------|-------|
| Sort queries | O(Q log Q) | O(Q) |
| Process all positions | O(N log N) | O(N) |
| Answer all queries | O(Q log N) | - |
| **Total** | **O((N+Q) log N)** | **O(N+Q)** |

---

## Key Takeaways
- Distinct count in ranges → offline: sort by right endpoint
- The trick: only the **last occurrence** of each value gets marked
- BIT sum in [l, r] = number of distinct values whose last occurrence falls in [l, r]
- For **online** version: use persistent segment tree (merge sort tree)

## Related
- [Persistent Segment Tree Concept](../Concepts/Persistent_Segment_Tree.md)
- [Problem 4: Mo's Algorithm for Distinct Count](04_Range_Distinct_Count.md)

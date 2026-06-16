# Problem 20: Building Bridges (Convex Hull Trick)

## Problem Statement
There are N pillars with heights h[1..N]. You want to build bridges connecting pillar 1 to pillar N, choosing a subset of intermediate pillars. The cost of a bridge between pillars i and j (i < j) is `(h[i] - h[j])² + w[j]` where w[j] is the weight cost at pillar j. Find the minimum total cost to reach pillar N from pillar 1.

**DP:** `dp[j] = min over i < j of (dp[i] + (h[i] - h[j])² + w[j])`

**Constraints:** N ≤ 10⁵, |h[i]| ≤ 10⁶

---

## Why CHT?
Expanding the quadratic: `dp[i] + h[i]² - 2·h[i]·h[j] + h[j]² + w[j]`
= `(-2·h[i])·h[j] + (dp[i] + h[i]²)` + constant depending on j.

This is a linear function in h[j] with slope m[i] = -2·h[i] and intercept b[i] = dp[i] + h[i]². CHT optimizes this from O(N²) to O(N log N).

---

## Approach

```
╔══════════════════════════════════════════════════════════════════╗
║  DECOMPOSE THE DP:                                              ║
║                                                                  ║
║  dp[j] = min(dp[i] + (h[i]-h[j])² + w[j])                    ║
║        = min(dp[i] + h[i]² - 2·h[i]·h[j]) + h[j]² + w[j]    ║
║        = min(m[i]·x[j] + b[i]) + h[j]² + w[j]               ║
║                                                                  ║
║  Where:                                                          ║
║    m[i] = -2·h[i]          (slope, depends only on i)          ║
║    b[i] = dp[i] + h[i]²   (intercept, depends only on i)      ║
║    x[j] = h[j]             (query point, depends only on j)    ║
║                                                                  ║
║  Use Li Chao tree (handles arbitrary slopes and query order)   ║
║  Or sort by slopes if possible for deque CHT                   ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Visualization

```
Pillars: h = [3, 1, 4, 1, 5], w = [0, 2, 1, 3, 1]

dp[1] = 0 (starting pillar)
Line for i=1: m=-6, b=0+9=9 → y = -6x + 9

dp[2] = (-6)(1) + 9 + 1 + 2 = -6+9+1+2 = 6
  Check: dp[1]+(3-1)²+w[2] = 0+4+2 = 6 ✓
Line for i=2: m=-2, b=6+1=7 → y = -2x + 7

dp[3] = min at x=h[3]=4:
  Line 1: -6(4)+9 = -15
  Line 2: -2(4)+7 = -1  ← min is -15
  dp[3] = -15 + 16 + 1 = 2
  Check: dp[1]+(3-4)²+1=0+1+1=2, dp[2]+(1-4)²+1=6+9+1=16
  Best from i=1: dp[3]=2 ✓
Line for i=3: m=-8, b=2+16=18 → y = -8x + 18

dp[4] = min at x=h[4]=1:
  Line 1: -6(1)+9 = 3
  Line 2: -2(1)+7 = 5
  Line 3: -8(1)+18 = 10
  Min = 3 (from line 1, i.e., jump from pillar 1)
  dp[4] = 3 + 1 + 3 = 7
  Check: dp[1]+(3-1)²+3=0+4+3=7 ✓
Line for i=4: m=-2, b=7+1=8 → y = -2x + 8

dp[5] = min at x=h[5]=5:
  Line 1: -6(5)+9 = -21
  Line 2: -2(5)+7 = -3
  Line 3: -8(5)+18 = -22 ← min!
  Line 4: -2(5)+8 = -2
  Min = -22 (from line 3, i.e., jump from pillar 3)
  dp[5] = -22 + 25 + 1 = 4
  Check: dp[3]+(4-5)²+1=2+1+1=4 ✓

Answer: dp[5] = 4
```

---

## Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

// Li Chao Tree for minimum query
struct LiChao {
    struct Line {
        long long m, b;
        Line() : m(0), b(LLONG_MAX / 2) {}
        Line(long long m, long long b) : m(m), b(b) {}
        long long eval(long long x) { return m * x + b; }
    };
    
    int lo, hi;
    vector<Line> tree;
    
    LiChao(int lo, int hi) : lo(lo), hi(hi), tree(4 * (hi - lo + 1)) {}
    
    void addLine(Line newLine, int node, int l, int r) {
        int mid = (l + r) / 2;
        bool leftBetter = newLine.eval(l) < tree[node].eval(l);
        bool midBetter = newLine.eval(mid) < tree[node].eval(mid);
        
        if (midBetter) swap(tree[node], newLine);
        if (l == r) return;
        
        if (leftBetter != midBetter)
            addLine(newLine, 2*node, l, mid);
        else
            addLine(newLine, 2*node+1, mid+1, r);
    }
    
    long long query(int x, int node, int l, int r) {
        long long res = tree[node].eval(x);
        if (l == r) return res;
        int mid = (l + r) / 2;
        if (x <= mid)
            return min(res, query(x, 2*node, l, mid));
        else
            return min(res, query(x, 2*node+1, mid+1, r));
    }
    
    void addLine(long long m, long long b) {
        addLine(Line(m, b), 1, lo, hi);
    }
    
    long long query(int x) {
        return query(x, 1, lo, hi);
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int n;
    cin >> n;
    
    vector<long long> h(n + 1), w(n + 1);
    for (int i = 1; i <= n; i++) cin >> h[i];
    for (int i = 1; i <= n; i++) cin >> w[i];
    
    // h values range: use offset if negative
    // h can be up to 10^6, so x range: [-10^6, 10^6]
    const int OFFSET = 1000001;
    const int RANGE = 2000002;
    
    LiChao lct(0, RANGE);
    
    vector<long long> dp(n + 1);
    dp[1] = 0;
    
    // Add line for i=1
    lct.addLine(-2 * h[1], dp[1] + h[1] * h[1]);
    
    for (int j = 2; j <= n; j++) {
        // Query at x = h[j] (shifted by OFFSET for non-negative indexing)
        long long best = lct.query(h[j] + OFFSET);
        dp[j] = best + h[j] * h[j] + w[j];
        
        // Add line for i=j
        lct.addLine(-2 * h[j], dp[j] + h[j] * h[j]);
    }
    
    cout << dp[n] << "\n";
    return 0;
}
```

**Note:** Since Li Chao tree uses coordinates as indices, shift negative h-values by OFFSET. Alternatively, use a dynamic Li Chao tree or the general CHT with binary search.

---

## Simpler Version with CHT (sorted slopes)

If heights are sorted, slopes `-2h[i]` are monotone → use deque CHT for O(N):

```cpp
// If h[] is sorted (increasing), slopes are decreasing → deque CHT works
struct CHT {
    struct Line { long long m, b; };
    deque<Line> hull;
    
    bool bad(Line a, Line b, Line c) {
        return (__int128)(c.b-a.b)*(a.m-b.m) <= (__int128)(b.b-a.b)*(a.m-c.m);
    }
    
    void add(long long m, long long b) {
        Line l = {m, b};
        while (hull.size() >= 2 && bad(hull[hull.size()-2], hull.back(), l))
            hull.pop_back();
        hull.push_back(l);
    }
    
    long long query(long long x) {
        while (hull.size() >= 2 && hull[0].m*x+hull[0].b >= hull[1].m*x+hull[1].b)
            hull.pop_front();
        return hull[0].m * x + hull[0].b;
    }
};
```

---

## Complexity
| Method | Time | Space |
|--------|------|-------|
| Li Chao Tree | O(N log M) | O(M) |
| CHT (sorted slopes) | O(N) | O(N) |
| Naive DP | O(N²) | O(N) |

---

## Key Takeaways
- Expand quadratic costs to expose the linear structure: (h[i]-h[j])² = h[i]² - 2h[i]h[j] + h[j]²
- Group terms by what depends on i vs j to identify slope, intercept, and query point
- Li Chao tree handles arbitrary slope/query order in O(log M) per operation
- If slopes are monotone AND queries are monotone → deque CHT gives O(1) amortized

## Related
- [Convex Hull Trick Concept](../Concepts/Convex_Hull_Trick_LiChao.md)
- [Problem 21: Partition Into K Segments](21_Partition_K_Segments.md)

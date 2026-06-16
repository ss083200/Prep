# Convex Hull Trick & Li Chao Tree

> **When to use:** Optimize DP recurrences of the form `dp[i] = min/max(a[j] × x[i] + b[j])` over all valid j. Reduces O(N²) DP to O(N log N) or even O(N).

---

## 1. The Problem Pattern

Many DP problems have this structure:
```
dp[i] = min over all j < i of { dp[j] + cost(j, i) }

where cost(j, i) can be written as:  m[j] × x[i] + b[j]
  m[j] = slope that depends only on j
  x[i] = value that depends only on i
  b[j] = intercept that depends only on j
```

This is evaluating a set of **linear functions** `y = m·x + b` and finding the minimum at a given x. That's exactly what the convex hull of these lines gives!

```
╔══════════════════════════════════════════════════════════════════╗
║  THE GEOMETRIC VIEW:                                            ║
║                                                                  ║
║  Each dp[j] + cost(j,i) = a line y = m[j]·x + b[j]           ║
║  For fixed x=x[i], find the line giving minimum y.             ║
║                                                                  ║
║  The minimum over all lines at each x traces the LOWER         ║
║  ENVELOPE (convex hull) of the set of lines!                   ║
║                                                                  ║
║  y ↑                                                            ║
║    |  ╲    ╱                                                    ║
║    |   ╲──╱   ← upper envelope (max)                           ║
║    |    ╲╱                                                      ║
║    |    ╱╲                                                      ║
║    |   ╱──╲   ← lower envelope (min)                           ║
║    |  ╱    ╲                                                    ║
║    └──────────→ x                                               ║
║                                                                  ║
║  Only lines on the lower envelope can ever be the minimum!     ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 2. Convex Hull Trick — When Slopes Are Monotone

If slopes are added in **decreasing order** (or queries are in increasing x order), we can use a simple stack/deque:

```
Lines added with slopes: 5, 3, 1, -2 (decreasing)

Lower envelope:
  y ↑
    |╲           line with slope 5
    | ╲  ╱       line with slope -2
    |  ╲╱
    |  /╲
    | / ╲╲       line with slope 3
    |/   ╲       line with slope 1
    └──────→ x

Convex hull = the lines that form the lower envelope.
When adding a new line: remove lines from the back if they're
no longer on the hull (the new line "dominates" them).
```

---

## 3. Convex Hull Trick Implementation (Monotone)

```cpp
struct Line {
    long long m, b;  // y = m*x + b
    long long eval(long long x) { return m * x + b; }
};

struct CHT {
    deque<Line> hull;
    
    // Check if line b is unnecessary (dominated by a and c)
    bool bad(Line a, Line b, Line c) {
        // Line b is bad if intersection(a,c) is to the left of intersection(a,b)
        // i.e., c becomes better before b does
        return (__int128)(c.b - a.b) * (a.m - b.m) <= 
               (__int128)(b.b - a.b) * (a.m - c.m);
    }
    
    // Add line (requires slopes in decreasing order for min-query)
    void addLine(long long m, long long b) {
        Line newLine = {m, b};
        while (hull.size() >= 2 && bad(hull[hull.size()-2], hull[hull.size()-1], newLine))
            hull.pop_back();
        hull.push_back(newLine);
    }
    
    // Query minimum at x (requires x values in increasing order)
    long long query(long long x) {
        while (hull.size() >= 2 && hull[0].eval(x) >= hull[1].eval(x))
            hull.pop_front();
        return hull[0].eval(x);
    }
};
```

**Time: O(1) amortized per add/query when monotone conditions are met.**

---

## 4. Convex Hull Trick — General (No Monotonicity)

When slopes aren't monotone or queries aren't sorted, use binary search on the hull:

```cpp
struct CHTGeneral {
    vector<Line> hull;
    
    bool bad(int i) {
        if (i == 0 || i == (int)hull.size() - 1) return false;
        Line a = hull[i-1], b = hull[i], c = hull[i+1];
        return (__int128)(c.b - a.b) * (a.m - b.m) <= 
               (__int128)(b.b - a.b) * (a.m - c.m);
    }
    
    // Add line (slopes must still be sorted — sort lines by slope first)
    void addLine(long long m, long long b) {
        hull.push_back({m, b});
        int sz = hull.size();
        while (sz >= 3 && bad(sz - 2)) {
            hull.erase(hull.begin() + sz - 2);
            sz--;
        }
    }
    
    // Query: binary search for optimal line at x
    long long query(long long x) {
        int lo = 0, hi = (int)hull.size() - 1;
        while (lo < hi) {
            int mid = (lo + hi) / 2;
            if (hull[mid].eval(x) > hull[mid+1].eval(x))
                lo = mid + 1;
            else
                hi = mid;
        }
        return hull[lo].eval(x);
    }
};
```

**Time: O(log N) per query.**

---

## 5. Li Chao Tree — The Elegant Alternative

A Li Chao tree is a segment tree where each node stores a line. It supports:
- Add line: O(log N)
- Query minimum at point x: O(log N)
- No monotonicity requirements!

```
╔══════════════════════════════════════════════════════════════════╗
║  LI CHAO TREE IDEA:                                            ║
║                                                                  ║
║  Each node covers a range of x-values [lo, hi].                ║
║  Each node stores the line that is "dominant" (gives minimum)   ║
║  at the MIDPOINT of its range.                                  ║
║                                                                  ║
║  When adding a new line:                                        ║
║  - Compare with existing line at midpoint                       ║
║  - Winner stays at this node                                    ║
║  - Loser might still win in one half → recurse into that half  ║
║                                                                  ║
║  Query: walk from root to leaf for x, taking min over all      ║
║  lines encountered on the path.                                 ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 6. Li Chao Tree Implementation

```cpp
struct LiChaoTree {
    struct Line {
        long long m, b;
        Line() : m(0), b(LLONG_MAX) {}  // "empty" line (always high)
        Line(long long m, long long b) : m(m), b(b) {}
        long long eval(long long x) { return m * x + b; }
    };
    
    int n;  // range of x values: [0, n-1]
    vector<Line> tree;
    
    LiChaoTree(int n) : n(n), tree(4 * n) {}
    
    // Add line to the tree (minimum query version)
    void addLine(Line newLine, int node, int lo, int hi) {
        int mid = (lo + hi) / 2;
        
        bool leftBetter = newLine.eval(lo) < tree[node].eval(lo);
        bool midBetter = newLine.eval(mid) < tree[node].eval(mid);
        
        if (midBetter) swap(tree[node], newLine);  // winner takes the node
        
        if (lo == hi) return;
        
        // The loser might win in one half
        if (leftBetter != midBetter)
            addLine(newLine, 2*node, lo, mid);      // loser might win on left
        else
            addLine(newLine, 2*node+1, mid+1, hi);  // loser might win on right
    }
    
    // Query minimum y at point x
    long long query(int x, int node, int lo, int hi) {
        long long res = tree[node].eval(x);
        if (lo == hi) return res;
        
        int mid = (lo + hi) / 2;
        if (x <= mid)
            return min(res, query(x, 2*node, lo, mid));
        else
            return min(res, query(x, 2*node+1, mid+1, hi));
    }
    
    // Public interface
    void addLine(long long m, long long b) {
        addLine(Line(m, b), 1, 0, n - 1);
    }
    
    long long query(int x) {
        return query(x, 1, 0, n - 1);
    }
};
```

---

## 7. Classic DP Example: Minimum Cost

```
Problem: dp[i] = min(dp[j] + (a[i] - a[j])²) for j < i
       = min(dp[j] + a[i]² - 2·a[i]·a[j] + a[j]²)
       = a[i]² + min(dp[j] + a[j]² - 2·a[j]·a[i])
                      ↑_____b[j]_____↑   ↑m[j]↑  ↑x[i]↑

This is: dp[i] = a[i]² + min over j of (m[j]·x[i] + b[j])
where:
  m[j] = -2·a[j]       (slope depends on j)
  b[j] = dp[j] + a[j]² (intercept depends on j)
  x[i] = a[i]          (query point depends on i)

→ Use Convex Hull Trick or Li Chao Tree!
```

```cpp
// Example: dp[i] = min(dp[j] + (a[i] - a[j])^2)
void solve(vector<int>& a) {
    int n = a.size();
    vector<long long> dp(n, 0);
    
    LiChaoTree lct(200001);  // range of x values
    // Add line for j=0: m=-2*a[0], b=dp[0]+a[0]^2
    lct.addLine(-2LL * a[0], dp[0] + (long long)a[0] * a[0]);
    
    for (int i = 1; i < n; i++) {
        // Query at x = a[i]
        dp[i] = (long long)a[i] * a[i] + lct.query(a[i]);
        // Add line for j=i
        lct.addLine(-2LL * a[i], dp[i] + (long long)a[i] * a[i]);
    }
}
```

---

## 8. Walkthrough

```
Array a = [1, 3, 5, 2], dp[0] = 0
dp[i] = min over j<i of (dp[j] + (a[i]-a[j])²)

Rewrite: dp[i] = a[i]² + min(-2·a[j]·a[i] + dp[j] + a[j]²)

Process i=0: dp[0]=0, add line m=-2, b=0+1=1 → y=-2x+1

Process i=1 (a[1]=3):
  Query at x=3: line y=-2(3)+1=-5
  dp[1] = 3² + (-5) = 9-5 = 4
  Verify: dp[0]+(3-1)²=0+4=4 ✓
  Add line m=-6, b=4+9=13 → y=-6x+13

Process i=2 (a[2]=5):
  Query at x=5: 
    Line 1: -2(5)+1=-9
    Line 2: -6(5)+13=-17
    Min = -17
  dp[2] = 25 + (-17) = 8
  Verify: min(dp[0]+(5-1)², dp[1]+(5-3)²) = min(16, 8) = 8 ✓
  Add line m=-10, b=8+25=33 → y=-10x+33

Process i=3 (a[3]=2):
  Query at x=2:
    Line 1: -2(2)+1=-3
    Line 2: -6(2)+13=1
    Line 3: -10(2)+33=13
    Min = -3
  dp[3] = 4 + (-3) = 1
  Verify: min(dp[0]+(2-1)², dp[1]+(2-3)², dp[2]+(2-5)²) 
        = min(1, 5, 17) = 1 ✓
```

---

## 9. Line Segments (Li Chao Extension)

Li Chao tree can also handle **line segments** (valid only in [xl, xr]):

```cpp
void addSegment(Line seg, int xl, int xr, int node, int lo, int hi) {
    if (xr < lo || hi < xl) return;  // segment doesn't cover this range
    if (xl <= lo && hi <= xr) {
        addLine(seg, node, lo, hi);  // fully covered → normal addLine
        return;
    }
    int mid = (lo + hi) / 2;
    addSegment(seg, xl, xr, 2*node, lo, mid);
    addSegment(seg, xl, xr, 2*node+1, mid+1, hi);
}
```

---

## 10. Complexity Comparison

| Method | Add Line | Query | Monotone Required? |
|--------|----------|-------|-------------------|
| CHT (deque, monotone) | O(1) amortized | O(1) amortized | Yes (slopes + queries) |
| CHT (sorted + binary search) | O(N) rebuild | O(log N) | Slopes sorted |
| **Li Chao Tree** | **O(log N)** | **O(log N)** | **No!** |

---

## 11. Common Mistakes

1. **Not identifying the CHT form** — The DP must decompose into `m[j]·x[i] + b[j]`. If it doesn't cleanly separate, CHT doesn't apply directly.

2. **Wrong sign for max vs min** — For maximum: maintain upper envelope (or negate all values and find minimum).

3. **Integer overflow** — Slopes × x values can overflow `long long`. Use `__int128` for intersection calculations.

4. **Li Chao range too small** — The x-range must cover all possible query values. If x can be negative, shift coordinates.

5. **Monotone CHT applied to non-monotone problem** — If slopes aren't sorted or queries aren't sorted, the deque approach gives wrong answers.

---

## 12. Decision Guide

```
╔══════════════════════════════════════════════════════════════════╗
║  WHEN TO USE CONVEX HULL TRICK:                                 ║
║                                                                  ║
║  DP recurrence: dp[i] = min/max(m[j]·x[i] + b[j]) + extra     ║
║                                                                  ║
║  Slopes decreasing + queries increasing → Deque CHT O(N)       ║
║  Slopes arbitrary + queries arbitrary → Li Chao Tree O(N log N)║
║                                                                  ║
║  COMMON DP PATTERNS:                                             ║
║  dp[i] = min(dp[j] + (a[i]-a[j])²)     ← CHT ✓              ║
║  dp[i] = min(dp[j] + b[j]·a[i])        ← CHT ✓              ║
║  dp[i] = min(dp[j] + c[j]·i + d[j])    ← CHT (x=i) ✓       ║
║                                                                  ║
║  If cost(j,i) doesn't decompose into m·x+b → try D&C DP      ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Related Problems
- [CF 319C — Kalila and Dimna](https://codeforces.com/contest/319/problem/C) — Classic CHT
- [CF 660F — Bear and Bowling 4](https://codeforces.com/contest/660/problem/F) — Li Chao tree
- [APIO 2014 — Sequence](https://oj.uz/problem/view/APIO14_sequence) — CHT optimization
- [CF 631E — Product Sum](https://codeforces.com/contest/631/problem/E) — CHT DP

## Related Files
- [Divide & Conquer DP](Divide_Conquer_DP_Optimization.md) — Alternative DP optimization
- [Knuth Optimization](Knuth_Optimization.md) — Another DP optimization
- [FFT/NTT](FFT_NTT.md) — Polynomial multiplication

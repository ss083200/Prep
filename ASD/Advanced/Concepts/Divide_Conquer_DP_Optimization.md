# Divide & Conquer DP Optimization

> **When to use:** Optimize DP recurrences of the form `dp[i][j] = min over k<j of (dp[i-1][k] + cost(k+1, j))` when the optimal split point `opt[i][j]` is monotone: `opt[i][j] ≤ opt[i][j+1]`. Reduces O(KN²) to O(KN log N).

---

## 1. The Problem Pattern

```
dp[i][j] = min over all k in [0, j-1] of { dp[i-1][k] + cost(k+1, j) }

i = "number of groups/partitions used so far" (1..K)
j = "we've placed elements 1..j" (1..N)
k = "last group ended at position k"

Naive: O(K × N × N) = O(KN²)

If opt[i][j] ≤ opt[i][j+1] for all j (monotonicity of optimal split):
→ D&C DP optimization: O(KN log N)
```

---

## 2. Why Does Monotonicity Help?

```
╔══════════════════════════════════════════════════════════════════╗
║  MONOTONICITY of opt[i][j]:                                     ║
║                                                                  ║
║  opt[i][j] = the k that minimizes dp[i-1][k] + cost(k+1,j)    ║
║                                                                  ║
║  If opt[i][j] ≤ opt[i][j+1], then:                            ║
║  "As j increases, the optimal split point never moves left"     ║
║                                                                  ║
║  Example: opt values for row i:                                  ║
║    j:    1  2  3  4  5  6  7  8                                ║
║    opt:  0  0  1  1  2  3  3  5                                 ║
║                     ↑ non-decreasing!                           ║
║                                                                  ║
║  KEY INSIGHT: If we know opt[i][j_mid], then:                   ║
║  - For j < j_mid: opt[i][j] ≤ opt[i][j_mid]                   ║
║  - For j > j_mid: opt[i][j] ≥ opt[i][j_mid]                   ║
║  → Divide and conquer on j!                                     ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 3. The Algorithm Visualized

```
Computing dp[i][1..N]:

Step 1: Solve for j_mid = N/2
        Search k in [0, N/2-1] to find opt[i][N/2]
        This takes O(N) time
        
        ┌─────────────────────────────────────┐
        │ j: 1 2 3 4 [5] 6 7 8 9 10          │
        │              ↑ solve j=5 first      │
        │    opt[i][5] found = 2              │
        └─────────────────────────────────────┘

Step 2: LEFT half: solve j in [1, 4], search k in [0, 2]
        RIGHT half: solve j in [6, 10], search k in [2, 9]
        
        ┌──────────────────┐  ┌──────────────────┐
        │ j: 1 2 [3] 4     │  │ j: 6 7 [8] 9 10  │
        │ k: 0..2          │  │ k: 2..9           │
        └──────────────────┘  └──────────────────┘

Step 3: Continue recursively...

Total work at each level of recursion: O(N)
(search ranges partition [0, N-1] without overlap)
Number of levels: O(log N)
Total: O(N log N) per row i → O(KN log N) overall
```

---

## 4. When Does Monotonicity Hold?

The monotonicity condition `opt[i][j] ≤ opt[i][j+1]` is guaranteed when the cost function satisfies the **Quadrangle Inequality (QI):**

```
cost(a, c) + cost(b, d) ≤ cost(a, d) + cost(b, c)
for all a ≤ b ≤ c ≤ d

Intuitively: "crossing is cheaper than nesting"

Common cost functions that satisfy QI:
╔═══════════════════════════════════════════════════╗
║  cost(l, r) = (sum[l..r])²                      ║ ✓
║  cost(l, r) = (r - l) × sum[l..r]               ║ ✓  
║  cost(l, r) = w[l..r] × (max[l..r] - min[l..r]) ║ depends
║  cost(l, r) = frequency-based costs              ║ often ✓
╚═══════════════════════════════════════════════════╝
```

---

## 5. Implementation

```cpp
#include <bits/stdc++.h>
using namespace std;

int N, K;
vector<long long> dp, ndp;  // dp = previous row, ndp = current row

// cost(l, r) = cost of grouping elements [l+1, r] together
// Precompute as needed (e.g., prefix sums for sum-based costs)
long long cost(int l, int r);

// Divide and conquer to fill ndp[jlo..jhi]
// opt_lo, opt_hi = range of valid k values for this range of j
void solve(int jlo, int jhi, int opt_lo, int opt_hi) {
    if (jlo > jhi) return;
    
    int jmid = (jlo + jhi) / 2;
    long long best = LLONG_MAX;
    int opt = opt_lo;
    
    // Find optimal k for j = jmid
    for (int k = opt_lo; k <= min(jmid - 1, opt_hi); k++) {
        long long val = dp[k] + cost(k + 1, jmid);
        if (val < best) {
            best = val;
            opt = k;
        }
    }
    ndp[jmid] = best;
    
    // Recurse on left and right halves
    solve(jlo, jmid - 1, opt_lo, opt);
    solve(jmid + 1, jhi, opt, opt_hi);
}

void computeDP() {
    dp.assign(N + 1, LLONG_MAX);
    ndp.assign(N + 1, LLONG_MAX);
    
    // Base case: dp[0][j] = cost(1, j) (one group covering all)
    dp[0] = 0;
    for (int j = 1; j <= N; j++)
        dp[j] = cost(1, j);
    
    // Fill rows 2..K
    for (int i = 2; i <= K; i++) {
        ndp.assign(N + 1, LLONG_MAX);
        solve(1, N, 0, N - 1);
        swap(dp, ndp);
    }
    
    // Answer is dp[N]
    cout << dp[N] << endl;
}
```

---

## 6. Complete Example: CSES — Partition into K Segments

**Problem:** Divide array `a[1..N]` into exactly K contiguous segments to minimize the sum of (segment_sum)².

```cpp
#include <bits/stdc++.h>
using namespace std;

int N, K;
vector<long long> prefix;
vector<long long> dp, ndp;

// cost(l, r) = (a[l] + a[l+1] + ... + a[r])²
long long cost(int l, int r) {
    long long s = prefix[r] - prefix[l - 1];
    return s * s;
}

void solve(int jlo, int jhi, int opt_lo, int opt_hi) {
    if (jlo > jhi) return;
    
    int jmid = (jlo + jhi) / 2;
    long long best = LLONG_MAX;
    int opt = opt_lo;
    
    for (int k = opt_lo; k <= min(jmid - 1, opt_hi); k++) {
        long long val = dp[k] + cost(k + 1, jmid);
        if (val < best) {
            best = val;
            opt = k;
        }
    }
    ndp[jmid] = best;
    
    solve(jlo, jmid - 1, opt_lo, opt);
    solve(jmid + 1, jhi, opt, opt_hi);
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    cin >> N >> K;
    vector<int> a(N + 1);
    prefix.resize(N + 1, 0);
    
    for (int i = 1; i <= N; i++) {
        cin >> a[i];
        prefix[i] = prefix[i-1] + a[i];
    }
    
    // Base: 1 group
    dp.resize(N + 1);
    dp[0] = 0;
    for (int j = 1; j <= N; j++)
        dp[j] = cost(1, j);
    
    ndp.resize(N + 1);
    
    for (int i = 2; i <= K; i++) {
        fill(ndp.begin(), ndp.end(), LLONG_MAX);
        solve(i, N, i - 1, N - 1);  // j needs at least i elements
        swap(dp, ndp);
    }
    
    cout << dp[N] << "\n";
    return 0;
}
```

---

## 7. Detailed Walkthrough

```
a = [3, 1, 4, 1, 5], K = 3
prefix = [0, 3, 4, 8, 9, 14]
cost(l,r) = (prefix[r] - prefix[l-1])²

Row 1 (one group):
  dp[1] = cost(1,1) = 9
  dp[2] = cost(1,2) = 16
  dp[3] = cost(1,3) = 64
  dp[4] = cost(1,4) = 81
  dp[5] = cost(1,5) = 196

Row 2 (two groups): solve(2, 5, 1, 4)
  jmid = 3, search k in [1, min(2,4)] = [1,2]
    k=1: dp[1] + cost(2,3) = 9 + (4+1)² = 9+25 = 34
    k=2: dp[2] + cost(3,3) = 16 + 16 = 32  ← best, opt=2
  ndp[3] = 32

  Left: solve(2, 2, 1, 2)
    jmid=2, search k in [1, min(1,2)] = [1,1]
    k=1: dp[1] + cost(2,2) = 9 + 1 = 10
    ndp[2] = 10, opt=1

  Right: solve(4, 5, 2, 4)
    jmid=4, search k in [2, min(3,4)] = [2,3]
    k=2: dp[2] + cost(3,4) = 16 + (4+1)² = 16+25 = 41
    k=3: dp[3] + cost(4,4) = 64 + 1 = 65
    ndp[4] = 41, opt=2
    
    Right-right: solve(5, 5, 2, 4)
      k=2: dp[2] + cost(3,5) = 16 + 100 = 116
      k=3: dp[3] + cost(4,5) = 64 + 36 = 100
      k=4: dp[4] + cost(5,5) = 81 + 25 = 106
      ndp[5] = 100, opt=3

Row 3 (three groups): apply D&C again on ndp values from row 2
  dp = [_, _, 10, 32, 41, 100]
  
  solve(3, 5, 2, 4)
  jmid=4:
    k=2: dp[2] + cost(3,4) = 10 + 25 = 35
    k=3: dp[3] + cost(4,4) = 32 + 1 = 33  ← best, opt=3
  ndp[4] = 33

  Right: solve(5, 5, 3, 4)
    k=3: dp[3] + cost(4,5) = 32 + 36 = 68
    k=4: dp[4] + cost(5,5) = 41 + 25 = 66  ← best
  ndp[5] = 66

Answer = ndp[5] = 66
Check: groups [3,1] [4,1] [5] → 16 + 25 + 25 = 66 ✓
```

---

## 8. Diagram: Recursion Tree

```
                    solve(1, 8, 0, 7)
                         jmid=4
                    opt[4] found = 2
                   /                  \
     solve(1,3, 0,2)              solve(5,8, 2,7)
          jmid=2                       jmid=6
     opt[2]=1                     opt[6]=4
      /       \                    /         \
 solve(1,1,0,1) solve(3,3,1,2)  solve(5,5,2,4) solve(7,8,4,7)
    jmid=1       jmid=3          jmid=5         jmid=7
    opt[1]=0     opt[3]=2        opt[5]=3       opt[7]=5

Total work at depth 0: scan 0..7 → 8 operations
Total work at depth 1: scan 0..2 + scan 2..7 → 8 operations  
Total work at depth 2: ≤ 8 operations (ranges partition [0,7])
→ O(N) per level × O(log N) levels = O(N log N)
```

---

## 9. Complexity

| Approach | Time | Space |
|----------|------|-------|
| Naive DP | O(KN²) | O(N) with rolling |
| D&C DP Optimization | O(KN log N) | O(N) with rolling |
| Knuth Optimization | O(KN) or O(N²) | O(N²) for opt table |

---

## 10. How to Verify Monotonicity

If you're unsure whether `opt[i][j]` is monotone, you can:

1. **Prove QI for cost function** (mathematical proof)
2. **Brute-force check** for small N:

```cpp
// Verify monotonicity for small inputs
bool checkMonotonicity(int n) {
    vector<vector<int>> opt(K+1, vector<int>(n+1, 0));
    // Compute all opt values by brute force
    for (int j = 1; j <= n; j++) {
        long long best = LLONG_MAX;
        for (int k = 0; k < j; k++) {
            long long val = dp[k] + cost(k+1, j);
            if (val < best) { best = val; opt[i][j] = k; }
        }
    }
    // Check: is opt[i][j] <= opt[i][j+1] for all j?
    for (int j = 1; j < n; j++)
        if (opt[i][j] > opt[i][j+1]) return false;
    return true;
}
```

---

## 11. Common Mistakes

1. **Off-by-one in k range** — When recursing, make sure `opt_lo` and `opt_hi` correctly bound the search. The optimal k for `jmid` is `opt`, so left uses `[opt_lo, opt]` and right uses `[opt, opt_hi]`.

2. **Base cases** — Ensure `jlo > jhi` is handled (return immediately). Also, k must be < jmid (can't split after position j).

3. **Applying when monotonicity doesn't hold** — Always verify! If opt isn't monotone, you'll get wrong answers silently.

4. **Wrong row handling** — Use two arrays (dp and ndp) and swap. Don't overwrite dp while computing ndp.

5. **Forgetting edge constraints** — For K groups and N elements, j ≥ i (need at least i elements for i groups).

---

## 12. When to Use D&C DP vs Other Optimizations

```
╔══════════════════════════════════════════════════════════════════╗
║  DECISION GUIDE:                                                ║
║                                                                  ║
║  dp[i][j] = min(dp[i-1][k] + cost(k+1,j))                    ║
║                                                                  ║
║  • cost decomposes as m[k]·x[j] + b[k]?                       ║
║    → Use Convex Hull Trick (faster: O(KN))                     ║
║                                                                  ║
║  • opt[i][j] is monotone (QI holds)?                           ║
║    → Use D&C DP (O(KN log N))                                  ║
║                                                                  ║
║  • opt[i][j-1] ≤ opt[i][j] ≤ opt[i+1][j] (both dims)?        ║
║    → Use Knuth Optimization (O(N²) for 2D)                    ║
║                                                                  ║
║  • None of the above?                                           ║
║    → Stuck with O(KN²) or try other approaches               ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Related Problems
- [CF 321E — Ciel and Gondola](https://codeforces.com/contest/321/problem/E) — Classic D&C DP
- [CSES — Partition Into K Segments (custom)](https://cses.fi/) — Minimize sum of squares
- [IOI 2014 — Holiday](https://oj.uz/problem/view/IOI14_holiday) — D&C DP + segment tree
- [CF 868F — Yet Another Minimization](https://codeforces.com/contest/868/problem/F) — D&C DP with cost maintenance

## Related Files
- [Convex Hull Trick & Li Chao](Convex_Hull_Trick_LiChao.md) — When cost is linear
- [Knuth Optimization](Knuth_Optimization.md) — When opt is bounded in both dimensions
- [Segment Tree](Segment_Tree_Lazy_Propagation.md) — Often combined with D&C DP

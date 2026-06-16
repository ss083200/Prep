# Knuth's Optimization

> **When to use:** Optimize interval DP of the form `dp[i][j] = min over i≤k<j of (dp[i][k] + dp[k+1][j] + cost(i,j))` from O(N³) to O(N²), when the optimal split point satisfies `opt[i][j-1] ≤ opt[i][j] ≤ opt[i+1][j]`.

---

## 1. The Problem Pattern

The classic interval DP:
```
dp[i][j] = min over k in [i, j-1] of { dp[i][k] + dp[k+1][j] + cost(i,j) }

Base case: dp[i][i] = 0 (or some value for single elements)

This is the "Optimal Binary Search Tree" / "Matrix Chain Multiplication" pattern.
Naive: O(N³) — for each (i,j) pair we try all k.
```

```
╔══════════════════════════════════════════════════════════════════╗
║  INTUITION: Merging intervals optimally                         ║
║                                                                  ║
║  Think of it as: "What's the cheapest way to merge N items     ║
║  into one, if merging items i..j costs cost(i,j)?"             ║
║                                                                  ║
║  Like Optimal BST: split [i..j] at k means:                    ║
║    - Left subtree handles [i..k]                                ║
║    - Right subtree handles [k+1..j]                             ║
║    - Root pays cost(i,j)                                        ║
║                                                                  ║
║     Example: merge [1,2,3,4,5] optimally                        ║
║                                                                  ║
║              [1..5] cost(1,5)                                    ║
║             /              \                                     ║
║        [1..2]            [3..5]                                  ║
║        cost(1,2)         cost(3,5)                               ║
║       /     \           /        \                               ║
║     [1]    [2]       [3..4]     [5]                             ║
║                      cost(3,4)                                   ║
║                     /        \                                   ║
║                   [3]       [4]                                  ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 2. Knuth's Condition

Knuth proved that if cost(i,j) satisfies two conditions:

```
1. QUADRANGLE INEQUALITY (QI):
   cost(a, c) + cost(b, d) ≤ cost(a, d) + cost(b, c)
   for all a ≤ b ≤ c ≤ d
   
   ("Crossing is cheaper than nesting")

2. MONOTONICITY:
   cost(a, c) ≤ cost(b, d)  whenever [a,c] ⊆ [b,d]
   (i.e., a ≥ b and c ≤ d)
   
   ("Larger intervals cost more")
```

Then the optimal split point `opt[i][j]` satisfies:
```
opt[i][j-1] ≤ opt[i][j] ≤ opt[i+1][j]
```

This means for each cell (i,j), instead of searching all k in [i, j-1], we only search k in [opt[i][j-1], opt[i+1][j]] — and the total work becomes O(N²)!

---

## 3. Why O(N²)?

```
╔══════════════════════════════════════════════════════════════════╗
║  PROOF SKETCH of O(N²) total work:                             ║
║                                                                  ║
║  For diagonal d (j-i = d), the search ranges are:              ║
║                                                                  ║
║  dp[1][1+d]: search [opt[1][d], opt[2][1+d]]                  ║
║  dp[2][2+d]: search [opt[2][1+d], opt[3][2+d]]                ║
║  dp[3][3+d]: search [opt[3][2+d], opt[4][3+d]]                ║
║  ...                                                            ║
║                                                                  ║
║  The ranges are TELESCOPING! Total search for diagonal d:      ║
║  = opt[N-d+1][N] - opt[1][d] + (N-d) ≤ N + N = O(N)          ║
║                                                                  ║
║  N diagonals × O(N) each = O(N²) total!                       ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 4. Implementation

```cpp
#include <bits/stdc++.h>
using namespace std;

const long long INF = 1e18;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int n;
    cin >> n;
    
    // Example: cost(i,j) = prefix[j] - prefix[i-1] (sum-based)
    vector<long long> prefix(n + 1, 0);
    for (int i = 1; i <= n; i++) {
        int x; cin >> x;
        prefix[i] = prefix[i-1] + x;
    }
    
    // cost(i, j) = sum of elements from i to j
    auto cost = [&](int i, int j) -> long long {
        return prefix[j] - prefix[i - 1];
    };
    
    // dp[i][j] = min cost to merge elements i..j
    vector<vector<long long>> dp(n + 1, vector<long long>(n + 1, 0));
    vector<vector<int>> opt(n + 1, vector<int>(n + 1, 0));
    
    // Base case: intervals of length 1
    for (int i = 1; i <= n; i++) {
        dp[i][i] = 0;
        opt[i][i] = i;  // only one choice
    }
    
    // Fill by increasing interval length
    for (int len = 2; len <= n; len++) {
        for (int i = 1; i + len - 1 <= n; i++) {
            int j = i + len - 1;
            dp[i][j] = INF;
            
            // Knuth's optimization: search k in [opt[i][j-1], opt[i+1][j]]
            int lo = opt[i][j-1];
            int hi = opt[i+1][j];
            
            for (int k = lo; k <= min(hi, j - 1); k++) {
                long long val = dp[i][k] + dp[k+1][j] + cost(i, j);
                if (val < dp[i][j]) {
                    dp[i][j] = val;
                    opt[i][j] = k;
                }
            }
        }
    }
    
    cout << dp[1][n] << "\n";
    return 0;
}
```

---

## 5. Classic Example: Optimal File Merging

**Problem:** You have N files with sizes a[1..N]. Merge adjacent files: merging files i..j costs sum(a[i..j]). Find minimum total cost to merge all into one file.

```
Example: files = [3, 5, 2, 8]

Option 1: ((3+5) + 2) + 8
  Merge [3,5] → cost 8, result [8, 2, 8]
  Merge [8,2] → cost 10, result [10, 8]
  Merge [10,8] → cost 18
  Total = 8 + 10 + 18 = 36

Option 2: (3 + (5+2)) + 8
  Merge [5,2] → cost 7, result [3, 7, 8]
  Merge [3,7] → cost 10, result [10, 8]
  Merge [10,8] → cost 18
  Total = 7 + 10 + 18 = 35

Option 3: (3+5) + (2+8)
  Merge [3,5] → cost 8, result [8, 2, 8]
  Merge [2,8] → cost 10, result [8, 10]
  Merge [8,10] → cost 18
  Total = 8 + 10 + 18 = 36

Optimal = 35 ← found by Knuth-optimized DP
```

---

## 6. Detailed Walkthrough

```
files = [3, 5, 2, 8], prefix = [0, 3, 8, 10, 18]
cost(i,j) = prefix[j] - prefix[i-1]

Base (len=1):
  dp[1][1]=0, dp[2][2]=0, dp[3][3]=0, dp[4][4]=0
  opt[1][1]=1, opt[2][2]=2, opt[3][3]=3, opt[4][4]=4

Length 2:
  dp[1][2]: k in [opt[1][1], opt[2][2]] = [1, 2], but k < j=2 so k=1
    k=1: dp[1][1] + dp[2][2] + cost(1,2) = 0+0+8 = 8
    dp[1][2] = 8, opt[1][2] = 1

  dp[2][3]: k in [opt[2][2], opt[3][3]] = [2, 3], k<3 so k=2
    k=2: 0+0+7 = 7
    dp[2][3] = 7, opt[2][3] = 2

  dp[3][4]: k in [opt[3][3], opt[4][4]] = [3, 4], k<4 so k=3
    k=3: 0+0+10 = 10
    dp[3][4] = 10, opt[3][4] = 3

Length 3:
  dp[1][3]: k in [opt[1][2], opt[2][3]] = [1, 2]
    k=1: dp[1][1] + dp[2][3] + cost(1,3) = 0+7+10 = 17
    k=2: dp[1][2] + dp[3][3] + cost(1,3) = 8+0+10 = 18
    dp[1][3] = 17, opt[1][3] = 1

  dp[2][4]: k in [opt[2][3], opt[3][4]] = [2, 3]
    k=2: dp[2][2] + dp[3][4] + cost(2,4) = 0+10+15 = 25
    k=3: dp[2][3] + dp[4][4] + cost(2,4) = 7+0+15 = 22
    dp[2][4] = 22, opt[2][4] = 3

Length 4:
  dp[1][4]: k in [opt[1][3], opt[2][4]] = [1, 3]
    k=1: dp[1][1] + dp[2][4] + cost(1,4) = 0+22+18 = 40
    k=2: dp[1][2] + dp[3][4] + cost(1,4) = 8+10+18 = 36
    k=3: dp[1][3] + dp[4][4] + cost(1,4) = 17+0+18 = 35 ← best!
    dp[1][4] = 35, opt[1][4] = 3

Answer: dp[1][4] = 35 ✓
(This matches: merge [5,2]→7, merge [3,7]→10, merge [10,8]→18, total=35)
```

---

## 7. Visualizing the opt Table

```
     j→  1   2   3   4
  i↓
  1      1   1   1   3
  2          2   2   3
  3              3   3
  4                  4

Check Knuth's condition: opt[i][j-1] ≤ opt[i][j] ≤ opt[i+1][j]

opt[1][3]=1, opt[1][4]=3, opt[2][4]=3
Is opt[1][3] ≤ opt[1][4] ≤ opt[2][4]?  →  1 ≤ 3 ≤ 3  ✓

opt[1][2]=1, opt[1][3]=1, opt[2][3]=2
Is opt[1][2] ≤ opt[1][3] ≤ opt[2][3]?  →  1 ≤ 1 ≤ 2  ✓
```

---

## 8. Verifying Quadrangle Inequality

For cost(i,j) = prefix[j] - prefix[i-1] (sum of range):

```
Need: cost(a,c) + cost(b,d) ≤ cost(a,d) + cost(b,c)
      for a ≤ b ≤ c ≤ d

LHS: (prefix[c]-prefix[a-1]) + (prefix[d]-prefix[b-1])
RHS: (prefix[d]-prefix[a-1]) + (prefix[c]-prefix[b-1])

LHS = prefix[c] + prefix[d] - prefix[a-1] - prefix[b-1]
RHS = prefix[d] + prefix[c] - prefix[a-1] - prefix[b-1]

LHS = RHS  ✓ (equality holds — "tight" QI)

Actually, for the FILE MERGING problem, the cost function 
inside the DP recurrence effectively accumulates — the full 
proof is more nuanced but sum-based costs satisfy QI.
```

---

## 9. Common Cost Functions That Satisfy Knuth's Conditions

```
╔══════════════════════════════════════════════════════════════════╗
║  1. cost(i,j) = sum(a[i..j])  → FILE MERGING problem          ║
║  2. cost(i,j) = sum × (j-i+1) → Optimal BST with frequencies  ║
║  3. cost(i,j) = w(i,j) where w satisfies QI + monotonicity    ║
║  4. If f is convex: cost(i,j) = f(prefix[j]-prefix[i-1])      ║
║                                                                  ║
║  DOES NOT SATISFY (common trap):                                ║
║  • cost(i,j) = max(a[i..j]) - min(a[i..j])  ← not always!    ║
║  • cost(i,j) = (number of distinct elements)² ← not always!   ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 10. Complexity Comparison

| Method | Time | Space | Condition |
|--------|------|-------|-----------|
| Naive interval DP | O(N³) | O(N²) | Always works |
| Knuth Optimization | O(N²) | O(N²) | QI + Monotonicity of cost |
| D&C DP | O(KN log N) | O(N) | 1D monotonicity of opt |
| CHT | O(KN) | O(N) | Linear cost function |

---

## 11. Template for Knuth Optimization

```cpp
// Generic Knuth optimization template
// dp[i][j] = min(dp[i][k] + dp[k+1][j] + w(i,j)) for k in [i, j-1]
// Requires: w satisfies QI and monotonicity

void knuthOptimization(int n, 
                       function<long long(int,int)> w) {
    vector<vector<long long>> dp(n+1, vector<long long>(n+1, 0));
    vector<vector<int>> opt(n+1, vector<int>(n+1));
    
    // Base: length 1
    for (int i = 1; i <= n; i++) opt[i][i] = i;
    
    // Fill by diagonal (increasing length)
    for (int len = 2; len <= n; len++) {
        for (int i = 1; i + len - 1 <= n; i++) {
            int j = i + len - 1;
            dp[i][j] = INF;
            
            int klo = opt[i][j-1];
            int khi = (j < n) ? opt[i+1][j] : j-1;
            // Edge case: opt[i+1][j] might not exist for i+1 > j
            // Handle by clamping khi
            
            for (int k = klo; k <= min(khi, j-1); k++) {
                long long val = dp[i][k] + dp[k+1][j] + w(i, j);
                if (val < dp[i][j]) {
                    dp[i][j] = val;
                    opt[i][j] = k;
                }
            }
        }
    }
    
    cout << dp[1][n] << "\n";
}
```

---

## 12. Common Mistakes

1. **Filling in wrong order** — Must fill diagonally (increasing length). If you fill row-by-row, opt[i+1][j] might not be computed yet.

2. **Boundary for opt[i+1][j] when i+1 > j** — This doesn't exist. Clamp khi to j-1 in the last row.

3. **Confusing with D&C DP** — Knuth is for interval DP (2D splitting). D&C DP is for 1D partition DP.

4. **Not verifying QI** — If cost doesn't satisfy QI, opt might not be monotone. Always verify on small cases.

5. **Off-by-one in k bounds** — k ranges over [i, j-1] (valid split points inside the interval). Combined with Knuth bounds: k in [max(i, opt[i][j-1]), min(j-1, opt[i+1][j])].

---

## 13. Summary Decision Guide

```
╔══════════════════════════════════════════════════════════════════╗
║  Q: Is my DP of the form dp[i][j] = min(dp[i][k]+dp[k+1][j]  ║
║     + cost(i,j))?                                               ║
║                                                                  ║
║  YES → Check: does cost satisfy QI?                             ║
║    YES → Use Knuth Optimization! O(N²)                         ║
║    NO  → Stuck with O(N³) interval DP                          ║
║                                                                  ║
║  NO → Is it dp[i][j] = min(dp[i-1][k] + cost(k+1,j))?        ║
║    YES → Check: cost linear in j? → Convex Hull Trick O(KN)    ║
║           opt monotone? → D&C DP O(KN log N)                   ║
║    NO  → Standard DP optimizations                              ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Related Problems
- [CF 1527E — Partition Game](https://codeforces.com/contest/1527/problem/E) — DP + Knuth-like optimization
- [SPOJ BRKSTRNG — Breaking String](https://www.spoj.com/problems/BRKSTRNG/) — Classic optimal splitting
- [UVa 10304 — Optimal BST](https://onlinejudge.org/index.php?option=com_onlinejudge&Itemid=8&category=15&page=show_problem&problem=1245) — Textbook Knuth
- [POJ 1738 — An old Stone Game](http://poj.org/problem?id=1738) — File merging variant

## Related Files
- [Convex Hull Trick & Li Chao](Convex_Hull_Trick_LiChao.md) — Linear cost optimization
- [Divide & Conquer DP](Divide_Conquer_DP_Optimization.md) — 1D monotonicity optimization
- [Segment Tree](Segment_Tree_Lazy_Propagation.md) — Often combined with DP

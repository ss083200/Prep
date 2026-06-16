# Problem 21: Partition Into K Segments (D&C DP)

## Problem Statement
Given an array `a[1..N]` of positive integers, partition it into exactly K contiguous segments to **minimize** the sum of (segment_sum)² over all segments.

**Constraints:** N ≤ 10⁵, K ≤ min(N, 50)

---

## Why D&C DP?
The DP is `dp[k][j] = min over i < j of (dp[k-1][i] + cost(i+1, j))` where cost(l,r) = (prefix[r]-prefix[l-1])². This cost satisfies the Quadrangle Inequality, so the optimal split point is monotone. D&C DP optimization reduces O(KN²) to O(KN log N).

---

## Approach

```
╔══════════════════════════════════════════════════════════════════╗
║  DP FORMULATION:                                                ║
║                                                                  ║
║  dp[k][j] = min cost of partitioning a[1..j] into k segments  ║
║  dp[k][j] = min over i in [k-1, j-1] of:                     ║
║             dp[k-1][i] + (prefix[j] - prefix[i])²             ║
║                                                                  ║
║  Base: dp[1][j] = prefix[j]²                                   ║
║  Answer: dp[K][N]                                               ║
║                                                                  ║
║  MONOTONICITY: opt[k][j] ≤ opt[k][j+1]                        ║
║  Proof: cost(l,r) = (sum)² satisfies quadrangle inequality    ║
║                                                                  ║
║  D&C: For row k, solve middle j first, then recurse:          ║
║    solve(jlo, jhi, klo, khi)                                   ║
║    Find opt for jmid by scanning [klo, min(jmid-1, khi)]      ║
║    Left: solve(jlo, jmid-1, klo, opt)                          ║
║    Right: solve(jmid+1, jhi, opt, khi)                         ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Visualization

```
Array: [3, 1, 4, 1, 5, 9], K=3
prefix = [0, 3, 4, 8, 9, 14, 23]

cost(l,r) = (prefix[r] - prefix[l-1])²

Row 1 (one segment):
  dp[1][1]=9, dp[1][2]=16, dp[1][3]=64, dp[1][4]=81, dp[1][5]=196, dp[1][6]=529

Row 2 (two segments), using D&C:
  solve(2, 6, 1, 5)
  jmid = 4:
    Scan k=1..3:
      k=1: dp[1][1] + cost(2,4)² = 9 + (9-3)² = 9+36 = 45
      k=2: dp[1][2] + cost(3,4)² = 16 + (9-4)² = 16+25 = 41
      k=3: dp[1][3] + cost(4,4)² = 64 + (9-8)² = 64+1 = 65
    Best: k=2, dp[2][4]=41, opt=2
    
  Left: solve(2, 3, 1, 2)
    jmid=2: scan k=1
      k=1: dp[1][1] + cost(2,2)² = 9+1=10
    dp[2][2]=10, opt=1
    
    jmid=3: scan k=1..2
      k=1: 9 + (8-3)²=9+25=34
      k=2: 16 + (8-4)²=16+16=32
    dp[2][3]=32, opt=2
    
  Right: solve(5, 6, 2, 5)
    jmid=5: scan k=2..4
      k=2: 16 + (14-4)²=116
      k=3: 64 + (14-8)²=100
      k=4: 81 + (14-9)²=106
    dp[2][5]=100, opt=3
    
    jmid=6: scan k=3..5
      k=3: 64 + (23-8)²=289
      k=4: 81 + (23-9)²=277
      k=5: 196 + (23-14)²=277
    dp[2][6]=277, opt=4 (or 5, tie)

Row 3: apply D&C again on dp[2] values...
  dp[2] = [_, _, 10, 32, 41, 100, 277]
  
  For dp[3][6]: best split of previous row...
  Eventually: dp[3][6] = optimal 3-partition answer
```

---

## Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

int N, K;
vector<long long> prefix;
vector<long long> dp, ndp;

long long cost(int l, int r) {
    long long s = prefix[r] - prefix[l - 1];
    return s * s;
}

void solve(int jlo, int jhi, int optlo, int opthi) {
    if (jlo > jhi) return;
    
    int jmid = (jlo + jhi) / 2;
    long long best = LLONG_MAX;
    int opt = optlo;
    
    for (int k = optlo; k <= min(jmid - 1, opthi); k++) {
        long long val = dp[k] + cost(k + 1, jmid);
        if (val < best) {
            best = val;
            opt = k;
        }
    }
    ndp[jmid] = best;
    
    solve(jlo, jmid - 1, optlo, opt);
    solve(jmid + 1, jhi, opt, opthi);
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
    
    // Base: row 1
    dp.resize(N + 1);
    for (int j = 1; j <= N; j++)
        dp[j] = cost(1, j);
    
    ndp.resize(N + 1);
    
    // Fill rows 2..K
    for (int k = 2; k <= K; k++) {
        fill(ndp.begin(), ndp.end(), LLONG_MAX);
        solve(k, N, k - 1, N - 1);
        swap(dp, ndp);
    }
    
    cout << dp[N] << "\n";
    return 0;
}
```

---

## Complexity
| Method | Time |
|--------|------|
| Naive DP | O(KN²) |
| **D&C DP** | **O(KN log N)** |

Space: O(N) with rolling arrays.

---

## Verifying Monotonicity

The cost function `cost(l,r) = (prefix[r] - prefix[l-1])²` satisfies QI because:
- For a ≤ b ≤ c ≤ d: crossing costs ≤ nesting costs
- sum([a,c])² + sum([b,d])² ≤ sum([a,d])² + sum([b,c])² (for positive partial sums)

When in doubt, compute opt values for small N and check they're non-decreasing.

---

## Key Takeaways
- D&C DP works when `opt[k][j]` is monotone (non-decreasing in j)
- The recursion splits the j-range, not the k-range
- Total work per row: O(N log N) because search ranges telescope
- Use rolling arrays (dp and ndp) since each row only depends on the previous row
- This problem template appears in: printer problems, painting fences, distributing tasks

## Related
- [D&C DP Optimization Concept](../Concepts/Divide_Conquer_DP_Optimization.md)
- [Problem 20: Building Bridges (CHT)](20_Building_Bridges.md)
- [Problem 22: Optimal BST (Knuth)](22_Optimal_BST_Cost.md)

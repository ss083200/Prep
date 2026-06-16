# Problem 22: Optimal BST Cost (Knuth Optimization)

## Problem Statement
Given N files with sizes `s[1..N]`, you want to merge them into one file. Each merge combines two **adjacent** files into one, costing the sum of their sizes. Find the minimum total cost to merge all files into one.

This is equivalent to finding the optimal binary search tree / optimal parenthesization for a sequence.

**Constraints:** N ≤ 5000

---

## Why Knuth Optimization?
The interval DP is `dp[i][j] = min over i ≤ k < j of (dp[i][k] + dp[k+1][j] + cost(i,j))` where cost(i,j) = prefix[j]-prefix[i-1]. This satisfies the Quadrangle Inequality + monotonicity condition, so we can bound the search for optimal k:

`opt[i][j-1] ≤ opt[i][j] ≤ opt[i+1][j]`

This reduces O(N³) to O(N²).

---

## Approach

```
╔══════════════════════════════════════════════════════════════════╗
║  INTERVAL DP:                                                    ║
║                                                                  ║
║  dp[i][j] = min cost to merge files i..j into one             ║
║  dp[i][j] = min over k of (dp[i][k] + dp[k+1][j]) + sum(i,j) ║
║                                                                  ║
║  Without optimization: for each (i,j), try all k → O(N³)      ║
║  With Knuth: for each (i,j), try k ∈ [opt[i][j-1],opt[i+1][j]]║
║  Total work telescopes to O(N²)!                               ║
║                                                                  ║
║  Iterate by increasing length len = j-i+1                       ║
║  Need opt[i][j-1] and opt[i+1][j] already computed            ║
║  Base: dp[i][i] = 0, opt[i][i] = i                            ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Visualization

```
Files: sizes = [4, 2, 3, 5]
prefix = [0, 4, 6, 9, 14]

Base cases (single files):
  dp[1][1]=0, dp[2][2]=0, dp[3][3]=0, dp[4][4]=0
  opt[i][i] = i for all i

Length 2:
  dp[1][2] = dp[1][1]+dp[2][2]+sum(1,2) = 0+0+6 = 6,  opt[1][2]=1
  dp[2][3] = dp[2][2]+dp[3][3]+sum(2,3) = 0+0+5 = 5,  opt[2][3]=2
  dp[3][4] = dp[3][3]+dp[4][4]+sum(3,4) = 0+0+8 = 8,  opt[3][4]=3

Length 3:
  dp[1][3]: try k ∈ [opt[1][2], opt[2][3]] = [1, 2]
    k=1: dp[1][1]+dp[2][3]+sum(1,3) = 0+5+9 = 14
    k=2: dp[1][2]+dp[3][3]+sum(1,3) = 6+0+9 = 15
    Best: dp[1][3]=14, opt[1][3]=1
  
  dp[2][4]: try k ∈ [opt[2][3], opt[3][4]] = [2, 3]
    k=2: dp[2][2]+dp[3][4]+sum(2,4) = 0+8+10 = 18
    k=3: dp[2][3]+dp[4][4]+sum(2,4) = 5+0+10 = 15
    Best: dp[2][4]=15, opt[2][4]=3

Length 4:
  dp[1][4]: try k ∈ [opt[1][3], opt[2][4]] = [1, 3]
    k=1: dp[1][1]+dp[2][4]+sum(1,4) = 0+15+14 = 29
    k=2: dp[1][2]+dp[3][4]+sum(1,4) = 6+8+14 = 28
    k=3: dp[1][3]+dp[4][4]+sum(1,4) = 14+0+14 = 28
    Best: dp[1][4]=28, opt[1][4]=2 (or 3, tie)

Answer: 28

Merge tree (k=2 at top):
         [4,2,3,5]=14
         /         \
      [4,2]=6    [3,5]=8
      /    \      /    \
    (4)   (2)   (3)   (5)
    
Total: 6 + 8 + 14 = 28 ✓
```

---

## Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int n;
    cin >> n;
    
    vector<long long> s(n + 1);
    vector<long long> prefix(n + 1, 0);
    for (int i = 1; i <= n; i++) {
        cin >> s[i];
        prefix[i] = prefix[i-1] + s[i];
    }
    
    // dp[i][j] = min cost to merge files i..j
    vector<vector<long long>> dp(n + 1, vector<long long>(n + 1, 0));
    vector<vector<int>> opt(n + 1, vector<int>(n + 1, 0));
    
    // Base case: single files
    for (int i = 1; i <= n; i++)
        opt[i][i] = i;
    
    // Fill by increasing length
    for (int len = 2; len <= n; len++) {
        for (int i = 1; i + len - 1 <= n; i++) {
            int j = i + len - 1;
            dp[i][j] = LLONG_MAX;
            long long sum_ij = prefix[j] - prefix[i-1];
            
            int lo = opt[i][j-1];
            int hi = opt[i+1][j];
            
            for (int k = lo; k <= hi && k < j; k++) {
                long long val = dp[i][k] + dp[k+1][j] + sum_ij;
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

## Why O(N²)?

```
For fixed length len, the total search range across all i values is:
  Σ (opt[i+1][j] - opt[i][j-1] + 1)  for all valid i
  
This telescopes! When you sum over all lengths and positions:
  Total comparisons = O(N²)

Intuition: think of it as a grid. opt[i][j] defines a monotone staircase
path through the grid. The total area under all staircases is O(N²).
```

---

## Quadrangle Inequality Condition

For Knuth optimization to apply, the cost function must satisfy:
1. **QI:** cost(a,c) + cost(b,d) ≤ cost(a,d) + cost(b,c) for a ≤ b ≤ c ≤ d
2. **Monotonicity:** cost(a,c) ≤ cost(b,d) for a ≤ b ≤ c ≤ d (wider intervals cost more)

For sum-based costs like prefix[j]-prefix[i-1], condition (1) holds trivially (LHS = RHS). For the full DP, one proves QI transfers from cost to the DP table.

---

## Complexity
| Method | Time | Space |
|--------|------|-------|
| Naive interval DP | O(N³) | O(N²) |
| **Knuth Optimization** | **O(N²)** | **O(N²)** |

---

## Key Takeaways
- Knuth optimization applies to **interval DP** (2D), while D&C optimization applies to **row-based DP** (1D transitions)
- The key insight: bounding the split search by `opt[i][j-1] ≤ k ≤ opt[i+1][j]`
- Must fill in increasing length order so both bounds are available
- Classic problems: file merging, matrix chain multiplication variants, optimal BST construction
- Works when cost satisfies both QI and monotonicity

## Related
- [Knuth Optimization Concept](../Concepts/Knuth_Optimization.md)
- [Problem 21: Partition K Segments (D&C DP)](21_Partition_K_Segments.md)

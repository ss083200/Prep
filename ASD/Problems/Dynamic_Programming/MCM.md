# Matrix Chain Multiplication

**Pattern:** Interval DP  
**Difficulty:** Hard  
**Companies:** Amazon, Google, De Shaw  
**Link:** [GeeksforGeeks](https://www.geeksforgeeks.org/problems/matrix-chain-multiplication0303/1)

---

## Problem Statement

Given dimensions of N matrices (arr[i-1] × arr[i] for matrix i), find the minimum number of scalar multiplications to multiply the chain.

### Examples

```
Input: arr = [40, 20, 30, 10, 30]  (4 matrices: 40×20, 20×30, 30×10, 10×30)
Output: 26000
Explanation: (A(BC))D → 20×30×10 + 40×20×10 + 40×10×30 = 26000
```

---

## Intuition

> **🔑 Hook: "Try every split point k: left chain [i..k] × right chain [k+1..j] + the final merge cost. The LAST multiplication combining the two sides costs rows(left) × cols(mid) × cols(right) = arr[i-1] × arr[k] × arr[j]."**

```
╔══════════════════════════════════════════════════════════════════╗
║  WHY arr[i-1] × arr[k] × arr[j] for the merge cost?            ║
║                                                                  ║
║  Matrix i has dimensions: arr[i-1] rows × arr[i] cols          ║
║  When we split at k:                                            ║
║    Left  chain [i..k]   → result is a (arr[i-1] × arr[k]) mat  ║
║    Right chain [k+1..j] → result is a (arr[k] × arr[j]) mat    ║
║                                                                  ║
║  Multiplying those two results:                                  ║
║    (arr[i-1] × arr[k]) × (arr[k] × arr[j])                     ║
║    = arr[i-1] × arr[k] × arr[j] scalar multiplications         ║
║                                                                  ║
║  EXAMPLE: arr = [40, 20, 30, 10, 30]                           ║
║    Matrices: A=40×20, B=20×30, C=30×10, D=10×30               ║
║                                                                  ║
║  Split A·B·C·D at k=2 (split after B):                         ║
║    Left: A·B   → 40×30 result, cost = dp[1][2]                 ║
║    Right: C·D  → 30×30 result, cost = dp[3][4]                 ║
║    Merge: 40 × 30 × 30 = 36000                                  ║
║    Total = dp[1][2] + dp[3][4] + 36000                         ║
║                                                                  ║
║  Split at k=1 (split after A):                                  ║
║    Left: A     → 40×20, cost = 0 (single matrix)               ║
║    Right: B·C·D → 20×30, cost = dp[2][4]                       ║
║    Merge: 40 × 20 × 30 = 24000                                  ║
║    Total = 0 + dp[2][4] + 24000                                 ║
║                                                                  ║
║  We take the minimum over all split points!                     ║
║                                                                  ║
║  FILL ORDER: Must fill by increasing chain length.              ║
║  dp[i][i] = 0 (base: single matrix, no multiply needed)        ║
║  Fill len=2: dp[1][2], dp[2][3], dp[3][4]                      ║
║  Fill len=3: dp[1][3], dp[2][4]                                 ║
║  Fill len=4: dp[1][4]  ← final answer                          ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — Brute Force Recursion — O(2^N)

**Idea:** Try every possible split point between matrices i and j. No caching.

```cpp
int matrixMultiplication(vector<int>& arr) {
    int n = arr.size() - 1;
    return solve(arr, 1, n);
}

int solve(vector<int>& arr, int i, int j) {
    if (i == j) return 0;  // Single matrix: no multiplication
    
    int ans = INT_MAX;
    for (int k = i; k < j; k++) {
        int cost = solve(arr, i, k) + solve(arr, k+1, j)
                   + arr[i-1] * arr[k] * arr[j];
        ans = min(ans, cost);
    }
    return ans;
}
```

| Time | Space |
|------|-------|
| O(2^N) exponential | O(N) stack |

---

## Approach 2 — Memoization — O(N³)

**Intuition:** Only O(N²) unique subproblems (i,j pairs). Cache them.

```cpp
int matrixMultiplication(vector<int>& arr) {
    int n = arr.size() - 1;
    vector<vector<int>> memo(n + 1, vector<int>(n + 1, -1));
    return solve(arr, 1, n, memo);
}

int solve(vector<int>& arr, int i, int j, vector<vector<int>>& memo) {
    if (i == j) return 0;
    if (memo[i][j] != -1) return memo[i][j];
    
    int ans = INT_MAX;
    for (int k = i; k < j; k++) {
        int cost = solve(arr, i, k, memo) + solve(arr, k+1, j, memo)
                   + arr[i-1] * arr[k] * arr[j];
        ans = min(ans, cost);
    }
    
    return memo[i][j] = ans;
}
```

| Time | Space |
|------|-------|
| O(N³) | O(N²) |

---

## Approach 3 — Bottom-Up Interval DP — O(N³) ⭐ OPTIMAL

**Intuition:** Fill table by increasing chain length. For each (i,j), try all split points k.

```cpp
int matrixMultiplication(vector<int>& arr) {
    int n = arr.size() - 1;  // Number of matrices
    vector<vector<int>> dp(n + 1, vector<int>(n + 1, 0));
    
    // len = chain length (2 to n)
    for (int len = 2; len <= n; len++) {
        for (int i = 1; i <= n - len + 1; i++) {
            int j = i + len - 1;
            dp[i][j] = INT_MAX;
            
            // Try every split point k between i and j
            for (int k = i; k < j; k++) {
                int cost = dp[i][k] + dp[k+1][j] + arr[i-1] * arr[k] * arr[j];
                dp[i][j] = min(dp[i][j], cost);
            }
        }
    }
    
    return dp[1][n];
}
```

| Time | Space |
|------|-------|
| O(N³) | O(N²) |

---

## Visual Dry Run

```
arr = [10, 20, 30, 40] → 3 matrices: A(10×20), B(20×30), C(30×40)

len=2:
  dp[1][2] = 10×20×30 = 6000      (A×B)
  dp[2][3] = 20×30×40 = 24000     (B×C)

len=3:
  dp[1][3]:
    k=1: dp[1][1]+dp[2][3]+10×20×40 = 0+24000+8000 = 32000  → A(BC)
    k=2: dp[1][2]+dp[3][3]+10×30×40 = 6000+0+12000 = 18000  → (AB)C ✓
  dp[1][3] = 18000
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute recursion | O(2^N) | O(N) | Exponential TLE |
| Memoization | O(N³) | O(N²) | Top-down |
| Interval DP | O(N³) | O(N²) | Bottom-up optimal ⭐ |

---

## Similar Problems
- [Burst Balloons (LC #312)](https://leetcode.com/problems/burst-balloons/)
- [Minimum Cost to Cut Stick (LC #1547)](https://leetcode.com/problems/minimum-cost-to-cut-a-stick/)
- [Minimum Score Triangulation (LC #1039)](https://leetcode.com/problems/minimum-score-triangulation-of-polygon/)

## Related Patterns
- [Interval DP](../../Patterns/47_Interval_DP.md)

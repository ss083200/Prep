# Burst Balloons — LC #312

**Pattern:** Interval DP  
**Difficulty:** Hard  
**Companies:** Google, Amazon  
**Link:** [LeetCode #312](https://leetcode.com/problems/burst-balloons/)

---

## Problem Statement

Given `n` balloons with numbers `nums[i]`, burst all to maximize coins. Bursting balloon `i` gives `nums[i-1] * nums[i] * nums[i+1]` coins (adjacent boundaries).

### Examples

```
Input: nums = [3,1,5,8]   Output: 167
  → burst 1: 3×1×5=15, burst 5: 3×5×8=120, burst 3: 1×3×8=24, burst 8: 1×8×1=8
  Total: 167
```

---

## Intuition

> **🔑 Hook: "Think REVERSE — which balloon to burst LAST in a range. If k is last in [i..j], its value is nums[i-1]×nums[k]×nums[j+1] (boundaries are i-1 and j+1 since everything else is already gone)."**

```
╔═══════════════════════════════════════════════════════════════╗
║  Key insight: Instead of "which to burst first" (hard due to ║
║  changing neighbors), think "which to burst LAST" in range.  ║
║                                                               ║
║  dp[i][j] = max coins from bursting all balloons in [i..j]  ║
║  If k is LAST burst in [i..j]:                               ║
║    dp[i][j] = dp[i][k-1] + dp[k+1][j]                      ║
║             + nums[i-1] * nums[k] * nums[j+1]               ║
╚═══════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — Brute Force (Permutations) — O(N!)

**Idea:** Try every order of bursting. N! permutations. Clearly TLE.

```cpp
// Conceptual only — too slow to implement for interviews
// Try every permutation of burst order, compute coins, take max
```

| Time | Space |
|------|-------|
| O(N! × N) | O(N) |

---

## Approach 2 — Memoization — O(N³)

**Intuition:** Think in reverse — which balloon to burst LAST in range [i,j]. Then boundaries are fixed at arr[i-1] and arr[j+1].

```cpp
int maxCoins(vector<int>& nums) {
    int n = nums.size();
    vector<int> arr(n + 2, 1);
    for (int i = 0; i < n; i++) arr[i+1] = nums[i];
    
    vector<vector<int>> memo(n+2, vector<int>(n+2, -1));
    return solve(arr, 1, n, memo);
}

int solve(vector<int>& arr, int i, int j, vector<vector<int>>& memo) {
    if (i > j) return 0;
    if (memo[i][j] != -1) return memo[i][j];
    
    int res = 0;
    for (int k = i; k <= j; k++) {
        // k is the LAST balloon burst in [i..j]
        int coins = arr[i-1] * arr[k] * arr[j+1];
        res = max(res, solve(arr, i, k-1, memo) + solve(arr, k+1, j, memo) + coins);
    }
    
    return memo[i][j] = res;
}
```

| Time | Space |
|------|-------|
| O(N³) | O(N²) |

---

## Approach 3 — Bottom-Up Interval DP — O(N³) ⭐ OPTIMAL

```cpp
int maxCoins(vector<int>& nums) {
    int n = nums.size();
    // Add virtual balloons: [1, nums..., 1]
    vector<int> arr(n + 2, 1);
    for (int i = 0; i < n; i++) arr[i + 1] = nums[i];
    
    // dp[i][j] = max coins from bursting all balloons in [i..j]
    vector<vector<int>> dp(n + 2, vector<int>(n + 2, 0));
    
    for (int len = 1; len <= n; len++) {
        for (int i = 1; i <= n - len + 1; i++) {
            int j = i + len - 1;
            for (int k = i; k <= j; k++) {
                // k is the LAST balloon burst in [i..j]
                dp[i][j] = max(dp[i][j], 
                    dp[i][k-1] + dp[k+1][j] + arr[i-1] * arr[k] * arr[j+1]);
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

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute force | O(N!) | O(N) | Impractical |
| Memoization | O(N³) | O(N²) | Top-down |
| Interval DP | O(N³) | O(N²) | Bottom-up optimal ⭐ |

---

## Similar Problems
- [MCM (Matrix Chain Multiplication)](https://leetcode.com/problems/minimum-score-triangulation-of-polygon/)
- [Minimum Cost to Cut Stick (LC #1547)](https://leetcode.com/problems/minimum-cost-to-cut-a-stick/)

## Related Patterns
- [Interval DP](../../Patterns/47_Interval_DP.md)

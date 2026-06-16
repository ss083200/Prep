# Minimum Cost to Cut a Stick — LC #1547

**Pattern:** Interval DP  
**Difficulty:** Hard  
**Companies:** Amazon, Google  
**Link:** [LeetCode #1547](https://leetcode.com/problems/minimum-cost-to-cut-a-stick/)

---

## Problem Statement

Given a wooden stick of length `n` and array `cuts` with positions to cut, each cut costs the length of the stick being cut. Return minimum total cost to make all cuts.

### Examples

```
Input: n=7, cuts=[1,3,4,5]   Output: 16
Input: n=9, cuts=[5,6,1,4,2] Output: 22
```

---

## Intuition

> **🔑 Hook: "Interval DP on sorted cuts. dp[i][j] = min cost to make all cuts between cuts[i] and cuts[j]. Try each cut k in between — cost = length of current stick + subproblem costs."**

```
Add boundaries 0 and n to cuts array, sort it.
cuts = [0, 1, 3, 4, 5, 7]

dp[i][j] = min cost to cut stick from cuts[i] to cuts[j]
For each k between i and j:
  dp[i][j] = min{ dp[i][k] + dp[k][j] + (cuts[j] - cuts[i]) }
  
The (cuts[j] - cuts[i]) is the cost of the current cut.
```

---

## Approach 1 — Brute Force Recursion — Exponential

**Idea:** Try every order of cuts. Extremely slow.

```cpp
int minCost(int n, vector<int>& cuts) {
    cuts.push_back(0);
    cuts.push_back(n);
    sort(cuts.begin(), cuts.end());
    int m = cuts.size();
    return solve(cuts, 0, m - 1);
}

int solve(vector<int>& cuts, int i, int j) {
    if (j - i <= 1) return 0;  // No cuts needed in this range
    
    int res = INT_MAX;
    for (int k = i + 1; k < j; k++) {
        res = min(res, solve(cuts, i, k) + solve(cuts, k, j) + cuts[j] - cuts[i]);
    }
    return res;
}
```

| Time | Space |
|------|-------|
| Exponential | O(C) stack |

---

## Approach 2 — Memoization — O(C³)

```cpp
int minCost(int n, vector<int>& cuts) {
    cuts.push_back(0);
    cuts.push_back(n);
    sort(cuts.begin(), cuts.end());
    int m = cuts.size();
    vector<vector<int>> memo(m, vector<int>(m, -1));
    return solve(cuts, 0, m-1, memo);
}

int solve(vector<int>& cuts, int i, int j, vector<vector<int>>& memo) {
    if (j - i <= 1) return 0;
    if (memo[i][j] != -1) return memo[i][j];
    
    int res = INT_MAX;
    for (int k = i+1; k < j; k++)
        res = min(res, solve(cuts, i, k, memo) + solve(cuts, k, j, memo) + cuts[j] - cuts[i]);
    
    return memo[i][j] = res;
}
```

| Time | Space |
|------|-------|
| O(C³) | O(C²) |

---

## Approach 3 — Bottom-Up Interval DP — O(C³) ⭐ OPTIMAL

```cpp
int minCost(int n, vector<int>& cuts) {
    cuts.push_back(0);
    cuts.push_back(n);
    sort(cuts.begin(), cuts.end());
    
    int m = cuts.size();
    vector<vector<int>> dp(m, vector<int>(m, 0));
    
    for (int len = 2; len < m; len++) {
        for (int i = 0; i + len < m; i++) {
            int j = i + len;
            dp[i][j] = INT_MAX;
            for (int k = i + 1; k < j; k++) {
                dp[i][j] = min(dp[i][j], 
                    dp[i][k] + dp[k][j] + cuts[j] - cuts[i]);
            }
        }
    }
    
    return dp[0][m-1];
}
```

| Time | Space |
|------|-------|
| O(C³) | O(C²) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute recursion | Exponential | O(C) | TLE |
| Memoization | O(C³) | O(C²) | Top-down |
| Interval DP | O(C³) | O(C²) | Bottom-up optimal ⭐ |

---

## Similar Problems
- [Burst Balloons (LC #312)](https://leetcode.com/problems/burst-balloons/)
- [Matrix Chain Multiplication](https://www.geeksforgeeks.org/matrix-chain-multiplication-dp-8/)

## Related Patterns
- [Interval DP](../../Patterns/47_Interval_DP.md)

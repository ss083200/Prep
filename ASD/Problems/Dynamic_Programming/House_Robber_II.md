# House Robber II — LC #213

**Pattern:** Circular DP  
**Difficulty:** Medium  
**Companies:** Amazon, Google  
**Link:** [LeetCode #213](https://leetcode.com/problems/house-robber-ii/)

---

## Problem Statement

Houses arranged in a circle (first and last are adjacent). You cannot rob adjacent houses. Return max money you can rob.

### Examples

```
Input: nums = [2,3,2]    Output: 3  (rob house 2)
Input: nums = [1,2,3,1]  Output: 4  (rob house 1 + house 3)
```

---

## Intuition

> **🔑 Hook: "Break the circle: run House Robber I twice — once on nums[0..n-2] and once on nums[1..n-1]. Answer = max of both."**

Since first and last are adjacent, we can't rob both. So either we skip the last house or skip the first house — solve both linear cases and take max.

---

## Approach 1 — Brute Force Recursion — O(2^N)

**Idea:** Try all combinations of rob/skip for circular array. Since first and last are adjacent, we split into two linear problems.

```cpp
int rob(vector<int>& nums) {
    int n = nums.size();
    if (n == 1) return nums[0];
    // Break circle: either exclude last or exclude first
    return max(solve(nums, 0, n-2, 0), solve(nums, 1, n-1, 0));
}

// Standard House Robber I recursion on subarray [lo..hi]
int solve(vector<int>& nums, int lo, int hi, int i) {
    if (lo + i > hi) return 0;
    return max(solve(nums, lo, hi, i+1),                    // Skip
               nums[lo+i] + solve(nums, lo, hi, i+2));      // Rob
}
```

| Time | Space |
|------|-------|
| O(2^N) | O(N) stack |

---

## Approach 2 — Memoization — O(N)

```cpp
int rob(vector<int>& nums) {
    int n = nums.size();
    if (n == 1) return nums[0];
    return max(robMemo(nums, 0, n-2), robMemo(nums, 1, n-1));
}

int robMemo(vector<int>& nums, int lo, int hi) {
    vector<int> memo(hi - lo + 1, -1);
    return solve(nums, lo, hi, 0, memo);
}

int solve(vector<int>& nums, int lo, int hi, int i, vector<int>& memo) {
    if (lo + i > hi) return 0;
    if (memo[i] != -1) return memo[i];
    memo[i] = max(solve(nums, lo, hi, i+1, memo),
                  nums[lo+i] + solve(nums, lo, hi, i+2, memo));
    return memo[i];
}
```

| Time | Space |
|------|-------|
| O(N) | O(N) |

---

## Approach 3 — Bottom-Up DP Array — O(N)

```cpp
int rob(vector<int>& nums) {
    int n = nums.size();
    if (n == 1) return nums[0];
    return max(robLinear(nums, 0, n-2), robLinear(nums, 1, n-1));
}

int robLinear(vector<int>& nums, int lo, int hi) {
    int len = hi - lo + 1;
    if (len == 1) return nums[lo];
    vector<int> dp(len);
    dp[0] = nums[lo];
    dp[1] = max(nums[lo], nums[lo+1]);
    for (int i = 2; i < len; i++)
        dp[i] = max(dp[i-1], dp[i-2] + nums[lo+i]);
    return dp[len-1];
}
```

| Time | Space |
|------|-------|
| O(N) | O(N) |

---

## Approach 4 — Space Optimized — O(N) time, O(1) space ⭐ OPTIMAL

```cpp
int rob(vector<int>& nums) {
    int n = nums.size();
    if (n == 1) return nums[0];
    // Break the circle: can't rob both first AND last
    return max(robLinear(nums, 0, n-2), robLinear(nums, 1, n-1));
}

int robLinear(vector<int>& nums, int lo, int hi) {
    int prev2 = 0, prev1 = 0;
    for (int i = lo; i <= hi; i++) {
        int curr = max(prev1, prev2 + nums[i]);
        prev2 = prev1;
        prev1 = curr;
    }
    return prev1;
}
```

| Time | Space |
|------|-------|
| O(N) | O(1) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute recursion | O(2^N) | O(N) | TLE |
| Memoization | O(N) | O(N) | Top-down |
| DP array | O(N) | O(N) | Bottom-up |
| Space optimized | O(N) | O(1) | Optimal ⭐ |

---

## Similar Problems
- [House Robber (LC #198)](https://leetcode.com/problems/house-robber/)
- [House Robber III (LC #337)](https://leetcode.com/problems/house-robber-iii/)

## Related Patterns
- [DP Fibonacci / Climbing](../../Patterns/44_DP_Fibonacci_Climbing.md)

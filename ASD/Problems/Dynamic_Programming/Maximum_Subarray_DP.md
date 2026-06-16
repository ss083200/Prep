# Maximum Subarray — LC #53

**Pattern:** Kadane's Algorithm / DP  
**Difficulty:** Medium  
**Companies:** Amazon, Microsoft, Meta, Google  
**Link:** [LeetCode #53](https://leetcode.com/problems/maximum-subarray/)

---

## Problem Statement

Given an integer array `nums`, find the subarray with the largest sum, and return its sum.

### Examples

```
Input: nums = [-2,1,-3,4,-1,2,1,-5,4]   Output: 6  ([4,-1,2,1])
Input: nums = [1]                          Output: 1
Input: nums = [5,4,-1,7,8]                Output: 23
```

---

## Intuition

> **🔑 Hook: "Kadane's: At each element, either extend current subarray or start fresh. dp[i] = max(nums[i], dp[i-1] + nums[i])."**

```
nums:  -2   1  -3   4  -1   2   1  -5   4
dp:    -2   1  -2   4   3   5   6   1   5
                     ^               ^
                     start fresh     max = 6
```

---

## Approach 1 — Brute Force — O(N²)

**Idea:** Check sum of every subarray, keep max.

```cpp
int maxSubArray(vector<int>& nums) {
    int maxSum = INT_MIN;
    for (int i = 0; i < nums.size(); i++) {
        int sum = 0;
        for (int j = i; j < nums.size(); j++) {
            sum += nums[j];
            maxSum = max(maxSum, sum);
        }
    }
    return maxSum;
}
```

| Time | Space |
|------|-------|
| O(N²) | O(1) |

---

## Approach 2 — Divide & Conquer — O(N log N)

**Idea:** Max subarray is either in left half, right half, or crosses the middle. Solve recursively.

```cpp
int maxSubArray(vector<int>& nums) {
    return solve(nums, 0, nums.size() - 1);
}

int solve(vector<int>& nums, int lo, int hi) {
    if (lo == hi) return nums[lo];
    int mid = lo + (hi - lo) / 2;
    
    // Max crossing subarray
    int leftMax = INT_MIN, sum = 0;
    for (int i = mid; i >= lo; i--) { sum += nums[i]; leftMax = max(leftMax, sum); }
    int rightMax = INT_MIN; sum = 0;
    for (int i = mid+1; i <= hi; i++) { sum += nums[i]; rightMax = max(rightMax, sum); }
    
    return max({solve(nums, lo, mid), solve(nums, mid+1, hi), leftMax + rightMax});
}
```

| Time | Space |
|------|-------|
| O(N log N) | O(log N) stack |

---

## Approach 3 — Kadane's Algorithm (DP) — O(N) ⭐ OPTIMAL

**Intuition:** At each element, decide: extend current subarray OR start fresh from here. If previous sum drags us down (negative), start fresh.

```cpp
int maxSubArray(vector<int>& nums) {
    int maxSum = nums[0], currSum = nums[0];
    
    for (int i = 1; i < nums.size(); i++) {
        currSum = max(nums[i], currSum + nums[i]);  // Extend or restart
        maxSum = max(maxSum, currSum);
    }
    
    return maxSum;
}
```

| Time | Space |
|------|-------|
| O(N) | O(1) |

**DP interpretation:** dp[i] = max subarray ending at i = max(nums[i], dp[i-1]+nums[i]). Space optimized since we only need prev value.

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute force | O(N²) | O(1) | Check all subarrays |
| Divide & Conquer | O(N log N) | O(log N) | Recursive split |
| Kadane's | O(N) | O(1) | Optimal ⭐ |

---

## Similar Problems
- [Maximum Product Subarray (LC #152)](https://leetcode.com/problems/maximum-product-subarray/)
- [Max Circular Subarray (LC #918)](https://leetcode.com/problems/maximum-sum-circular-subarray/)

## Related Patterns
- [Kadane's Algorithm](../../Patterns/38_Kadane_Algorithm.md)

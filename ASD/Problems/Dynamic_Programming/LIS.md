# Longest Increasing Subsequence — LC #300

**Pattern:** 1D DP / Binary Search  
**Difficulty:** Medium  
**Companies:** Amazon, Google, Microsoft  
**Link:** [LeetCode #300](https://leetcode.com/problems/longest-increasing-subsequence/)

---

## Problem Statement

Given an integer array `nums`, return the length of the longest strictly increasing subsequence.

### Examples

```
Input:  nums = [10,9,2,5,3,7,101,18]
Output: 4 (subsequence: [2,3,7,101] or [2,5,7,101])

Input:  nums = [0,1,0,3,2,3]
Output: 4 (subsequence: [0,1,2,3])
```

### Constraints
- `1 <= nums.length <= 2500`
- `-10^4 <= nums[i] <= 10^4`

---

## Intuition

> **🔑 Hook: "O(N²) DP: dp[i] = longest ending at i, check all j < i. O(N log N): maintain 'tails' array — binary search for where each element fits."**

### O(N²) DP Approach

```
╔═══════════════════════════════════════════════════════════════════╗
║  dp[i] = length of LIS ending at index i                         ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  nums: [10, 9, 2, 5, 3, 7, 101, 18]                            ║
║  dp:   [ 1, 1, 1, 2, 2, 3,  4,   4]                            ║
║                                                                   ║
║  dp[5] (val=7): check all j < 5 where nums[j] < 7              ║
║    j=2 (val=2, dp=1): dp[5] = max(dp[5], 1+1) = 2             ║
║    j=3 (val=5, dp=2): dp[5] = max(2, 2+1) = 3                 ║
║    j=4 (val=3, dp=2): dp[5] = max(3, 2+1) = 3                 ║
║                                                                   ║
║  Answer = max(dp) = 4                                            ║
╚═══════════════════════════════════════════════════════════════════╝
```

### O(N log N) — Patience Sorting / Tails Array

```
╔═══════════════════════════════════════════════════════════════════╗
║  TAILS ARRAY — "smallest tail of all increasing subsequences     ║
║  of each length"                                                  ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  tails[i] = smallest ending element of all IS of length i+1     ║
║  tails is always sorted! → binary search                         ║
║                                                                   ║
║  nums: [10, 9, 2, 5, 3, 7, 101, 18]                            ║
║                                                                   ║
║  Process 10:  tails = [10]                                       ║
║  Process 9:   9 < 10, replace → tails = [9]                     ║
║  Process 2:   2 < 9, replace → tails = [2]                      ║
║  Process 5:   5 > 2, extend → tails = [2, 5]                    ║
║  Process 3:   3 > 2 but < 5, replace → tails = [2, 3]          ║
║  Process 7:   7 > 3, extend → tails = [2, 3, 7]                ║
║  Process 101: 101 > 7, extend → tails = [2, 3, 7, 101]         ║
║  Process 18:  18 > 7 but < 101, replace → tails = [2, 3, 7, 18]║
║                                                                   ║
║  Length of tails = 4 = LIS length ✓                              ║
║                                                                   ║
║  NOTE: tails doesn't store an actual LIS! Just its length.      ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — Brute Force Recursion — O(2^N)

**Idea:** For each element, decide include/exclude in subsequence. Track previous element to maintain increasing order.

```cpp
int lengthOfLIS(vector<int>& nums) {
    return solve(nums, 0, -1);
}

int solve(vector<int>& nums, int idx, int prevIdx) {
    if (idx == nums.size()) return 0;
    
    // Skip current element
    int skip = solve(nums, idx + 1, prevIdx);
    
    // Take current (if it's greater than prev)
    int take = 0;
    if (prevIdx == -1 || nums[idx] > nums[prevIdx])
        take = 1 + solve(nums, idx + 1, idx);
    
    return max(skip, take);
}
```

| Time | Space |
|------|-------|
| O(2^N) | O(N) stack |

---

## Approach 2 — O(N²) DP

```cpp
int lengthOfLIS(vector<int>& nums) {
    int n = nums.size();
    vector<int> dp(n, 1);  // Every element is a subsequence of length 1
    
    for (int i = 1; i < n; i++) {
        for (int j = 0; j < i; j++) {
            if (nums[j] < nums[i]) {
                dp[i] = max(dp[i], dp[j] + 1);
            }
        }
    }
    
    return *max_element(dp.begin(), dp.end());
}
```

| Time | Space |
|------|-------|
| O(N²) | O(N) |

---

## Approach 3 — O(N log N) Binary Search (Patience Sort) ⭐ OPTIMAL

```cpp
int lengthOfLIS(vector<int>& nums) {
    vector<int> tails;  // tails[i] = smallest tail of IS of length i+1
    
    for (int num : nums) {
        // Binary search: find first element in tails >= num
        auto it = lower_bound(tails.begin(), tails.end(), num);
        
        if (it == tails.end()) {
            tails.push_back(num);  // Extend: num is larger than all tails
        } else {
            *it = num;             // Replace: keep smallest possible tail
        }
    }
    
    return tails.size();
}
```

| Time | Space |
|------|-------|
| O(N log N) | O(N) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute recursion | O(2^N) | O(N) | Include/exclude |
| DP | O(N²) | O(N) | Classic DP |
| Binary Search | O(N log N) | O(N) | Optimal ⭐ |

---

## Similar Problems
- [Longest String Chain (LC #1048)](https://leetcode.com/problems/longest-string-chain/)
- [Russian Doll Envelopes (LC #354)](https://leetcode.com/problems/russian-doll-envelopes/) — 2D LIS
- [Number of LIS (LC #673)](https://leetcode.com/problems/number-of-longest-increasing-subsequence/)

## Related Patterns
- [DP LIS](../../Patterns/47_DP_LIS.md)

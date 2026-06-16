# Target Sum — LC #494

**Pattern:** DP / Subset Sum  
**Difficulty:** Medium  
**Companies:** Meta, Amazon, Google  
**Link:** [LeetCode #494](https://leetcode.com/problems/target-sum/)

---

## Problem Statement

Given array `nums` and integer `target`, assign `+` or `-` to each element. Return the number of ways to achieve `target`.

### Examples

```
Input: nums = [1,1,1,1,1], target = 3   Output: 5
  → -1+1+1+1+1, +1-1+1+1+1, +1+1-1+1+1, +1+1+1-1+1, +1+1+1+1-1
```

---

## 🔑 Core Intuition — The Mathematical Transformation

> "Don't think +/- assignment. Transform it: split array into P (positive set) and N (negative set). P - N = target, P + N = sum → P = (sum+target)/2. Now it's just: COUNT subsets summing to P!"

```
╔═══════════════════════════════════════════════════════════════════╗
║  WHY SUBSET SUM?                                                  ║
║                                                                   ║
║  Let P = set of numbers assigned +                               ║
║  Let N = set of numbers assigned -                               ║
║                                                                   ║
║  P - N = target                                                  ║
║  P + N = sum (total of all numbers)                              ║
║                                                                   ║
║  Adding: 2P = sum + target → P = (sum + target) / 2             ║
║                                                                   ║
║  Problem reduces to: how many subsets sum to P?                  ║
║  This is 0/1 knapsack COUNTING variant!                          ║
║                                                                   ║
║  Edge cases:                                                      ║
║  - (sum + target) is ODD → impossible → return 0                ║
║  - |target| > sum → impossible → return 0                       ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — Brute Force Recursion — O(2^N)

**Idea:** For each number, try + or -. Count combinations reaching target.

```cpp
int findTargetSumWays(vector<int>& nums, int target) {
    return solve(nums, 0, target);
}

int solve(vector<int>& nums, int idx, int remaining) {
    if (idx == nums.size())
        return remaining == 0 ? 1 : 0;
    
    return solve(nums, idx + 1, remaining - nums[idx]) +  // Assign +
           solve(nums, idx + 1, remaining + nums[idx]);    // Assign -
}
```

| Time | Space |
|------|-------|
| O(2^N) | O(N) stack |

---

## Approach 2 — Memoization — O(N × sum)

**Intuition:** State = (index, current_sum). Cache results.

```cpp
int findTargetSumWays(vector<int>& nums, int target) {
    int n = nums.size();
    map<pair<int,int>, int> memo;
    return solve(nums, 0, target, memo);
}

int solve(vector<int>& nums, int idx, int rem, map<pair<int,int>, int>& memo) {
    if (idx == nums.size()) return rem == 0 ? 1 : 0;
    
    auto key = make_pair(idx, rem);
    if (memo.count(key)) return memo[key];
    
    memo[key] = solve(nums, idx+1, rem - nums[idx], memo) +
                solve(nums, idx+1, rem + nums[idx], memo);
    return memo[key];
}
```

| Time | Space |
|------|-------|
| O(N × sum) | O(N × sum) |

---

## Approach 3 — Subset Sum DP (Transformed) — O(N × P) ⭐ OPTIMAL

```cpp
int findTargetSumWays(vector<int>& nums, int target) {
    int sum = accumulate(nums.begin(), nums.end(), 0);
    
    // Edge cases: impossible configurations
    if ((sum + target) % 2 != 0 || abs(target) > sum) return 0;
    
    int P = (sum + target) / 2;  // Subset sum target
    
    // Count subsets that sum to P (0/1 knapsack counting)
    vector<int> dp(P + 1, 0);
    dp[0] = 1;  // One way to make sum 0: empty subset
    
    for (int num : nums) {
        for (int j = P; j >= num; j--) {  // Reverse for 0/1 (each item once)
            dp[j] += dp[j - num];
        }
    }
    
    return dp[P];
}
```

| Time | Space |
|------|-------|
| O(N × P) where P = (sum+target)/2 | O(P) |

---

## Visual Dry Run

```
nums = [1,1,1,1,1], target = 3
sum = 5, P = (5+3)/2 = 4

Count subsets summing to 4 (choose 4 ones to be +, 1 to be -):
  +1+1+1+1-1 = 3 ✓ (4 ways to choose which one gets -)
  That's C(5,4) = 5 ways ✓

dp after processing each 1:
  [1,0,0,0,0] → [1,1,0,0,0] → [1,2,1,0,0] → [1,3,3,1,0] → [1,4,6,4,1] → dp[4]=5? 
  Wait: actually with all zeros allowed...
  
Actually: dp[0]=1, process num=1 five times:
  After 1st: [1,1,0,0,0]
  After 2nd: [1,2,1,0,0]
  After 3rd: [1,3,3,1,0]
  After 4th: [1,4,6,4,1]
  After 5th: [1,5,10,10,5]
  
dp[4] = 5 ✓
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute recursion | O(2^N) | O(N) | TLE for N > 20 |
| Memoization | O(N × sum) | O(N × sum) | Works but heavy |
| Subset sum DP | O(N × P) | O(P) | Optimal ⭐ |

---

## Similar Problems
- [Partition Equal Subset Sum (LC #416)](https://leetcode.com/problems/partition-equal-subset-sum/)
- [Last Stone Weight II (LC #1049)](https://leetcode.com/problems/last-stone-weight-ii/)

## Related Patterns
- [Knapsack](../../Patterns/45_Knapsack.md)

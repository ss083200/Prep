# Minimum Size Subarray Sum — LC #209

**Pattern:** Variable Sliding Window  
**Difficulty:** Medium  
**Companies:** Meta, Amazon  
**Link:** [LeetCode #209](https://leetcode.com/problems/minimum-size-subarray-sum/)

---

## Problem Statement

Given an array of positive integers `nums` and a positive integer `target`, return the **minimal length** of a subarray whose sum is greater than or equal to `target`. If there is no such subarray, return `0` instead.

### Examples

**Example 1:**
```
Input: target = 7, nums = [2, 3, 1, 2, 4, 3]
Output: 2
Explanation: The subarray [4, 3] has minimal length = 2 with sum = 7 >= 7.
```

**Example 2:**
```
Input: target = 4, nums = [1, 4, 4]
Output: 1
Explanation: The subarray [4] has sum = 4 >= 4.
```

**Example 3:**
```
Input: target = 11, nums = [1, 1, 1, 1, 1, 1, 1, 1]
Output: 0
Explanation: No subarray sums to 11.
```

### Constraints
- `1 <= target <= 10⁹`
- `1 <= nums.length <= 10⁵`
- `1 <= nums[i] <= 10⁴`

**Follow-up:** O(N log N) solution using binary search on prefix sums.

---

## Intuition

Since all elements are **positive**, the sum increases as we expand and decreases as we shrink. This monotonicity enables a sliding window:
1. Expand right to increase the sum.
2. Once `sum >= target`, shrink from left to find the shortest valid window.
3. Each time we shrink successfully, update the minimum length.

**Why sliding window works here but not for arrays with negatives:** With negatives, shrinking doesn't guarantee the sum decreases, so you can't prune the search space.

---

## Optimal — O(N) time, O(1) space

```cpp
int minSubArrayLen(int target, vector<int>& nums) {
    int l = 0, sum = 0, best = INT_MAX;
    for (int r = 0; r < (int)nums.size(); r++) {
        sum += nums[r];
        while (sum >= target) {
            best = min(best, r - l + 1);
            sum -= nums[l++];
        }
    }
    return best == INT_MAX ? 0 : best;
}
```

### Dry Run
```
target = 7, nums = [2, 3, 1, 2, 4, 3]

r=0: sum=2 < 7
r=1: sum=5 < 7
r=2: sum=6 < 7
r=3: sum=8 >= 7 → best=4 (window [2,3,1,2])
  shrink: sum=8-2=6 < 7. l=1. 
r=4: sum=6+4=10 >= 7 → best=min(4, 4)=4 (window [3,1,2,4])
  shrink: sum=10-3=7 >= 7 → best=min(4, 3)=3 (window [1,2,4])
  shrink: sum=7-1=6 < 7. l=3.
r=5: sum=6+3=9 >= 7 → best=min(3, 3)=3 (window [2,4,3])
  shrink: sum=9-2=7 >= 7 → best=min(3, 2)=2 (window [4,3]) ✓
  shrink: sum=7-4=3 < 7. l=5.

Result: 2 ✓
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Optimal | O(N) | O(1) |

Each element enters and leaves the window at most once → amortized O(N).

---

## Similar Problems
- Maximum Subarray (LC #53) — Kadane's (different technique, allows negatives)
- Subarray Product Less Than K (LC #713)
- Longest Subarray After Deleting One Element (LC #1493)

---

## Related Patterns
- [Sliding Window](../../Patterns/02_Sliding_Window.md)

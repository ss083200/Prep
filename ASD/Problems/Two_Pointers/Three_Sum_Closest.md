# Three Sum Closest — LC #16

**Pattern:** Sort + Two Pointers  
**Difficulty:** Medium  
**Companies:** Amazon, Meta  
**Link:** [LeetCode #16](https://leetcode.com/problems/3sum-closest/)

---

## Problem Statement

Given an integer array `nums` of length `n` and an integer `target`, find three integers in `nums` such that the sum is **closest** to `target`.

Return the sum of the three integers.

You may assume that each input would have **exactly one solution**.

### Examples

**Example 1:**
```
Input: nums = [-1, 2, 1, -4], target = 1
Output: 2
Explanation: The sum that is closest to target is 2 = (-1) + 2 + 1.
```

**Example 2:**
```
Input: nums = [0, 0, 0], target = 1
Output: 0
Explanation: The sum closest to 1 is 0.
```

### Constraints
- `3 <= nums.length <= 500`
- `-1000 <= nums[i] <= 1000`
- `-10⁴ <= target <= 10⁴`

---

## Intuition

Same framework as 3Sum, but instead of looking for sum == 0, we track which sum has the smallest absolute difference from `target`.

1. Sort the array.
2. Fix one element, use two pointers on the remainder.
3. At each step, update `closest` if `|sum - target|` improves.
4. Move pointers based on whether `sum < target` (need larger) or `sum > target` (need smaller).
5. If `sum == target`, return immediately (can't get closer than 0 difference).

---

## Optimal — O(N²) time

```cpp
int threeSumClosest(vector<int>& nums, int target) {
    sort(nums.begin(), nums.end());
    int closest = nums[0] + nums[1] + nums[2];
    for (int i = 0; i < (int)nums.size() - 2; i++) {
        int l = i + 1, r = nums.size() - 1;
        while (l < r) {
            int sum = nums[i] + nums[l] + nums[r];
            if (abs(sum - target) < abs(closest - target))
                closest = sum;
            if (sum < target) l++;
            else if (sum > target) r--;
            else return target;   // exact match, distance = 0
        }
    }
    return closest;
}
```

### Dry Run
```
nums = [-1, 2, 1, -4], target = 1
After sort: [-4, -1, 1, 2]
closest = -4 + (-1) + 1 = -4

i=0 (nums[i]=-4):
  l=1(-1), r=3(2): sum = -4-1+2 = -3, |−3−1|=4 < |−4−1|=5 → closest=-3
                    sum < target → l++
  l=2(1), r=3(2): sum = -4+1+2 = -1, |−1−1|=2 < 4 → closest=-1
                   sum < target → l++
  l=3 >= r → done

i=1 (nums[i]=-1):
  l=2(1), r=3(2): sum = -1+1+2 = 2, |2−1|=1 < 2 → closest=2
                   sum > target → r--
  l=2 >= r → done

i=2: only 1 element left, skip

Return closest = 2 ✓
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Optimal | O(N²) | O(1) (O(log N) for sort) |

---

## Similar Problems
- 3Sum (LC #15)
- 4Sum (LC #18)
- 3Sum Smaller (LC #259)

---

## Related Patterns
- [Two Pointers](../../Patterns/01_Two_Pointers.md)

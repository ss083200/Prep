# Binary Search — LC #704

**Pattern:** Standard Binary Search  
**Difficulty:** Easy  
**Companies:** Amazon, Microsoft  
**Link:** [LeetCode #704](https://leetcode.com/problems/binary-search/)

---

## Problem Statement

Given an array of integers `nums` which is sorted in ascending order, and an integer `target`, write a function to search `target` in `nums`. If `target` exists, then return its index. Otherwise, return `-1`.

You must write an algorithm with O(log n) runtime complexity.

### Examples

**Example 1:**
```
Input: nums = [-1, 0, 3, 5, 9, 12], target = 9
Output: 4
Explanation: 9 exists in nums and its index is 4.
```

**Example 2:**
```
Input: nums = [-1, 0, 3, 5, 9, 12], target = 2
Output: -1
Explanation: 2 does not exist in nums so return -1.
```

### Constraints
- `1 <= nums.length <= 10⁴`
- `-10⁴ < nums[i], target < 10⁴`
- All integers in `nums` are **unique**.
- `nums` is sorted in ascending order.

---

## Intuition

> **🔑 Hook: "Open the dictionary in the middle."**
> Looking up a word, you don't read page by page — you flip to the middle, see if you've gone too far or not far enough, and throw away half the book. Repeat. That's binary search.

Binary search halves the search space each iteration by comparing the middle element with the target:

```
nums = [-1, 0, 3, 5, 9, 12]   target = 9

         l              m              r
      [ -1   0   3   5   9   12 ]
                    ↑m = 3
   3 < 9  →  target is to the RIGHT  →  throw away left half (l = m+1)

                         l    m    r
      [ .   .   .   5   9   12 ]
                    ↑m = 9  →  FOUND ✓
```

The rule at each step:
- `nums[mid] == target` → **found**.
- `nums[mid] < target` → target is bigger → search the **right** half.
- `nums[mid] > target` → target is smaller → search the **left** half.

Every comparison deletes half the candidates: 6 → 3 → 1. So N elements take only `log₂ N` steps (1,000,000 elements → just ~20 checks).

**Why `l + (r - l) / 2` instead of `(l + r) / 2`?** If `l` and `r` are both near INT_MAX, `l + r` overflows. `l + (r - l)/2` computes the same midpoint without ever adding two large numbers.

---

## Optimal — O(log N) time, O(1) space

```cpp
int search(vector<int>& nums, int target) {
    int l = 0, r = nums.size() - 1;
    while (l <= r) {
        int m = l + (r - l) / 2;
        if (nums[m] == target) return m;
        else if (nums[m] < target) l = m + 1;
        else r = m - 1;
    }
    return -1;
}
```

### Dry Run
```
nums = [-1, 0, 3, 5, 9, 12], target = 9

l=0, r=5: m=2, nums[2]=3 < 9 → l=3
l=3, r=5: m=4, nums[4]=9 == 9 → return 4 ✓
```

### Template: `l <= r` vs `l < r`
- `l <= r`: Search for exact match. Loop exits when space is empty.
- `l < r`: Search for boundary (lower_bound). Loop exits when l == r (converged).

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Optimal | O(log N) | O(1) |

---

## Related Patterns
- [Binary Search](../../Patterns/03_Binary_Search.md)

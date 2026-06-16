# Search Insert Position — LC #35

**Pattern:** Lower Bound (Binary Search on Boundary)  
**Difficulty:** Easy  
**Companies:** Amazon  
**Link:** [LeetCode #35](https://leetcode.com/problems/search-insert-position/)

---

## Problem Statement

Given a sorted array of distinct integers and a target value, return the index if the target is found. If not, return the index where it would be if it were inserted in order.

You must write an algorithm with O(log n) runtime complexity.

### Examples

**Example 1:**
```
Input: nums = [1,3,5,6], target = 5
Output: 2
```

**Example 2:**
```
Input: nums = [1,3,5,6], target = 2
Output: 1   (would slot between 1 and 3)
```

**Example 3:**
```
Input: nums = [1,3,5,6], target = 7
Output: 4   (goes at the very end)
```

### Constraints
- `1 <= nums.length <= 10⁴`
- `-10⁴ <= nums[i] <= 10⁴`
- `nums` contains **distinct** values sorted in ascending order.
- `-10⁴ <= target <= 10⁴`

---

## Intuition

> **🔑 Hook: "Find the first seat too big for me."**
> The answer is simply the index of the **first element ≥ target** — that's exactly where target belongs (whether it's already there or needs to squeeze in). This is the textbook `lower_bound`.

```
nums = [1, 3, 5, 6]   target = 2

        1     3     5     6
       <2   >=2 ←first    
        |     ↑
        |   answer index = 1   (2 slides in here)
      smaller │ bigger-or-equal
```

We search the half-open range `[0, n]` (note: `r = n`, one past the end, so target larger than everything returns `n`). We shrink toward the first position whose value is **not less than** target.

---

## Optimal — O(log N)

```cpp
int searchInsert(vector<int>& nums, int target) {
    int l = 0, r = nums.size();        // r = n (one PAST the end) so 'insert at end' works
    while (l < r) {                    // converge to the boundary index
        int m = l + (r - l) / 2;
        if (nums[m] < target)
            l = m + 1;    // m is too small → answer is strictly right of m
        else
            r = m;        // nums[m] >= target → m is a candidate → keep it, look left
    }
    return l;             // first index where nums[l] >= target (== insert position)
}
```

**Why `r = nums.size()` not `size()-1`?** If target is larger than every element, the insert index is `n`. Starting `r` at `n` lets the answer reach that spot.

### Dry Run — `nums = [1,3,5,6]`, `target = 2`

```
[1  3  5  6]   l=0, r=4
    ↑m=2   nums[2]=5 >= 2 → r = 2

[1  3]         l=0, r=2
 ↑m=1     nums[1]=3 >= 2 → r = 1

[1]            l=0, r=1
 ↑m=0     nums[0]=1 < 2  → l = 1

 l == r == 1 → return 1 ✓
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Optimal | O(log N) | O(1) |

---

## Similar Problems
- First Bad Version (LC #278)
- Find First and Last Position (LC #34)

---

## Related Patterns
- [Binary Search](../../Patterns/03_Binary_Search.md)

# Find First and Last Position of Element — LC #34

**Pattern:** Lower Bound / Upper Bound  
**Difficulty:** Medium  
**Companies:** Amazon, Google  
**Link:** [LeetCode #34](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/)

---

## Problem Statement

Given an array of integers `nums` sorted in non-decreasing order, find the starting and ending position of a given `target` value.

If `target` is not found in the array, return `[-1, -1]`.

You must write an algorithm with O(log n) runtime complexity.

### Examples

**Example 1:**
```
Input: nums = [5,7,7,8,8,10], target = 8
Output: [3,4]
```

**Example 2:**
```
Input: nums = [5,7,7,8,8,10], target = 6
Output: [-1,-1]
```

**Example 3:**
```
Input: nums = [], target = 0
Output: [-1,-1]
```

### Constraints
- `0 <= nums.length <= 10⁵`
- `-10⁹ <= nums[i] <= 10⁹`
- `nums` is a non-decreasing array.
- `-10⁹ <= target <= 10⁹`

---

## Intuition

> **🔑 Hook: "Find the left wall and the right wall."**
> Duplicates of the target form a block. We run binary search twice: once to find the **first** occurrence (left wall), once to find the **last** (right wall).

```
nums = [5, 7, 7, 8, 8, 10]   target = 8
                  ╓──────╛
 indices: 0  1  2  3  4   5
                 ↑     ↑
              first   last      → answer [3, 4]
```

**Clever trick:** the *last* index of `target` equals `lowerBound(target + 1) - 1` — the position just before where `target+1` would start.

```
lowerBound(8)   → index 3  (first element >= 8)
lowerBound(9)   → index 5  (first element >= 9)
last            → 5 - 1 = 4 ✓
```

---

## Optimal — O(log N)

```cpp
vector<int> searchRange(vector<int>& nums, int target) {
    int first = lowerBound(nums, target);        // first index with value >= target
    // If target isn't present, first is out of range or points to a bigger value.
    if (first == (int)nums.size() || nums[first] != target)
        return {-1, -1};
    int last = lowerBound(nums, target + 1) - 1;  // last index of target
    return {first, last};
}

// Standard lower_bound: first index i with nums[i] >= target (or n if none)
int lowerBound(vector<int>& nums, int target) {
    int l = 0, r = nums.size();    // r = n so 'not found' returns n
    while (l < r) {
        int m = l + (r - l) / 2;
        if (nums[m] < target) l = m + 1;   // too small → go right
        else r = m;                        // candidate → keep, go left
    }
    return l;
}
```

### Dry Run — `nums = [5,7,7,8,8,10]`, `target = 8`

```
lowerBound(8):
  [5 7 7 8 8 10]  l=0,r=6  m=3 nums[3]=8 >=8 → r=3
  [5 7 7]         l=0,r=3  m=1 nums[1]=7 <8  → l=2
  [7]             l=2,r=3  m=2 nums[2]=7 <8  → l=3
  l==r==3  → first = 3

lowerBound(9):
  ... converges to index 5  → last = 5 - 1 = 4

Return [3, 4] ✓
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Two binary searches | O(log N) | O(1) |

---

## Similar Problems
- Search Insert Position (LC #35)
- First Bad Version (LC #278)

---

## Related Patterns
- [Binary Search](../../Patterns/03_Binary_Search.md)

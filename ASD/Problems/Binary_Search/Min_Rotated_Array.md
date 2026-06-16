# Find Minimum in Rotated Sorted Array — LC #153

**Pattern:** Modified Binary Search  
**Difficulty:** Medium  
**Companies:** Amazon, Microsoft  
**Link:** [LeetCode #153](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/)

---

## Problem Statement

Suppose an array of length `n` sorted in ascending order is **rotated** between 1 and n times. Given the sorted rotated array `nums` of **unique** elements, return the minimum element of this array.

You must write an algorithm that runs in O(log n) time.

### Examples

**Example 1:**
```
Input: nums = [3,4,5,1,2]
Output: 1
Explanation: original was [1,2,3,4,5], rotated 3 times.
```

**Example 2:**
```
Input: nums = [4,5,6,7,0,1,2]
Output: 0
```

**Example 3:**
```
Input: nums = [11,13,15,17]
Output: 11   (not rotated / rotated n times)
```

### Constraints
- `n == nums.length`
- `1 <= n <= 5000`
- `-5000 <= nums[i] <= 5000`
- All integers of `nums` are **unique**.
- `nums` is sorted and rotated between 1 and n times.

---

## Intuition

> **🔑 Hook: "The minimum is the bottom of the cliff."**
> A rotated sorted array is two ascending ramps with one drop. The minimum sits right at the bottom of that drop. Compare `nums[m]` with `nums[r]` to learn which side the cliff is on.

```
nums = [4, 5, 6, 7, 0, 1, 2]

  7 |        ●                 high ramp
  6 |     ●  |
  5 |  ●     |
  4 |●       | │← cliff
  2 |        | |        ●
  1 |        | |     ●
  0 |        | |●  ← MINIMUM (bottom of cliff)
    +----------------------
     0  1  2  3  4  5  6

Rule (compare mid to RIGHT end):
  nums[m] > nums[r]  → cliff is to the RIGHT of m → min in (m, r]  → l = m+1
  nums[m] <= nums[r] → right side is clean/sorted   → min at m or LEFT → r = m
```

We compare to `nums[r]` (not `nums[l]`) because the right end is the reliable anchor for locating the drop.

---

## Optimal — O(log N)

```cpp
int findMin(vector<int>& nums) {
    int l = 0, r = nums.size() - 1;
    while (l < r) {                    // converge onto the minimum
        int m = l + (r - l) / 2;
        if (nums[m] > nums[r])
            l = m + 1;    // m sits on the high ramp → min is strictly to the right
        else
            r = m;        // m could BE the min (right part is sorted) → keep m, go left
    }
    return nums[l];       // l == r → index of the minimum
}
```

**Why compare with `nums[r]` and not `nums[l]`?** With `nums[l]`, a non-rotated array (`[1,2,3]`) would mislead the comparison. `nums[r]` cleanly distinguishes "on the high ramp" from "already in the low ramp."

### Dry Run — `nums = [4,5,6,7,0,1,2]`

```
l=0, r=6   m=3  nums[3]=7 > nums[6]=2 → high ramp → l = 4
l=4, r=6   m=5  nums[5]=1 < nums[6]=2 → low ramp  → r = 5
l=4, r=5   m=4  nums[4]=0 < nums[5]=1 → low ramp  → r = 4
l == r == 4 → return nums[4] = 0 ✓
```

---

## Variant — LC #154 (with duplicates)
When `nums[m] == nums[r]` we can't tell which side the cliff is on, so shrink safely with `r--`. Worst case becomes O(N).

```cpp
if (nums[m] > nums[r]) l = m + 1;
else if (nums[m] < nums[r]) r = m;
else r--;   // duplicates: nudge the right boundary in
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Unique (LC #153) | O(log N) | O(1) |
| Duplicates (LC #154) | O(N) worst | O(1) |

---

## Similar Problems
- Search in Rotated Sorted Array (LC #33)
- Find Peak Element (LC #162)

---

## Related Patterns
- [Binary Search](../../Patterns/03_Binary_Search.md)

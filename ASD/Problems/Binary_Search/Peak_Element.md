# Find Peak Element — LC #162

**Pattern:** Binary Search on Condition (Slope)
**Difficulty:** Medium
**Companies:** Google, Amazon
**Link:** [LeetCode #162](https://leetcode.com/problems/find-peak-element/)

---

## Problem Statement

A peak element is an element that is strictly greater than its neighbors.

Given a 0-indexed integer array `nums`, find a peak element, and return its index. If the array contains multiple peaks, return the index to **any** of the peaks.

You may imagine that `nums[-1] = nums[n] = -∞`. In other words, an element is always considered to be strictly greater than a neighbor that is outside the array.

You must write an algorithm that runs in O(log n) time.

### Examples

**Example 1:**

```
Input: nums = [1,2,3,1]
Output: 2
Explanation: 3 is a peak element, its index is 2.
```

**Example 2:**

```
Input: nums = [1,2,1,3,5,6,4]
Output: 5
Explanation: Index 1 (peak 2) or index 5 (peak 6) are both valid.
```

### Constraints

- `1 <= nums.length <= 1000`
- `-2³¹ <= nums[i] <= 2³¹ - 1`
- `nums[i] != nums[i + 1]` for all valid `i`.

---

## Intuition

> **🔑 Hook: "Always walk uphill — you must hit a summit."**
> If the slope at `mid` goes **up** (`nums[m] < nums[m+1]`), a peak must lie to the **right**. If it goes **down**, a peak lies at `m` or to the **left**. Walking uphill in a bounded array guarantees you reach a peak.

```
nums = [1, 2, 1, 3, 5, 6, 4]

value
  6 |               ●  ← peak
  5 |            ●  |
  3 |         ●  |  |   ●
  2 |   ●     |  |  |   |
  1 |●  |  ●  |  |  |   |
    +---------------------- index
     0  1  2  3  4  5   6

At mid, look at the slope:
   nums[m] < nums[m+1]  ↑ uphill → peak is to the RIGHT (l = m+1)
   nums[m] > nums[m+1]  ↓ downhill→ peak is HERE or LEFT (r = m)
```

The ∞ boundaries guarantee a peak always exists, so we never run off the edge.

---

## Optimal — O(log N)

```cpp
int findPeakElement(vector<int>& nums) {
    int l = 0, r = nums.size() - 1;
    while (l < r) {                       // converge to a single peak index
        int m = l + (r - l) / 2;
        if (nums[m] > nums[m + 1])
            r = m;        // downhill ahead → peak is m itself or to its left
        else
            l = m + 1;    // uphill ahead → a higher element exists to the right
    }
    return l;             // l == r points at a peak
}
```

**Why is `m + 1` always safe?** The loop runs only while `l < r`, so `m < r`, meaning `m + 1 <= r` is a valid index. No out-of-bounds.

### Dry Run — `nums = [1,2,1,3,5,6,4]`

```
l=0, r=6   m=3  nums[3]=3 < nums[4]=5  uphill → l = 4
l=4, r=6   m=5  nums[5]=6 > nums[6]=4  downhill → r = 5
l=4, r=5   m=4  nums[4]=5 < nums[5]=6  uphill → l = 5
l == r == 5 → return 5  (nums[5]=6 is a peak) ✓
```

---

## Complexity

| Approach | Time     | Space |
| -------- | -------- | ----- |
| Optimal  | O(log N) | O(1)  |

---

## Similar Problems

- Peak Index in a Mountain Array (LC #852)
- Find Minimum in Rotated Sorted Array (LC #153)

---

## Related Patterns

- [Binary Search](../../Patterns/03_Binary_Search.md)

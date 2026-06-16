# Move Zeroes — LC #283

**Pattern:** Two Pointers (Same Direction)  
**Difficulty:** Easy  
**Companies:** Meta, Amazon  
**Link:** [LeetCode #283](https://leetcode.com/problems/move-zeroes/)

---

## Problem Statement

Given an integer array `nums`, move all `0`'s to the end of it while maintaining the relative order of the non-zero elements.

**Note:** You must do this in-place without making a copy of the array.

### Examples

**Example 1:**
```
Input: nums = [0, 1, 0, 3, 12]
Output: [1, 3, 12, 0, 0]
```

**Example 2:**
```
Input: nums = [0]
Output: [0]
```

### Constraints
- `1 <= nums.length <= 10⁴`
- `-2³¹ <= nums[i] <= 2³¹ - 1`

**Follow-up:** Could you minimize the total number of operations done?

---

## Intuition

Think of this as a partitioning problem: non-zero elements should come first, zeros last.

Use a **read/write pointer** technique:
- `slow` (write pointer) tracks where the next non-zero element should be placed.
- `fast` (read pointer) scans through the array looking for non-zero elements.

Every time `fast` finds a non-zero, swap it with position `slow` and advance `slow`. This guarantees:
1. Everything before `slow` is non-zero and in original relative order.
2. Everything between `slow` and `fast` is zero.

---

## Optimal — O(N) time, O(1) space

```cpp
void moveZeroes(vector<int>& nums) {
    int slow = 0;
    for (int fast = 0; fast < (int)nums.size(); fast++) {
        if (nums[fast] != 0) {
            swap(nums[slow], nums[fast]);
            slow++;
        }
    }
}
```

### Dry Run
```
nums = [0, 1, 0, 3, 12]
       s
       f

fast=0: nums[0]=0, skip
fast=1: nums[1]=1≠0, swap(nums[0], nums[1]) → [1, 0, 0, 3, 12], slow=1
fast=2: nums[2]=0, skip
fast=3: nums[3]=3≠0, swap(nums[1], nums[3]) → [1, 3, 0, 0, 12], slow=2
fast=4: nums[4]=12≠0, swap(nums[2], nums[4]) → [1, 3, 12, 0, 0], slow=3

Result: [1, 3, 12, 0, 0] ✓
```

### Why swap instead of overwrite?
Swap preserves the zero at the `slow` position, pushing it forward. This avoids a second pass to fill zeros at the end.

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Optimal | O(N) | O(1) |

---

## Similar Problems
- Remove Element (LC #27)
- Remove Duplicates from Sorted Array (LC #26)
- Sort Colors (LC #75)

---

## Related Patterns
- [Two Pointers](../../Patterns/01_Two_Pointers.md)
- [Dutch National Flag](../../Patterns/06_Dutch_National_Flag.md)

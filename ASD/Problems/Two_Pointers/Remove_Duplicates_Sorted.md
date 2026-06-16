# Remove Duplicates from Sorted Array — LC #26

**Pattern:** Two Pointers (Same Direction)  
**Difficulty:** Easy  
**Companies:** Amazon, Microsoft  
**Link:** [LeetCode #26](https://leetcode.com/problems/remove-duplicates-from-sorted-array/)

---

## Problem Statement

Given an integer array `nums` sorted in non-decreasing order, remove the duplicates in-place such that each unique element appears only once. The relative order of the elements should be kept the same.

Return `k` after placing the final result in the first `k` slots of `nums`.

Do not allocate extra space for another array. You must do this by modifying the input array in-place with O(1) extra memory.

### Examples

**Example 1:**
```
Input: nums = [1, 1, 2]
Output: 2, nums = [1, 2, _]
Explanation: Function returns k=2 with first two elements being 1 and 2.
It doesn't matter what's left beyond position k.
```

**Example 2:**
```
Input: nums = [0, 0, 1, 1, 1, 2, 2, 3, 3, 4]
Output: 5, nums = [0, 1, 2, 3, 4, _, _, _, _, _]
```

### Constraints
- `1 <= nums.length <= 3 × 10⁴`
- `-100 <= nums[i] <= 100`
- `nums` is sorted in non-decreasing order.

---

## Intuition

Since the array is sorted, duplicates are adjacent. Use a **slow/fast pointer**:
- `slow` marks the position of the last unique element written.
- `fast` scans ahead. When `nums[fast] != nums[slow]`, we've found a new unique element → place it at `slow + 1`.

This is the classic "overwrite in-place" technique for sorted arrays.

---

## Optimal — O(N) time, O(1) space

```cpp
int removeDuplicates(vector<int>& nums) {
    if (nums.empty()) return 0;
    int slow = 0;
    for (int fast = 1; fast < (int)nums.size(); fast++) {
        if (nums[fast] != nums[slow]) {
            slow++;
            nums[slow] = nums[fast];
        }
    }
    return slow + 1;
}
```

### Dry Run
```
nums = [0, 0, 1, 1, 1, 2, 2, 3, 3, 4]
        s  f

fast=1: nums[1]=0 == nums[0]=0, skip
fast=2: nums[2]=1 != nums[0]=0, slow=1, nums[1]=1 → [0,1,1,1,1,2,2,3,3,4]
fast=3: nums[3]=1 == nums[1]=1, skip
fast=4: nums[4]=1 == nums[1]=1, skip
fast=5: nums[5]=2 != nums[1]=1, slow=2, nums[2]=2 → [0,1,2,1,1,2,2,3,3,4]
fast=6: nums[6]=2 == nums[2]=2, skip
fast=7: nums[7]=3 != nums[2]=2, slow=3, nums[3]=3
fast=8: nums[8]=3 == nums[3]=3, skip
fast=9: nums[9]=4 != nums[3]=3, slow=4, nums[4]=4

Return slow+1 = 5. nums = [0, 1, 2, 3, 4, ...] ✓
```

---

## Variant — Remove Duplicates II (LC #80): Allow at most 2 of each

```cpp
int removeDuplicates(vector<int>& nums) {
    int k = 0;
    for (int x : nums)
        if (k < 2 || x != nums[k - 2])
            nums[k++] = x;
    return k;
}
```

**Explanation:** We allow writing `x` if either we haven't written 2 elements yet, or `x` differs from the element two positions back. This generalizes to "allow at most N" by changing `2` to `N`.

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Optimal | O(N) | O(1) |

---

## Similar Problems
- Remove Element (LC #27)
- Move Zeroes (LC #283)

---

## Related Patterns
- [Two Pointers](../../Patterns/01_Two_Pointers.md)
- Remove Duplicates II (LC #80)

---

## Related Patterns
- [Two Pointers](../../Patterns/01_Two_Pointers.md)

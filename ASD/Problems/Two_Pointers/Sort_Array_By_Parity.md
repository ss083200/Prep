# Sort Array By Parity — LC #905

**Pattern:** Two Pointers (Opposite)  
**Difficulty:** Easy  
**Companies:** Amazon  
**Link:** [LeetCode #905](https://leetcode.com/problems/sort-array-by-parity/)

---

## Problem Statement

Given an integer array `nums`, move all the even integers at the beginning of the array followed by all the odd integers.

Return **any array** that satisfies this condition.

### Examples

**Example 1:**
```
Input: nums = [3, 1, 2, 4]
Output: [2, 4, 3, 1]
Explanation: [4, 2, 3, 1], [2, 4, 1, 3], [4, 2, 1, 3] are also accepted.
```

**Example 2:**
```
Input: nums = [0]
Output: [0]
```

### Constraints
- `1 <= nums.length <= 5000`
- `0 <= nums[i] <= 5000`

---

## Intuition

This is a partitioning problem (like the Dutch National Flag with 2 categories instead of 3). Use two pointers:
- `l` advances from the left looking for odd numbers (misplaced).
- `r` advances from the right looking for even numbers (misplaced).
- When both find misplaced elements, swap them.

---

## Optimal — O(N) time, O(1) space

```cpp
vector<int> sortArrayByParity(vector<int>& nums) {
    int l = 0, r = nums.size() - 1;
    while (l < r) {
        if (nums[l] % 2 == 0) l++;        // even in right place
        else if (nums[r] % 2 == 1) r--;   // odd in right place
        else swap(nums[l++], nums[r--]);   // both misplaced → swap
    }
    return nums;
}
```

### Dry Run
```
nums = [3, 1, 2, 4]
l=0, r=3

l=0(3 odd), r=3(4 even) → both misplaced, swap → [4, 1, 2, 3], l=1, r=2
l=1(1 odd), r=2(2 even) → both misplaced, swap → [4, 2, 1, 3], l=2, r=1
l >= r → done

Result: [4, 2, 1, 3] ✓ (all evens before odds)
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Optimal | O(N) | O(1) |

---

## Similar Problems
- Sort Colors (LC #75)
- Move Zeroes (LC #283)

---

## Related Patterns
- [Two Pointers](../../Patterns/01_Two_Pointers.md)
- [Dutch National Flag](../../Patterns/06_Dutch_National_Flag.md)

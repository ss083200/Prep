# Squares of a Sorted Array — LC #977

**Pattern:** Two Pointers (Opposite)  
**Difficulty:** Easy  
**Companies:** Amazon, Meta  
**Link:** [LeetCode #977](https://leetcode.com/problems/squares-of-a-sorted-array/)

---

## Problem Statement

Given an integer array `nums` sorted in **non-decreasing order**, return an array of **the squares of each number** sorted in non-decreasing order.

### Examples

**Example 1:**
```
Input: nums = [-4, -1, 0, 3, 10]
Output: [0, 1, 9, 16, 100]
Explanation: After squaring: [16, 1, 0, 9, 100]. After sorting: [0, 1, 9, 16, 100].
```

**Example 2:**
```
Input: nums = [-7, -3, 2, 3, 11]
Output: [4, 9, 9, 49, 121]
```

### Constraints
- `1 <= nums.length <= 10⁴`
- `-10⁴ <= nums[i] <= 10⁴`
- `nums` is sorted in non-decreasing order.

**Follow-up:** Could you find an O(n) solution using a different approach?

---

## Intuition

Since the array is sorted, the largest squares come from the **extremes** (most negative or most positive values). For example, in `[-4, -1, 0, 3, 10]`:
- Left extreme: (-4)² = 16
- Right extreme: 10² = 100

**Key Insight:** Use two pointers at both ends. Compare absolute values (or squares). Place the larger one at the end of the result array and move that pointer inward. Fill the result from right to left.

---

## Brute Force — O(N log N) time

```cpp
vector<int> sortedSquares(vector<int>& nums) {
    for (int& x : nums) x = x * x;
    sort(nums.begin(), nums.end());
    return nums;
}
```

**Problem:** We're not leveraging the sorted property of the input.

---

## Optimal — O(N) time, O(N) space (output)

```cpp
vector<int> sortedSquares(vector<int>& nums) {
    int n = nums.size();
    vector<int> res(n);
    int l = 0, r = n - 1, pos = n - 1;
    while (l <= r) {
        int ls = nums[l] * nums[l], rs = nums[r] * nums[r];
        if (ls > rs) { res[pos--] = ls; l++; }
        else         { res[pos--] = rs; r--; }
    }
    return res;
}
```

### Dry Run
```
nums = [-4, -1, 0, 3, 10]
l=0, r=4, pos=4

l=0(-4²=16) vs r=4(10²=100): 100>16 → res[4]=100, r=3, pos=3
l=0(-4²=16) vs r=3(3²=9): 16>9 → res[3]=16, l=1, pos=2
l=1(-1²=1) vs r=3(3²=9): 9>1 → res[2]=9, r=2, pos=1
l=1(-1²=1) vs r=2(0²=0): 1>0 → res[1]=1, l=2, pos=0
l=2(0²=0) vs r=2(0²=0): equal → res[0]=0, r=1, pos=-1
l > r → done

res = [0, 1, 9, 16, 100] ✓
```

### Why fill from the back?
We know the largest squares. We don't know the smallest (it could be anywhere depending on where the zero-crossing is). Filling from the back with the known largest values is clean and avoids any edge case with the zero-crossing point.

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Brute Force | O(N log N) | O(1) extra |
| Optimal | O(N) | O(N) output |

---

## Similar Problems
- Merge Sorted Array (LC #88)

---

## Related Patterns
- [Two Pointers](../../Patterns/01_Two_Pointers.md)
- Sort Array By Parity (LC #905)

---

## Related Patterns
- [Two Pointers](../../Patterns/01_Two_Pointers.md)

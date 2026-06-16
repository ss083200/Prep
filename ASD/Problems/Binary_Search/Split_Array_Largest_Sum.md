# Split Array Largest Sum — LC #410

**Pattern:** Binary Search on Answer (Minimize the Maximum)  
**Difficulty:** Hard  
**Companies:** Google, Amazon  
**Link:** [LeetCode #410](https://leetcode.com/problems/split-array-largest-sum/)

---

## Problem Statement

Given an integer array `nums` and an integer `k`, split `nums` into `k` non-empty **contiguous** subarrays.

Write an algorithm to minimize the **largest sum** among these `k` subarrays. Return the minimized largest sum.

### Examples

**Example 1:**
```
Input: nums = [7,2,5,10,8], k = 2
Output: 18
Explanation: Best split is [7,2,5] and [10,8]:
  sums = 14 and 18 → largest = 18. No 2-way split beats it.
```

**Example 2:**
```
Input: nums = [1,2,3,4,5], k = 2
Output: 9
Explanation: [1,2,3] and [4,5] → sums 6 and 9 → largest = 9.
```

### Constraints
- `1 <= nums.length <= 1000`
- `0 <= nums[i] <= 10⁶`
- `1 <= k <= min(50, nums.length)`

---

## Intuition

> **🔑 Hook: "Same as Book Allocation — only the story changed."**
> Guess the largest-sum ceiling; count how many contiguous pieces you need to stay under it. Fewer pieces if the ceiling is higher. Binary-search the smallest ceiling needing `≤ k` pieces.

**Bounds of the answer:**
```
low  = max(nums)   ← a single element must fit in some subarray
high = sum(nums)   ← everything in one subarray (k = 1)
```

```
nums = [7, 2, 5, 10, 8]   k = 2
        └── 14 ──┘  └─ 18 ─┘
                      ↑ largest sum = 18  (minimize this)

ceiling:   ... 17   18   19 ...
pieces<=k?      ✗    ✓    ✓
                     ↑ smallest ✓ = answer
```

---

## Optimal — O(N log S)

```cpp
int splitArray(vector<int>& nums, int k) {
    int l = *max_element(nums.begin(), nums.end()); // smallest feasible ceiling
    int r = accumulate(nums.begin(), nums.end(), 0); // largest feasible ceiling
    while (l < r) {
        int m = l + (r - l) / 2;          // candidate largest-sum ceiling
        if (canSplit(nums, m, k))
            r = m;        // ceiling m achievable with <= k parts → try smaller
        else
            l = m + 1;    // ceiling too low (needs > k parts) → raise it
    }
    return l;
}

// Minimum number of contiguous parts so that each part's sum <= maxSum.
bool canSplit(vector<int>& nums, int maxSum, int k) {
    int parts = 1, cur = 0;
    for (int x : nums) {
        if (cur + x > maxSum) {           // x can't join current part...
            parts++;                      // ...open a new part
            cur = 0;
        }
        cur += x;                         // add x to current part
    }
    return parts <= k;                    // within the allowed k parts?
}
```

### Dry Run — `nums = [7,2,5,10,8]`, `k = 2`
```
l = 10 (max), r = 32 (sum)
m=21 → parts: [7,2,5]=14,[10,8]=18 → 2 ≤ 2 ✓ → r = 21
m=15 → [7,2,5]=14,[10]=10,[8] → 3 > 2 ✗ → l = 16
m=18 → [7,2,5]=14,[10,8]=18 → 2 ✓ → r = 18
m=17 → [7,2,5]=14,[10],[8] → 3 ✗ → l = 18
l == r == 18 → return 18 ✓
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Optimal | O(N log S) | O(1) |

---

## Key Insight
Identical logic to **Book Allocation / Painter's Partition** — the `canSplit` greedy check and the min-of-max binary search are the same; only the narrative differs.

---

## Similar Problems
- Book Allocation / Painter's Partition
- Capacity to Ship Packages (LC #1011)
- Koko Eating Bananas (LC #875)

---

## Related Patterns
- [Binary Search](../../Patterns/03_Binary_Search.md)

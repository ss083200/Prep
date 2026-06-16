# Median of Two Sorted Arrays — LC #4

**Pattern:** Binary Search on Partition  
**Difficulty:** Hard  
**Companies:** Google, Amazon, Microsoft  
**Link:** [LeetCode #4](https://leetcode.com/problems/median-of-two-sorted-arrays/)

---

## Problem Statement

Given two sorted arrays `nums1` and `nums2` of size `m` and `n` respectively, return the **median** of the two sorted arrays.

The overall run time complexity should be **O(log (m+n))**.

### Examples

**Example 1:**
```
Input: nums1 = [1,3], nums2 = [2]
Output: 2.00000
Explanation: merged = [1,2,3], median = 2.
```

**Example 2:**
```
Input: nums1 = [1,2], nums2 = [3,4]
Output: 2.50000
Explanation: merged = [1,2,3,4], median = (2+3)/2 = 2.5.
```

### Constraints
- `nums1.length == m`, `nums2.length == n`
- `0 <= m <= 1000`, `0 <= n <= 1000`
- `1 <= m + n <= 2000`
- `-10⁶ <= nums1[i], nums2[i] <= 10⁶`

---

## Intuition

> **🔑 Hook: "Cut both decks so the left halves hold exactly half the cards — and every left card ≤ every right card."**
> The median splits the merged array into a **left half** and **right half** of equal size. We don't merge — we just find *where to cut each array* so the combined left half is correct. Binary-search the cut position in the smaller array; the other cut is forced.

**The partition idea.** Imagine cutting each array into left/right parts:

```
nums1:  L1 │ R1           We choose cut i in nums1 (i elements on the left)
nums2:  L2 │ R2           Then cut j in nums2 is FORCED so that
                          |L1| + |L2| = half of total elements.

Combined left  = L1 ∪ L2   (must contain the smaller half)
Combined right = R1 ∪ R2

A VALID cut needs the "crossing" condition:
        left1 ≤ right2   AND   left2 ≤ right1
   (everything on the left is ≤ everything on the right)
```

Picture the four boundary values around the cuts:

```
              cut i                       cut j
   nums1: ... left1 │ right1      nums2: ... left2 │ right2
                  \                              /
                   \   must satisfy both:       /
                    left1 ≤ right2   and   left2 ≤ right1
```

- If `left1 > right2` → we took **too many** from nums1 → move cut `i` **left**.
- If `left2 > right1` → we took **too few** from nums1 → move cut `i` **right**.

Once valid:
```
odd total  → median = max(left1, left2)                      (left half has the extra one)
even total → median = (max(left1,left2) + min(right1,right2)) / 2
```

**Why search the smaller array?** Keeps the range `[0, m]` minimal → O(log min(m,n)). We use `INT_MIN`/`INT_MAX` sentinels when a cut lands at index 0 or the end, so the crossing checks still work without special-casing.

---

## Optimal — O(log min(m,n))

```cpp
double findMedianSortedArrays(vector<int>& nums1, vector<int>& nums2) {
    if (nums1.size() > nums2.size()) swap(nums1, nums2);  // always binary-search the SMALLER
    int m = nums1.size(), n = nums2.size();
    int l = 0, r = m;                       // i (cut in nums1) ranges over [0, m]

    while (l <= r) {
        int i = l + (r - l) / 2;            // cut in nums1: i elements on its left
        int j = (m + n + 1) / 2 - i;        // cut in nums2: forced so left half = ceil(total/2)

        // Four boundary values. Sentinels handle "cut at the very edge".
        int left1  = (i == 0) ? INT_MIN : nums1[i - 1]; // largest on nums1's left
        int right1 = (i == m) ? INT_MAX : nums1[i];     // smallest on nums1's right
        int left2  = (j == 0) ? INT_MIN : nums2[j - 1]; // largest on nums2's left
        int right2 = (j == n) ? INT_MAX : nums2[j];     // smallest on nums2's right

        if (left1 <= right2 && left2 <= right1) {       // valid partition found
            if ((m + n) % 2 == 0)
                return (max(left1, left2) + min(right1, right2)) / 2.0; // even total
            return max(left1, left2);                   // odd total: median is the left max
        }
        else if (left1 > right2)
            r = i - 1;     // nums1's left is too big → take fewer from nums1 → move cut left
        else
            l = i + 1;     // nums1's left is too small → take more from nums1 → move cut right
    }
    return 0.0;            // unreachable for valid input
}
```

**Why `j = (m + n + 1) / 2 - i`?** The combined left half must hold `ceil((m+n)/2)` elements. Since nums1 contributes `i`, nums2 must contribute the rest. The `+1` makes it work for both odd and even totals (left half gets the extra element when odd).

### Dry Run — `nums1 = [1,3]`, `nums2 = [2]`

```
swap so smaller is nums1: nums1=[2] (m=1), nums2=[1,3] (n=2)
l=0, r=1, total=3 (odd), half = (1+3... )→ (3+1)/2 = 2

i=0 → j = 2 - 0 = 2
  left1  = INT_MIN (i==0)
  right1 = nums1[0] = 2
  left2  = nums2[1] = 3
  right2 = INT_MAX (j==n)
  check: left1(−∞) ≤ right2(∞) ✓  but  left2(3) ≤ right1(2)? NO
  → left2 > right1 → l = i+1 = 1

i=1 → j = 2 - 1 = 1
  left1  = nums1[0] = 2
  right1 = INT_MAX (i==m)
  left2  = nums2[0] = 1
  right2 = nums2[1] = 3
  check: left1(2) ≤ right2(3) ✓  and  left2(1) ≤ right1(∞) ✓  VALID
  odd total → median = max(left1, left2) = max(2,1) = 2 ✓
```

Layout at the valid cut:
```
nums1: [ │ 2 ]        nums2: [ 1 │ 3 ]
  left half  = {1, 2}      ← max = 2  (the median)
  right half = {3}
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Merge then pick middle | O(m+n) | O(m+n) |
| Binary search on partition | O(log min(m,n)) | O(1) |

---

## Similar Problems
- Kth Smallest Element in Sorted Matrix (LC #378)
- Find K-th Smallest Pair Distance (LC #719)

---

## Related Patterns
- [Binary Search](../../Patterns/03_Binary_Search.md)

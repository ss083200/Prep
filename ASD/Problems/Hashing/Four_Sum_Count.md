# 4Sum II — LC #454

**Pattern:** Hash Map (Meet in the Middle)  
**Difficulty:** Medium  
**Companies:** Amazon, Google  
**Link:** [LeetCode #454](https://leetcode.com/problems/4sum-ii/)

---

## Problem Statement

Given four integer arrays `nums1`, `nums2`, `nums3`, and `nums4` all of length `n`, return the number of tuples `(i, j, k, l)` such that:
- `0 <= i, j, k, l < n`
- `nums1[i] + nums2[j] + nums3[k] + nums4[l] == 0`

### Examples

**Example 1:**
```
Input: nums1 = [1,2], nums2 = [-2,-1], nums3 = [-1,2], nums4 = [0,2]
Output: 2
Explanation:
(0,0,0,1): 1 + (-2) + (-1) + 2 = 0
(1,1,0,0): 2 + (-1) + (-1) + 0 = 0
```

**Example 2:**
```
Input: nums1 = [0], nums2 = [0], nums3 = [0], nums4 = [0]
Output: 1
```

### Constraints
- `n == nums1.length == nums2.length == nums3.length == nums4.length`
- `1 <= n <= 200`
- `-2²⁸ <= nums1[i], nums2[i], nums3[i], nums4[i] <= 2²⁸`

---

## Intuition

> **🔑 Hook: "Split 4 into 2 + 2, meet in the middle."**
> Brute force over four arrays is O(N⁴). Instead, precompute **all** sums of the first two arrays into a map (`sum → how many ways`). Then for every pair from the last two arrays, look up the negation. Two O(N²) passes → O(N²) total.

```
   group A = nums1 + nums2          group B = nums3 + nums4
   store every a+b in map:          for every c+d, need a+b = -(c+d)

   map[a+b]++   (N² entries)        count += map[-(c+d)]

        └─────────── they 'meet' at value 0 ──────────┘
```

We add `map[-(c+d)]` (not just +1) because that sum might be reachable multiple ways — each combination is a distinct tuple.

---

## Optimal — O(N²) time, O(N²) space

```cpp
int fourSumCount(vector<int>& A, vector<int>& B, vector<int>& C, vector<int>& D) {
    unordered_map<int, int> mp;          // (a+b) -> number of (i,j) pairs giving that sum
    for (int a : A)
        for (int b : B)
            mp[a + b]++;                 // record every pair sum from the first half

    int count = 0;
    for (int c : C)
        for (int d : D)
            if (mp.count(-(c + d)))      // need a+b such that (a+b)+(c+d)=0
                count += mp[-(c + d)];   // add ALL pairs that produce the needed sum
    return count;
}
```

### Dry Run — Example 1
```
A=[1,2] B=[-2,-1]: sums = 1-2=-1, 1-1=0, 2-2=0, 2-1=1
  map = {-1:1, 0:2, 1:1}
C=[-1,2] D=[0,2]: pairs = -1+0=-1, -1+2=1, 2+0=2, 2+2=4
  need -(c+d): for -1 → need 1 → map[1]=1 → count=1
               for  1 → need -1 → map[-1]=1 → count=2
               for  2 → need -2 → 0
               for  4 → need -4 → 0
return 2 ✓
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Brute force | O(N⁴) | O(1) |
| Meet in the middle | O(N²) | O(N²) |

---

## Similar Problems
- Two Sum (LC #1)
- 4Sum (LC #18) — single array, distinct quadruples

---

## Related Patterns
- [Hashing](../../Patterns/05_Hashing.md)

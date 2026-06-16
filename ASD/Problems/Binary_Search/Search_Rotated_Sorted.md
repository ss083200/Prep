# Search in Rotated Sorted Array — LC #33

**Pattern:** Modified Binary Search  
**Difficulty:** Medium  
**Companies:** Amazon, Meta, Google  
**Link:** [LeetCode #33](https://leetcode.com/problems/search-in-rotated-sorted-array/)

---

## Problem Statement

There is an integer array `nums` sorted in ascending order (with **distinct** values).

Prior to being passed to your function, `nums` is possibly **rotated** at an unknown pivot index `k` (`1 <= k < nums.length`) such that the resulting array is `[nums[k], nums[k+1], ..., nums[n-1], nums[0], nums[1], ..., nums[k-1]]`.

Given the array `nums` after the possible rotation and an integer `target`, return the index of `target` if it is in `nums`, or `-1` if it is not.

You must write an algorithm with **O(log n)** runtime complexity.

### Examples

**Example 1:**
```
Input: nums = [4, 5, 6, 7, 0, 1, 2], target = 0
Output: 4
```

**Example 2:**
```
Input: nums = [4, 5, 6, 7, 0, 1, 2], target = 3
Output: -1
```

**Example 3:**
```
Input: nums = [1], target = 0
Output: -1
```

### Constraints
- `1 <= nums.length <= 5000`
- `-10⁴ <= nums[i] <= 10⁴`
- All values of `nums` are **unique**.
- `nums` is an ascending array that is possibly rotated.
- `-10⁴ <= target <= 10⁴`

---

## Intuition

> **🔑 Hook: "Half is always whole."**
> No matter where you rotate a sorted array, *at least one side of the midpoint is still perfectly sorted.* Find that sorted side, and you instantly know whether your target lives there.

Picture the array as a sorted line that got "cut" at the pivot and the front piece moved to the back:

```
Original sorted:   0  1  2  4  5  6  7
                              |
                         cut here (pivot)
Rotate front to back ↓

Rotated:           4  5  6  7  0  1  2
                   └── high ──┘└─ low ─┘
                   (big values) (small values)
```

The graph of a rotated array looks like two ascending ramps with one cliff (the pivot):

```
value
  7 |        ●                    ← left ramp (high block)
  6 |     ●  |
  5 |  ●     |
  4 |●       |
    |        |   ● ← cliff drop   ← right ramp (low block)
  2 |        |      ●
  1 |        |   ●
  0 |        |●
    +------------------------- index
     0  1  2  3  4  5  6
              ↑ pivot
```

**The decision at every `mid`:** compare `nums[l]` with `nums[mid]`.

```
Case A: nums[l] <= nums[mid]   →  LEFT half [l..mid] is sorted (no cliff in it)

   l        mid           r
   ●  ●  ●  ●   ?  ?  ?
   └─ sorted ─┘
   Ask: is target inside [nums[l], nums[mid])?
        YES → go left (r = mid-1)
        NO  → go right (l = mid+1)

Case B: nums[l] > nums[mid]    →  RIGHT half [mid..r] is sorted (cliff is on the left)

   l        mid           r
   ?  ?  ?  ●   ●  ●  ●
            └─ sorted ─┘
   Ask: is target inside (nums[mid], nums[r]]?
        YES → go right (l = mid+1)
        NO  → go left  (r = mid-1)
```

We always test the target against the **sorted** half (where the range is trustworthy), then discard half the array → O(log N).

## Optimal — O(log N)

```cpp
int search(vector<int>& nums, int target) {
    int l = 0, r = nums.size() - 1;          // search the whole array, inclusive bounds

    while (l <= r) {                          // l<=r: keep going while window is non-empty
        int m = l + (r - l) / 2;              // midpoint; (r-l)/2 form avoids int overflow

        if (nums[m] == target) return m;      // direct hit — done

        // ---- Decide which half is the "sorted" (cliff-free) half ----
        if (nums[l] <= nums[m]) {
            // CASE A: left half [l..m] is sorted.
            // Only the sorted half has a trustworthy [min, max] range to test against.
            if (nums[l] <= target && target < nums[m])
                r = m - 1;                    // target lies inside sorted left → shrink right
            else
                l = m + 1;                    // target must be in the messy right half
        } else {
            // CASE B: right half [m..r] is sorted (the cliff/pivot is on the left).
            if (nums[m] < target && target <= nums[r])
                l = m + 1;                    // target lies inside sorted right → shrink left
            else
                r = m - 1;                    // target must be in the messy left half
        }
    }
    return -1;                                // window emptied → not found
}
```

**Why test against the *sorted* half only?** In the unsorted half the values aren't in order, so `min <= target <= max` would lie to us. The sorted half guarantees a clean range, so the "is target in this range?" question is always reliable.

### Dry Run — `nums = [4,5,6,7,0,1,2]`, `target = 0`

```
Step 1:  l=0 ───────────── m=3 ───────────── r=6
         [ 4   5   6   7 | 0   1   2 ]
           ↑l          ↑m              ↑r
         nums[m]=7 ≠ 0
         nums[l]=4 <= nums[m]=7  →  LEFT [4,5,6,7] is sorted
         Is 0 in [4, 7)?  NO  →  drop left half, l = m+1 = 4

Step 2:               l=4 ── m=5 ── r=6
         [ . . . . | 0   1   2 ]
                     ↑l  ↑m  ↑r
         nums[m]=1 ≠ 0
         nums[l]=0 <= nums[m]=1  →  LEFT [0,1] is sorted
         Is 0 in [0, 1)?  YES →  drop right half, r = m-1 = 4

Step 3:               l=r=4
         [ . . . . | 0 ]
                     ↑ m
         nums[m]=0 == target  →  return 4 ✓
```

Each step **halves** the candidates: 7 → 3 → 1 → done. That's the log N magic.

---

## Variant — Search in Rotated Array II (LC #81): with duplicates

When `nums[l] == nums[m] == nums[r]`, we can't determine which half is sorted. Fallback: `l++; r--;` This makes worst case O(N).

```cpp
// Add this check before the sorted-half logic:
if (nums[l] == nums[m] && nums[m] == nums[r]) { l++; r--; continue; }
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Optimal (distinct) | O(log N) | O(1) |
| With duplicates | O(N) worst | O(1) |

---

## Similar Problems
- Find Minimum in Rotated Sorted Array (LC #153)
- Search in Rotated Sorted Array II (LC #81)

---

## Related Patterns
- [Binary Search](../../Patterns/03_Binary_Search.md)

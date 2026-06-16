# Count Number of Nice Subarrays — LC #1248

**Pattern:** Exactly K = AtMost(K) − AtMost(K−1)  
**Difficulty:** Medium  
**Companies:** Amazon  
**Link:** [LeetCode #1248](https://leetcode.com/problems/count-number-of-nice-subarrays/)

---

## Problem Statement

Given an array of integers `nums` and an integer `k`, a continuous subarray is called **nice** if there are `k` odd numbers on it.

Return the number of nice sub-arrays.

### Examples

**Example 1:**
```
Input: nums = [1, 1, 2, 1, 1], k = 3
Output: 2
Explanation: The subarrays with 3 odd numbers are [1,1,2,1] and [1,2,1,1].
```

**Example 2:**
```
Input: nums = [2, 4, 6], k = 1
Output: 0
Explanation: No odd numbers exist.
```

**Example 3:**
```
Input: nums = [2, 2, 2, 1, 2, 2, 1, 2, 2, 2], k = 2
Output: 16
```

### Constraints
- `1 <= nums.length <= 50000`
- `1 <= nums[i] <= 10⁵`
- `1 <= k <= nums.length`

---

## Intuition

**Problem:** Count subarrays with **exactly** K odd numbers.

**Challenge:** Sliding window directly counts "at most K" problems easily, but "exactly K" is harder.

**Key Trick:** `exactly(K) = atMost(K) - atMost(K-1)`

**Why?** `atMost(K)` counts all subarrays with 0, 1, 2, ..., K odds. Subtracting `atMost(K-1)` (subarrays with 0, 1, ..., K-1 odds) leaves only those with exactly K odds.

For `atMost(K)`: use sliding window. For each `r`, count subarrays ending at `r` with ≤ K odds = `r - l + 1` (all subarrays from any start in `[l, r]` to `r`).

---

## Optimal — O(N) time, O(1) space

```cpp
int atMost(vector<int>& nums, int k) {
    if (k < 0) return 0;
    int l = 0, count = 0, res = 0;
    for (int r = 0; r < (int)nums.size(); r++) {
        count += nums[r] & 1;          // odd → +1
        while (count > k) {
            count -= nums[l] & 1;
            l++;
        }
        res += r - l + 1;             // all valid subarrays ending at r
    }
    return res;
}

int numberOfSubarrays(vector<int>& nums, int k) {
    return atMost(nums, k) - atMost(nums, k - 1);
}
```

### Dry Run
```
nums = [1, 1, 2, 1, 1], k = 3

atMost(3):
  r=0(odd): count=1, res+=1=1
  r=1(odd): count=2, res+=2=3
  r=2(even): count=2, res+=3=6
  r=3(odd): count=3, res+=4=10
  r=4(odd): count=4>3, shrink: l=0(odd), count=3, l=1. res+=4=14
  Total: 14

atMost(2):
  r=0(odd): count=1, res+=1=1
  r=1(odd): count=2, res+=2=3
  r=2(even): count=2, res+=3=6
  r=3(odd): count=3>2, shrink: l=0(odd), count=2, l=1. res+=3=9
  r=4(odd): count=3>2, shrink: l=1(odd), count=2, l=2. res+=3=12
  Total: 12

exactly(3) = 14 - 12 = 2 ✓
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Optimal | O(N) | O(1) |

Two passes of O(N) each = O(N).

---

## Similar Problems
- Subarrays with K Different Integers (LC #992) — same technique
- Binary Subarrays With Sum (LC #930)
- Count Subarrays Where Max Element Appears at Least K Times (LC #2962)

---

## Related Patterns
- [Sliding Window](../../Patterns/02_Sliding_Window.md)

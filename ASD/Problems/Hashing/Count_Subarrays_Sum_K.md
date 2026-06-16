# Subarray Sum Equals K — LC #560

**Pattern:** Prefix Sum + Hash Map  
**Difficulty:** Medium  
**Companies:** Google, Meta, Amazon  
**Link:** [LeetCode #560](https://leetcode.com/problems/subarray-sum-equals-k/)

---

## Problem Statement

Given an array of integers `nums` and an integer `k`, return *the total number of subarrays whose sum equals to `k`*.

A subarray is a contiguous **non-empty** sequence of elements within an array.

### Examples

**Example 1:**
```
Input: nums = [1,1,1], k = 2
Output: 2
Explanation: [1,1] (indices 0-1) and [1,1] (indices 1-2).
```

**Example 2:**
```
Input: nums = [1,2,3], k = 3
Output: 2
Explanation: [1,2] and [3].
```

### Constraints
- `1 <= nums.length <= 2 * 10⁴`
- `-1000 <= nums[i] <= 1000`
- `-10⁷ <= k <= 10⁷`

---

## Intuition

> **🔑 Hook: "If my running total minus k was seen before, a k-sum ends here."**
> Let `prefix[j]` = sum of `nums[0..j]`. A subarray `(i, j]` sums to `k` exactly when `prefix[j] - prefix[i] = k`, i.e. `prefix[i] = prefix[j] - k`. So at each `j`, count how many earlier prefixes equal `prefix[j] - k`.

```
nums = [1, 2, 3], k = 3      running prefix and lookups:

 prefix so far:  0  1  3  6
                 ↑(seed)
 j=0 pref=1  need 1-3=-2  count 0   map{0:1,1:1}
 j=1 pref=3  need 3-3= 0  count +=map[0]=1  (subarray [1,2])  map{...,3:1}
 j=2 pref=6  need 6-3= 3  count +=map[3]=1  (subarray [3])    total=2 ✅
```

**Why seed `mp[0] = 1`?** It represents the empty prefix (sum 0 before any element). This lets subarrays that start at index 0 be counted (when `prefix[j] == k`).

---

## Optimal — O(N) time, O(N) space

```cpp
int subarraySum(vector<int>& nums, int k) {
    unordered_map<int, int> mp;   // prefix sum -> how many times it occurred
    mp[0] = 1;                    // empty prefix: enables subarrays starting at index 0
    int prefSum = 0, count = 0;
    for (int x : nums) {
        prefSum += x;                       // running prefix sum
        if (mp.count(prefSum - k))
            count += mp[prefSum - k];       // each matching earlier prefix = one subarray
        mp[prefSum]++;                      // record this prefix for future j's
    }
    return count;
}
```

### Dry Run — `nums = [1,1,1]`, `k = 2`
```
mp={0:1} pref=0 count=0
x=1 pref=1 need 1-2=-1 → 0   mp={0:1,1:1}
x=1 pref=2 need 2-2= 0 → +1  count=1   mp={0:1,1:1,2:1}
x=1 pref=3 need 3-2= 1 → +1  count=2   mp={...,3:1}
return 2 ✓
```

---

## Why Sliding Window does NOT work here
With **negative numbers**, growing the window doesn't monotonically increase the sum, and shrinking doesn't monotonically decrease it. So the "expand/contract" sliding-window invariant breaks. Prefix-sum + hashing handles negatives cleanly.

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Brute force (all subarrays) | O(N²) | O(1) |
| Prefix sum + map | O(N) | O(N) |

---

## Similar Problems
- Contiguous Array (LC #525)
- Subarrays with K Different Integers (LC #992)
- Binary Subarrays With Sum (LC #930)

---

## Related Patterns
- [Hashing](../../Patterns/05_Hashing.md)
- [Prefix Sums](../../Patterns/06_Prefix_Sums.md)

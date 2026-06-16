# Contiguous Array (Equal 0s and 1s) — LC #525

**Pattern:** Prefix Sum + Hash Map  
**Difficulty:** Medium  
**Companies:** Amazon, De Shaw, Meta  
**Link:** [LeetCode #525](https://leetcode.com/problems/contiguous-array/)

---

## Problem Statement

Given a binary array `nums`, return *the maximum length of a contiguous subarray with an equal number of `0` and `1`*.

### Examples

**Example 1:**
```
Input: nums = [0,1]
Output: 2
Explanation: [0, 1] has equal number of 0 and 1.
```

**Example 2:**
```
Input: nums = [0,1,0]
Output: 2
Explanation: [0, 1] or [1, 0], length 2.
```

**Example 3:**
```
Input: nums = [0,1,1,1,1,1,0,0,0]
Output: 6
Explanation: [1,1,1,0,0,0] has three 1s and three 0s.
```

### Constraints
- `1 <= nums.length <= 10⁵`
- `nums[i]` is either `0` or `1`.

---

## Intuition

> **🔑 Hook: "Turn 0 into −1 — now it's the longest zero-sum subarray."**
> Replace every `0` with `−1`. A subarray with equal 0s and 1s now has **sum 0**. So this becomes the classic *longest subarray with sum 0*: when the running prefix sum repeats, the span between equals zero.

```
nums   =  0   1   1   1   1   1   0   0   0
as ±1  = -1  +1  +1  +1  +1  +1  -1  -1  -1
prefix =  -1   0   1   2   3   4   3   2   1
               ↑                   ↑       ↑
        prefix 0 first at idx1   prefix 3 repeats   prefix 1 repeats

prefix=1 first appears at index 2, again at index 8
→ subarray (2, 8] = indices 3..8 sums to 0 → length 8-2 = 6 ✅
```

**Seed `mp[0] = -1`** so a prefix that returns to 0 measures length from the very start.

---

## Optimal — O(N) time, O(N) space

```cpp
int findMaxLength(vector<int>& nums) {
    unordered_map<int, int> mp;      // prefix sum -> earliest index it appeared
    mp[0] = -1;                      // virtual prefix before index 0
    int prefSum = 0, ans = 0;
    for (int i = 0; i < (int)nums.size(); i++) {
        prefSum += (nums[i] == 0) ? -1 : 1;   // treat 0 as -1, 1 as +1
        if (mp.count(prefSum))
            ans = max(ans, i - mp[prefSum]);  // same sum seen before → zero-sum span
        else
            mp[prefSum] = i;                  // store FIRST occurrence only
    }
    return ans;
}
```

### Dry Run — `nums = [0,1,0]`
```
mp={0:-1}
i=0 v=0 pref=-1 new → mp{0:-1,-1:0}
i=1 v=1 pref= 0 seen at -1 → ans=max(0, 1-(-1))=2
i=2 v=0 pref=-1 seen at 0  → ans=max(2, 2-0)=2
return 2 ✓
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Prefix sum + map | O(N) | O(N) |

---

## Similar Problems
- Subarray Sum Equals K (LC #560)
- Largest Subarray with 0 Sum (GFG)

---

## Related Patterns
- [Hashing](../../Patterns/05_Hashing.md)
- [Prefix Sums](../../Patterns/06_Prefix_Sums.md)

# Largest Subarray with 0 Sum — GFG

**Pattern:** Prefix Sum + Hash Map  
**Difficulty:** Medium  
**Companies:** Amazon, De Shaw  
**Link:** [GFG — Largest subarray with 0 sum](https://www.geeksforgeeks.org/find-the-largest-subarray-with-0-sum/)

---

## Problem Statement

Given an array `arr[]` of integers, find the length of the **longest subarray** with a sum equal to `0`.

### Examples

**Example 1:**
```
Input: arr = [15, -2, 2, -8, 1, 7, 10, 23]
Output: 5
Explanation: The longest 0-sum subarray is [-2, 2, -8, 1, 7] (length 5).
```

**Example 2:**
```
Input: arr = [1, 2, 3]
Output: 0   (no subarray sums to 0)
```

**Example 3:**
```
Input: arr = [0, 0, 0]
Output: 3
```

### Constraints
- `1 <= arr.length <= 10⁵`
- `-10⁹ <= arr[i] <= 10⁹`

---

## Intuition

> **🔑 Hook: "Same running total twice = zero in between."**
> Track the prefix sum as you scan. If the prefix sum at index `j` equals the prefix sum seen earlier at index `i`, then everything between them adds up to **zero** (the parts cancelled out). The length is `j - i`.

```
arr   =  15  -2   2  -8   1   7  10  23
prefix=  15  13  15   7   8  15  25  48
          ↑       ↑           ↑
        first    repeat=15   repeat=15
        (idx0)   (idx2)      (idx5)

prefix 15 first seen at index 0; seen again at index 5
→ subarray (0, 5] = indices 1..5 sums to 0, length = 5 - 0 = 5 ✅
```

**Store only the FIRST occurrence** of each prefix sum — that gives the *longest* span when it repeats later.

---

## Optimal — O(N) time, O(N) space

```cpp
int maxLen(vector<int>& arr) {
    unordered_map<int, int> mp;       // prefix-sum -> earliest index it appeared
    int prefSum = 0, ans = 0;
    for (int i = 0; i < (int)arr.size(); i++) {
        prefSum += arr[i];
        if (prefSum == 0)
            ans = i + 1;              // whole prefix [0..i] sums to 0
        else if (mp.count(prefSum))
            ans = max(ans, i - mp[prefSum]); // span since first time we saw this sum
        else
            mp[prefSum] = i;          // record FIRST occurrence only (keep it longest)
    }
    return ans;
}
```

**Why `if (prefSum == 0) ans = i + 1`?** A prefix sum of 0 means the subarray from the very start to `i` is zero-sum — length `i + 1`. (Equivalently, we could initialize `mp[0] = -1`.)

### Dry Run — `arr = [15,-2,2,-8,1,7,10,23]`
```
i=0 sum=15  new → mp{15:0}
i=1 sum=13  new → mp{15:0,13:1}
i=2 sum=15  seen at 0 → ans=max(0, 2-0)=2
i=3 sum=7   new → mp adds 7:3
i=4 sum=8   new → mp adds 8:4
i=5 sum=15  seen at 0 → ans=max(2, 5-0)=5
i=6 sum=25  new
i=7 sum=48  new
return 5 ✓
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Prefix sum + map | O(N) | O(N) |

---

## Similar Problems
- Subarray Sum Equals K (LC #560)
- Contiguous Array / Equal 0s and 1s (LC #525)

---

## Related Patterns
- [Hashing](../../Patterns/05_Hashing.md)
- [Prefix Sums](../../Patterns/06_Prefix_Sums.md)

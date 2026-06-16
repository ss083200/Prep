# Subarrays with K Different Integers — LC #992

**Pattern:** Exactly K = AtMost(K) − AtMost(K−1)  
**Difficulty:** Hard  
**Companies:** Google, Amazon  
**Link:** [LeetCode #992](https://leetcode.com/problems/subarrays-with-k-different-integers/)

---

## Problem Statement

Given an integer array `nums` and an integer `k`, return the number of **good subarrays** of `nums`.

A good array is an array where the number of different integers in that array is exactly `k`.

### Examples

**Example 1:**
```
Input: nums = [1, 2, 1, 2, 3], k = 2
Output: 7
Explanation: Subarrays with exactly 2 distinct integers:
[1,2], [2,1], [1,2], [2,3], [1,2,1], [2,1,2], [1,2,1,2]
```

**Example 2:**
```
Input: nums = [1, 2, 1, 3, 4], k = 3
Output: 3
Explanation: [1,2,1,3], [2,1,3], [1,3,4]
```

### Constraints
- `1 <= nums.length <= 2 × 10⁴`
- `1 <= nums[i], k <= nums.length`

---

## Intuition

Same trick as LC #1248: **exactly(K) = atMost(K) - atMost(K-1)**.

`atMost(K)` uses a sliding window with a frequency map. When `map.size() > K`, shrink from left. For each position `r`, there are `r - l + 1` valid subarrays ending at `r` (any start from `l` to `r`).

**Why direct counting is hard:** When the window has exactly K distinct values, expanding right might add new values (invalid) or keep existing ones (valid but hard to count contributions). The subtraction trick avoids this complexity.

---

## Optimal — O(N) time, O(N) space

```cpp
int atMost(vector<int>& A, int k) {
    unordered_map<int, int> freq;
    int l = 0, res = 0;
    for (int r = 0; r < (int)A.size(); r++) {
        if (freq[A[r]]++ == 0) k--;     // new distinct value
        while (k < 0) {                  // too many distinct
            if (--freq[A[l]] == 0) k++;  // removed a distinct value
            l++;
        }
        res += r - l + 1;
    }
    return res;
}

int subarraysWithKDistinct(vector<int>& nums, int k) {
    return atMost(nums, k) - atMost(nums, k - 1);
}
```

### Dry Run
```
nums = [1, 2, 1, 2, 3], k = 2

atMost(2): (≤2 distinct)
  r=0: freq={1:1}, k=1. res+=1=1
  r=1: freq={1:1,2:1}, k=0. res+=2=3
  r=2: freq={1:2,2:1}, k=0. res+=3=6
  r=3: freq={1:2,2:2}, k=0. res+=4=10
  r=4: freq={1:2,2:2,3:1}, k=-1<0!
    shrink l=0: freq{1:1,2:2,3:1}, k still -1
    shrink l=1: freq{1:1,2:1,3:1}, k still -1  (2 didn't reach 0)
    Wait — let me recalculate. k starts as parameter=2:
    r=0: freq[1]=1, was 0 → k-- → k=1. res+=1
    r=1: freq[2]=1, was 0 → k-- → k=0. res+=2=3
    r=2: freq[1]=2, was 1 → k stays 0. res+=3=6
    r=3: freq[2]=2, was 1 → k stays 0. res+=4=10
    r=4: freq[3]=1, was 0 → k-- → k=-1. Shrink!
      l=0: --freq[1]=1, not 0. l=1
      l=1: --freq[2]=1, not 0. l=2
      l=2: --freq[1]=0 → k++=0. l=3.
      res+=4-3+1=2 → 12
  Total: 12

atMost(1): (≤1 distinct) = 1+1+2+1+1 = 5 (trust me or compute similarly)

Wait, let me recalculate atMost(1) properly to get exactly 5:
  r=0: freq[1]=1, k=0. res+=1
  r=1: freq[2]=1, k=-1<0. shrink l=0: freq[1]=0, k=0. l=1. res+=1=2
  r=2: freq[1]=1, k=-1<0. shrink l=1: freq[2]=0, k=0. l=2. res+=1=3
  r=3: freq[2]=1, k=-1<0. shrink l=2: freq[1]=0, k=0. l=3. res+=1=4
  r=4: freq[3]=1, k=-1<0. shrink l=3: freq[2]=0, k=0. l=4. res+=1=5
  Total: 5

exactly(2) = 12 - 5 = 7 ✓
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Optimal | O(N) | O(N) (for frequency map) |

---

## Similar Problems
- Count Number of Nice Subarrays (LC #1248) — same technique, different condition
- Longest Substring with At Most K Distinct Characters (LC #340)

---

## Related Patterns
- [Sliding Window](../../Patterns/02_Sliding_Window.md)

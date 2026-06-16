# Contains Duplicate II — LC #219

**Pattern:** Hash Map + Window  
**Difficulty:** Easy  
**Companies:** Amazon  
**Link:** [LeetCode #219](https://leetcode.com/problems/contains-duplicate-ii/)

---

## Problem Statement

Given an integer array `nums` and an integer `k`, return `true` if there are two **distinct indices** `i` and `j` in the array such that `nums[i] == nums[j]` and `abs(i - j) <= k`.

### Examples

**Example 1:**
```
Input: nums = [1,2,3,1], k = 3
Output: true
Explanation: nums[0]==nums[3] and |0-3| = 3 <= k.
```

**Example 2:**
```
Input: nums = [1,0,1,1], k = 1
Output: true   (indices 2 and 3, distance 1)
```

**Example 3:**
```
Input: nums = [1,2,3,1,2,3], k = 2
Output: false  (nearest equal values are 3 apart > k)
```

### Constraints
- `1 <= nums.length <= 10⁵`
- `-10⁹ <= nums[i] <= 10⁹`
- `0 <= k <= 10⁵`

---

## Intuition

> **🔑 Hook: "Only remember the last k neighbours."**
> We need a duplicate *within distance k*. So track the **most recent index** of each value; when we see it again, check if the gap is ≤ k. Equivalently, keep a sliding set of the last `k` values — a repeat inside that window is the answer.

```
nums = [1,2,3,1], k = 3

lastIndex map grows as we scan:
 i=0 v=1 → store 1:0
 i=1 v=2 → store 2:1
 i=2 v=3 → store 3:2
 i=3 v=1 → seen 1 at idx 0, gap = 3-0 = 3 <= k ✓ → true
          └── only the gap matters ──┘
```

---

## Approach 1 — last-seen index map, O(N)

```cpp
bool containsNearbyDuplicate(vector<int>& nums, int k) {
    unordered_map<int, int> mp;              // value -> most recent index
    for (int i = 0; i < (int)nums.size(); i++) {
        if (mp.count(nums[i]) && i - mp[nums[i]] <= k)
            return true;                     // same value within k positions
        mp[nums[i]] = i;                     // overwrite with the latest index
    }
    return false;
}
```
We overwrite the index each time so `mp[v]` is always the *closest* previous occurrence — the only one that could satisfy the gap.

---

## Approach 2 — sliding window set of size k, O(N)

```cpp
bool containsNearbyDuplicate(vector<int>& nums, int k) {
    unordered_set<int> window;               // values in the last k indices
    for (int i = 0; i < (int)nums.size(); i++) {
        if (window.count(nums[i])) return true;  // duplicate inside the window
        window.insert(nums[i]);
        if ((int)window.size() > k)          // window grew past k...
            window.erase(nums[i - k]);       // ...drop the element that fell out of range
    }
    return false;
}
```
The set holds at most `k` elements, so any duplicate found is guaranteed within distance `k`.

### Dry Run (Approach 2) — `nums=[1,0,1,1]`, `k=1`
```
i=0 v=1 window={1}
i=1 v=0 window={1,0} size>1 → erase nums[0]=1 → window={0}
i=2 v=1 window={0,1}
i=3 v=1 → 1 in window → return true ✓
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Last-seen map | O(N) | O(N) |
| Window set | O(N) | O(min(N,k)) |

---

## Similar Problems
- Contains Duplicate (LC #217)
- Contains Duplicate III (LC #220)

---

## Related Patterns
- [Hashing](../../Patterns/05_Hashing.md)
- [Sliding Window](../../Patterns/02_Sliding_Window.md)

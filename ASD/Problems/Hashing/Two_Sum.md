# Two Sum — LC #1

**Pattern:** Hash Map  
**Difficulty:** Easy  
**Companies:** Amazon, Google, Meta  
**Link:** [LeetCode #1](https://leetcode.com/problems/two-sum/)

---

## Problem Statement

Given an array of integers `nums` and an integer `target`, return *indices of the two numbers such that they add up to `target`*.

You may assume that each input would have **exactly one solution**, and you may not use the same element twice.

You can return the answer in any order.

### Examples

**Example 1:**
```
Input: nums = [2,7,11,15], target = 9
Output: [0,1]
Explanation: nums[0] + nums[1] == 9, so we return [0, 1].
```

**Example 2:**
```
Input: nums = [3,2,4], target = 6
Output: [1,2]
```

**Example 3:**
```
Input: nums = [3,3], target = 6
Output: [0,1]
```

### Constraints
- `2 <= nums.length <= 10⁴`
- `-10⁹ <= nums[i] <= 10⁹`
- `-10⁹ <= target <= 10⁹`
- Only one valid answer exists.

---

## Intuition

> **🔑 Hook: "Remember everyone you've met; ask for your missing half."**
> For each number `x`, its partner must be `target - x`. Instead of scanning the rest of the array (O(N²)), keep a map of "value → index" of everything seen so far and ask the map in O(1): *have I already met my complement?*

```
nums = [2, 7, 11, 15], target = 9

 i=0  x=2   need 9-2=7   map={}            → 7 not seen → store 2→0
 i=1  x=7   need 9-7=2   map={2:0}         → 2 SEEN at idx 0! → return [0, 1]
          \__________________________________/
           complement lookup is O(1)
```

**Why store AFTER checking?** We check the map first (so we never pair an element with itself), then insert. This also naturally handles duplicates like `[3,3]`.

---

## Brute Force — O(N²)

```cpp
vector<int> twoSum(vector<int>& nums, int target) {
    for (int i = 0; i < (int)nums.size(); i++)
        for (int j = i + 1; j < (int)nums.size(); j++)
            if (nums[i] + nums[j] == target) return {i, j};
    return {};
}
```
Check every pair. Simple but quadratic — too slow for 10⁴ elements in tight limits.

---

## Optimal — O(N) with a hash map

```cpp
vector<int> twoSum(vector<int>& nums, int target) {
    unordered_map<int, int> mp;          // value -> index of everything seen so far
    for (int i = 0; i < (int)nums.size(); i++) {
        int comp = target - nums[i];     // the partner we need
        if (mp.count(comp))              // have we already met that partner?
            return {mp[comp], i};        // yes → earlier index first, then i
        mp[nums[i]] = i;                 // record current value for future lookups
    }
    return {};                           // problem guarantees this is unreachable
}
```

### Dry Run — `nums = [3,2,4]`, `target = 6`
```
i=0  x=3  comp=3  map empty            → store {3:0}
i=1  x=2  comp=4  map={3:0}, no 4      → store {3:0, 2:1}
i=2  x=4  comp=2  map has 2 at idx 1   → return [1, 2] ✓
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Brute force | O(N²) | O(1) |
| Hash map | O(N) | O(N) |

---

## Similar Problems
- Two Sum II – Input Array Is Sorted (LC #167) — two pointers
- 3Sum (LC #15)
- 4Sum II (LC #454)

---

## Related Patterns
- [Hashing](../../Patterns/05_Hashing.md)

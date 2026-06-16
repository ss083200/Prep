# Two Sum — LC #1

**Pattern:** Hashing  
**Difficulty:** Easy  
**Companies:** Every company  
**Link:** [LeetCode #1](https://leetcode.com/problems/two-sum/)

---

## Problem Statement

Given array and target, return indices of two numbers that add up to target. Exactly one solution exists.

### Examples

```
Input: nums = [2,7,11,15], target = 9    Output: [0,1]
```

---

## Approach 1 — Brute Force — O(N²)

```cpp
vector<int> twoSum(vector<int>& nums, int target) {
    for (int i = 0; i < nums.size(); i++)
        for (int j = i + 1; j < nums.size(); j++)
            if (nums[i] + nums[j] == target) return {i, j};
    return {};
}
```

## Approach 2 — Hash Map (One Pass) — O(N) ⭐

```cpp
vector<int> twoSum(vector<int>& nums, int target) {
    unordered_map<int, int> seen;  // value → index
    for (int i = 0; i < nums.size(); i++) {
        int complement = target - nums[i];
        if (seen.count(complement)) return {seen[complement], i};
        seen[nums[i]] = i;
    }
    return {};
}
```

| Approach | Time | Space |
|----------|------|-------|
| Brute Force | O(N²) | O(1) |
| Hash Map | O(N) | O(N) ⭐ |

---

## Similar Problems
- [3Sum (LC #15)](https://leetcode.com/problems/3sum/)
- [Two Sum II - Sorted (LC #167)](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/)

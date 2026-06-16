# Longest Consecutive Sequence — LC #128

**Pattern:** Hashing  
**Difficulty:** Medium  
**Companies:** Google, Amazon, Meta, Microsoft  
**Link:** [LeetCode #128](https://leetcode.com/problems/longest-consecutive-sequence/)

---

## Problem Statement

Given unsorted array, find the length of the longest consecutive elements sequence in O(N) time.

### Examples

```
Input: nums = [100,4,200,1,3,2]    Output: 4 (sequence: [1,2,3,4])
```

---

## 🔑 Core Intuition

> "Put everything in a HashSet. For each number, only start counting if (num-1) is NOT in the set — this means it's the START of a sequence. Then count forwards."

---

## Approach 1 — Sort — O(N log N)

```cpp
int longestConsecutive(vector<int>& nums) {
    if (nums.empty()) return 0;
    sort(nums.begin(), nums.end());
    int maxLen = 1, curr = 1;
    for (int i = 1; i < nums.size(); i++) {
        if (nums[i] == nums[i-1]) continue;
        if (nums[i] == nums[i-1] + 1) curr++;
        else curr = 1;
        maxLen = max(maxLen, curr);
    }
    return maxLen;
}
```

## Approach 2 — HashSet — O(N) ⭐

```cpp
int longestConsecutive(vector<int>& nums) {
    unordered_set<int> numSet(nums.begin(), nums.end());
    int maxLen = 0;
    
    for (int num : numSet) {
        // Only start counting from sequence start
        if (!numSet.count(num - 1)) {
            int curr = num;
            int length = 1;
            while (numSet.count(curr + 1)) {
                curr++;
                length++;
            }
            maxLen = max(maxLen, length);
        }
    }
    
    return maxLen;
}
```

| Approach | Time | Space |
|----------|------|-------|
| Sort | O(N log N) | O(1) |
| HashSet | O(N) | O(N) ⭐ |

---

## Similar Problems
- [Union Find problems](https://leetcode.com/problems/longest-consecutive-sequence/)
- [Missing Number (LC #268)](https://leetcode.com/problems/missing-number/)

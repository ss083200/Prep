# 3Sum — LC #15

**Pattern:** Two Pointers / Sorting  
**Difficulty:** Medium  
**Companies:** Amazon, Meta, Google, Microsoft, Bloomberg  
**Link:** [LeetCode #15](https://leetcode.com/problems/3sum/)

---

## Problem Statement

Find all unique triplets that sum to zero.

### Examples

```
Input: nums = [-1,0,1,2,-1,-4]
Output: [[-1,-1,2],[-1,0,1]]
```

---

## 🔑 Core Intuition

> "Sort → fix one element → two-pointer on remaining. Skip duplicates at all levels."

---

## Approach 1 — Brute Force — O(N³)

```cpp
vector<vector<int>> threeSum(vector<int>& nums) {
    set<vector<int>> result;
    sort(nums.begin(), nums.end());
    for (int i = 0; i < nums.size(); i++)
        for (int j = i+1; j < nums.size(); j++)
            for (int k = j+1; k < nums.size(); k++)
                if (nums[i]+nums[j]+nums[k] == 0)
                    result.insert({nums[i], nums[j], nums[k]});
    return vector<vector<int>>(result.begin(), result.end());
}
```

## Approach 2 — Sort + Two Pointers — O(N²) ⭐

```cpp
vector<vector<int>> threeSum(vector<int>& nums) {
    sort(nums.begin(), nums.end());
    vector<vector<int>> result;
    
    for (int i = 0; i < (int)nums.size() - 2; i++) {
        if (i > 0 && nums[i] == nums[i-1]) continue;  // Skip duplicate i
        
        int lo = i + 1, hi = nums.size() - 1;
        while (lo < hi) {
            int sum = nums[i] + nums[lo] + nums[hi];
            if (sum < 0) lo++;
            else if (sum > 0) hi--;
            else {
                result.push_back({nums[i], nums[lo], nums[hi]});
                while (lo < hi && nums[lo] == nums[lo+1]) lo++;   // Skip dup
                while (lo < hi && nums[hi] == nums[hi-1]) hi--;   // Skip dup
                lo++; hi--;
            }
        }
    }
    
    return result;
}
```

| Approach | Time | Space |
|----------|------|-------|
| Brute Force | O(N³) | O(1) |
| Two Pointers | O(N²) | O(1) ⭐ |

---

## Similar Problems
- [Two Sum (LC #1)](https://leetcode.com/problems/two-sum/)
- [4Sum (LC #18)](https://leetcode.com/problems/4sum/)
- [3Sum Closest (LC #16)](https://leetcode.com/problems/3sum-closest/)

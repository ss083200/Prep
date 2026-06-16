# Product of Array Except Self — LC #238

**Pattern:** Prefix/Suffix Products  
**Difficulty:** Medium  
**Companies:** Amazon, Meta, Google, Microsoft, Apple  
**Link:** [LeetCode #238](https://leetcode.com/problems/product-of-array-except-self/)

---

## Problem Statement

Return array where `answer[i]` = product of all elements except `nums[i]`. No division. O(N) time.

### Examples

```
Input: nums = [1,2,3,4]    Output: [24,12,8,6]
Input: nums = [-1,1,0,-3,3] Output: [0,0,9,0,0]
```

---

## 🔑 Core Intuition

> "answer[i] = (product of all elements to the left) × (product of all elements to the right). Compute prefix products L→R, then suffix products R→L."

```
╔════════════════════════════════════════════════════════╗
║  nums =    [1,   2,   3,   4]                         ║
║  prefix =  [1,   1,   2,   6]   (product before i)   ║
║  suffix =  [24,  12,  4,   1]   (product after i)    ║
║  answer =  [24,  12,  8,   6]   prefix × suffix      ║
╚════════════════════════════════════════════════════════╝
```

---

## Approach 1 — Two Arrays (Prefix + Suffix) — O(N) time, O(N) space

```cpp
vector<int> productExceptSelf(vector<int>& nums) {
    int n = nums.size();
    vector<int> prefix(n, 1), suffix(n, 1), result(n);
    
    for (int i = 1; i < n; i++) prefix[i] = prefix[i-1] * nums[i-1];
    for (int i = n-2; i >= 0; i--) suffix[i] = suffix[i+1] * nums[i+1];
    for (int i = 0; i < n; i++) result[i] = prefix[i] * suffix[i];
    
    return result;
}
```

## Approach 2 — Single Array + Running Suffix — O(N) time, O(1) space ⭐

```cpp
vector<int> productExceptSelf(vector<int>& nums) {
    int n = nums.size();
    vector<int> answer(n, 1);
    
    // Left pass: answer[i] = product of all elements to the left
    int prefix = 1;
    for (int i = 0; i < n; i++) {
        answer[i] = prefix;
        prefix *= nums[i];
    }
    
    // Right pass: multiply by product of all elements to the right
    int suffix = 1;
    for (int i = n - 1; i >= 0; i--) {
        answer[i] *= suffix;
        suffix *= nums[i];
    }
    
    return answer;
}
```

| Approach | Time | Space |
|----------|------|-------|
| Two Arrays | O(N) | O(N) |
| Single Array | O(N) | O(1) ⭐ (output not counted) |

---

## Similar Problems
- [Trapping Rain Water (LC #42)](https://leetcode.com/problems/trapping-rain-water/)
- [Maximum Product Subarray (LC #152)](https://leetcode.com/problems/maximum-product-subarray/)

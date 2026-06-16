# Subarray Sum Equals K / Maximum Subarray — LC #560 / #53

**Pattern:** Prefix Sum / Kadane's  
**Difficulty:** Medium  
**Companies:** Google, Meta, Amazon, Microsoft  

---

## Subarray Sum Equals K (LC #560)

### Problem
Find total number of continuous subarrays whose sum equals k.

### Deep Intuition

> "If prefix[j] - prefix[i] = k, then subarray (i,j] sums to k. So for each j, we need count of prefix[i] = prefix[j] - k. Store prefix sums in a HashMap!"

```
╔══════════════════════════════════════════════════════════════╗
║  nums = [1, 1, 1], k = 2                                    ║
║                                                              ║
║  prefix sums: 0, 1, 2, 3                                    ║
║                                                              ║
║  At prefix=2: need prefix=0, found 1 time → count=1        ║
║  At prefix=3: need prefix=1, found 1 time → count=2        ║
║                                                              ║
║  Subarrays: [1,1] starting at index 0, [1,1] at index 1    ║
╚══════════════════════════════════════════════════════════════╝
```

### Solution

```cpp
int subarraySum(vector<int>& nums, int k) {
    unordered_map<int, int> prefixCount;
    prefixCount[0] = 1;  // Empty prefix
    int sum = 0, count = 0;
    
    for (int num : nums) {
        sum += num;
        if (prefixCount.count(sum - k))
            count += prefixCount[sum - k];
        prefixCount[sum]++;
    }
    
    return count;
}
```

| Time | Space |
|------|-------|
| O(N) | O(N) |

---

## Maximum Subarray (LC #53) — Kadane's Algorithm

### Problem
Find contiguous subarray with largest sum.

### Deep Intuition

> "At each position, decide: extend previous subarray or start fresh? If previous sum is negative, starting fresh is always better. This is Kadane's algorithm."

```
╔══════════════════════════════════════════════════════════════╗
║  nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]                    ║
║                                                              ║
║  currentMax: -2, 1, -2, 4, 3, 5, 6, 1, 5                   ║
║  Decision:   S   S   E   S  E  E  E  E  E                  ║
║  (S=start fresh, E=extend)                                   ║
║                                                              ║
║  globalMax = 6 (subarray [4, -1, 2, 1])                     ║
║                                                              ║
║  Rule: currentMax = max(nums[i], currentMax + nums[i])       ║
║  If currentMax < 0, reset! Previous sum is dragging us down. ║
╚══════════════════════════════════════════════════════════════╝
```

### Solution

```cpp
int maxSubArray(vector<int>& nums) {
    int currentMax = nums[0], globalMax = nums[0];
    
    for (int i = 1; i < nums.size(); i++) {
        currentMax = max(nums[i], currentMax + nums[i]);
        globalMax = max(globalMax, currentMax);
    }
    
    return globalMax;
}
```

| Time | Space |
|------|-------|
| O(N) | O(1) |

### Follow-up: Divide and Conquer O(N log N)
Split array, max subarray is either in left half, right half, or crosses middle.

---

## Maximum Product Subarray (LC #152)

### Intuition
> "Track both max AND min at each position. A negative × negative = positive (min can become max!)"

```cpp
int maxProduct(vector<int>& nums) {
    int maxSoFar = nums[0], minSoFar = nums[0], result = nums[0];
    
    for (int i = 1; i < nums.size(); i++) {
        if (nums[i] < 0) swap(maxSoFar, minSoFar);  // Negative flips max/min
        
        maxSoFar = max(nums[i], maxSoFar * nums[i]);
        minSoFar = min(nums[i], minSoFar * nums[i]);
        result = max(result, maxSoFar);
    }
    
    return result;
}
```

---

## Similar Problems
- [Minimum Size Subarray Sum (LC #209)](https://leetcode.com/problems/minimum-size-subarray-sum/)
- [Subarray Product Less Than K (LC #713)](https://leetcode.com/problems/subarray-product-less-than-k/)

# Sliding Window Maximum — LC #239

**Pattern:** Heap / Monotonic Deque  
**Difficulty:** Hard  
**Companies:** Amazon, Google, Microsoft, Meta  
**Link:** [LeetCode #239](https://leetcode.com/problems/sliding-window-maximum/)

---

## Problem Statement

Given array `nums` and sliding window of size `k`, return the max value in each window position as it slides from left to right.

### Examples

```
Input: nums = [1,3,-1,-3,5,3,6,7], k = 3
Output: [3,3,5,5,6,7]

Window positions:         Max:
[1  3  -1] -3  5  3  6  7    → 3
 1 [3  -1  -3] 5  3  6  7    → 3
 1  3 [-1  -3  5] 3  6  7    → 5
 1  3  -1 [-3  5  3] 6  7    → 5
 1  3  -1  -3 [5  3  6] 7    → 6
 1  3  -1  -3  5 [3  6  7]   → 7
```

---

## 🔑 Core Intuition

> "Monotonic decreasing deque: front = max of current window. Remove elements that can never be the answer (smaller elements behind larger ones). Remove front if it falls outside window."

```
╔═══════════════════════════════════════════════════════════╗
║  MONOTONIC DEQUE PROPERTY                                 ║
║  Always decreasing: front is largest in window            ║
║                                                           ║
║  nums = [1, 3, -1, -3, 5, ...]  k=3                     ║
║                                                           ║
║  Step 1: deque = [1]                                     ║
║  Step 2: 3 > 1 → pop 1, deque = [3]                    ║
║  Step 3: -1 < 3 → deque = [3, -1]   window full → ans=3║
║  Step 4: -3 < -1 → deque = [3,-1,-3] ans=3             ║
║  Step 5: 5 > all → pop all, deque = [5]  ans=5         ║
║                                                           ║
║  KEY: When we see a bigger element, smaller elements     ║
║  to its left will NEVER be the max (they leave first)    ║
╚═══════════════════════════════════════════════════════════╝
```

---

## Approach 1 — Brute Force — O(N·K)

```cpp
vector<int> maxSlidingWindow(vector<int>& nums, int k) {
    vector<int> result;
    for (int i = 0; i <= nums.size() - k; i++) {
        int maxVal = *max_element(nums.begin() + i, nums.begin() + i + k);
        result.push_back(maxVal);
    }
    return result;
}
```

---

## Approach 2 — Max-Heap — O(N log N)

```cpp
vector<int> maxSlidingWindow(vector<int>& nums, int k) {
    priority_queue<pair<int,int>> maxHeap;  // {value, index}
    vector<int> result;
    
    for (int i = 0; i < nums.size(); i++) {
        maxHeap.push({nums[i], i});
        
        // Remove elements outside window (lazy deletion)
        while (maxHeap.top().second <= i - k) maxHeap.pop();
        
        if (i >= k - 1) result.push_back(maxHeap.top().first);
    }
    return result;
}
```

| Time | Space |
|------|-------|
| O(N log N) worst | O(N) |

---

## Approach 3 — Monotonic Deque — O(N) ⭐ OPTIMAL

```cpp
vector<int> maxSlidingWindow(vector<int>& nums, int k) {
    deque<int> dq;  // Stores INDICES, maintains decreasing values
    vector<int> result;
    
    for (int i = 0; i < nums.size(); i++) {
        // Remove elements outside window from front
        while (!dq.empty() && dq.front() <= i - k)
            dq.pop_front();
        
        // Remove smaller elements from back (they'll never be max)
        while (!dq.empty() && nums[dq.back()] <= nums[i])
            dq.pop_back();
        
        dq.push_back(i);
        
        // Window is full, record answer
        if (i >= k - 1)
            result.push_back(nums[dq.front()]);
    }
    
    return result;
}
```

| Time | Space |
|------|-------|
| O(N) | O(K) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute Force | O(N·K) | O(1) | TLE for large inputs |
| Max-Heap | O(N log N) | O(N) | Lazy deletion |
| Monotonic Deque | O(N) | O(K) | Optimal ⭐ |

---

## Similar Problems
- [Min Stack (LC #155)](https://leetcode.com/problems/min-stack/)
- [Shortest Subarray with Sum ≥ K (LC #862)](https://leetcode.com/problems/shortest-subarray-with-sum-at-least-k/)
- [Sliding Window Median (LC #480)](https://leetcode.com/problems/sliding-window-median/)

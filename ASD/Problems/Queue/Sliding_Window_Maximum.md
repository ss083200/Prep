# Sliding Window Maximum — LC #239

**Pattern:** Monotonic Deque  
**Difficulty:** Hard  
**Companies:** Amazon, Google, Meta, Microsoft  
**Link:** [LeetCode #239](https://leetcode.com/problems/sliding-window-maximum/)

---

## Problem Statement

Given array and window size k, return max of each sliding window.

### Examples

```
Input: nums=[1,3,-1,-3,5,3,6,7], k=3
Output: [3,3,5,5,6,7]
```

---

## 🔑 Hook
> "Monotonic decreasing deque: front = max of current window. Remove smaller elements from back (they'll never be max). Remove expired elements from front."

---

## Approach 1 — Brute Force — O(NK)

```cpp
vector<int> maxSlidingWindow(vector<int>& nums, int k) {
    vector<int> result;
    for (int i = 0; i <= nums.size() - k; i++)
        result.push_back(*max_element(nums.begin()+i, nums.begin()+i+k));
    return result;
}
```

| Time | Space |
|------|-------|
| O(NK) | O(1) |

---

## Approach 2 — Max Heap — O(N log N)

```cpp
vector<int> maxSlidingWindow(vector<int>& nums, int k) {
    priority_queue<pair<int,int>> pq;  // {value, index}
    vector<int> result;
    
    for (int i = 0; i < nums.size(); i++) {
        pq.push({nums[i], i});
        if (i >= k - 1) {
            while (pq.top().second <= i - k) pq.pop();  // Remove expired
            result.push_back(pq.top().first);
        }
    }
    return result;
}
```

| Time | Space |
|------|-------|
| O(N log N) | O(N) |

---

## Approach 3 — Monotonic Deque — O(N) ⭐ OPTIMAL

```cpp
vector<int> maxSlidingWindow(vector<int>& nums, int k) {
    deque<int> dq;  // Stores indices, values are decreasing
    vector<int> result;
    
    for (int i = 0; i < nums.size(); i++) {
        // Remove expired elements from front
        while (!dq.empty() && dq.front() <= i - k)
            dq.pop_front();
        
        // Remove smaller elements from back (they're useless)
        while (!dq.empty() && nums[dq.back()] <= nums[i])
            dq.pop_back();
        
        dq.push_back(i);
        
        // Window is full, record max (front of deque)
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

## Visual Dry Run

```
nums = [1, 3, -1, -3, 5, 3, 6, 7], k=3

i=0: dq=[0]           (val: 1)
i=1: dq=[1]           (3>1, pop 0) → val: 3
i=2: dq=[1,2]         (-1<3, keep) → result=[3]
i=3: dq=[1,2,3]→[1,3] → expired check: 1 still valid? i-k=0, 1>0 ✓
     Actually dq=[1,3]  → result=[3,3]  (wait, -3 < -1, keep: dq=[1,2,3])
     Front=1, i-k=0, 1>0 ✓ → max=nums[1]=3
i=4: Remove from back: 5>all → dq=[4] → result=[3,3,5]
i=5: dq=[4,5] → max=5 → result=[3,3,5,5]
i=6: dq=[6] → max=6 → result=[3,3,5,5,6]
i=7: dq=[7] → max=7 → result=[3,3,5,5,6,7]
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute force | O(NK) | O(1) | TLE for large N |
| Heap | O(N log N) | O(N) | Lazy deletion |
| Monotonic deque | O(N) | O(K) | Optimal |

## Related Patterns
- [Sliding Window](../../Patterns/02_Sliding_Window.md)
- [Monotonic Stack/Deque](../../Patterns/07_Stack_Monotonic.md)

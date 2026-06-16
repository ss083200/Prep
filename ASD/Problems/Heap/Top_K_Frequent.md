# Top K Frequent Elements — LC #347

**Pattern:** Heap / Bucket Sort  
**Difficulty:** Medium  
**Companies:** Amazon, Meta, Google, Microsoft  
**Link:** [LeetCode #347](https://leetcode.com/problems/top-k-frequent-elements/)

---

## Problem Statement

Given an integer array `nums` and an integer `k`, return the `k` most frequent elements. Answer may be returned in any order.

### Examples

```
Input: nums = [1,1,1,2,2,3], k = 2    Output: [1,2]
Input: nums = [1], k = 1               Output: [1]
```

---

## 🔑 Core Intuition

> "Count frequencies → then find top K. Three ways: sort by freq (N log N), min-heap of size K (N log K), bucket sort by frequency (O(N))."

---

## Approach 1 — Sort by Frequency — O(N log N)

```cpp
vector<int> topKFrequent(vector<int>& nums, int k) {
    unordered_map<int, int> freq;
    for (int n : nums) freq[n]++;
    
    vector<pair<int,int>> freqVec(freq.begin(), freq.end());
    sort(freqVec.begin(), freqVec.end(), [](auto& a, auto& b) {
        return a.second > b.second;
    });
    
    vector<int> result;
    for (int i = 0; i < k; i++) result.push_back(freqVec[i].first);
    return result;
}
```

---

## Approach 2 — Min-Heap of size K — O(N log K)

```cpp
vector<int> topKFrequent(vector<int>& nums, int k) {
    unordered_map<int, int> freq;
    for (int n : nums) freq[n]++;
    
    // Min-heap: (frequency, number) — smallest freq on top
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<>> minHeap;
    
    for (auto& [num, cnt] : freq) {
        minHeap.push({cnt, num});
        if (minHeap.size() > k) minHeap.pop();  // Keep only top K
    }
    
    vector<int> result;
    while (!minHeap.empty()) {
        result.push_back(minHeap.top().second);
        minHeap.pop();
    }
    return result;
}
```

| Time | Space |
|------|-------|
| O(N log K) | O(N) map + O(K) heap |

---

## Approach 3 — Bucket Sort — O(N) ⭐ OPTIMAL

**Intuition:** Maximum frequency ≤ N. Create buckets where bucket[i] = numbers with frequency i. Collect from highest bucket down.

```cpp
vector<int> topKFrequent(vector<int>& nums, int k) {
    unordered_map<int, int> freq;
    for (int n : nums) freq[n]++;
    
    int n = nums.size();
    vector<vector<int>> buckets(n + 1);  // bucket[freq] = list of numbers
    for (auto& [num, cnt] : freq)
        buckets[cnt].push_back(num);
    
    vector<int> result;
    for (int i = n; i >= 0 && result.size() < k; i--) {
        for (int num : buckets[i]) {
            result.push_back(num);
            if (result.size() == k) break;
        }
    }
    
    return result;
}
```

| Time | Space |
|------|-------|
| O(N) | O(N) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Sort | O(N log N) | O(N) | Simple |
| Min-Heap | O(N log K) | O(N) | Good for streaming |
| Bucket Sort | O(N) | O(N) | Optimal ⭐ |

---

## Similar Problems
- [Kth Largest Element (LC #215)](https://leetcode.com/problems/kth-largest-element-in-an-array/)
- [Sort Characters by Frequency (LC #451)](https://leetcode.com/problems/sort-characters-by-frequency/)
- [Top K Frequent Words (LC #692)](https://leetcode.com/problems/top-k-frequent-words/)

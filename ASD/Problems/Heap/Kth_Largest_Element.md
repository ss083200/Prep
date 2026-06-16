# Kth Largest Element in Array — LC #215

**Pattern:** Heap / QuickSelect  
**Difficulty:** Medium  
**Companies:** Meta, Amazon, Google, Microsoft, Apple  
**Link:** [LeetCode #215](https://leetcode.com/problems/kth-largest-element-in-an-array/)

---

## Problem Statement

Given an integer array `nums` and an integer `k`, return the `k`th largest element. Note: it is the kth largest in sorted order, not the kth distinct.

### Examples

```
Input: nums = [3,2,1,5,6,4], k = 2    Output: 5
Input: nums = [3,2,3,1,2,4,5,5,6], k = 4   Output: 4
```

---

## 🔑 Core Intuition

> "Three approaches: Sort (N log N), Min-Heap of size k (N log k), QuickSelect (average O(N)). QuickSelect = partial quicksort — only recurse into the partition containing the answer."

---

## Approach 1 — Sort — O(N log N)

```cpp
int findKthLargest(vector<int>& nums, int k) {
    sort(nums.begin(), nums.end());
    return nums[nums.size() - k];
}
```

| Time | Space |
|------|-------|
| O(N log N) | O(1) |

---

## Approach 2 — Min-Heap of size K — O(N log K)

**Intuition:** Maintain a min-heap of size k. The top = kth largest. For each element, if it's bigger than top → pop top and push new element.

```cpp
int findKthLargest(vector<int>& nums, int k) {
    priority_queue<int, vector<int>, greater<int>> minHeap;  // Min-heap
    
    for (int num : nums) {
        minHeap.push(num);
        if (minHeap.size() > k) minHeap.pop();  // Keep only k largest
    }
    
    return minHeap.top();  // Smallest among k largest = kth largest
}
```

| Time | Space |
|------|-------|
| O(N log K) | O(K) |

---

## Approach 3 — QuickSelect — O(N) average ⭐

**Intuition:** Partition array around a pivot. If pivot lands at position (n-k), we found the answer. Otherwise recurse into the relevant half only.

```cpp
int findKthLargest(vector<int>& nums, int k) {
    int target = nums.size() - k;  // Index in sorted array
    return quickSelect(nums, 0, nums.size() - 1, target);
}

int quickSelect(vector<int>& nums, int lo, int hi, int target) {
    // Random pivot to avoid worst case
    int pivotIdx = lo + rand() % (hi - lo + 1);
    swap(nums[pivotIdx], nums[hi]);
    
    int pivot = nums[hi];
    int storeIdx = lo;
    
    for (int i = lo; i < hi; i++) {
        if (nums[i] <= pivot) {
            swap(nums[i], nums[storeIdx]);
            storeIdx++;
        }
    }
    swap(nums[storeIdx], nums[hi]);
    
    if (storeIdx == target) return nums[storeIdx];
    else if (storeIdx < target) return quickSelect(nums, storeIdx + 1, hi, target);
    else return quickSelect(nums, lo, storeIdx - 1, target);
}
```

| Time | Space |
|------|-------|
| O(N) average, O(N²) worst | O(log N) stack |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Sort | O(N log N) | O(1) | Simple |
| Min-Heap | O(N log K) | O(K) | Good when K << N |
| QuickSelect | O(N) avg | O(log N) | Fastest average ⭐ |

---

## Similar Problems
- [Top K Frequent Elements (LC #347)](https://leetcode.com/problems/top-k-frequent-elements/)
- [Kth Largest in Stream (LC #703)](https://leetcode.com/problems/kth-largest-element-in-a-stream/)
- [K Closest Points (LC #973)](https://leetcode.com/problems/k-closest-points-to-origin/)

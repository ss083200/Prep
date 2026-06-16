# Find Median from Data Stream — LC #295

**Pattern:** Two Heaps  
**Difficulty:** Hard  
**Companies:** Amazon, Google, Meta, Microsoft, Apple  
**Link:** [LeetCode #295](https://leetcode.com/problems/find-median-from-data-stream/)

---

## Problem Statement

Design a data structure that supports adding integers and finding the median of all elements added so far.

### Examples

```
addNum(1)    → median = 1
addNum(2)    → median = 1.5
addNum(3)    → median = 2
```

---

## 🔑 Core Intuition

> "Two heaps: max-heap for lower half, min-heap for upper half. Median is always at the tops. Balance sizes so they differ by at most 1."

```
╔═══════════════════════════════════════════════════════════════════╗
║  TWO HEAPS INVARIANT                                              ║
║                                                                   ║
║  maxHeap (lower half)     |     minHeap (upper half)             ║
║  stores smaller elements  |     stores larger elements           ║
║  top = largest of lower   |     top = smallest of upper          ║
║                                                                   ║
║  [1, 2, 3] | [4, 5, 6]                                          ║
║   maxH top=3  minH top=4                                         ║
║                                                                   ║
║  Median = (3 + 4) / 2 = 3.5  (even count)                       ║
║  OR median = maxHeap.top()     (odd count, maxH has extra)       ║
║                                                                   ║
║  BALANCE RULE: |maxH.size - minH.size| <= 1                     ║
║  We keep maxH.size >= minH.size (maxH holds median for odd)     ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — Brute Force (Sort on every query) — O(N log N) per find

```cpp
class MedianFinder {
    vector<int> data;
public:
    void addNum(int num) { data.push_back(num); }
    double findMedian() {
        sort(data.begin(), data.end());
        int n = data.size();
        return n % 2 ? data[n/2] : (data[n/2-1] + data[n/2]) / 2.0;
    }
};
```

---

## Approach 2 — Two Heaps — O(log N) add, O(1) find ⭐ OPTIMAL

```cpp
class MedianFinder {
    priority_queue<int> maxHeap;                              // Lower half (max on top)
    priority_queue<int, vector<int>, greater<int>> minHeap;  // Upper half (min on top)
    
public:
    void addNum(int num) {
        maxHeap.push(num);  // Always add to lower half first
        
        // Ensure maxHeap's top <= minHeap's top
        minHeap.push(maxHeap.top());
        maxHeap.pop();
        
        // Balance: maxHeap can have at most 1 more than minHeap
        if (minHeap.size() > maxHeap.size()) {
            maxHeap.push(minHeap.top());
            minHeap.pop();
        }
    }
    
    double findMedian() {
        if (maxHeap.size() > minHeap.size())
            return maxHeap.top();  // Odd count
        return (maxHeap.top() + minHeap.top()) / 2.0;  // Even count
    }
};
```

| Operation | Time | Space |
|-----------|------|-------|
| addNum | O(log N) | - |
| findMedian | O(1) | - |
| Total space | - | O(N) |

---

## Approach 3 — Sorted Insertion (Binary Search) — O(N) add, O(1) find

```cpp
class MedianFinder {
    vector<int> data;
public:
    void addNum(int num) {
        auto it = lower_bound(data.begin(), data.end(), num);
        data.insert(it, num);  // O(N) due to shifting
    }
    double findMedian() {
        int n = data.size();
        return n % 2 ? data[n/2] : (data[n/2-1] + data[n/2]) / 2.0;
    }
};
```

---

## Complexity Summary

| Approach | addNum | findMedian | Space |
|----------|--------|------------|-------|
| Sort on query | O(1) | O(N log N) | O(N) |
| Two Heaps | O(log N) | O(1) | O(N) ⭐ |
| Sorted insertion | O(N) | O(1) | O(N) |

---

## Similar Problems
- [Sliding Window Median (LC #480)](https://leetcode.com/problems/sliding-window-median/)
- [IPO (LC #502)](https://leetcode.com/problems/ipo/)

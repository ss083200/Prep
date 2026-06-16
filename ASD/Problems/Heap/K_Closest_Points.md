# K Closest Points to Origin — LC #973

**Pattern:** Heap / QuickSelect  
**Difficulty:** Medium  
**Companies:** Amazon, Meta, Google  
**Link:** [LeetCode #973](https://leetcode.com/problems/k-closest-points-to-origin/)

---

## Problem Statement

Given array of points and integer `k`, return the `k` closest points to origin (0,0). Distance = sqrt(x² + y²) but we compare x² + y² directly.

### Examples

```
Input: points = [[1,3],[-2,2]], k = 1
Output: [[-2,2]]   (dist² = 4+4 = 8 vs 1+9 = 10)
```

---

## 🔑 Core Intuition

> "Same pattern as Kth Largest — find K smallest distances. Max-heap of size K, QuickSelect, or simple sort."

---

## Approach 1 — Sort — O(N log N)

```cpp
vector<vector<int>> kClosest(vector<vector<int>>& points, int k) {
    sort(points.begin(), points.end(), [](auto& a, auto& b) {
        return a[0]*a[0] + a[1]*a[1] < b[0]*b[0] + b[1]*b[1];
    });
    return vector<vector<int>>(points.begin(), points.begin() + k);
}
```

---

## Approach 2 — Max-Heap of size K — O(N log K) ⭐

```cpp
vector<vector<int>> kClosest(vector<vector<int>>& points, int k) {
    // Max-heap: (distance², point) — farthest of K closest on top
    auto cmp = [](vector<int>& a, vector<int>& b) {
        return a[0]*a[0]+a[1]*a[1] < b[0]*b[0]+b[1]*b[1];
    };
    priority_queue<vector<int>, vector<vector<int>>, decltype(cmp)> maxHeap(cmp);
    
    for (auto& p : points) {
        maxHeap.push(p);
        if (maxHeap.size() > k) maxHeap.pop();
    }
    
    vector<vector<int>> result;
    while (!maxHeap.empty()) {
        result.push_back(maxHeap.top());
        maxHeap.pop();
    }
    return result;
}
```

---

## Approach 3 — QuickSelect — O(N) average

```cpp
vector<vector<int>> kClosest(vector<vector<int>>& points, int k) {
    int lo = 0, hi = points.size() - 1;
    while (lo < hi) {
        int pivot = partition(points, lo, hi);
        if (pivot == k) break;
        else if (pivot < k) lo = pivot + 1;
        else hi = pivot - 1;
    }
    return vector<vector<int>>(points.begin(), points.begin() + k);
}

int partition(vector<vector<int>>& pts, int lo, int hi) {
    int pivotDist = dist(pts[hi]);
    int store = lo;
    for (int i = lo; i < hi; i++) {
        if (dist(pts[i]) <= pivotDist) swap(pts[i], pts[store++]);
    }
    swap(pts[store], pts[hi]);
    return store;
}

int dist(vector<int>& p) { return p[0]*p[0] + p[1]*p[1]; }
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Sort | O(N log N) | O(1) | Simple |
| Max-Heap | O(N log K) | O(K) | Optimal for streaming ⭐ |
| QuickSelect | O(N) avg | O(1) | Best average |

---

## Similar Problems
- [Kth Largest Element (LC #215)](https://leetcode.com/problems/kth-largest-element-in-an-array/)
- [Top K Frequent Elements (LC #347)](https://leetcode.com/problems/top-k-frequent-elements/)

# Insert Interval — LC #57

**Pattern:** Intervals  
**Difficulty:** Medium  
**Companies:** Google, Amazon, Meta, Microsoft  
**Link:** [LeetCode #57](https://leetcode.com/problems/insert-interval/)

---

## Problem Statement

Given a sorted list of non-overlapping intervals, insert a new interval (merge if necessary).

### Examples

```
Input: intervals = [[1,3],[6,9]], newInterval = [2,5]
Output: [[1,5],[6,9]]

Input: intervals = [[1,2],[3,5],[6,7],[8,10],[12,16]], newInterval = [4,8]
Output: [[1,2],[3,10],[12,16]]
```

---

## 🔑 Core Intuition

> "Three phases: (1) Add all intervals ending before new one starts. (2) Merge all overlapping with new interval. (3) Add remaining."

```
╔═══════════════════════════════════════════════════════╗
║  intervals = [1,2] [3,5] [6,7] [8,10] [12,16]       ║
║  newInterval = [4,8]                                  ║
║                                                       ║
║  Phase 1: [1,2] ends before 4 → add directly         ║
║  Phase 2: [3,5] overlaps [4,8] → merge to [3,8]     ║
║           [6,7] overlaps [3,8] → merge to [3,8]     ║
║           [8,10] overlaps [3,8] → merge to [3,10]   ║
║  Phase 3: [12,16] starts after 10 → add directly    ║
║                                                       ║
║  Result: [1,2] [3,10] [12,16]                        ║
╚═══════════════════════════════════════════════════════╝
```

---

## Approach — Three-Phase Linear Scan — O(N) ⭐

```cpp
vector<vector<int>> insert(vector<vector<int>>& intervals, vector<int>& newInterval) {
    vector<vector<int>> result;
    int i = 0, n = intervals.size();
    
    // Phase 1: Add all intervals that end before newInterval starts
    while (i < n && intervals[i][1] < newInterval[0]) {
        result.push_back(intervals[i]);
        i++;
    }
    
    // Phase 2: Merge all overlapping intervals with newInterval
    while (i < n && intervals[i][0] <= newInterval[1]) {
        newInterval[0] = min(newInterval[0], intervals[i][0]);
        newInterval[1] = max(newInterval[1], intervals[i][1]);
        i++;
    }
    result.push_back(newInterval);
    
    // Phase 3: Add remaining intervals
    while (i < n) {
        result.push_back(intervals[i]);
        i++;
    }
    
    return result;
}
```

| Time | Space |
|------|-------|
| O(N) | O(N) output |

---

## Similar Problems
- [Merge Intervals (LC #56)](https://leetcode.com/problems/merge-intervals/)
- [Range Module (LC #715)](https://leetcode.com/problems/range-module/)

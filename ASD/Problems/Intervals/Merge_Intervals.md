# Merge Intervals — LC #56

**Pattern:** Intervals  
**Difficulty:** Medium  
**Companies:** Google, Amazon, Meta, Microsoft, Bloomberg  
**Link:** [LeetCode #56](https://leetcode.com/problems/merge-intervals/)

---

## Problem Statement

Given array of intervals, merge all overlapping intervals.

### Examples

```
Input: intervals = [[1,3],[2,6],[8,10],[15,18]]
Output: [[1,6],[8,10],[15,18]]

Input: intervals = [[1,4],[4,5]]
Output: [[1,5]]
```

---

## 🔑 Core Intuition

> "Sort by start time. If current interval overlaps with previous (start ≤ prev_end), merge by extending end. Otherwise start new interval."

```
╔═══════════════════════════════════════════════════════╗
║  Sorted: [1,3] [2,6] [8,10] [15,18]                 ║
║                                                       ║
║  [1───3]                                             ║
║     [2──────6]    → overlap! merge to [1,6]          ║
║                [8──10]  → no overlap, new interval   ║
║                           [15──18] → new interval    ║
║                                                       ║
║  Result: [1,6] [8,10] [15,18]                        ║
╚═══════════════════════════════════════════════════════╝
```

---

## Approach 1 — Sort + Linear Merge — O(N log N) ⭐

```cpp
vector<vector<int>> merge(vector<vector<int>>& intervals) {
    sort(intervals.begin(), intervals.end());  // Sort by start
    vector<vector<int>> merged;
    
    for (auto& interval : intervals) {
        // No overlap: new interval starts after previous ends
        if (merged.empty() || merged.back()[1] < interval[0]) {
            merged.push_back(interval);
        } else {
            // Overlap: extend end of last merged interval
            merged.back()[1] = max(merged.back()[1], interval[1]);
        }
    }
    
    return merged;
}
```

| Time | Space |
|------|-------|
| O(N log N) | O(N) output |

---

## Similar Problems
- [Insert Interval (LC #57)](https://leetcode.com/problems/insert-interval/)
- [Non-overlapping Intervals (LC #435)](https://leetcode.com/problems/non-overlapping-intervals/)
- [Meeting Rooms II (LC #253)](https://leetcode.com/problems/meeting-rooms-ii/)

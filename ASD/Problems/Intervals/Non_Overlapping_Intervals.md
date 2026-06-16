# Non-Overlapping Intervals — LC #435

**Pattern:** Intervals / Greedy  
**Difficulty:** Medium  
**Companies:** Google, Amazon, Meta  
**Link:** [LeetCode #435](https://leetcode.com/problems/non-overlapping-intervals/)

---

## Problem Statement

Given array of intervals, return the minimum number of intervals to remove to make the rest non-overlapping.

### Examples

```
Input: intervals = [[1,2],[2,3],[3,4],[1,3]]
Output: 1    (Remove [1,3])

Input: intervals = [[1,2],[1,2],[1,2]]
Output: 2
```

---

## 🔑 Core Intuition

> "Greedy: Sort by end time. When overlap detected, remove the interval that ends later (it blocks more future intervals). Equivalent to: count max non-overlapping, subtract from total."

```
╔═══════════════════════════════════════════════════════════╗
║  Sorted by end: [1,2] [1,3] [2,3] [3,4]                 ║
║                                                           ║
║  Keep [1,2] (ends earliest)                              ║
║  [1,3] overlaps with [1,2] → REMOVE (ends later)        ║
║  [2,3] starts at 2 ≥ 2 → no overlap, KEEP              ║
║  [3,4] starts at 3 ≥ 3 → no overlap, KEEP              ║
║                                                           ║
║  Kept: 3 intervals → removed = 4 - 3 = 1                ║
╚═══════════════════════════════════════════════════════════╝
```

---

## Approach — Greedy (Sort by End) — O(N log N) ⭐

```cpp
int eraseOverlapIntervals(vector<vector<int>>& intervals) {
    sort(intervals.begin(), intervals.end(), [](auto& a, auto& b) {
        return a[1] < b[1];  // Sort by end time
    });
    
    int kept = 1;  // Keep first interval
    int prevEnd = intervals[0][1];
    
    for (int i = 1; i < intervals.size(); i++) {
        if (intervals[i][0] >= prevEnd) {  // No overlap
            kept++;
            prevEnd = intervals[i][1];
        }
        // If overlap, skip (remove) current interval
    }
    
    return intervals.size() - kept;
}
```

| Time | Space |
|------|-------|
| O(N log N) | O(1) |

---

## Similar Problems
- [Merge Intervals (LC #56)](https://leetcode.com/problems/merge-intervals/)
- [Minimum Number of Arrows (LC #452)](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/)

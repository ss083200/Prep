# Non-overlapping Intervals — LC #435

**Pattern:** Greedy (Sort by End)  
**Difficulty:** Medium  
**Companies:** Amazon, Google  
**Link:** [LeetCode #435](https://leetcode.com/problems/non-overlapping-intervals/)

---

## Problem Statement

Given array of intervals, return minimum number of intervals to remove to make the rest non-overlapping.

### Examples

```
Input: intervals = [[1,2],[2,3],[3,4],[1,3]]   Output: 1  (remove [1,3])
Input: intervals = [[1,2],[1,2],[1,2]]          Output: 2
```

---

## 🔑 Hook
> "Equivalent to: N - max_non_overlapping. Sort by end time, greedily keep non-overlapping. Remove count = total - kept."

---

## Approach 1 — DP — O(N²)

Sort by end. `dp[i]` = max non-overlapping ending at i.

---

## Approach 2 — Greedy — O(N log N) ⭐

```cpp
int eraseOverlapIntervals(vector<vector<int>>& intervals) {
    sort(intervals.begin(), intervals.end(), [](auto& a, auto& b) {
        return a[1] < b[1];  // Sort by end time
    });
    
    int kept = 1, prevEnd = intervals[0][1];
    
    for (int i = 1; i < intervals.size(); i++) {
        if (intervals[i][0] >= prevEnd) {  // No overlap
            kept++;
            prevEnd = intervals[i][1];
        }
        // else: overlaps → remove this one (greedy: keep earlier-ending)
    }
    
    return intervals.size() - kept;
}
```

| Time | Space |
|------|-------|
| O(N log N) | O(1) extra (sort in place) |

---

## Complexity Summary

| Approach | Time | Space |
|----------|------|-------|
| DP | O(N²) | O(N) |
| Greedy | O(N log N) | O(1) |

## Related Patterns
- [Greedy Interval Scheduling](../../Patterns/35_Greedy_Interval_Scheduling.md)

# Activity Selection / N Meetings in One Room

**Pattern:** Greedy (Sort by End Time)  
**Difficulty:** Medium  
**Companies:** Amazon, De Shaw  
**Link:** [GeeksforGeeks](https://www.geeksforgeeks.org/problems/n-meetings-in-one-room-1587115620/1)

---

## Problem Statement

Given N meetings with start and end times, find maximum number of meetings that can be held in one room (no overlap).

### Examples

```
Input: start=[1,3,0,5,8,5], end=[2,4,6,7,9,9]
Output: 4  (meetings ending at 2,4,7,9)
```

---

## 🔑 Hook
> "Sort by end time. Greedily pick earliest-ending meeting that doesn't conflict. This leaves maximum room for future meetings."

---

## Approach 1 — Brute Force (Try all subsets) — O(2^N)

Generate all subsets of non-overlapping meetings, find max size. Impractical.

---

## Approach 2 — DP (like Weighted Job Scheduling) — O(N log N)

Sort by end, binary search for last compatible. Overkill for unweighted case.

---

## Approach 3 — Greedy (Sort by End) — O(N log N) ⭐ OPTIMAL

```cpp
int maxMeetings(vector<int>& start, vector<int>& end, int n) {
    // Create meeting indices sorted by end time
    vector<int> idx(n);
    iota(idx.begin(), idx.end(), 0);
    sort(idx.begin(), idx.end(), [&](int a, int b) {
        return end[a] < end[b];
    });
    
    int count = 1;              // Pick first meeting
    int lastEnd = end[idx[0]];  // End time of last picked meeting
    
    for (int i = 1; i < n; i++) {
        if (start[idx[i]] > lastEnd) {  // No overlap
            count++;
            lastEnd = end[idx[i]];
        }
    }
    
    return count;
}
```

| Time | Space |
|------|-------|
| O(N log N) | O(N) for sorting |

---

## Why Greedy Works (Proof sketch)

Sorting by end time ensures we always pick the meeting that finishes earliest, leaving the maximum possible time window for remaining meetings. By exchange argument: replacing any selected meeting with one that ends later can only reduce opportunities.

---

## Non-overlapping Intervals (LC #435) — Variant

"Find minimum number of intervals to remove for no overlap" = N - max non-overlapping = N - activity selection result.

```cpp
int eraseOverlapIntervals(vector<vector<int>>& intervals) {
    sort(intervals.begin(), intervals.end(), [](auto& a, auto& b) {
        return a[1] < b[1];  // Sort by end
    });
    
    int keep = 1, lastEnd = intervals[0][1];
    for (int i = 1; i < intervals.size(); i++) {
        if (intervals[i][0] >= lastEnd) {
            keep++;
            lastEnd = intervals[i][1];
        }
    }
    
    return intervals.size() - keep;
}
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| All subsets | O(2^N) | O(N) | Impractical |
| Greedy | O(N log N) | O(N) | Sort by end time |

---

## Similar Problems
- [Non-overlapping Intervals (LC #435)](https://leetcode.com/problems/non-overlapping-intervals/)
- [Minimum Number of Arrows (LC #452)](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/)
- [Meeting Rooms II (LC #253)](https://leetcode.com/problems/meeting-rooms-ii/)

## Related Patterns
- [Greedy Interval Scheduling](../../Patterns/35_Greedy_Interval_Scheduling.md)

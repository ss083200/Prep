# Minimum Number of Arrows to Burst Balloons — LC #452

**Pattern:** Intervals / Greedy  
**Difficulty:** Medium  
**Companies:** Google, Amazon  
**Link:** [LeetCode #452](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/)

---

## Problem Statement

Balloons represented as intervals [start, end]. An arrow at x bursts all balloons where start ≤ x ≤ end. Find minimum arrows to burst all.

### Examples

```
Input: points = [[10,16],[2,8],[1,6],[7,12]]
Output: 2  (arrows at x=6 and x=11)
```

---

## 🔑 Core Intuition

> "Same as non-overlapping intervals but slightly different overlap condition. Sort by end. Fire arrow at the end of current group. Any balloon starting after this end needs a new arrow."

---

## Approach — Greedy (Sort by End) — O(N log N) ⭐

```cpp
int findMinArrowShots(vector<vector<int>>& points) {
    sort(points.begin(), points.end(), [](auto& a, auto& b) {
        return a[1] < b[1];  // Sort by end
    });
    
    int arrows = 1;
    int arrowPos = points[0][1];  // Fire arrow at end of first balloon
    
    for (int i = 1; i < points.size(); i++) {
        if (points[i][0] > arrowPos) {  // Balloon not reached
            arrows++;
            arrowPos = points[i][1];
        }
    }
    
    return arrows;
}
```

| Time | Space |
|------|-------|
| O(N log N) | O(1) |

---

## Similar Problems
- [Non-Overlapping Intervals (LC #435)](https://leetcode.com/problems/non-overlapping-intervals/)
- [Merge Intervals (LC #56)](https://leetcode.com/problems/merge-intervals/)

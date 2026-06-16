# Meeting Rooms II — LC #253

**Pattern:** Heap / Intervals  
**Difficulty:** Medium  
**Companies:** Google, Amazon, Meta, Microsoft, Bloomberg  
**Link:** [LeetCode #253](https://leetcode.com/problems/meeting-rooms-ii/)

---

## Problem Statement

Given an array of meeting time intervals `[[start, end], ...]`, find the minimum number of conference rooms required.

### Examples

```
Input: intervals = [[0,30],[5,10],[15,20]]
Output: 2    (meetings [0,30] and [5,10] overlap)

Input: intervals = [[7,10],[2,4]]
Output: 1
```

---

## 🔑 Core Intuition

> "Track 'how many meetings are happening simultaneously at peak'. Min-heap tracks earliest ending meeting — if new meeting starts after earliest end, reuse that room."

```
╔══════════════════════════════════════════════╗
║  Timeline:                                    ║
║  [0─────────────────────────30]              ║
║       [5────10]                              ║
║                  [15───20]                   ║
║                                              ║
║  At time 5: 2 meetings active → need 2 rooms║
║  At time 15: [5,10] ended, 2 active again   ║
║  Peak = 2 rooms                              ║
╚══════════════════════════════════════════════╝
```

---

## Approach 1 — Brute Force (Check all pairs) — O(N²)

```cpp
int minMeetingRooms(vector<vector<int>>& intervals) {
    int maxRooms = 0;
    for (auto& interval : intervals) {
        int count = 0;
        for (auto& other : intervals) {
            if (other[0] < interval[1] && other[1] > interval[0]) count++;
        }
        maxRooms = max(maxRooms, count);
    }
    return maxRooms;
}
```

---

## Approach 2 — Min-Heap (Simulate Room Assignment) — O(N log N) ⭐

```cpp
int minMeetingRooms(vector<vector<int>>& intervals) {
    sort(intervals.begin(), intervals.end());  // Sort by start time
    
    priority_queue<int, vector<int>, greater<int>> minHeap;  // End times
    
    for (auto& interval : intervals) {
        // If earliest ending room is free, reuse it
        if (!minHeap.empty() && minHeap.top() <= interval[0]) {
            minHeap.pop();
        }
        minHeap.push(interval[1]);  // Assign room (push end time)
    }
    
    return minHeap.size();  // Heap size = number of rooms in use
}
```

| Time | Space |
|------|-------|
| O(N log N) | O(N) |

---

## Approach 3 — Sweep Line (Start/End Events) — O(N log N) ⭐

**Intuition:** +1 at each start, -1 at each end. Max running sum = answer.

```cpp
int minMeetingRooms(vector<vector<int>>& intervals) {
    vector<pair<int,int>> events;
    for (auto& i : intervals) {
        events.push_back({i[0], 1});   // Meeting starts
        events.push_back({i[1], -1});  // Meeting ends
    }
    
    sort(events.begin(), events.end());
    
    int rooms = 0, maxRooms = 0;
    for (auto& [time, delta] : events) {
        rooms += delta;
        maxRooms = max(maxRooms, rooms);
    }
    
    return maxRooms;
}
```

| Time | Space |
|------|-------|
| O(N log N) | O(N) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute Force | O(N²) | O(1) | TLE |
| Min-Heap | O(N log N) | O(N) | Intuitive simulation ⭐ |
| Sweep Line | O(N log N) | O(N) | Elegant ⭐ |

---

## Similar Problems
- [Meeting Rooms (LC #252)](https://leetcode.com/problems/meeting-rooms/)
- [Merge Intervals (LC #56)](https://leetcode.com/problems/merge-intervals/)
- [Car Pooling (LC #1094)](https://leetcode.com/problems/car-pooling/)

# 35 — Greedy: Interval Scheduling

> **Recognize me when:** you have a set of **intervals** (meetings, jobs, ranges) and must select/merge/remove/cover them optimally — "max non-overlapping," "min rooms," "min removals," "merge overlaps," "min arrows." The key move is **sort by the right endpoint (or start)**, then make a locally optimal choice that's provably global.

---

## The Idea

Sorting reveals structure. Two canonical sorts unlock most interval problems:
- **Sort by end time** → greedily keep the interval that finishes earliest (maximizes room for the rest).
- **Sort by start time** → sweep left-to-right to merge overlaps or count concurrent intervals.

```mermaid
flowchart LR
    note["Earliest-finish-first leaves the most time for future intervals.<br/>This greedy choice is provably optimal for max non-overlapping selection."]
```

> **Why earliest finish, not shortest or earliest start:** finishing soonest frees the resource quickest. An exchange argument shows any optimal solution can be rewritten to start with the earliest-finishing interval — so greedy never loses.

---

## Template A — Max Non-Overlapping / Min Removals (LC #435)

```cpp
int eraseOverlapIntervals(vector<vector<int>>& iv) {
    sort(iv.begin(), iv.end(), [](auto& a, auto& b){ return a[1] < b[1]; }); // by END
    int keep = 0, lastEnd = INT_MIN;
    for (auto& x : iv) {
        if (x[0] >= lastEnd) {            // no overlap with last kept
            keep++;
            lastEnd = x[1];               // extend the "kept" frontier
        }                                 // else: overlaps → remove this one
    }
    return (int)iv.size() - keep;         // removals = total − kept
}
```

```mermaid
flowchart TD
    Sort["sort by end ascending"] --> Iter["scan intervals"]
    Iter --> NoOverlap{"start ≥ lastEnd?"}
    NoOverlap -->|yes| Keep["keep it, update lastEnd"]
    NoOverlap -->|no| Drop["overlap → discard"]
```

---

## Template B — Merge Intervals (LC #56)

Sort by **start**; merge each interval into the previous if they overlap.

```cpp
vector<vector<int>> merge(vector<vector<int>>& iv) {
    sort(iv.begin(), iv.end());                    // by start
    vector<vector<int>> res;
    for (auto& x : iv) {
        if (!res.empty() && x[0] <= res.back()[1])  // overlaps previous
            res.back()[1] = max(res.back()[1], x[1]); // extend end
        else
            res.push_back(x);                        // disjoint → new block
    }
    return res;
}
```

> **Overlap test `x[0] <= res.back()[1]`:** touching intervals (`[1,2],[2,3]`) usually count as overlapping → use `<=`. If touching should stay separate, use `<`.

---

## Template C — Minimum Meeting Rooms (LC #253)

Count maximum **concurrent** intervals. Min-heap of end times, or separate sorted starts/ends sweep.

```cpp
int minMeetingRooms(vector<vector<int>>& iv) {
    sort(iv.begin(), iv.end());                    // by start
    priority_queue<int, vector<int>, greater<int>> endHeap;  // active end times
    int rooms = 0;
    for (auto& m : iv) {
        if (!endHeap.empty() && endHeap.top() <= m[0])
            endHeap.pop();                          // a room freed up
        endHeap.push(m[1]);                         // occupy a room
        rooms = max(rooms, (int)endHeap.size());
    }
    return rooms;
}
```

```mermaid
flowchart LR
    note["Heap of end times = currently busy rooms.<br/>Peak heap size during the sweep = minimum rooms needed."]
```

---

## Template D — Minimum Arrows to Burst Balloons (LC #452)

Sort by end; shoot an arrow at each "earliest end," skip all balloons it pierces. (Same greedy as max non-overlapping.)

---

## Recognition Signals

- "Maximum non-overlapping intervals" / "minimum intervals to remove."
- "Merge overlapping intervals" / "insert interval."
- "Minimum meeting rooms / platforms / CPUs."
- "Minimum arrows / points to cover all intervals."
- Anything sortable by endpoint where a local choice frees up future capacity.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Merge Intervals (LC #56) | Medium | Sort by start, merge |
| Insert Interval (LC #57) | Medium | Single insert + merge |
| Non-overlapping Intervals (LC #435) | Medium | Sort by end, remove |
| Minimum Number of Arrows (LC #452) | Medium | Sort by end, cover |
| Meeting Rooms II (LC #253) | Medium | Heap of end times |
| Car Pooling (LC #1094) | Medium | Difference array sweep |

---

## Related Files
- Patterns: [Greedy (General)](36_Greedy_General.md), [Prefix Sum / Difference Array](04_Prefix_Sum_Difference_Array.md), [Top-K Elements](28_Top_K_Elements.md)
- Concepts: [Sorting Algorithms](../Concepts/Sorting_Algorithms.md), [Heaps / Priority Queue](../Concepts/Heaps_Priority_Queue.md)
- Problems: [Intervals](../Problems/Intervals/README.md), [Greedy](../Problems/Greedy/README.md)

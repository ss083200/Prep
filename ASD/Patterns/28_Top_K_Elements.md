# 28 — Top-K Elements (Heap)

> **Recognize me when:** you must find the **K largest / smallest / most frequent** elements, or the **Kth** such element, without fully sorting. A heap of size K gives O(N log K) — far better than O(N log N) sorting when K ≪ N.

---

## The Idea

To keep the **K largest** elements, use a **min-heap of size K**: the smallest of your current top-K sits at the top, so any new element bigger than it kicks the smallest out. (For K **smallest**, use a max-heap.)

```mermaid
flowchart LR
    note["Want K LARGEST → MIN-heap of size K (pop the smallest when full).<br/>Want K SMALLEST → MAX-heap of size K (pop the largest when full)."]
```

> **The counter-intuitive flip:** to track the largest you keep a *min*-heap. The heap top is the "weakest survivor" — the bar a newcomer must beat to enter the club.

---

## Template — Kth Largest Element (LC #215)

```cpp
int findKthLargest(vector<int>& nums, int k) {
    priority_queue<int, vector<int>, greater<int>> minHeap;   // min-heap
    for (int x : nums) {
        minHeap.push(x);
        if ((int)minHeap.size() > k) minHeap.pop();           // drop smallest
    }
    return minHeap.top();                                     // Kth largest
}
```

```mermaid
flowchart TD
    Push["push element"] --> Size{"heap size > K?"}
    Size -->|yes| Pop["pop smallest (heap top)"]
    Size -->|no| Keep["keep all"]
    Pop --> Next["next element"]
    Keep --> Next
    Next --> End["top = Kth largest"]
```

> **Complexity:** O(N log K) time, O(K) space. Compare to sorting's O(N log N). Quickselect gives O(N) average for the *Kth* element specifically, but the heap also yields *all* K with their order.

---

## Template — Top K Frequent Elements (LC #347)

Count frequencies, then heap by frequency.

```cpp
vector<int> topKFrequent(vector<int>& nums, int k) {
    unordered_map<int,int> freq;
    for (int x : nums) freq[x]++;
    // min-heap of {frequency, value}, size K
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<>> pq;
    for (auto& [val, f] : freq) {
        pq.push({f, val});
        if ((int)pq.size() > k) pq.pop();          // drop least frequent
    }
    vector<int> res;
    while (!pq.empty()) { res.push_back(pq.top().second); pq.pop(); }
    return res;
}
```

> **Bucket-sort alternative:** since frequencies range 1..N, you can bucket by frequency for **O(N)** — index = frequency, collect from the high end. Mention this when interviewer pushes past O(N log K).

---

## Variant — K Closest Points to Origin (LC #973)

Use a **max-heap of size K** keyed by distance; pop the farthest when full → the K closest remain.

```cpp
vector<vector<int>> kClosest(vector<vector<int>>& pts, int k) {
    priority_queue<pair<int,int>> pq;             // max-heap by distance
    for (int i = 0; i < (int)pts.size(); i++) {
        int d = pts[i][0]*pts[i][0] + pts[i][1]*pts[i][1];
        pq.push({d, i});
        if ((int)pq.size() > k) pq.pop();         // drop farthest
    }
    vector<vector<int>> res;
    while (!pq.empty()) { res.push_back(pts[pq.top().second]); pq.pop(); }
    return res;
}
```

---

## Recognition Signals

- "K largest / smallest / closest / most frequent."
- "Kth largest / Kth smallest" element.
- Need a partial order without a full sort, especially when K ≪ N or data is streaming.
- "Top K" with a custom comparator (distance, frequency, weight).

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Kth Largest Element in an Array (LC #215) | Medium | Min-heap size K / quickselect |
| Top K Frequent Elements (LC #347) | Medium | Freq + heap / bucket |
| K Closest Points to Origin (LC #973) | Medium | Max-heap by distance |
| Top K Frequent Words (LC #692) | Medium | Heap with tie-break |
| Sort Characters By Frequency (LC #451) | Medium | Freq + heap/bucket |

---

## Related Files
- Patterns: [Two Heaps](29_Two_Heaps.md), [K-Way Merge](30_K_Way_Merge.md)
- Concepts: [Heaps / Priority Queue](../Concepts/Heaps_Priority_Queue.md), [Hash Tables](../Concepts/Hash_Tables.md)
- Problems: [Heap](../Problems/Heap/README.md)

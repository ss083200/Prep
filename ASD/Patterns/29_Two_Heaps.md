# 29 — Two Heaps (Running Median)

> **Recognize me when:** you must maintain the **median** (or a balanced split around the middle) of a **stream** of numbers, or repeatedly query "the middle element" as data arrives. Two heaps give O(log N) insert and O(1) median.

---

## The Idea

Split the numbers into two halves:
- A **max-heap** `lo` holds the **smaller half** (its top = largest of the small half).
- A **min-heap** `hi` holds the **larger half** (its top = smallest of the large half).

Keep the heaps **balanced** (sizes differ by ≤ 1). The median sits at the tops.

```mermaid
flowchart LR
    subgraph lo["max-heap (smaller half)"]
    L["top = max of small half"]
    end
    subgraph hi["min-heap (larger half)"]
    H["top = min of large half"]
    end
    L --- M["MEDIAN lives between the two tops"]
    M --- H
```

> **The mental model:** the two heap tops "kiss" in the middle. If sizes are equal, the median is the average of both tops; otherwise it's the top of the larger heap.

---

## Template — Find Median from Data Stream (LC #295)

```cpp
class MedianFinder {
    priority_queue<int> lo;                                  // max-heap (smaller half)
    priority_queue<int, vector<int>, greater<int>> hi;       // min-heap (larger half)
public:
    void addNum(int num) {
        // 1. push onto lo, then move lo's top to hi (keeps lo's max ≤ hi's min)
        lo.push(num);
        hi.push(lo.top()); lo.pop();
        // 2. rebalance so lo is never smaller than hi
        if (hi.size() > lo.size()) {
            lo.push(hi.top()); hi.pop();
        }
    }
    double findMedian() {
        if (lo.size() > hi.size()) return lo.top();          // odd count
        return (lo.top() + hi.top()) / 2.0;                  // even count
    }
};
```

```mermaid
flowchart TD
    Add["push num to lo (max-heap)"] --> Move["move lo.top → hi (min-heap)"]
    Move --> Bal{"hi larger than lo?"}
    Bal -->|yes| Fix["move hi.top → lo"]
    Bal -->|no| Done["balanced"]
    Fix --> Done
    Done --> Q["median = lo.top (odd) or avg of tops (even)"]
```

> **Why push-to-lo-then-shuffle:** this two-step "push then transfer" guarantees the ordering invariant (every element in `lo` ≤ every element in `hi`) without manual comparisons. The rebalance keeps `lo.size() == hi.size()` or `lo.size() == hi.size() + 1`.

---

## Variant — Sliding Window Median (LC #480)

Same two-heap idea, but you must also **remove** the element leaving the window. Since heaps don't support arbitrary delete, use **lazy deletion** (a hash map of "to-delete" counts) or a balanced BST / multiset.

```cpp
// Sketch: multiset-based two-pointer median for a window of size k
double windowMedian(multiset<int>& w, int k) {
    auto mid = next(w.begin(), (k - 1) / 2);
    if (k % 2) return *mid;
    return ((double)*mid + *next(mid)) / 2.0;
}
```

---

## Variant — IPO / Maximize Capital (LC #502)

Two heaps with different keys: a **min-heap by capital** to unlock affordable projects, and a **max-heap by profit** to pick the best unlocked one each round.

---

## Recognition Signals

- "Median of a stream / running median."
- "Balance two halves around the middle value."
- "Sliding window median."
- Repeatedly query the middle while inserting/removing.
- Scheduling where you alternate between "cheapest available" and "most profitable."

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Find Median from Data Stream (LC #295) | Hard | Classic two heaps |
| Sliding Window Median (LC #480) | Hard | Two heaps + lazy delete |
| IPO (LC #502) | Hard | Two heaps, different keys |
| Maximize Capital / Project selection | Hard | Min-cap + max-profit heaps |

---

## Related Files
- Patterns: [Top-K Elements](28_Top_K_Elements.md), [K-Way Merge](30_K_Way_Merge.md), [Sliding Window](02_Sliding_Window.md)
- Concepts: [Heaps / Priority Queue](../Concepts/Heaps_Priority_Queue.md)
- Problems: [Heap](../Problems/Heap/README.md)

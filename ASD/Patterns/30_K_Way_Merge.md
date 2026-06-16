# 30 — K-Way Merge (Heap)

> **Recognize me when:** you must merge **K sorted lists/arrays/streams** into one sorted output, or find a "smallest range / Kth smallest across multiple sorted sequences." A min-heap holding one element per list yields O(N log K).

---

## The Idea

Put the **head of each sorted list** into a min-heap. Repeatedly pop the global minimum and push the **next element from the same list**. The heap never holds more than K items.

```mermaid
flowchart LR
    L1["list1: 1 → 4 → 7"]
    L2["list2: 2 → 5 → 8"]
    L3["list3: 3 → 6 → 9"]
    L1 --> H[("min-heap (one head per list)")]
    L2 --> H
    L3 --> H
    H --> Out["pop min → output, push next from that list"]
```

> **Why K not N in the heap:** at any moment only one "frontier" element per list competes. The heap size stays K, giving log K per operation across N total elements → O(N log K).

---

## Template — Merge K Sorted Lists (LC #23)

```cpp
struct Node { int val; ListNode* node; };
struct Cmp { bool operator()(const Node& a, const Node& b){ return a.val > b.val; } };

ListNode* mergeKLists(vector<ListNode*>& lists) {
    priority_queue<Node, vector<Node>, Cmp> pq;
    for (auto* l : lists) if (l) pq.push({l->val, l});      // seed with each head
    ListNode dummy, *tail = &dummy;
    while (!pq.empty()) {
        auto [v, n] = pq.top(); pq.pop();
        tail->next = n; tail = n;                           // append min
        if (n->next) pq.push({n->next->val, n->next});      // push successor
    }
    tail->next = nullptr;
    return dummy.next;
}
```

```mermaid
flowchart TD
    Seed["push head of every list"] --> Pop["pop global min → append to output"]
    Pop --> Adv{"that list has a next?"}
    Adv -->|yes| Push["push next from same list"]
    Adv -->|no| Skip["nothing to push"]
    Push --> Loop["repeat until heap empty"]
    Skip --> Loop
```

> **Divide-and-conquer alternative:** pairwise-merge lists (merge list1+list2, list3+list4, …) in log K rounds. Same O(N log K), no heap — handy when a heap feels heavy.

---

## Variant — Kth Smallest in a Sorted Matrix (LC #378)

Each row is a sorted list; k-way merge and stop after K pops. (Binary search on value is the optimal alternative — O(N log(max−min)).)

```cpp
int kthSmallest(vector<vector<int>>& mat, int k) {
    int n = mat.size();
    // {value, row, col}
    priority_queue<array<int,3>, vector<array<int,3>>, greater<>> pq;
    for (int r = 0; r < n; r++) pq.push({mat[r][0], r, 0});  // first col
    int res = 0;
    while (k--) {
        auto [v, r, c] = pq.top(); pq.pop();
        res = v;
        if (c + 1 < n) pq.push({mat[r][c+1], r, c+1});       // next in same row
    }
    return res;
}
```

---

## Variant — Smallest Range Covering K Lists (LC #632)

Keep one element from each list in the heap; the current range is `[heap min, running max]`. Pop the min and advance its list, shrinking the range while every list is still represented.

---

## Recognition Signals

- "Merge K sorted lists / arrays / files."
- "Kth smallest across multiple sorted sequences" or "in a sorted matrix."
- "Smallest range that includes at least one number from each of K lists."
- External sorting / merging sorted chunks too large for memory.
- "Ugly numbers / super ugly number" (merge multiple multiplied sequences).

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Merge k Sorted Lists (LC #23) | Hard | Heap / divide & conquer |
| Kth Smallest Element in a Sorted Matrix (LC #378) | Medium | K-way merge / binary search |
| Smallest Range Covering Elements from K Lists (LC #632) | Hard | Heap frontier + range |
| Find K Pairs with Smallest Sums (LC #373) | Medium | Heap over pair frontier |
| Super Ugly Number (LC #313) | Medium | Multi-pointer merge |

---

## Related Files
- Patterns: [Top-K Elements](28_Top_K_Elements.md), [Two Heaps](29_Two_Heaps.md), [Binary Search](03_Binary_Search.md), [Divide & Conquer](43_Divide_and_Conquer.md)
- Concepts: [Heaps / Priority Queue](../Concepts/Heaps_Priority_Queue.md), [Linked Lists](../Concepts/Linked_Lists.md)
- Problems: [Heap](../Problems/Heap/README.md)

# Heaps & Priority Queue — C++ Internals

> **Goal:** Understand the binary-heap array representation, implement min/max heaps from scratch (heapify, sift-up/down, heap sort), and master `std::priority_queue` with custom comparators — the engine behind "top K", "merge K lists", and "median of a stream."

---

## 1. What Is a Heap?

A **binary heap** is a **complete binary tree** (all levels full except the last, filled left to right) satisfying the **heap property**:

- **Max-heap**: every parent ≥ its children → root is the maximum.
- **Min-heap**: every parent ≤ its children → root is the minimum.

Because it's *complete*, we store it in a **flat array** — no pointers needed.

```mermaid
flowchart TD
    A["50 (idx 0)"] --> B["30 (idx 1)"]
    A --> C["40 (idx 2)"]
    B --> D["10 (idx 3)"]
    B --> E["20 (idx 4)"]
    C --> F["35 (idx 5)"]
    note["Array: [50,30,40,10,20,35]<br/>Max-heap: each parent ≥ children"]
```

### Index arithmetic (the key to array storage)

For a node at index `i` (0-based):
- **parent**: `(i - 1) / 2`
- **left child**: `2*i + 1`
- **right child**: `2*i + 2`

```mermaid
flowchart LR
    I["node i"] -->|"2i+1"| L["left child"]
    I -->|"2i+2"| R["right child"]
    I -->|"(i-1)/2"| P["parent"]
```

---

## 2. Sift-Up (Bubble Up) — Used by Insert

After appending a new element at the end, **swap it upward** with its parent while it violates the heap property.

```mermaid
flowchart TD
    Start["insert 60 at end"] --> S1["60 > parent 40? swap"]
    S1 --> S2["60 > parent 50? swap"]
    S2 --> Done["60 is new root"]
```

```cpp
void siftUp(vector<int>& heap, int i) {        // max-heap
    while (i > 0) {
        int parent = (i - 1) / 2;
        if (heap[i] <= heap[parent]) break;
        swap(heap[i], heap[parent]);
        i = parent;
    }
}
void push(vector<int>& heap, int x) {
    heap.push_back(x);
    siftUp(heap, heap.size() - 1);
}
```

**O(log n)** — at most tree-height swaps.

---

## 3. Sift-Down (Bubble Down) — Used by Extract

To remove the root: swap it with the last element, shrink the array, then **push the new root down**, swapping with the larger child until the heap property holds.

```mermaid
flowchart TD
    Start["extract max: swap root↔last, pop"] --> S1["new root smaller than children?"]
    S1 --> S2["swap with LARGER child"]
    S2 --> S3["repeat until ≥ both children"]
```

```cpp
void siftDown(vector<int>& heap, int n, int i) {  // max-heap, size n
    while (true) {
        int largest = i, l = 2*i + 1, r = 2*i + 2;
        if (l < n && heap[l] > heap[largest]) largest = l;
        if (r < n && heap[r] > heap[largest]) largest = r;
        if (largest == i) break;
        swap(heap[i], heap[largest]);
        i = largest;
    }
}
int pop(vector<int>& heap) {              // remove + return max
    int top = heap[0];
    heap[0] = heap.back();
    heap.pop_back();
    if (!heap.empty()) siftDown(heap, heap.size(), 0);
    return top;
}
```

**O(log n).**

---

## 4. Build-Heap (Heapify) — Why It's O(n), Not O(n log n)

To turn an arbitrary array into a heap, sift-down every **non-leaf** node from the last one up to the root.

```cpp
void buildHeap(vector<int>& a) {
    int n = a.size();
    for (int i = n/2 - 1; i >= 0; i--)   // last non-leaf is at n/2-1
        siftDown(a, n, i);
}
```

**Why O(n)?** Most nodes are near the bottom and sift down only a little. The sum `Σ (nodes at height h) × h` converges to O(n), not O(n log n). This is a favorite interview "gotcha."

```mermaid
flowchart TD
    note["Half the nodes are leaves (sift 0).<br/>Quarter sift ≤1. Eighth sift ≤2.<br/>Σ n/2^(h+1) · h = O(n)"]
```

---

## 5. Heap Sort

Build a max-heap, then repeatedly extract the max to the end of the array.

```cpp
void heapSort(vector<int>& a) {
    int n = a.size();
    buildHeap(a);                        // O(n)
    for (int i = n - 1; i > 0; i--) {    // O(n log n)
        swap(a[0], a[i]);                // max to end
        siftDown(a, i, 0);               // restore on shrunk heap
    }
}
```

In-place, O(1) extra space, guaranteed O(n log n). Not stable. See [Sorting Algorithms](Sorting_Algorithms.md).

---

## 6. `std::priority_queue` — Use This in Interviews

By default a **max-heap**.

```cpp
#include <queue>
priority_queue<int> maxHeap;     // max on top
maxHeap.push(3);
maxHeap.push(7);
maxHeap.top();                   // 7
maxHeap.pop();                   // removes 7
maxHeap.size();  maxHeap.empty();
```

### Min-heap

```cpp
priority_queue<int, vector<int>, greater<int>> minHeap;   // min on top
```

### Custom comparator

The comparator defines a **"lower priority"** relation: it returns `true` when `a` should come **out later** than `b` (i.e. behaves opposite to sort).

```cpp
// Min-heap of pairs by first element
auto cmp = [](const pair<int,int>& a, const pair<int,int>& b){
    return a.first > b.first;        // '>' → smallest first comes out first
};
priority_queue<pair<int,int>, vector<pair<int,int>>, decltype(cmp)> pq(cmp);

// Max-heap by second, custom struct
struct Item { int val, freq; };
auto byFreq = [](const Item& a, const Item& b){ return a.freq < b.freq; };
priority_queue<Item, vector<Item>, decltype(byFreq)> heap(byFreq);
```

> **The mental flip:** For `std::sort`, comparator `a < b` means ascending. For `priority_queue`, comparator `a < b` makes it a **max**-heap (largest on top). They're *opposite* — a constant source of bugs. Quick check: `priority_queue<int>` with default `less<int>` is a *max*-heap.

---

## 7. Canonical Heap Applications

### Top K largest elements — O(n log k)

Keep a **min-heap of size k**. The root is the smallest of your current top-k; if a new element beats it, replace.

```cpp
vector<int> topK(vector<int>& a, int k) {
    priority_queue<int, vector<int>, greater<int>> minHeap;  // size ≤ k
    for (int x : a) {
        minHeap.push(x);
        if ((int)minHeap.size() > k) minHeap.pop();  // drop smallest
    }
    vector<int> res;
    while (!minHeap.empty()) { res.push_back(minHeap.top()); minHeap.pop(); }
    return res;
}
```

> **Counterintuitive but correct:** to find the *largest* k, use a *min*-heap. The min-heap's root lets you cheaply discard anything too small.

### Merge K sorted lists — O(N log k)

Push the head of each list; pop the min, push its successor. See [Merge K Sorted Lists](../Problems/Heap/Merge_K_Sorted_Lists.md).

### Median of a data stream — Two Heaps

Maintain a **max-heap of the lower half** and a **min-heap of the upper half**, balanced in size. The median is the top(s).

```mermaid
flowchart LR
    Lo["max-heap<br/>(lower half)<br/>top = largest small"] -. median between tops .- Hi["min-heap<br/>(upper half)<br/>top = smallest large"]
```

```cpp
class MedianFinder {
    priority_queue<int> lo;                                  // max-heap
    priority_queue<int, vector<int>, greater<int>> hi;       // min-heap
public:
    void addNum(int num) {
        lo.push(num);
        hi.push(lo.top()); lo.pop();          // balance values
        if (hi.size() > lo.size()) { lo.push(hi.top()); hi.pop(); } // balance sizes
    }
    double findMedian() {
        if (lo.size() > hi.size()) return lo.top();
        return (lo.top() + hi.top()) / 2.0;
    }
};
```

---

## 8. Complexity Recap

| Operation | Binary Heap |
|---|---|
| `push` (insert) | O(log n) |
| `pop` (extract root) | O(log n) |
| `top` (peek) | O(1) |
| Build heap from array | O(n) |
| Heap sort | O(n log n) |
| Find arbitrary element | O(n) — heaps aren't searchable |
| Decrease/increase key | O(log n) — needs index map |

> **Limitation:** A heap gives fast access to the *extremum only*. Searching or deleting an arbitrary element is O(n) unless you maintain a separate index map.

---

## Related Files
- Patterns: [Top-K Elements](../Patterns/28_Top_K_Elements.md), [Two Heaps](../Patterns/29_Two_Heaps.md), [K-Way Merge](../Patterns/30_K_Way_Merge.md)
- Concepts: [Sorting Algorithms](Sorting_Algorithms.md)
- Problems: [Heap / Priority Queue](../Problems/Heap/README.md)

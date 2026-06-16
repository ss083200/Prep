# Sorting Algorithms — From Scratch in C++

> **Goal:** Understand *how* each sort works (not just memorize), *when* to pick which, and the stability/space/complexity trade-offs that interviewers love to probe. Every algorithm includes a working C++ implementation and an intuition diagram.

---

## 0. The Big Picture

```mermaid
flowchart TD
    Root["Sorting Algorithms"]
    Root --> Comp["Comparison-based<br/>(lower bound: O(n log n))"]
    Root --> NonComp["Non-comparison<br/>(can beat n log n)"]
    Comp --> Simple["Simple O(n²)<br/>Bubble, Selection, Insertion"]
    Comp --> Efficient["Efficient O(n log n)<br/>Merge, Quick, Heap"]
    NonComp --> Linear["Counting, Radix, Bucket<br/>O(n+k) under assumptions"]
```

**Why O(n log n) is the comparison lower bound:** With `n` elements there are `n!` possible orderings. Each comparison gives 1 bit (yes/no), so you need at least `log₂(n!) ≈ n log n` comparisons to distinguish all orderings. Non-comparison sorts escape this by *not* comparing — they use the values as array indices.

---

## 1. Master Comparison Table

| Algorithm | Best | Average | Worst | Space | Stable? | Notes |
|---|---|---|---|---|---|---|
| Bubble | O(n) | O(n²) | O(n²) | O(1) | ✅ | Early-exit if no swaps |
| Selection | O(n²) | O(n²) | O(n²) | O(1) | ❌ | Fewest swaps (n-1) |
| Insertion | O(n) | O(n²) | O(n²) | O(1) | ✅ | Great for nearly-sorted/small |
| Merge | O(n log n) | O(n log n) | O(n log n) | O(n) | ✅ | Guaranteed; external sort |
| Quick | O(n log n) | O(n log n) | O(n²) | O(log n) | ❌ | Fastest in practice |
| Heap | O(n log n) | O(n log n) | O(n log n) | O(1) | ❌ | In-place guaranteed |
| Counting | O(n+k) | O(n+k) | O(n+k) | O(k) | ✅ | k = value range |
| Radix | O(d·(n+k)) | O(d·(n+k)) | O(d·(n+k)) | O(n+k) | ✅ | d = digit count |
| Bucket | O(n+k) | O(n+k) | O(n²) | O(n) | ✅ | Uniform distribution |

> **Stability** = equal elements keep their original relative order. Matters when sorting by a secondary key after a primary one.

---

## 2. Bubble Sort

**Idea:** Repeatedly swap adjacent out-of-order pairs; the largest "bubbles up" to the end each pass.

```mermaid
flowchart LR
    A["5 1 4 2"] -->|pass 1| B["1 4 2 5"] -->|pass 2| C["1 2 4 5"]
    note["Largest element settles at the end each pass"]
```

```cpp
void bubbleSort(vector<int>& a) {
    int n = a.size();
    for (int i = 0; i < n - 1; i++) {
        bool swapped = false;
        for (int j = 0; j < n - 1 - i; j++) {   // last i already sorted
            if (a[j] > a[j + 1]) {
                swap(a[j], a[j + 1]);
                swapped = true;
            }
        }
        if (!swapped) break;     // already sorted → O(n) best case
    }
}
```

**When:** Almost never in practice — but the early-exit teaches the "detect sorted" optimization.

---

## 3. Selection Sort

**Idea:** Find the minimum of the unsorted part, swap it to the front. Minimizes *swaps* (exactly n−1).

```cpp
void selectionSort(vector<int>& a) {
    int n = a.size();
    for (int i = 0; i < n - 1; i++) {
        int minIdx = i;
        for (int j = i + 1; j < n; j++)
            if (a[j] < a[minIdx]) minIdx = j;
        swap(a[i], a[minIdx]);
    }
}
```

**When:** When writes are expensive (swaps cost more than comparisons), e.g. flash memory.

> **Not stable:** swapping a distant min can leap over an equal element. (Selection sort can be made stable with insertion instead of swap, at extra cost.)

---

## 4. Insertion Sort

**Idea:** Grow a sorted prefix; take each new element and "insert" it backward into its correct slot — like sorting a hand of cards.

```mermaid
flowchart LR
    S0["[5] 3 4 1"] --> S1["[3 5] 4 1"] --> S2["[3 4 5] 1"] --> S3["[1 3 4 5]"]
    note["Sorted prefix in brackets grows left to right"]
```

```cpp
void insertionSort(vector<int>& a) {
    int n = a.size();
    for (int i = 1; i < n; i++) {
        int key = a[i], j = i - 1;
        while (j >= 0 && a[j] > key) {   // shift larger elements right
            a[j + 1] = a[j];
            j--;
        }
        a[j + 1] = key;
    }
}
```

**When:** Small arrays (n ≤ ~16) or **nearly sorted** data → O(n). This is why `std::sort` switches to insertion sort for tiny subranges.

---

## 5. Merge Sort

**Idea (Divide & Conquer):** Split in half, sort each half recursively, then **merge** two sorted halves in linear time.

```mermaid
flowchart TD
    A["38 27 43 3 9 82 10"] --> B["38 27 43 3"]
    A --> C["9 82 10"]
    B --> D["38 27"]
    B --> E["43 3"]
    D --> F["sort+merge → 27 38"]
    E --> G["sort+merge → 3 43"]
    F --> H["merge → 3 27 38 43"]
    G --> H
    C --> I["...→ 9 10 82"]
    H --> J["final merge → 3 9 10 27 38 43 82"]
    I --> J
```

```cpp
void merge(vector<int>& arr, int left, int mid, int right) {
    vector<int> temp;
    temp.reserve(right - left + 1);

    int i = left, j = mid + 1;

    // Merge two sorted halves by picking the smaller front element
    while (i <= mid && j <= right) {
        if (arr[i] <= arr[j]) {   // <= preserves stability
            temp.push_back(arr[i++]);
        } else {
            temp.push_back(arr[j++]);
        }
    }

    // Copy remaining elements from whichever half isn't exhausted
    while (i <= mid) temp.push_back(arr[i++]);
    while (j <= right) temp.push_back(arr[j++]);

    // Write merged result back to original array
    for (int k = left; k <= right; k++) {
        arr[k] = temp[k - left];
    }
}

void mergeSort(vector<int>& arr, int left, int right) {
    if (left >= right) return;
    int mid = left + (right - left) / 2;
    mergeSort(arr, left, mid);
    mergeSort(arr, mid + 1, right);
    merge(arr, left, mid, right);
}
// call: mergeSort(arr, 0, arr.size()-1);
```

**When:** Need **guaranteed** O(n log n), **stability**, sorting linked lists, or **external sorting** (data doesn't fit in RAM). Also the backbone of **counting inversions**.

> **Recurrence:** T(n) = 2T(n/2) + O(n) = O(n log n) by the Master Theorem.

---

## 6. Quick Sort

**Idea:** Pick a **pivot**, **partition** so smaller elements go left and larger go right, recurse on both sides. The pivot lands in its final position after each partition.

```mermaid
flowchart TD
    A["pivot=4: [3 1 4 2 5]"] --> P["partition around 4"]
    P --> L["left: 3 1 2"]
    P --> Piv["4 (final position)"]
    P --> R["right: 5"]
    L --> LR["recurse → 1 2 3"]
    R --> RR["recurse → 5"]
    LR --> Done["1 2 3 4 5"]
    Piv --> Done
    RR --> Done
```

```cpp
int partition(vector<int>& arr, int lo, int hi) {
    int pivot = arr[hi];     // Lomuto: last element as pivot
    int storeIdx = lo - 1;  // boundary of the "less than pivot" region

    for (int j = lo; j < hi; j++) {
        if (arr[j] < pivot) {
            storeIdx++;
            swap(arr[storeIdx], arr[j]);
        }
    }

    // Place pivot in its correct sorted position
    swap(arr[storeIdx + 1], arr[hi]);
    return storeIdx + 1;  // pivot's final index
}

void quickSort(vector<int>& arr, int lo, int hi) {
    if (lo >= hi) return;
    int pivotIdx = partition(arr, lo, hi);
    quickSort(arr, lo, pivotIdx - 1);
    quickSort(arr, pivotIdx + 1, hi);
}
```

**Worst case O(n²):** already-sorted input with last-element pivot → partitions of size n−1 and 0. **Fix:** randomized pivot or median-of-three.

```cpp
// Randomized pivot — defeats adversarial inputs
int randPartition(vector<int>& arr, int lo, int hi) {
    int randomIdx = lo + rand() % (hi - lo + 1);
    swap(arr[randomIdx], arr[hi]);
    return partition(arr, lo, hi);
}
```

**When:** General-purpose in-memory sorting — fastest constant factors, cache-friendly. Basis of **QuickSelect** (Kth largest in O(n) average).

---

## 7. Heap Sort

**Idea:** Build a max-heap, then repeatedly swap the root (max) to the end and sift down the new root. In-place, guaranteed O(n log n).

```cpp
void siftDown(vector<int>& arr, int heapSize, int i) {
    while (true) {
        int largest = i;
        int leftChild = 2 * i + 1;
        int rightChild = 2 * i + 2;

        if (leftChild < heapSize && arr[leftChild] > arr[largest]) {
            largest = leftChild;
        }
        if (rightChild < heapSize && arr[rightChild] > arr[largest]) {
            largest = rightChild;
        }

        if (largest == i) break;  // heap property satisfied
        swap(arr[i], arr[largest]);
        i = largest;
    }
}

void heapSort(vector<int>& arr) {
    int n = arr.size();

    // Build max-heap from bottom up (only internal nodes need sifting)
    for (int i = n / 2 - 1; i >= 0; i--) {
        siftDown(arr, n, i);
    }

    // Repeatedly extract the max (root) and place it at the end
    for (int i = n - 1; i > 0; i--) {
        swap(arr[0], arr[i]);    // move current max to sorted region
        siftDown(arr, i, 0);    // restore heap on the remaining elements
    }
}
```

**When:** Need guaranteed O(n log n) **and** O(1) space (merge sort needs O(n)). Not stable, poor cache locality → usually slower than quicksort in practice. See [Heaps & Priority Queue](Heaps_Priority_Queue.md).

---

## 8. Counting Sort (Non-Comparison)

**Idea:** Count occurrences of each value, then reconstruct. Works when values are **small integers in a known range [0, k]**.

```mermaid
flowchart LR
    A["input: 2 5 3 2 5"] --> C["count[]: idx2→2, idx3→1, idx5→2"]
    C --> O["output: 2 2 3 5 5"]
```

```cpp
void countingSort(vector<int>& a, int maxVal) {
    vector<int> count(maxVal + 1, 0);
    for (int x : a) count[x]++;
    int idx = 0;
    for (int v = 0; v <= maxVal; v++)
        while (count[v]-- > 0) a[idx++] = v;
}
```

**When:** k = O(n), e.g. sorting ages, grades, bytes. **O(n + k)** beats O(n log n). Stable version (using prefix counts) is the building block of radix sort.

> **Trap:** If k is huge (e.g. sorting 32-bit ints by value), `count` array is enormous. Counting sort only wins when the value range is small.

---

## 9. Radix Sort (Non-Comparison)

**Idea:** Stably sort by each digit from **least significant to most significant**, using counting sort per digit.

```mermaid
flowchart LR
    A["170 45 75 90 802 24"] -->|by 1s| B["170 90 802 24 45 75"]
    B -->|by 10s| C["802 24 45 170 75 90"]
    C -->|by 100s| D["24 45 75 90 170 802"]
```

```cpp
void radixSort(vector<int>& a) {
    if (a.empty()) return;
    int mx = *max_element(a.begin(), a.end());
    for (int exp = 1; mx / exp > 0; exp *= 10) {
        vector<int> out(a.size());
        int count[10] = {0};
        for (int x : a) count[(x / exp) % 10]++;
        for (int i = 1; i < 10; i++) count[i] += count[i - 1]; // prefix
        for (int i = a.size() - 1; i >= 0; i--) {              // reverse → stable
            int d = (a[i] / exp) % 10;
            out[--count[d]] = a[i];
        }
        a = out;
    }
}
```

**When:** Sorting many fixed-width integers/strings. O(d·(n+k)) with d = number of digits.

---

## 10. Bucket Sort (Non-Comparison)

**Idea:** Distribute elements into buckets by range, sort each bucket (insertion sort), concatenate. Best when input is **uniformly distributed**.

```cpp
void bucketSort(vector<float>& a) {       // assumes values in [0, 1)
    int n = a.size();
    vector<vector<float>> buckets(n);
    for (float x : a) buckets[int(n * x)].push_back(x);
    for (auto& b : buckets) sort(b.begin(), b.end());
    int idx = 0;
    for (auto& b : buckets) for (float x : b) a[idx++] = x;
}
```

**When:** Floating-point keys uniformly spread over a range. Worst case O(n²) if all land in one bucket.

---

## 11. How `std::sort` Actually Works (Introsort)

```mermaid
flowchart TD
    Start["std::sort"] --> QS["Quicksort partitioning"]
    QS --> Depth{"Recursion depth<br/>> 2·log n?"}
    Depth -->|yes: avoid O(n²)| HS["switch to Heapsort"]
    Depth -->|no| Small{"Subrange size<br/>< ~16?"}
    Small -->|yes| IS["Insertion sort"]
    Small -->|no| QS
```

**Introsort = Quicksort + Heapsort fallback + Insertion sort for small ranges.** This gives quicksort's speed with heapsort's worst-case guarantee. That's why you should just call `std::sort` unless asked to implement.

---

## 12. Decision Guide — Which Sort?

| Situation | Pick |
|---|---|
| General interview answer | `std::sort` (introsort) |
| Need stability | `std::stable_sort` or merge sort |
| Guaranteed O(n log n) + O(1) space | Heap sort |
| Nearly sorted / tiny array | Insertion sort |
| Small integer range | Counting sort |
| Many fixed-width integers | Radix sort |
| Linked list | Merge sort (no random access needed) |
| Kth element (not full sort) | QuickSelect — O(n) avg |
| External (data > RAM) | Merge sort |

---

## Related Files
- Concepts: [Heaps & Priority Queue](Heaps_Priority_Queue.md), [Arrays & Strings](Arrays_and_Strings.md)
- Patterns: [Binary Search](../Patterns/03_Binary_Search.md)
- Problems: [Count Inversions](../Problems/Arrays_Strings/Count_Inversions.md), [Kth Largest](../Problems/Heap/Kth_Largest_Array.md)

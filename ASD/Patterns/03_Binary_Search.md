# 03 — Binary Search

> **Recognize me when:** the search space is **sorted or monotonic**, and you can discard half of it with each check. Brute force scans O(n); binary search halves the space → O(log n). The hardest variant — "binary search on the answer" — applies even when the *array* isn't sorted but the *answer* is monotonic.

---

## The Idea

Maintain `[lo, hi]`. Probe the middle; based on the comparison, throw away the half that can't contain the answer.

```mermaid
flowchart LR
    A["[lo .......... hi]"] --> B["probe mid"]
    B --> C{"target vs a[mid]"}
    C -->|"<"| L["search left half"]
    C -->|">"| R["search right half"]
    C -->|"=="| F["found"]
```

---

## Template — Classic

```cpp
int binarySearch(vector<int>& a, int target) {
    int lo = 0, hi = a.size() - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;     // avoids overflow
        if (a[mid] == target) return mid;
        else if (a[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}
```

> **Overflow guard:** use `lo + (hi - lo)/2`, never `(lo + hi)/2`, which can overflow for large indices.

---

## Template — Lower Bound (first index ≥ target)

The most reusable form. Returns the **insertion point**; handles "first/last occurrence" and "smallest valid" cleanly.

```cpp
int lowerBound(vector<int>& a, int target) {
    int lo = 0, hi = a.size();            // note: hi = n (exclusive)
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] < target) lo = mid + 1;
        else hi = mid;                    // mid could be the answer
    }
    return lo;                            // first index with a[i] >= target
}
```

```mermaid
flowchart TD
    Start["lo=0, hi=n"] --> C{"a[mid] < target?"}
    C -->|yes| Move["lo = mid+1 (answer is right)"]
    C -->|no| Keep["hi = mid (mid still candidate)"]
    Move --> Loop{"lo < hi?"}
    Keep --> Loop
    Loop -->|yes| C
    Loop -->|no| Done["return lo"]
```

---

## Binary Search on the Answer

When the array isn't sorted but a **predicate `feasible(x)` is monotonic** (false...false, true...true), binary-search the smallest/largest `x` that satisfies it.

```mermaid
flowchart LR
    note["feasible: F F F F T T T T<br/>Binary search the boundary →<br/>smallest x with feasible(x)=true"]
```

```cpp
// Koko Eating Bananas (LC #875): min speed to finish in h hours
int minEatingSpeed(vector<int>& piles, int h) {
    auto hoursNeeded = [&](int speed) {
        long long hrs = 0;
        for (int p : piles) hrs += (p + speed - 1) / speed;  // ceil div
        return hrs;
    };
    int lo = 1, hi = *max_element(piles.begin(), piles.end());
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (hoursNeeded(mid) <= h) hi = mid;   // feasible → try smaller speed
        else lo = mid + 1;
    }
    return lo;
}
```

> **The trick:** identify what makes a candidate answer "feasible" and confirm feasibility is monotonic in the answer. Then you binary-search the value range, not the array.

---

## Rotated Sorted Array (LC #33)

One half of `[lo, hi]` is always sorted; decide which, then check if target lies within it.

```cpp
int searchRotated(vector<int>& a, int target) {
    int lo = 0, hi = a.size() - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] == target) return mid;
        if (a[lo] <= a[mid]) {                 // left half sorted
            if (a[lo] <= target && target < a[mid]) hi = mid - 1;
            else lo = mid + 1;
        } else {                                // right half sorted
            if (a[mid] < target && target <= a[hi]) lo = mid + 1;
            else hi = mid - 1;
        }
    }
    return -1;
}
```

---

## Recognition Signals

- Input is **sorted** (or rotated-sorted).
- "Find min/max value such that condition holds" → search on answer.
- "Minimize the maximum / maximize the minimum" → search on answer.
- O(log n) target complexity hinted by constraints (n up to 1e9).
- "kth smallest in sorted matrix / multiplication table" → search on answer.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Binary Search (LC #704) | Easy | Classic |
| First Bad Version (LC #278) | Easy | Boundary search |
| Search Insert Position (LC #35) | Easy | Lower bound |
| Find Peak Element (LC #162) | Medium | Unsorted, slope |
| Search in Rotated Sorted Array (LC #33) | Medium | Rotated |
| Koko Eating Bananas (LC #875) | Medium | Search on answer |
| Find Min in Rotated Sorted Array (LC #153) | Medium | Rotated boundary |
| Median of Two Sorted Arrays (LC #4) | Hard | Partition search |
| Split Array Largest Sum (LC #410) | Hard | Search on answer |

---

## Related Files
- Patterns: [Two Pointers](01_Two_Pointers.md)
- Concepts: [Sorting Algorithms](../Concepts/Sorting_Algorithms.md), [Arrays & Strings](../Concepts/Arrays_and_Strings.md)
- Problems: [Binary Search](../Problems/Binary_Search/README.md)

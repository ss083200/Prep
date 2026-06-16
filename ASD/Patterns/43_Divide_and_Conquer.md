# 43 — Divide & Conquer

> **Recognize me when:** a problem **splits into independent halves**, each solved recursively, then **combined** — sorting, "count something across the split" (inversions, reverse pairs), majority element, closest pair, or "the answer is in the left, the right, or crosses the middle." Recurrences often give O(N log N).

---

## The Idea

Three steps: **Divide** the input into subproblems, **Conquer** each recursively, **Combine** the sub-answers — handling whatever interaction happens *across* the boundary.

```mermaid
flowchart TD
    P["problem of size n"] --> L["left half (n/2)"]
    P --> R["right half (n/2)"]
    L --> CL["solve recursively"]
    R --> CR["solve recursively"]
    CL --> M["COMBINE: merge + account for cross-boundary interactions"]
    CR --> M
    M --> A["answer"]
```

> **The combine step is where the cleverness lives:** recursion handles the halves for free; the real work (and the interview insight) is counting/merging the part that *crosses* the midpoint.

---

## Recurrence Intuition (Master Theorem)

`T(n) = a·T(n/b) + f(n)` where `a` = subproblems, `b` = shrink factor, `f(n)` = combine cost.

| Recurrence | Result | Example |
|---|---|---|
| `2T(n/2) + O(n)` | **O(n log n)** | merge sort, count inversions |
| `2T(n/2) + O(1)` | **O(n)** | sum of array (binary) |
| `T(n/2) + O(1)` | **O(log n)** | binary search |
| `7T(n/2) + O(n²)` | ~O(n^2.81) | Strassen matrix mult |

---

## Template A — Merge Sort (the canonical D&C)

```cpp
void mergeSort(vector<int>& a, int l, int r) {
    if (l >= r) return;
    int m = l + (r - l) / 2;
    mergeSort(a, l, m);                 // conquer left
    mergeSort(a, m + 1, r);             // conquer right
    // combine: merge two sorted halves
    vector<int> tmp;
    int i = l, j = m + 1;
    while (i <= m && j <= r)
        tmp.push_back(a[i] <= a[j] ? a[i++] : a[j++]);
    while (i <= m) tmp.push_back(a[i++]);
    while (j <= r) tmp.push_back(a[j++]);
    copy(tmp.begin(), tmp.end(), a.begin() + l);
}
```

---

## Template B — Count Inversions / Reverse Pairs (LC #493)

Same skeleton as merge sort, but **count cross-boundary pairs** during the merge — pairs where a left element beats a right one.

```cpp
long long mergeCount(vector<int>& a, int l, int r) {
    if (l >= r) return 0;
    int m = l + (r - l) / 2;
    long long cnt = mergeCount(a, l, m) + mergeCount(a, m + 1, r);
    // count cross pairs: left i, right j with a[i] > 2*a[j]  (reverse pairs)
    int j = m + 1;
    for (int i = l; i <= m; i++) {
        while (j <= r && a[i] > 2LL * a[j]) j++;
        cnt += (j - (m + 1));
    }
    // then merge the two halves (sort step, as in merge sort)
    sort(a.begin() + l, a.begin() + r + 1);   // (or inline two-pointer merge)
    return cnt;
}
```

```mermaid
flowchart LR
    note["Left and right halves are sorted by recursion.<br/>Cross pairs (i in left, j in right) are counted with a two-pointer sweep — O(n) per level."]
```

> **Why sorting helps counting:** once both halves are sorted, a monotonic two-pointer sweep counts all qualifying cross-pairs in O(n) instead of O(n²) — that's the payoff of D&C here.

---

## Template C — Majority Element (Boyer-Moore is faster, but D&C teaches the idea)

The majority of the whole array is the majority of the left half, the right half, or determined by a count across the merge.

```cpp
int majority(vector<int>& nums, int lo, int hi) {
    // Base case: single element is trivially the majority of itself
    if (lo == hi) return nums[lo];

    int mid = (lo + hi) / 2;

    // Recursively find majority candidates in each half
    int leftMajority = majority(nums, lo, mid);
    int rightMajority = majority(nums, mid + 1, hi);

    // If both halves agree, that's the majority
    if (leftMajority == rightMajority) return leftMajority;

    // Otherwise, count occurrences of each candidate across the full range
    int leftCount = count(nums.begin() + lo, nums.begin() + hi + 1, leftMajority);
    int rightCount = count(nums.begin() + lo, nums.begin() + hi + 1, rightMajority);

    // Whichever appears more often in this range is the answer
    return (leftCount > rightCount) ? leftMajority : rightMajority;
}
```

---

## Other Classic D&C

- **Quickselect** — Kth element in O(n) average (partition, recurse one side).
- **Closest Pair of Points** — O(n log n) geometry.
- **Maximum Subarray** (D&C view) — left max suffix + right max prefix across mid (Kadane is O(n), but D&C illustrates the cross-boundary idea).
- **Pow(x, n)** — `x^n = (x^(n/2))²`.

---

## Recognition Signals

- "Count pairs / inversions / something across a split."
- "Sort," "Kth element," "closest pair."
- Answer = best of (left, right, crossing-the-middle).
- A recurrence of the form `a·T(n/b) + f(n)` fits naturally.
- Parallelizable independent halves.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Sort an Array (LC #912) | Medium | Merge / quick sort |
| Count of Smaller Numbers After Self (LC #315) | Hard | Merge sort counting |
| Reverse Pairs (LC #493) | Hard | Cross-pair count |
| Kth Largest Element (LC #215) | Medium | Quickselect |
| Majority Element (LC #169) | Easy | D&C / Boyer-Moore |
| Different Ways to Add Parentheses (LC #241) | Medium | Split on operators |

---

## Related Files
- Patterns: [Binary Search](03_Binary_Search.md), [K-Way Merge](30_K_Way_Merge.md), [Boyer-Moore Voting](08_Boyer_Moore_Voting.md), [Math & Number Theory](42_Math_Number_Theory.md)
- Concepts: [Sorting Algorithms](../Concepts/Sorting_Algorithms.md)
- Problems: [Math & Geometry](../Problems/Math_Geometry/README.md), [Arrays / Strings](../Problems/Arrays_Strings/README.md)

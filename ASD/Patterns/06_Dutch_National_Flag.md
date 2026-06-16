# 06 — Dutch National Flag (3-Way Partition)

> **Recognize me when:** you must partition an array into **three groups** in a single pass — typically `< pivot`, `== pivot`, `> pivot`, or three categories like 0/1/2. Brute force counts then overwrites (two passes); Dutch flag does it in **one pass, O(1) space**.

---

## The Idea

Maintain three regions with three pointers:
- `low` — boundary of the "less than" region (everything before it is final).
- `mid` — current element under inspection.
- `high` — boundary of the "greater than" region (everything after it is final).

```mermaid
flowchart LR
    subgraph Array
    A["[ <pivot | ==pivot | unknown | >pivot ]"]
    end
    note["low: end of '<' zone, mid: cursor, high: start of '>' zone.<br/>Invariant: [0,low) all <, [low,mid) all ==, (high,n) all >."]
```

---

## Template — Sort Colors (LC #75)

Sort an array of 0s, 1s, 2s in place.

```cpp
void sortColors(vector<int>& a) {
    int low = 0, mid = 0, high = a.size() - 1;
    while (mid <= high) {
        if (a[mid] == 0) {
            swap(a[low++], a[mid++]);    // send 0 to front; mid safe to advance
        } else if (a[mid] == 1) {
            mid++;                        // 1 is in the middle zone already
        } else {                          // a[mid] == 2
            swap(a[mid], a[high--]);     // send 2 to back; DON'T advance mid
        }
    }
}
```

```mermaid
flowchart TD
    C{"a[mid]?"}
    C -->|0| Z["swap(low,mid); low++, mid++"]
    C -->|1| O["mid++"]
    C -->|2| T["swap(mid,high); high-- (re-check mid)"]
    Z --> Loop{"mid <= high?"}
    O --> Loop
    T --> Loop
    Loop -->|yes| C
```

> **The subtle rule:** when you swap with `high`, **do not advance `mid`** — the value you just pulled from `high` is unexamined and could be a 0 or 2 that still needs placing. When you swap with `low`, you *can* advance `mid` because the value coming from `low` was already inspected (it was a 1).

---

## Generalizing to a Pivot (Quicksort partition)

The same three-way split powers **3-way quicksort**, which handles arrays with many duplicate keys efficiently (avoids the O(n²) blowup on equal elements).

```cpp
// Partition around pivot value p: [<p][==p][>p]
void threeWayPartition(vector<int>& a, int p) {
    int low = 0, mid = 0, high = a.size() - 1;
    while (mid <= high) {
        if (a[mid] < p)      swap(a[low++], a[mid++]);
        else if (a[mid] > p) swap(a[mid], a[high--]);
        else                 mid++;
    }
}
```

---

## Recognition Signals

- "Sort an array of 0s, 1s, 2s" or three discrete categories.
- "Partition array around a pivot / value" in one pass, O(1) space.
- "Move all X to front, Y to back" with a middle group.
- Quicksort with many duplicate keys → 3-way partition.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Sort Colors (LC #75) | Medium | Classic 0/1/2 |
| Partition Array (3-way) | Medium | Around pivot |
| Wiggle Sort (LC #280/#324) | Medium | Related partitioning |
| Sort Array by Parity (LC #905) | Easy | 2-way (degenerate) |

---

## Related Files
- Patterns: [Two Pointers](01_Two_Pointers.md), [Cyclic Sort](05_Cyclic_Sort.md)
- Concepts: [Sorting Algorithms](../Concepts/Sorting_Algorithms.md) (quicksort partition), [Arrays & Strings](../Concepts/Arrays_and_Strings.md)
- Problems: [Arrays & Strings](../Problems/Arrays_Strings/README.md)

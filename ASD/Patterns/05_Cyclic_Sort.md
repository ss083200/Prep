# 05 — Cyclic Sort

> **Recognize me when:** the array contains **numbers in a known range** like `1..n` or `0..n-1` (often with one missing, one duplicate, or scrambled). The number itself tells you its correct index. Brute force sorts in O(n log n) or uses O(n) extra space; cyclic sort fixes everything in **O(n) time, O(1) space**.

---

## The Idea

Each value `v` belongs at index `v-1` (for 1..n) or `v` (for 0..n-1). Walk the array; whenever an element is out of place, **swap it home**. After one pass, everything that *can* be in place is, and the misplaced slots reveal missing/duplicate numbers.

```mermaid
flowchart LR
    note["value 3 belongs at index 2.<br/>Keep swapping a[i] to its correct slot<br/>until a[i] is already correct, then i++."]
```

```mermaid
flowchart TD
    Start["i = 0"] --> C{"a[i] is at correct index?<br/>(a[i] == i+1)"}
    C -->|no| Swap["swap a[i] with a[a[i]-1]"]
    C -->|yes| Adv["i++"]
    Swap --> C
    Adv --> Done{"i < n?"}
    Done -->|yes| C
```

---

## Template

```cpp
// Place each value v at index v-1 (array of 1..n)
void cyclicSort(vector<int>& a) {
    int i = 0, n = a.size();
    while (i < n) {
        int correct = a[i] - 1;               // home index of a[i]
        if (a[i] != a[correct])               // not already home → swap
            swap(a[i], a[correct]);
        else
            i++;                              // in place (or duplicate) → advance
    }
}
```

> **Why O(n) despite the inner loop:** every swap puts at least one element in its final position, so there are at most n swaps total across the whole run.

---

## Finding the Missing Number

After cyclic sort, the first index `i` where `a[i] != i+1` is missing `i+1`.

```cpp
int findMissing(vector<int>& a) {            // a holds 1..n with one missing
    int i = 0, n = a.size();
    while (i < n) {
        int correct = a[i] - 1;
        if (a[i] > 0 && a[i] <= n && a[i] != a[correct]) swap(a[i], a[correct]);
        else i++;
    }
    for (int j = 0; j < n; j++)
        if (a[j] != j + 1) return j + 1;     // missing value
    return n + 1;
}
```

```mermaid
flowchart LR
    sorted["after sort: [1,2,_,4]"] --> scan["scan: index 2 holds wrong value"]
    scan --> ans["missing = 3"]
```

---

## Finding All Duplicates / All Missing (LC #442, #448)

Once sorted, any index `i` where `a[i] != i+1` exposes both a duplicate (`a[i]`) and a missing (`i+1`).

```cpp
vector<int> findDisappeared(vector<int>& a) {
    int i = 0, n = a.size();
    while (i < n) {
        int c = a[i] - 1;
        if (a[i] != a[c]) swap(a[i], a[c]);
        else i++;
    }
    vector<int> res;
    for (int j = 0; j < n; j++)
        if (a[j] != j + 1) res.push_back(j + 1);   // these are missing
    return res;
}
```

---

## Recognition Signals

- Array of size n contains values in range **1..n** or **0..n-1**.
- "Find the missing number / duplicate number / all missing / all duplicates."
- "First missing positive" (LC #41) — cyclic sort ignoring out-of-range values.
- Asked for **O(n) time and O(1) extra space** (rules out hashing/sorting).

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Missing Number (LC #268) | Easy | One missing (0..n) |
| Find All Numbers Disappeared (LC #448) | Easy | All missing |
| Find the Duplicate Number (LC #287) | Medium | Duplicate (also Floyd's) |
| Find All Duplicates (LC #442) | Medium | All duplicates |
| Set Mismatch (LC #645) | Easy | One dup + one missing |
| First Missing Positive (LC #41) | Hard | Cyclic sort, ignore invalid |

---

## Related Files
- Patterns: [Fast & Slow Pointers](09_Fast_Slow_Pointers.md) (alt for LC #287), [Dutch National Flag](06_Dutch_National_Flag.md)
- Concepts: [Arrays & Strings](../Concepts/Arrays_and_Strings.md), [Sorting Algorithms](../Concepts/Sorting_Algorithms.md)
- Problems: [Arrays & Strings](../Problems/Arrays_Strings/README.md)

# Book Allocation / Painter's Partition — GFG / Coding Ninjas

**Pattern:** Binary Search on Answer (Minimize the Maximum)  
**Difficulty:** Medium  
**Companies:** Google, Amazon, De Shaw  
**Link:** [GFG — Allocate Minimum Pages](https://www.geeksforgeeks.org/allocate-minimum-number-pages/)

---

## Problem Statement

Given an array `pages[]` of `n` integers, where `pages[i]` is the number of pages in the `i`th book, and an integer `m` (number of students), allocate all books to `m` students such that:
- Each student gets **at least one** book.
- Each student is assigned a **contiguous** sequence of books.
- Every book is allocated to exactly one student.

The goal is to **minimize the maximum** number of pages assigned to any student. Return that minimized maximum. If `m > n` (not enough books), return `-1`.

### Examples

**Example 1:**
```
Input: pages = [12, 34, 67, 90], m = 2
Output: 113
Explanation: Best split is [12,34,67] and [90]:
  student1 = 113, student2 = 90 → max = 113. No split does better.
```

**Example 2:**
```
Input: pages = [25, 46, 28, 49, 24], m = 4
Output: 71
```

### Constraints
- `1 <= n <= 10⁵`
- `1 <= pages[i] <= 10⁴`

---

## Intuition

> **🔑 Hook: "Guess the workload cap; count the students."**
> Fix a maximum page limit per student. A bigger cap means fewer students are needed. We binary-search the smallest cap that still needs `≤ m` students.

**Bounds of the answer:**
```
low  = max(pages)   ← one student must read the thickest single book
high = sum(pages)   ← one student reads everything
```

```
allotted pages:        │ books given so far
student 1 ─────────▶ [12, 34, 67]   = 113
student 2 ─────────▶ [90]          = 90
                         ↑ max = 113  (this is what we minimize)

cap:        ... 112  113  114 ...
fits in m?       ✗    ✓    ✓
                      ↑ smallest ✓ = answer
```

---

## Optimal — O(N log S)

```cpp
int allocateBooks(vector<int>& pages, int m) {
    int n = pages.size();
    if (m > n) return -1;                 // can't give every student a book
    int l = *max_element(pages.begin(), pages.end()); // lower bound on the cap
    int r = accumulate(pages.begin(), pages.end(), 0); // upper bound on the cap
    while (l < r) {
        int mid = l + (r - l) / 2;        // candidate page cap
        if (isValid(pages, mid, m))
            r = mid;      // cap works with <= m students → try smaller cap
        else
            l = mid + 1;  // cap too tight (needs > m students) → raise it
    }
    return l;
}

// How many students are needed if no one exceeds maxPages?
bool isValid(vector<int>& pages, int maxPages, int m) {
    int students = 1, cur = 0;
    for (int p : pages) {
        if (cur + p > maxPages) {         // can't fit this book for current student
            students++;                   // give it to the next student
            cur = 0;
        }
        cur += p;                         // assign book p to current student
    }
    return students <= m;                 // did we stay within m students?
}
```

### Dry Run — `pages = [12,34,67,90]`, `m = 2`
```
l = 90 (max), r = 203 (sum)
m=146 → students: [12,34,67]=113, [90]=90 → 2 ≤ 2 ✓ → r = 146
m=118 → [12,34,67]=113,[90] → 2 ✓ → r = 118
m=104 → [12,34]=46,[67]=67? 46+67=113>104 → split → [12,34],[67],[90] = 3 > 2 ✗ → l = 105
m=111 → [12,34,67]=113>111 → [12,34],[67,90] no 67+90=157... → 3 students ✗ → l=112
... converges to 113 ✓
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Optimal | O(N log S) | O(1) |

---

## Similar Problems
- Split Array Largest Sum (LC #410) — **identical** logic
- Capacity to Ship Packages (LC #1011)
- Aggressive Cows (maximize the minimum — mirror image)

---

## Related Patterns
- [Binary Search](../../Patterns/03_Binary_Search.md)

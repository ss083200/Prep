# First Bad Version — LC #278

**Pattern:** Binary Search on Boundary  
**Difficulty:** Easy  
**Companies:** Meta, Google  
**Link:** [LeetCode #278](https://leetcode.com/problems/first-bad-version/)

---

## Problem Statement

You are a product manager and currently leading a team to develop a new product. Unfortunately, the latest version of your product fails the quality check. Since each version is developed based on the previous version, all the versions after a bad version are also bad.

Suppose you have `n` versions `[1, 2, ..., n]` and you want to find out the first bad one, which causes all the following ones to be bad.

You are given an API `bool isBadVersion(version)` which returns whether `version` is bad. Implement a function to find the first bad version. You should minimize the number of calls to the API.

### Examples

**Example 1:**
```
Input: n = 5, bad = 4
Output: 4
Explanation:
call isBadVersion(3) → false
call isBadVersion(5) → true
call isBadVersion(4) → true
Then 4 is the first bad version.
```

**Example 2:**
```
Input: n = 1, bad = 1
Output: 1
```

### Constraints
- `1 <= bad <= n <= 2³¹ - 1`

---

## Intuition

> **🔑 Hook: "Find the first domino that fell."**
> Once one version goes bad, every later one is bad too. The versions form a clean `good good good BAD BAD BAD` line. We're hunting the *first* BAD — the boundary.

```
version:   1     2     3     4     5
isBad?   good  good  good  BAD   BAD
                          ↑
                  FIRST bad version = answer
         └──── good ────┘└──── bad ────┘
```

Because the pattern is monotone (`good…good bad…bad`), we binary-search for the leftmost `bad`:
- If `isBadVersion(m)` is **true** → `m` might be the first bad → keep `m`, look left (`r = m`).
- If **false** → `m` is good → the first bad must be to the right (`l = m + 1`).

We never use `l <= r` here — we use `l < r` so the window *converges* onto the single boundary index.

---

## Optimal — O(log N)

```cpp
int firstBadVersion(int n) {
    int l = 1, r = n;                 // answer is somewhere in [1, n]
    while (l < r) {                   // stop when window collapses to ONE index
        int m = l + (r - l) / 2;      // midpoint without overflow (n can be ~2^31)
        if (isBadVersion(m))
            r = m;        // m is bad → first-bad is m or earlier → KEEP m
        else
            l = m + 1;    // m is good → first-bad is strictly after m → DROP m
    }
    return l;             // l == r → the unique first bad version
}
```

**Why `r = m` (not `m - 1`)?** A bad `m` is a *candidate answer*, so we must not discard it. A good `m` can never be the answer, so we safely drop it with `l = m + 1`.

### Dry Run — `n = 5`, first bad = 4

```
[1  2  3  4  5]   l=1, r=5
       ↑m=3   isBad(3)=false → good → l = 4

      [4  5]      l=4, r=5
       ↑m=4   isBad(4)=true  → bad  → r = 4

      [4]         l == r == 4 → return 4 ✓
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Optimal | O(log N) | O(1) |

---

## Similar Problems
- Search Insert Position (LC #35)
- Find First and Last Position (LC #34)

---

## Related Patterns
- [Binary Search](../../Patterns/03_Binary_Search.md)

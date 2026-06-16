# Aggressive Cows — SPOJ / GFG

**Pattern:** Binary Search on Answer (Maximize the Minimum)  
**Difficulty:** Hard  
**Companies:** Google, De Shaw  
**Link:** [SPOJ — AGGRCOW](https://www.spoj.com/problems/AGGRCOW/) · [GFG](https://www.geeksforgeeks.org/aggressive-cows-detailed-solution-spoj/)

---

## Problem Statement

Farmer John has built a new long barn with `n` stalls located at positions `stalls[]` (on a number line). He has `c` aggressive cows and wants to assign them to stalls so that the **minimum distance** between any two cows is as **large** as possible.

Return the largest possible value of this minimum distance.

### Examples

**Example 1:**
```
Input: stalls = [1, 2, 4, 8, 9], c = 3
Output: 3
Explanation: Place cows at positions 1, 4, 8 (or 1, 4, 9).
  Gaps: |4-1|=3, |8-4|=4 → minimum gap = 3. No placement beats 3.
```

**Example 2:**
```
Input: stalls = [1, 2, 8, 4, 9], c = 3
Output: 3
```

### Constraints
- `2 <= c <= n <= 10⁵`
- `0 <= stalls[i] <= 10⁹`

---

## Intuition

> **🔑 Hook: "Guess the spacing; can the cows fit?"**
> Guess a minimum gap `d`. Greedily place cows left-to-right, each at least `d` away from the last. If we fit all `c` cows, `d` is achievable → try a bigger gap. This is *maximize-the-minimum*, the mirror of Book Allocation.

**Sort first** — distances only make sense on an ordered line.

```
stalls (sorted): 1   2   4   8   9
                 ↑
        try d = 3: place cow at 1
        next stall >= 1+3=4? → place at 4  (skip 2)
        next stall >= 4+3=7? → place at 8  (skip ... 8>=7 yes)
        placed 3 cows = c ✓  → d=3 works

gap d:    ... 3    4    5 ...
fits c?        ✓    ✗    ✗
               ↑ LARGEST ✓ = answer
```

Note the `✓✓✗✗` shape (works for small d, fails for large d) — opposite of the minimize problems — so we hunt the **rightmost ✓** using upper-mid.

---

## Optimal — O(N log D), D = position range

```cpp
int aggressiveCows(vector<int>& stalls, int c) {
    sort(stalls.begin(), stalls.end());          // distances need ordered positions
    int l = 1;                                   // smallest meaningful gap
    int r = stalls.back() - stalls[0];           // largest possible gap
    while (l < r) {
        int m = l + (r - l + 1) / 2;   // UPPER-mid: bias right when maximizing
        if (canPlace(stalls, m, c))
            l = m;        // gap m fits all cows → try BIGGER (keep m)
        else
            r = m - 1;    // gap m too wide → shrink it
    }
    return l;
}

// Can we seat c cows so adjacent cows are >= dist apart?
bool canPlace(vector<int>& stalls, int dist, int c) {
    int cnt = 1, last = stalls[0];               // first cow at the first stall
    for (int i = 1; i < (int)stalls.size(); i++) {
        if (stalls[i] - last >= dist) {          // far enough from the last cow?
            cnt++;                               // seat another cow here
            last = stalls[i];
        }
    }
    return cnt >= c;                             // seated all cows?
}
```

**Why upper-mid `l + (r - l + 1) / 2`?** When the update is `l = m` (we keep `m` as a candidate), a plain lower-mid can get stuck in an infinite loop at `l == m`. Upper-mid pushes `m` toward `r`, guaranteeing progress.

### Dry Run — `stalls = [1,2,4,8,9]`, `c = 3`
```
sorted: [1,2,4,8,9]   l=1, r=8
m=5 (upper) → place 1, next>=6 → 8, next>=13 → none → 2 cows < 3 ✗ → r = 4
m=3 → place 1, >=4 → 4, >=7 → 8 → 3 cows ✓ → l = 3
m=4 (upper of [3,4]) → place 1, >=5 → 8, >=12 → none → 2 < 3 ✗ → r = 3
l == r == 3 → return 3 ✓
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Optimal | O(N log D) | O(1) |

---

## Note — maximize vs minimize
| Goal | mid | update on success |
|---|---|---|
| **Maximize** the minimum (this problem) | upper-mid `l+(r-l+1)/2` | `l = m` |
| **Minimize** the maximum (Book Allocation) | lower-mid `l+(r-l)/2` | `r = m` |

---

## Similar Problems
- Book Allocation (minimize the maximum — mirror)
- Magnetic Force Between Two Balls (LC #1552) — same as this
- Split Array Largest Sum (LC #410)

---

## Related Patterns
- [Binary Search](../../Patterns/03_Binary_Search.md)

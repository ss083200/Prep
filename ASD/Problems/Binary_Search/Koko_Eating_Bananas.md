# Koko Eating Bananas — LC #875

**Pattern:** Binary Search on Answer  
**Difficulty:** Medium  
**Companies:** Google, Amazon  
**Link:** [LeetCode #875](https://leetcode.com/problems/koko-eating-bananas/)

---

## Problem Statement

Koko loves to eat bananas. There are `n` piles of bananas, the `i`th pile has `piles[i]` bananas. The guards have gone and will come back in `h` hours.

Koko can decide her bananas-per-hour eating speed of `k`. Each hour, she chooses a pile and eats `k` bananas from it. If the pile has fewer than `k` bananas, she eats all of them and won't eat any more during that hour.

Return the minimum integer `k` such that she can eat all the bananas within `h` hours.

### Examples

**Example 1:**
```
Input: piles = [3, 6, 7, 11], h = 8
Output: 4
Explanation: At speed 4:
- Pile 3: ceil(3/4) = 1 hour
- Pile 6: ceil(6/4) = 2 hours  
- Pile 7: ceil(7/4) = 2 hours
- Pile 11: ceil(11/4) = 3 hours
Total = 8 hours ≤ h ✓
Speed 3 would need 10 hours > 8 ✗.
```

**Example 2:**
```
Input: piles = [30, 11, 23, 4, 20], h = 5
Output: 30
```

**Example 3:**
```
Input: piles = [30, 11, 23, 4, 20], h = 6
Output: 23
```

### Constraints
- `1 <= piles.length <= 10⁴`
- `piles.length <= h <= 10⁹`
- `1 <= piles[i] <= 10⁹`

---

## Intuition

> **🔑 Hook: "Guess the speed, then check the clock."**
> We don't compute the speed — we *guess* it and verify. Slow speed = too many hours (fails). Fast speed = finishes early (works). The boundary between "fails" and "works" is our answer. Binary search finds that boundary.

**The two facts that unlock this problem:**

1. **The answer lives in a known range.** Minimum useful speed = `1` banana/hr. Maximum useful speed = `max(piles)` (eating faster than the biggest pile is pointless — she still spends 1 hour on each pile).

2. **"Can she finish at speed k?" is monotone.** If speed `k` works, every speed `> k` also works. Draw it:

```
speed:    1   2   3   4   5   6   7  ...  11
finish?   ✗   ✗   ✗   ✓   ✓   ✓   ✓  ...   ✓
                      ↑
              FIRST "✓"  ← this is the answer we hunt for
          └─ fails ─┘└──────── works ────────┘
```

Because it's a clean `✗✗✗✓✓✓` pattern, we binary-search for the **leftmost ✓**.

**Checking one speed** (`canFinish`): for each pile, hours = `ceil(pile / k)` (she can't share an hour between piles). Sum them, compare to `h`.

```
piles = [3, 6, 7, 11], try k = 4

pile 3:  🍌🍌🍌            → ceil(3/4)  = 1 hr
pile 6:  🍌🍌🍌🍌|🍌🍌      → ceil(6/4)  = 2 hr
pile 7:  🍌🍌🍌🍌|🍌🍌🍌    → ceil(7/4)  = 2 hr
pile 11: 🍌🍌🍌🍌|🍌🍌🍌🍌|🍌🍌🍌 → ceil(11/4) = 3 hr
                              total = 8 hr ≤ h=8 ✓  (k=4 works)
```

---

## Optimal — O(N log M) where M = max(piles)

```cpp
int minEatingSpeed(vector<int>& piles, int h) {
    int l = 1;                                       // slowest sensible speed
    int r = *max_element(piles.begin(), piles.end()); // fastest sensible speed
    // Invariant: answer is the leftmost speed in [l, r] that "works".
    while (l < r) {                                  // l<r: converge to the boundary
        int m = l + (r - l) / 2;                     // candidate speed
        if (canFinish(piles, m, h))
            r = m;          // m works → answer is m or something SLOWER → keep m, search left
        else
            l = m + 1;      // m too slow → must go FASTER → discard m and everything slower
    }
    return l;               // l == r == leftmost speed that works
}

// Can Koko clear all piles at speed k within h hours?
bool canFinish(vector<int>& piles, int k, int h) {
    long hours = 0;
    for (int p : piles)
        hours += (p + k - 1) / k;   // ceil(p/k): integer trick, no floating point
    return hours <= h;              // true = fast enough
}
```

**Why `r = m` (keep m) but `l = m + 1` (drop m)?** When `m` works, `m` itself might be the answer, so we keep it in the window. When `m` fails, `m` can never be the answer, so we throw it away. This asymmetry is what makes us land on the *leftmost* ✓.

**Why `(p + k - 1) / k` for ceiling?** Integer division truncates (floors). Adding `k-1` before dividing pushes any remainder up to the next whole hour: `ceil(7/4) = (7+3)/4 = 10/4 = 2`. Avoids slow/inexact floating-point `ceil()`.

### Dry Run — `piles = [3, 6, 7, 11]`, `h = 8`

```
range starts as [l=1 .................. r=11]

┌──── m=6 ──── hours = 1+1+2+2 = 6 ≤ 8 ✓ works → r = 6   (search slower half)
│     [1 ........ 6]
├──── m=3 ──── hours = 1+2+3+4 = 10 > 8 ✗ fails → l = 4  (need faster)
│        [4 .. 6]
├──── m=5 ──── hours = 1+2+2+3 = 8 ≤ 8 ✓ works → r = 5
│        [4 5]
├──── m=4 ──── hours = 1+2+2+3 = 8 ≤ 8 ✓ works → r = 4
│        [4]
└──── l == r == 4  →  return 4 ✓
```

Notice the window shrinking: `[1..11] → [1..6] → [4..6] → [4..5] → [4..4]`. Classic log-shaped collapse.

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Optimal | O(N × log(max_pile)) | O(1) |

---

## Similar Problems
- Capacity to Ship Packages (LC #1011) — same template
- Split Array Largest Sum (LC #410)
- Magnetic Force Between Two Balls (LC #1552)

---

## Related Patterns
- [Binary Search](../../Patterns/03_Binary_Search.md)

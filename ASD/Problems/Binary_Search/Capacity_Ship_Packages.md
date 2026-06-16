# Capacity to Ship Packages Within D Days — LC #1011

**Pattern:** Binary Search on Answer  
**Difficulty:** Medium  
**Companies:** Amazon, Google  
**Link:** [LeetCode #1011](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/)

---

## Problem Statement

A conveyor belt has packages that must be shipped from one port to another within `days` days.

The `i`th package on the belt has a weight of `weights[i]`. Each day, we load the ship with packages on the belt **in the given order**. We may not load more weight than the maximum weight capacity of the ship.

Return the **least** weight capacity of the ship that will result in all the packages being shipped within `days` days.

### Examples

**Example 1:**
```
Input: weights = [1,2,3,4,5,6,7,8,9,10], days = 5
Output: 15
Explanation: A capacity of 15 ships in 5 days like this:
Day 1: 1,2,3,4,5   Day 2: 6,7   Day 3: 8   Day 4: 9   Day 5: 10
Note: splitting like 1..6 (cap 14) would need 6 days.
```

**Example 2:**
```
Input: weights = [3,2,2,4,1,4], days = 3
Output: 6
```

**Example 3:**
```
Input: weights = [1,2,3,1,1], days = 4
Output: 3
```

### Constraints
- `1 <= days <= weights.length <= 5 * 10⁴`
- `1 <= weights[i] <= 500`

---

## Intuition

> **🔑 Hook: "Guess the truck size; count the trips."**
> Pick a capacity, simulate the days needed. Bigger capacity → fewer days. We binary-search the smallest capacity whose day-count still fits in `days`.

**Bounds of the answer:**
```
low  = max(weights)   ← the ship must at least carry the heaviest single package
high = sum(weights)   ← carry everything in ONE day
```

**Monotonicity** — the `✗✗✗✓✓✓` pattern again:
```
capacity:  ... 13   14   15   16 ...
fits days?      ✗    ✗    ✓    ✓
                          ↑
                   smallest ✓ = answer (15)
```

---

## Optimal — O(N log S), S = sum(weights)

```cpp
int shipWithinDays(vector<int>& weights, int days) {
    int l = *max_element(weights.begin(), weights.end()); // min possible capacity
    int r = accumulate(weights.begin(), weights.end(), 0); // max needed capacity
    while (l < r) {                       // converge to smallest valid capacity
        int m = l + (r - l) / 2;          // candidate capacity
        if (canShip(weights, m, days))
            r = m;        // m works → try to go smaller (keep m)
        else
            l = m + 1;    // m too small (needs too many days) → go bigger
    }
    return l;
}

// Days needed if the ship holds at most `cap` per day.
bool canShip(vector<int>& w, int cap, int days) {
    int d = 1, cur = 0;                   // start on day 1
    for (int x : w) {
        if (cur + x > cap) {              // adding x overflows today's load...
            d++;                          // ...so start a NEW day
            cur = 0;
        }
        cur += x;                         // place package x on current day
    }
    return d <= days;                     // fit within the deadline?
}
```

### Dry Run — `weights = [1..10]`, `days = 5`
```
l = 10 (max), r = 55 (sum)
m=32 → canShip? days used = 2 ≤ 5 ✓ → r = 32
m=21 → days = 3 ≤ 5 ✓ → r = 21
m=15 → days = 5 ≤ 5 ✓ → r = 15
m=12 → days = 6 > 5 ✗ → l = 13
m=14 → days = 6 > 5 ✗ → l = 15
l == r == 15 → return 15 ✓
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Optimal | O(N log S) | O(1) |

---

## Similar Problems
- Koko Eating Bananas (LC #875) — same template
- Split Array Largest Sum (LC #410) — *identical* logic
- Book Allocation / Painter's Partition

---

## Related Patterns
- [Binary Search](../../Patterns/03_Binary_Search.md)

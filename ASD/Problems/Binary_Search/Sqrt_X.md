# Sqrt(x) — LC #69

**Pattern:** Binary Search on Answer  
**Difficulty:** Easy  
**Companies:** Amazon, Microsoft  
**Link:** [LeetCode #69](https://leetcode.com/problems/sqrtx/)

---

## Problem Statement

Given a non-negative integer `x`, return the square root of `x` rounded down to the nearest integer. The returned integer should be **non-negative** as well.

You **must not use** any built-in exponent function or operator (e.g. `pow(x, 0.5)` or `x ** 0.5`).

### Examples

**Example 1:**
```
Input: x = 4
Output: 2
```

**Example 2:**
```
Input: x = 8
Output: 2
Explanation: sqrt(8) = 2.828..., rounded down = 2.
```

### Constraints
- `0 <= x <= 2³¹ - 1`

---

## Intuition

> **🔑 Hook: "Guess a number, square it, adjust."**
> The answer `r` is the largest integer with `r*r <= x`. Guess the middle of `[1, x]`, square it: too big → guess lower; too small → guess higher. The boundary between "square ≤ x" and "square > x" is our floor-sqrt.

```
for x = 8, candidates and their squares:

  guess:   1    2    3    4 ...
  square:  1    4    9   16
  <= 8?    ✓    ✓    ✗    ✗
               ↑
        largest ✓  →  answer = 2 (floor of 2.83)
        └ fits ┘└─ overshoots ─┘
```

We binary-search this `✓✓✗✗` boundary. Use `long` for `m * m` because `m*m` can overflow a 32-bit int when `x` is near 2³¹.

---

## Optimal — O(log N)

```cpp
int mySqrt(int x) {
    if (x < 2) return x;               // sqrt(0)=0, sqrt(1)=1 handled directly
    long l = 1, r = x / 2;             // sqrt(x) <= x/2 for x >= 2, shrinks the range
    while (l <= r) {
        long m = l + (r - l) / 2;      // candidate root
        long sq = m * m;               // long: avoid 32-bit overflow
        if (sq == x) return (int)m;    // perfect square
        else if (sq < x) l = m + 1;    // m too small → search higher
        else r = m - 1;                // m too big   → search lower
    }
    return (int)r;   // r ends just below the boundary = floor(sqrt(x))
}
```

**Why return `r`?** When the loop exits, `l` overshot (`l*l > x`) and `r` is the last value with `r*r <= x` — exactly the floor we want.

### Dry Run — `x = 8`

```
l=1, r=4
  m=2  → 2*2=4  < 8 → l = 3
l=3, r=4
  m=3  → 3*3=9  > 8 → r = 2
l=3, r=2  → loop ends (l > r)
return r = 2 ✓   (floor of 2.828)
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Optimal | O(log N) | O(1) |

---

## Similar Problems
- Valid Perfect Square (LC #367)
- Koko Eating Bananas (LC #875) — binary search on answer

---

## Related Patterns
- [Binary Search](../../Patterns/03_Binary_Search.md)

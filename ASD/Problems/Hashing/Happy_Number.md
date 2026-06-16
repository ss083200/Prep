# Happy Number — LC #202

**Pattern:** Hash Set / Floyd's Cycle Detection  
**Difficulty:** Easy  
**Companies:** Amazon  
**Link:** [LeetCode #202](https://leetcode.com/problems/happy-number/)

---

## Problem Statement

Write an algorithm to determine if a number `n` is **happy**.

A happy number is a number defined by the following process:
- Starting with any positive integer, replace the number by the **sum of the squares of its digits**.
- Repeat the process until the number equals 1 (where it will stay), or it **loops endlessly in a cycle** that does not include 1.
- Those numbers for which this process **ends in 1** are happy.

Return `true` if `n` is a happy number, and `false` if not.

### Examples

**Example 1:**
```
Input: n = 19
Output: true
Explanation:
1² + 9² = 82
8² + 2² = 68
6² + 8² = 100
1² + 0² + 0² = 1  → happy!
```

**Example 2:**
```
Input: n = 2
Output: false   (falls into the cycle 4→16→37→58→89→145→42→20→4…)
```

### Constraints
- `1 <= n <= 2³¹ - 1`

---

## Intuition

> **🔑 Hook: "Either you reach 1, or you go in circles."**
> Repeatedly applying digit-square-sum either lands on 1 (happy) or revisits a number it has seen before (a cycle → not happy). Detecting "have I been here?" is a cycle-detection problem — solvable with a hash set OR Floyd's tortoise-and-hare.

```
19 → 82 → 68 → 100 → 1  ✅ happy (chain ends at 1)

 2 → 4 → 16 → 37 → 58 → 89 → 145 → 42 → 20 → 4   ❌
                                            └─────────┘
                                    4 repeats → cycle, never 1
```

Key fact: digit-square-sums stay bounded (e.g. for any number, the sum of squares of digits drops into a small range), so the sequence must eventually repeat — guaranteeing termination.

---

## Approach 1 — Hash Set (track seen numbers)

```cpp
bool isHappy(int n) {
    unordered_set<int> seen;             // numbers we've already produced
    while (n != 1) {
        if (seen.count(n)) return false; // revisited → stuck in a cycle
        seen.insert(n);
        n = sumOfSquares(n);             // advance to next number
    }
    return true;                         // reached 1
}

int sumOfSquares(int n) {
    int s = 0;
    while (n) {                          // peel digits right to left
        int d = n % 10;
        s += d * d;
        n /= 10;
    }
    return s;
}
```

## Approach 2 — Floyd's Cycle Detection (O(1) space)

> Treat the sequence as a linked list where `next(x) = sumOfSquares(x)`. A slow and fast pointer either meet at 1 (happy) or meet inside a cycle (not happy).

```cpp
bool isHappy(int n) {
    int slow = n, fast = sumOfSquares(n);    // fast starts one step ahead
    while (fast != 1 && slow != fast) {
        slow = sumOfSquares(slow);           // 1 step
        fast = sumOfSquares(sumOfSquares(fast)); // 2 steps
    }
    return fast == 1;   // if they met because fast hit 1 → happy; else cycle
}
```

### Dry Run (Approach 1) — `n = 19`
```
seen={}    n=19 → store 19, n=82
seen={19}  n=82 → store 82, n=68
seen=...   n=68 → n=100
           n=100 → n=1
n==1 → return true ✓
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Hash set | O(log n) per step | O(k) seen numbers |
| Floyd's cycle | O(log n) per step | O(1) |

---

## Similar Problems
- Linked List Cycle (LC #141) — same Floyd's technique
- Find the Duplicate Number (LC #287)

---

## Related Patterns
- [Hashing](../../Patterns/05_Hashing.md)
- [Fast & Slow Pointers](../../Patterns/04_Fast_Slow_Pointers.md)

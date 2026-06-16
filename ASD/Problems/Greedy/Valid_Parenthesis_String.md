# Valid Parenthesis String — LC #678

**Pattern:** Greedy Range  
**Difficulty:** Medium  
**Companies:** Amazon, Google  
**Link:** [LeetCode #678](https://leetcode.com/problems/valid-parenthesis-string/)

---

## Problem Statement

Given string with `(`, `)`, and `*` (can be `(`, `)`, or empty), determine if it's valid.

### Examples

```
Input: "()"    Output: true
Input: "(*)"   Output: true
Input: "(*))"  Output: true
```

---

## 🔑 Hook
> "Track range [low, high] of possible open-parenthesis counts. `(` increases both, `)` decreases both, `*` expands range. Valid if low can be 0 at end."

---

## Approach 1 — Brute Force (3^N backtracking) — O(3^N)

Try all 3 possibilities for each `*`.

---

## Approach 2 — DP — O(N²)

`dp[i][j]` = can first i chars result in j open parens?

---

## Approach 3 — Greedy (Min/Max Range) — O(N) ⭐ OPTIMAL

```cpp
bool checkValidString(string s) {
    int low = 0, high = 0;
    // low = minimum possible open count
    // high = maximum possible open count
    
    for (char c : s) {
        if (c == '(') {
            low++;   // Must be open
            high++;
        } else if (c == ')') {
            low--;   // Must close
            high--;
        } else {  // '*'
            low--;   // * could be ')'
            high++;  // * could be '('
        }
        
        if (high < 0) return false;  // Too many ')' even being optimistic
        low = max(low, 0);           // Can't have negative open count
    }
    
    return low == 0;  // Can we reach exactly 0 open?
}
```

| Time | Space |
|------|-------|
| O(N) | O(1) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Backtracking | O(3^N) | O(N) | Try all * possibilities |
| DP | O(N²) | O(N²) | State: position × open count |
| Greedy range | O(N) | O(1) | Track [low, high] |

## Related Patterns
- [Greedy General](../../Patterns/36_Greedy_General.md)

# Score of Parentheses — LC #856

**Pattern:** Stack  
**Difficulty:** Medium  
**Companies:** Amazon, Google  
**Link:** [LeetCode #856](https://leetcode.com/problems/score-of-parentheses/)

---

## Problem Statement

Given a balanced parentheses string `s`, return the score based on the following rules:
- `"()"` has score 1
- `AB` has score `A + B` (concatenation = addition)
- `(A)` has score `2 * A` (wrapping = doubling)

### Examples

**Example 1:**
```
Input:  s = "()"
Output: 1
```

**Example 2:**
```
Input:  s = "(())"
Output: 2
Explanation: (()) = 2 * score("()") = 2 * 1 = 2
```

**Example 3:**
```
Input:  s = "()()"
Output: 2
Explanation: () + () = 1 + 1 = 2
```

**Example 4:**
```
Input:  s = "(()(()))"
Output: 6
Explanation: (A B) where A=(), B=(())
  A = 1, B = 2
  (AB) = 2 * (A+B) = 2 * 3 = 6
```

### Constraints
- `2 <= s.length <= 50`
- `s` consists of only `'('` and `')'`
- `s` is a balanced parentheses string

---

## Intuition

> **🔑 Hook: "Stack holds scores at each depth level. '(' pushes 0 (new level), ')' doubles inner or takes 1 for empty, adds to parent."**

Think of nesting levels. Each `(` starts a new scoring level. Each `)` resolves that level.

```
╔═══════════════════════════════════════════════════════════════╗
║  SCORING RULES AS TREE                                        ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  "(()(()))"                                                   ║
║                                                               ║
║       (          )                                            ║
║      / \                                                      ║
║    ()  (   )        Score: 2 * (1 + 2) = 6                   ║
║         |                                                     ║
║        ()           Score: 2 * 1 = 2                          ║
║                                                               ║
║  Stack approach:                                              ║
║  - '(' → push 0 (start new level with score 0)              ║
║  - ')' → pop the inner score:                                 ║
║    - If inner == 0: it was "()" → contribute 1               ║
║    - If inner > 0: it was "(A)" → contribute 2*inner         ║
║    Add contribution to new stack top (parent level)          ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — Stack

```cpp
int scoreOfParentheses(string s) {
    stack<int> st;
    st.push(0);  // Base level score
    
    for (char c : s) {
        if (c == '(') {
            st.push(0);  // New nesting level, score starts at 0
        } else {
            int inner = st.top(); st.pop();
            int contribution = (inner == 0) ? 1 : 2 * inner;
            st.top() += contribution;  // Add to parent level
        }
    }
    
    return st.top();
}
```

## Approach 2 — Depth-based (O(1) space)

```cpp
int scoreOfParentheses(string s) {
    int depth = 0, score = 0;
    
    for (int i = 0; i < s.size(); i++) {
        if (s[i] == '(') {
            depth++;
        } else {
            depth--;
            // Only "()" pairs contribute: score = 2^depth
            if (s[i-1] == '(') {
                score += (1 << depth);  // 2^depth
            }
        }
    }
    
    return score;
}
```

**Why 2^depth?** Each `()` at depth `d` contributes `2^d` because every wrapping `(...)` doubles the score. If `()` is nested `d` levels deep, it's been doubled `d` times.

---

## Dry Run — Stack Approach

```
Input: "(()(()))"

┌────────────────────────────────────────────────────────────────┐
│ Init: stack = [0]  (base level)                                 │
│                                                                  │
│ '(': push 0. stack: [0, 0]                                      │
│ '(': push 0. stack: [0, 0, 0]                                   │
│ ')': pop 0 (inner=0 → "()" → 1). stack top += 1 → [0, 1]     │
│ '(': push 0. stack: [0, 1, 0]                                   │
│ '(': push 0. stack: [0, 1, 0, 0]                                │
│ ')': pop 0 (inner=0 → "()" → 1). stack top += 1 → [0, 1, 1]  │
│ ')': pop 1 (inner=1 → 2*1=2). stack top += 2 → [0, 3]        │
│ ')': pop 3 (inner=3 → 2*3=6). stack top += 6 → [6]           │
│                                                                  │
│ Answer: 6 ✓                                                      │
└────────────────────────────────────────────────────────────────┘
```

---

## Dry Run — Depth Approach

```
Input: "(()(()))"

┌────────────────────────────────────────────────────────────────┐
│ '(' depth=1                                                      │
│ '(' depth=2                                                      │
│ ')' depth=1. prev='(' → score += 2^1 = 2. score=2              │
│ '(' depth=2                                                      │
│ '(' depth=3                                                      │
│ ')' depth=2. prev='(' → score += 2^2 = 4. score=6              │
│ ')' depth=1. prev=')' → skip                                    │
│ ')' depth=0. prev=')' → skip                                    │
│                                                                  │
│ Answer: 6 ✓                                                      │
└────────────────────────────────────────────────────────────────┘
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Stack | O(N) | O(N) | Stack depth = max nesting |
| Depth-based | O(N) | O(1) | Only tracks depth counter |

---

## Similar Problems
- [Valid Parentheses (LC #20)](https://leetcode.com/problems/valid-parentheses/)
- [Longest Valid Parentheses (LC #32)](https://leetcode.com/problems/longest-valid-parentheses/)
- [Maximum Nesting Depth (LC #1614)](https://leetcode.com/problems/maximum-nesting-depth-of-the-parentheses/)

## Related Patterns
- [Stack](../../Patterns/11_Monotonic_Stack.md)

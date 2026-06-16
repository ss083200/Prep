# Valid Parentheses — LC #20

**Pattern:** Stack  
**Difficulty:** Easy  
**Companies:** Amazon, Meta, Google, Microsoft, Apple  
**Link:** [LeetCode #20](https://leetcode.com/problems/valid-parentheses/)

---

## Problem Statement

Given a string `s` containing just the characters `'('`, `')'`, `'{'`, `'}'`, `'['` and `']'`, determine if the input string is valid.

An input string is valid if:
1. Open brackets must be closed by the same type of brackets.
2. Open brackets must be closed in the correct order.
3. Every close bracket has a corresponding open bracket of the same type.

### Examples

**Example 1:**
```
Input:  s = "()"
Output: true
```

**Example 2:**
```
Input:  s = "()[]{}"
Output: true
```

**Example 3:**
```
Input:  s = "(]"
Output: false
```

**Example 4:**
```
Input:  s = "([)]"
Output: false
```

**Example 5:**
```
Input:  s = "{[]}"
Output: true
```

### Constraints
- `1 <= s.length <= 10^4`
- `s` consists of parentheses only `'()[]{}'`.

---

## Intuition

> **🔑 Hook: "Open bracket? Push. Close bracket? Pop and check if it matches. Stack empty at end = valid."**

The stack is the natural data structure for matching nested pairs. The most recent unmatched opening bracket must be closed first (LIFO = Last In, First Out).

```
╔═══════════════════════════════════════════════════════════════╗
║  WHY A STACK?                                                 ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  Input: "({[]})"                                              ║
║                                                               ║
║  Reading left to right:                                       ║
║   '(' → push → stack: [(]                                    ║
║   '{' → push → stack: [(, {]                                 ║
║   '[' → push → stack: [(, {, []                              ║
║   ']' → pop '[', matches ']' ✓ → stack: [(, {]              ║
║   '}' → pop '{', matches '}' ✓ → stack: [(]                 ║
║   ')' → pop '(', matches ')' ✓ → stack: []                  ║
║                                                               ║
║  Stack empty at end → VALID ✓                                ║
║                                                               ║
║ ──────────────────────────────────────────────────────────── ║
║                                                               ║
║  INVALID cases:                                               ║
║  1. Close bracket but stack empty → no match                 ║
║     ")" → pop from empty stack → INVALID                     ║
║                                                               ║
║  2. Close bracket doesn't match top                           ║
║     "([)]" → stack: [(, [] → ')' doesn't match '[' → INVALID║
║                                                               ║
║  3. String ends with unmatched opens                         ║
║     "((" → stack: [(, (] → not empty → INVALID              ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

---

## Optimal — O(N) time, O(N) space

```cpp
bool isValid(string s) {
    stack<char> st;
    
    for (char c : s) {
        if (c == '(' || c == '{' || c == '[') {
            st.push(c);                    // Opening bracket → push
        } else {
            if (st.empty()) return false;  // Nothing to match with
            
            char top = st.top(); st.pop();
            // Check if the popped opening bracket matches this closing bracket
            if (c == ')' && top != '(') return false;
            if (c == '}' && top != '{') return false;
            if (c == ']' && top != '[') return false;
        }
    }
    
    return st.empty();  // All brackets matched? (no leftover opens)
}
```

**Alternative — Push expected closing bracket:**
```cpp
bool isValid(string s) {
    stack<char> st;
    for (char c : s) {
        // When we see an open, push the EXPECTED closing bracket
        if (c == '(') st.push(')');
        else if (c == '{') st.push('}');
        else if (c == '[') st.push(']');
        // When we see a close, check if it matches what we expect
        else if (st.empty() || st.top() != c) return false;
        else st.pop();  // Match found
    }
    return st.empty();
}
```

---

## Dry Run — Visual

```
Input: "({[]})"

┌──────────────────────────────────────────────────────┐
│ char='('  → push '('     stack: [ ( ]                │
│ char='{'  → push '{'     stack: [ (, { ]             │
│ char='['  → push '['     stack: [ (, {, [ ]          │
│ char=']'  → pop '[', matches ']' ✓  stack: [ (, { ] │
│ char='}'  → pop '{', matches '}' ✓  stack: [ ( ]    │
│ char=')'  → pop '(', matches ')' ✓  stack: [ ]      │
│                                                       │
│ Stack empty → return true ✓                          │
└──────────────────────────────────────────────────────┘
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Stack | O(N) | O(N) | Worst case: all opening brackets |

---

## Similar Problems
- [Longest Valid Parentheses (LC #32)](https://leetcode.com/problems/longest-valid-parentheses/)
- [Remove Invalid Parentheses (LC #301)](https://leetcode.com/problems/remove-invalid-parentheses/)
- [Score of Parentheses (LC #856)](https://leetcode.com/problems/score-of-parentheses/)

## Related Patterns
- [Stack](../../Patterns/11_Monotonic_Stack.md)

# Longest Valid Parentheses — LC #32

**Pattern:** Stack / DP  
**Difficulty:** Hard  
**Companies:** Amazon, Google, Meta, Microsoft  
**Link:** [LeetCode #32](https://leetcode.com/problems/longest-valid-parentheses/)

---

## Problem Statement

Given a string containing just the characters `'('` and `')'`, return the length of the longest valid (well-formed) parentheses substring.

### Examples

**Example 1:**
```
Input:  s = "(()"
Output: 2
Explanation: The longest valid parentheses substring is "()".
```

**Example 2:**
```
Input:  s = ")()())"
Output: 4
Explanation: The longest valid parentheses substring is "()()".
```

**Example 3:**
```
Input:  s = ""
Output: 0
```

### Constraints
- `0 <= s.length <= 3 * 10^4`
- `s[i]` is `'('` or `')'`

---

## Intuition

> **🔑 Hook: "Stack stores the index of the last unmatched boundary. Valid length = current index − stack top."**

The key insight: we use the stack to track **boundaries** (indices that can't be part of any valid substring). The length of the valid substring ending at position `i` = `i - last_unmatched_boundary`.

```
╔═══════════════════════════════════════════════════════════════════╗
║  THE BOUNDARY TRICK                                               ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  s = ")()())"                                                    ║
║  idx:  0 1 2 3 4 5                                               ║
║                                                                   ║
║  Stack starts with [-1] (sentinel = boundary before string)      ║
║                                                                   ║
║  i=0 ')': no '(' to match → pop -1, stack empty                 ║
║    Push 0 as new boundary. stack: [0]                            ║
║                                                                   ║
║  i=1 '(': push 1. stack: [0, 1]                                 ║
║                                                                   ║
║  i=2 ')': match! pop 1. length = 2 - stack.top(0) = 2           ║
║    maxLen = 2. stack: [0]                                        ║
║                                                                   ║
║  i=3 '(': push 3. stack: [0, 3]                                 ║
║                                                                   ║
║  i=4 ')': match! pop 3. length = 4 - stack.top(0) = 4           ║
║    maxLen = 4. stack: [0]                                        ║
║                                                                   ║
║  i=5 ')': no '(' to match → pop 0, stack empty                  ║
║    Push 5 as new boundary. stack: [5]                            ║
║                                                                   ║
║  Answer: 4 ✓                                                     ║
║                                                                   ║
║  ─────────────────────────────────────────────────────────────── ║
║                                                                   ║
║  What's on the stack?                                            ║
║  - '(' indices waiting to be matched                             ║
║  - Boundary indices (unmatched ')') that separate valid regions  ║
║  - Stack top = the "left edge" of the current valid region       ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — Stack (Best for interviews)

```cpp
int longestValidParentheses(string s) {
    stack<int> st;
    st.push(-1);       // Sentinel: boundary before string starts
    int maxLen = 0;
    
    for (int i = 0; i < s.size(); i++) {
        if (s[i] == '(') {
            st.push(i);  // Push index of unmatched '('
        } else {
            st.pop();    // Try to match with '('
            
            if (st.empty()) {
                // No matching '(' — this ')' becomes new boundary
                st.push(i);
            } else {
                // Valid match — length = i - new stack top (boundary)
                maxLen = max(maxLen, i - st.top());
            }
        }
    }
    
    return maxLen;
}
```

## Approach 2 — Two-Pass O(1) Space

```cpp
int longestValidParentheses(string s) {
    int left = 0, right = 0, maxLen = 0;
    int n = s.size();
    
    // Left to right pass
    for (int i = 0; i < n; i++) {
        if (s[i] == '(') left++;
        else right++;
        
        if (left == right) maxLen = max(maxLen, 2 * right);
        else if (right > left) left = right = 0;  // Reset — invalid
    }
    
    left = right = 0;
    
    // Right to left pass (catches cases like "(()")
    for (int i = n - 1; i >= 0; i--) {
        if (s[i] == '(') left++;
        else right++;
        
        if (left == right) maxLen = max(maxLen, 2 * left);
        else if (left > right) left = right = 0;  // Reset — invalid
    }
    
    return maxLen;
}
```

## Approach 3 — DP

```cpp
int longestValidParentheses(string s) {
    int n = s.size();
    vector<int> dp(n, 0);  // dp[i] = length of valid substring ending at i
    int maxLen = 0;
    
    for (int i = 1; i < n; i++) {
        if (s[i] == ')') {
            if (s[i-1] == '(') {
                // Pattern: ...()
                dp[i] = (i >= 2 ? dp[i-2] : 0) + 2;
            }
            else if (dp[i-1] > 0) {
                // Pattern: ...))
                int matchIdx = i - dp[i-1] - 1;  // Index that should be '('
                if (matchIdx >= 0 && s[matchIdx] == '(') {
                    dp[i] = dp[i-1] + 2 + (matchIdx >= 1 ? dp[matchIdx-1] : 0);
                }
            }
            maxLen = max(maxLen, dp[i]);
        }
    }
    
    return maxLen;
}
```

---

## Dry Run — Stack Approach

```
Input: "(()"

┌────────────────────────────────────────────────────────────┐
│ Init: stack = [-1]                                          │
│                                                              │
│ i=0, '(': push 0. stack: [-1, 0]                           │
│                                                              │
│ i=1, '(': push 1. stack: [-1, 0, 1]                        │
│                                                              │
│ i=2, ')': pop 1. stack not empty → len = 2 - 0 = 2        │
│   maxLen = 2. stack: [-1, 0]                                │
│                                                              │
│ Answer: 2 ✓                                                 │
└────────────────────────────────────────────────────────────┘
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Stack | O(N) | O(N) | Single pass + stack |
| Two-Pass | O(N) | O(1) | Two scans, no extra space |
| DP | O(N) | O(N) | dp array |

---

## Similar Problems
- [Valid Parentheses (LC #20)](https://leetcode.com/problems/valid-parentheses/)
- [Remove Invalid Parentheses (LC #301)](https://leetcode.com/problems/remove-invalid-parentheses/)
- [Maximum Nesting Depth (LC #1614)](https://leetcode.com/problems/maximum-nesting-depth-of-the-parentheses/)

## Related Patterns
- [Monotonic Stack](../../Patterns/11_Monotonic_Stack.md)
- [Dynamic Programming](../../Patterns/44_DP_Fibonacci_Climbing.md)

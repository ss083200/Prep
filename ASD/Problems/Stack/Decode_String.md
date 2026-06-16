# Decode String — LC #394

**Pattern:** Stack  
**Difficulty:** Medium  
**Companies:** Google, Amazon, Meta, Microsoft, Bloomberg  
**Link:** [LeetCode #394](https://leetcode.com/problems/decode-string/)

---

## Problem Statement

Given an encoded string, return its decoded string. The encoding rule is: `k[encoded_string]`, where the `encoded_string` inside the square brackets is repeated exactly `k` times.

You may assume:
- The input string is always valid (no extra white spaces, brackets are well-formed).
- `k` is guaranteed to be a positive integer.
- The original data does not contain digits (digits are only for repeat counts).

### Examples

**Example 1:**
```
Input:  s = "3[a]2[bc]"
Output: "aaabcbc"
```

**Example 2:**
```
Input:  s = "3[a2[c]]"
Output: "accaccacc"
```

**Example 3:**
```
Input:  s = "2[abc]3[cd]ef"
Output: "abcabccdcdcdef"
```

### Constraints
- `1 <= s.length <= 30`
- `s` consists of lowercase English letters, digits, and brackets.
- `1 <= k <= 300`

---

## Intuition

> **🔑 Hook: "On '[', push current state (string + count) and start fresh. On ']', pop old state and repeat current string k times."**

Nested encoding requires remembering the "outer context" when entering a nested bracket. This is exactly what a stack does — save state on `[`, restore on `]`.

```
╔═══════════════════════════════════════════════════════════════════╗
║  DECODING "3[a2[c]]" — NESTED BRACKETS                           ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  State: (current_string, current_count)                          ║
║                                                                   ║
║  char '3': count = 3                                             ║
║  char '[': PUSH ("", 3) to stack. Reset: str="", count=0        ║
║    stack: [("", 3)]                                              ║
║                                                                   ║
║  char 'a': str = "a"                                             ║
║  char '2': count = 2                                             ║
║  char '[': PUSH ("a", 2) to stack. Reset: str="", count=0       ║
║    stack: [("", 3), ("a", 2)]                                    ║
║                                                                   ║
║  char 'c': str = "c"                                             ║
║  char ']': POP ("a", 2). str = "a" + "c"×2 = "acc"              ║
║    stack: [("", 3)]                                              ║
║                                                                   ║
║  char ']': POP ("", 3). str = "" + "acc"×3 = "accaccacc"        ║
║    stack: []                                                      ║
║                                                                   ║
║  Result: "accaccacc" ✓                                           ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝
```

### The Stack Stores:
- The **string built so far** before entering the bracket
- The **repeat count** for the current bracket level

When we hit `]`:
- Pop the previous string and count
- Current string gets repeated `count` times
- Append to previous string → this becomes the new current

---

## Optimal — Stack — O(N × maxK) time

```cpp
string decodeString(string s) {
    stack<pair<string, int>> st;  // {previous_string, repeat_count}
    string curr = "";             // Current string being built
    int count = 0;                // Current number being parsed
    
    for (char c : s) {
        if (isdigit(c)) {
            count = count * 10 + (c - '0');  // Handle multi-digit numbers like "12[a]"
        }
        else if (c == '[') {
            // Save current state and start fresh inside brackets
            st.push({curr, count});
            curr = "";
            count = 0;
        }
        else if (c == ']') {
            // Pop previous state and apply repetition
            auto [prevStr, repeatCount] = st.top();
            st.pop();
            
            string repeated = "";
            for (int i = 0; i < repeatCount; i++) {
                repeated += curr;
            }
            curr = prevStr + repeated;  // Append repeated part to previous string
        }
        else {
            curr += c;  // Regular character — append to current string
        }
    }
    
    return curr;
}
```

---

## Recursive Approach (Alternative)

```cpp
class Solution {
    int i = 0;  // Global index
public:
    string decodeString(string s) {
        string result = "";
        
        while (i < s.size() && s[i] != ']') {
            if (isdigit(s[i])) {
                int count = 0;
                while (i < s.size() && isdigit(s[i])) {
                    count = count * 10 + (s[i] - '0');
                    i++;
                }
                i++;  // Skip '['
                string inner = decodeString(s);  // Recurse for content inside []
                i++;  // Skip ']'
                while (count-- > 0) result += inner;
            } else {
                result += s[i++];
            }
        }
        
        return result;
    }
};
```

---

## Dry Run — Visual

```
Input: "2[abc]3[cd]ef"

┌────────────────────────────────────────────────────────────────┐
│ '2': count = 2                                                  │
│ '[': push("", 2). Reset: curr="", count=0                      │
│   stack: [("", 2)]                                              │
│                                                                  │
│ 'a': curr = "a"                                                 │
│ 'b': curr = "ab"                                                │
│ 'c': curr = "abc"                                               │
│                                                                  │
│ ']': pop("", 2). curr = "" + "abc"×2 = "abcabc"               │
│   stack: []                                                      │
│                                                                  │
│ '3': count = 3                                                  │
│ '[': push("abcabc", 3). Reset: curr="", count=0                │
│   stack: [("abcabc", 3)]                                        │
│                                                                  │
│ 'c': curr = "c"                                                 │
│ 'd': curr = "cd"                                                │
│                                                                  │
│ ']': pop("abcabc", 3). curr = "abcabc" + "cd"×3 = "abcabccdcdcd"│
│   stack: []                                                      │
│                                                                  │
│ 'e': curr = "abcabccdcdcde"                                    │
│ 'f': curr = "abcabccdcdcdef"                                   │
│                                                                  │
│ Result: "abcabccdcdcdef" ✓                                      │
└────────────────────────────────────────────────────────────────┘
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Stack | O(N × maxK) | O(N) | String repetition dominates |
| Recursive | O(N × maxK) | O(D) | D = nesting depth |

Where `maxK` = maximum repeat count, N = output length.

---

## Similar Problems
- [Number of Atoms (LC #726)](https://leetcode.com/problems/number-of-atoms/)
- [Brace Expansion (LC #1087)](https://leetcode.com/problems/brace-expansion/)
- [Basic Calculator (LC #224)](https://leetcode.com/problems/basic-calculator/)

## Related Patterns
- [Stack](../../Patterns/11_Monotonic_Stack.md)
- [Expression Parsing](../../Patterns/13_Expression_Parsing_Stack.md)

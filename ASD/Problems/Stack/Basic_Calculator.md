# Basic Calculator — LC #224 / #227

**Pattern:** Expression Parsing (Stack)  
**Difficulty:** Hard  
**Companies:** Google, Amazon, Microsoft, Meta  
**Link:** [LC #224](https://leetcode.com/problems/basic-calculator/) / [LC #227](https://leetcode.com/problems/basic-calculator-ii/)

---

## Problem Statement

### Basic Calculator I (LC #224)
Given a string `s` representing a valid expression with `+`, `-`, `(`, `)`, digits, and spaces, evaluate it and return its value.

### Basic Calculator II (LC #227)
Given a string `s` containing `+`, `-`, `*`, `/`, digits, and spaces (no parentheses), evaluate it.

### Examples

**LC 224:**
```
Input:  s = "(1+(4+5+2)-3)+(6+8)"
Output: 23
```

**LC 227:**
```
Input:  s = "3+2*2"
Output: 7
```
```
Input:  s = " 3/2 "
Output: 1
```

### Constraints
- `1 <= s.length <= 3 * 10^5`
- `s` consists of digits, `+`, `-`, `*`, `/`, `(`, `)`, spaces
- Expression is always valid

---

## Intuition

> **🔑 Hook: "BC-I: Stack saves (result, sign) at each '(' level. BC-II: Process higher-precedence ops immediately, defer + and -."**

### Basic Calculator I — Parentheses with +/-

Only `+` and `-` means no precedence issues. Parentheses require saving current state. Strategy:
- Track running `result` and current `sign` (+1 or -1)
- On `(`: push result and sign, reset
- On `)`: pop and combine

```
╔══════════════════════════════════════════════════════════════╗
║  BC-I: "(1+(4+5+2)-3)+(6+8)"                               ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║  '(' : push (result=0, sign=+1). Reset result=0, sign=+1   ║
║  '1' : result = 0 + 1*1 = 1                                ║
║  '+' : sign = +1                                            ║
║  '(' : push (result=1, sign=+1). Reset result=0, sign=+1   ║
║  '4' : result = 0 + 1*4 = 4                                ║
║  '+' : sign = +1                                            ║
║  '5' : result = 4 + 1*5 = 9                                ║
║  '+' : sign = +1                                            ║
║  '2' : result = 9 + 1*2 = 11                               ║
║  ')' : pop (1, +1). result = 1 + 1*11 = 12                 ║
║  '-' : sign = -1                                            ║
║  '3' : result = 12 + (-1)*3 = 9                            ║
║  ')' : pop (0, +1). result = 0 + 1*9 = 9                   ║
║  '+' : sign = +1                                            ║
║  '(' : push (result=9, sign=+1). Reset result=0, sign=+1   ║
║  '6' : result = 0 + 1*6 = 6                                ║
║  '+' : sign = +1                                            ║
║  '8' : result = 6 + 1*8 = 14                               ║
║  ')' : pop (9, +1). result = 9 + 1*14 = 23                 ║
║                                                              ║
║  Answer: 23 ✓                                               ║
╚══════════════════════════════════════════════════════════════╝
```

### Basic Calculator II — Operator Precedence

Strategy: Track the **previous operator**. When we encounter a new operator (or end of string):
- If prev was `*` or `/`: immediately compute with top of stack
- If prev was `+`: push number
- If prev was `-`: push -number

This ensures `*` and `/` bind tighter without explicit parentheses.

```
╔══════════════════════════════════════════════════════════════╗
║  BC-II: "3+2*2"                                             ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║  prevOp = '+', num = 0                                      ║
║                                                              ║
║  '3' : num = 3                                              ║
║  '+' : prevOp was '+' → push 3. stack: [3]                  ║
║        prevOp = '+', num = 0                                ║
║  '2' : num = 2                                              ║
║  '*' : prevOp was '+' → push 2. stack: [3, 2]              ║
║        prevOp = '*', num = 0                                ║
║  '2' : num = 2                                              ║
║  END : prevOp was '*' → pop 2, push 2*2=4. stack: [3, 4]   ║
║                                                              ║
║  Sum stack: 3 + 4 = 7 ✓                                    ║
╚══════════════════════════════════════════════════════════════╝
```

---

## Solution — Basic Calculator I (LC #224)

```cpp
int calculate(string s) {
    stack<int> nums;   // Stores previous result
    stack<int> signs;  // Stores sign before '('
    
    int result = 0;
    int sign = 1;      // Current sign: +1 or -1
    int num = 0;
    
    for (int i = 0; i < s.size(); i++) {
        char c = s[i];
        
        if (isdigit(c)) {
            num = num * 10 + (c - '0');  // Build multi-digit number
        }
        else if (c == '+' || c == '-') {
            result += sign * num;        // Apply previous number
            num = 0;
            sign = (c == '+') ? 1 : -1;
        }
        else if (c == '(') {
            // Save current state
            nums.push(result);
            signs.push(sign);
            // Reset for inner expression
            result = 0;
            sign = 1;
        }
        else if (c == ')') {
            result += sign * num;  // Apply last number inside parens
            num = 0;
            // Combine with saved state
            result = nums.top() + signs.top() * result;
            nums.pop();
            signs.pop();
        }
        // Skip spaces
    }
    
    result += sign * num;  // Don't forget the last number
    return result;
}
```

## Solution — Basic Calculator II (LC #227)

```cpp
int calculate(string s) {
    stack<int> st;
    int num = 0;
    char prevOp = '+';  // Treat beginning as if preceded by '+'
    
    for (int i = 0; i < s.size(); i++) {
        char c = s[i];
        
        if (isdigit(c)) {
            num = num * 10 + (c - '0');
        }
        
        // Process when we hit an operator OR end of string
        if ((!isdigit(c) && c != ' ') || i == s.size() - 1) {
            if (prevOp == '+') st.push(num);
            else if (prevOp == '-') st.push(-num);
            else if (prevOp == '*') {
                int top = st.top(); st.pop();
                st.push(top * num);
            }
            else if (prevOp == '/') {
                int top = st.top(); st.pop();
                st.push(top / num);  // Integer division truncates toward zero
            }
            
            prevOp = c;
            num = 0;
        }
    }
    
    // Sum everything in stack
    int result = 0;
    while (!st.empty()) {
        result += st.top();
        st.pop();
    }
    return result;
}
```

---

## Dry Run — BC-II: "14-3/2"

```
┌──────────────────────────────────────────────────────────┐
│ prevOp = '+', num = 0                                     │
│                                                            │
│ '1': num = 1                                              │
│ '4': num = 14                                             │
│ '-': prevOp='+' → push 14. stack:[14]. prevOp='-', num=0 │
│ '3': num = 3                                              │
│ '/': prevOp='-' → push -3. stack:[14,-3]. prevOp='/', num=0│
│ '2': num = 2                                              │
│ END: prevOp='/' → pop -3, push -3/2 = -1. stack:[14,-1]  │
│                                                            │
│ Sum: 14 + (-1) = 13 ✓                                    │
└──────────────────────────────────────────────────────────┘
```

---

## Complexity

| Variant | Time | Space | Notes |
|---------|------|-------|-------|
| BC-I | O(N) | O(N) | Stack depth = nesting level |
| BC-II | O(N) | O(N) | Stack stores all terms |

---

## Similar Problems
- [Basic Calculator III (LC #772)](https://leetcode.com/problems/basic-calculator-iii/) — combines both
- [Evaluate Reverse Polish Notation (LC #150)](https://leetcode.com/problems/evaluate-reverse-polish-notation/)
- [Decode String (LC #394)](https://leetcode.com/problems/decode-string/)

## Related Patterns
- [Expression Parsing Stack](../../Patterns/13_Expression_Parsing_Stack.md)

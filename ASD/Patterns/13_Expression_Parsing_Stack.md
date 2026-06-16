# 13 — Expression Parsing with Stack

> **Recognize me when:** you must validate or **evaluate expressions**, match **brackets**, decode nested strings, or process anything with **nesting/precedence**. A stack naturally captures "remember this until its matching close." These run in O(n) with a single pass.

---

## The Idea

A stack remembers **pending context** — an open bracket awaiting its close, an operand awaiting its operator, or an outer string awaiting an inner repetition. When the closing token arrives, you **pop and resolve**.

```mermaid
flowchart LR
    note["Open token → push context.<br/>Close token → pop & combine.<br/>Empty stack at end (for matching) → valid."]
```

---

## Pattern A — Bracket Matching (LC #20)

```cpp
bool isValid(string s) {
    stack<char> st;
    unordered_map<char,char> pair = {{')','('}, {']','['}, {'}','{'}};
    for (char c : s) {
        if (c == '(' || c == '[' || c == '{') st.push(c);
        else {
            if (st.empty() || st.top() != pair[c]) return false;  // mismatch
            st.pop();
        }
    }
    return st.empty();                    // leftover opens → invalid
}
```

> **Two failure modes:** a closing bracket with the wrong/no matching open (check on close), and unclosed opens (check stack empty at the end).

---

## Pattern B — Evaluate Arithmetic (Basic Calculator II, LC #227)

Handle `+ - * /` without parentheses by deferring addition/subtraction on a stack and applying `* /` immediately to the top.

```cpp
int calculate(string s) {
    stack<int> operands;
    int currentNum = 0;
    char lastOperator = '+';  // treat first number as "+number"

    for (int i = 0; i < (int)s.size(); i++) {
        char ch = s[i];

        // Build multi-digit number
        if (isdigit(ch)) {
            currentNum = currentNum * 10 + (ch - '0');
        }

        // Process when we hit an operator OR reach the end of string
        bool isOperator = (!isdigit(ch) && ch != ' ');
        bool isEnd = (i + 1 == (int)s.size());

        if (isOperator || isEnd) {
            if (lastOperator == '+') {
                operands.push(currentNum);
            } else if (lastOperator == '-') {
                operands.push(-currentNum);
            } else if (lastOperator == '*') {
                int topVal = operands.top();
                operands.pop();
                operands.push(topVal * currentNum);
            } else if (lastOperator == '/') {
                int topVal = operands.top();
                operands.pop();
                operands.push(topVal / currentNum);
            }

            lastOperator = ch;  // save this operator for the next number
            currentNum = 0;
        }
    }

    // Sum all values on the stack (additions and subtractions were deferred)
    int result = 0;
    while (!operands.empty()) {
        result += operands.top();
        operands.pop();
    }
    return result;
}
```

```mermaid
flowchart TD
    note["Push +num / −num for low-precedence ops;<br/>for * and /, pop top, apply, push result.<br/>Final answer = sum of the stack."]
```

For **Basic Calculator I/III** (with parentheses), recurse or push the running result + sign onto a stack at each `(` and restore at `)`.

---

## Pattern C — Decode Nested String (LC #394)

`"3[a2[c]]" → "accaccacc"`. Push the repeat count and the string-so-far at each `[`; pop and expand at each `]`.

```cpp
string decodeString(string s) {
    stack<int> repeatCounts;
    stack<string> previousStrings;
    string currentStr = "";
    int currentNum = 0;

    for (char ch : s) {
        if (isdigit(ch)) {
            currentNum = currentNum * 10 + (ch - '0');
        }
        else if (ch == '[') {
            // Save current context before entering nested segment
            repeatCounts.push(currentNum);
            previousStrings.push(currentStr);
            currentStr = "";
            currentNum = 0;
        }
        else if (ch == ']') {
            // Pop context: repeat the inner segment and attach to outer
            string outer = previousStrings.top();
            previousStrings.pop();
            int times = repeatCounts.top();
            repeatCounts.pop();

            for (int i = 0; i < times; i++) {
                outer += currentStr;
            }
            currentStr = outer;
        }
        else {
            currentStr += ch;  // regular character, append to current
        }
    }

    return currentStr;
}
```

```mermaid
flowchart LR
    note["'[' saves the outer context (count + prefix).<br/>']' pops it, repeats the inner segment, and reattaches."]
```

---

## Pattern D — Longest Valid Parentheses (LC #32)

Stack of **indices**; the gap between the current index and the last unmatched index gives the valid length.

```cpp
int longestValidParentheses(string s) {
    stack<int> st; st.push(-1);          // sentinel base
    int best = 0;
    for (int i = 0; i < (int)s.size(); i++) {
        if (s[i] == '(') st.push(i);
        else {
            st.pop();
            if (st.empty()) st.push(i);  // new base for next valid run
            else best = max(best, i - st.top());
        }
    }
    return best;
}
```

---

## Recognition Signals

- "Valid parentheses / balanced brackets / minimum removals to balance."
- "Evaluate expression" (infix, postfix/RPN, with precedence or parentheses).
- "Decode string with k[...] repetition" / nested structure expansion.
- "Longest valid parentheses substring."
- Anything with **nesting, matching pairs, or operator precedence**.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Valid Parentheses (LC #20) | Easy | Matching |
| Evaluate Reverse Polish Notation (LC #150) | Medium | Postfix eval |
| Min Add to Make Parentheses Valid (LC #921) | Medium | Counting |
| Basic Calculator II (LC #227) | Medium | Precedence |
| Decode String (LC #394) | Medium | Nested expansion |
| Basic Calculator (LC #224) | Hard | Parentheses + sign |
| Longest Valid Parentheses (LC #32) | Hard | Index stack |
| Basic Calculator III (LC #772) | Hard | Full precedence + parens |

---

## Related Files
- Patterns: [Monotonic Stack](11_Monotonic_Stack.md), [Backtracking Subsets/Perms](33_Backtracking_Subsets_Perms.md)
- Concepts: [Stacks & Queues](../Concepts/Stacks_and_Queues.md)
- Problems: [Stack](../Problems/Stack/README.md)

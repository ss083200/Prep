# Min Stack — LC #155

**Pattern:** Stack Design  
**Difficulty:** Medium  
**Companies:** Amazon, Microsoft, Google, Bloomberg  
**Link:** [LeetCode #155](https://leetcode.com/problems/min-stack/)

---

## Problem Statement

Design a stack that supports push, pop, top, and retrieving the minimum element in constant time.

Implement the `MinStack` class:
- `MinStack()` initializes the stack object.
- `void push(int val)` pushes the element val onto the stack.
- `void pop()` removes the element on the top of the stack.
- `int top()` gets the top element of the stack.
- `int getMin()` retrieves the minimum element in the stack.

You must implement a solution with **O(1) time** for each function.

### Examples

```
Input:
["MinStack","push","push","push","getMin","pop","top","getMin"]
[[],[-2],[0],[-3],[],[],[],[]]

Output: [null,null,null,null,-3,null,0,-2]
```

### Constraints
- `-2^31 <= val <= 2^31 - 1`
- Methods `pop`, `top` and `getMin` operations will always be called on non-empty stacks.
- At most `3 * 10^4` calls will be made to `push`, `pop`, `top`, and `getMin`.

---

## Intuition

> **🔑 Hook: "Store the minimum AT each level of the stack — when you pop, the minimum below is already stored."**

The challenge: When we pop the current minimum, how do we know what the next minimum is?

**Key insight:** At each point in the stack's history, we store what the minimum was at that level. This way, removing the top always reveals the correct minimum for the remaining elements.

```
╔═══════════════════════════════════════════════════════════════╗
║  TWO APPROACHES — SAME IDEA                                   ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  Approach 1: Two stacks                                      ║
║  ┌─────────┐  ┌─────────┐                                   ║
║  │ Main    │  │ Min     │  ← tracks min at each level       ║
║  │  -3 ←──┼──┼── -3    │                                    ║
║  │   0 ←──┼──┼── -2    │                                    ║
║  │  -2 ←──┼──┼── -2    │                                    ║
║  └─────────┘  └─────────┘                                   ║
║                                                               ║
║  getMin() = minStack.top() = -3                              ║
║  After pop(): removes -3 from both                           ║
║  getMin() = minStack.top() = -2 ✓                            ║
║                                                               ║
║  ─────────────────────────────────────────────────────────── ║
║                                                               ║
║  Approach 2: Single stack with pairs                         ║
║  ┌───────────────┐                                           ║
║  │ (-3, min=-3)  │ ← top                                    ║
║  │ ( 0, min=-2)  │                                           ║
║  │ (-2, min=-2)  │                                           ║
║  └───────────────┘                                           ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

---

## Approach 1: Two Stacks

```cpp
class MinStack {
    stack<int> st;       // Main stack
    stack<int> minSt;    // Tracks minimum at each level
    
public:
    MinStack() {}
    
    void push(int val) {
        st.push(val);
        // Push current minimum (min of val and previous min)
        int curMin = minSt.empty() ? val : min(val, minSt.top());
        minSt.push(curMin);
    }
    
    void pop() {
        st.pop();
        minSt.pop();     // Remove the min for this level
    }
    
    int top() {
        return st.top();
    }
    
    int getMin() {
        return minSt.top();  // O(1) — always have the answer
    }
};
```

## Approach 2: Single Stack with Pairs

```cpp
class MinStack {
    stack<pair<int, int>> st;  // {value, current_minimum}
    
public:
    MinStack() {}
    
    void push(int val) {
        int curMin = st.empty() ? val : min(val, st.top().second);
        st.push({val, curMin});
    }
    
    void pop() {
        st.pop();
    }
    
    int top() {
        return st.top().first;
    }
    
    int getMin() {
        return st.top().second;
    }
};
```

---

## Dry Run — Visual

```
Operations: push(-2), push(0), push(-3), getMin, pop, top, getMin

┌───────────────────────────────────────────────────────────┐
│ push(-2):                                                  │
│   Stack: [(-2, min=-2)]                                    │
│                                                             │
│ push(0):                                                   │
│   min(0, -2) = -2                                          │
│   Stack: [(-2, min=-2), (0, min=-2)]                       │
│                                                             │
│ push(-3):                                                  │
│   min(-3, -2) = -3                                         │
│   Stack: [(-2, min=-2), (0, min=-2), (-3, min=-3)]         │
│                                                             │
│ getMin():                                                  │
│   Return top().second = -3 ✓                               │
│                                                             │
│ pop():                                                     │
│   Remove (-3, min=-3)                                      │
│   Stack: [(-2, min=-2), (0, min=-2)]                       │
│                                                             │
│ top():                                                     │
│   Return top().first = 0 ✓                                 │
│                                                             │
│ getMin():                                                  │
│   Return top().second = -2 ✓                               │
└───────────────────────────────────────────────────────────┘
```

---

## Complexity

| Approach | Time (each op) | Space | Notes |
|----------|---------------|-------|-------|
| Two Stacks | O(1) | O(N) | Extra stack for minimums |
| Single Stack (pairs) | O(1) | O(N) | Pair stores val + min |

---

## Similar Problems
- [Max Stack (LC #716)](https://leetcode.com/problems/max-stack/)
- [Implement Queue using Stacks (LC #232)](https://leetcode.com/problems/implement-queue-using-stacks/)

## Related Patterns
- [Stack](../../Patterns/11_Monotonic_Stack.md)

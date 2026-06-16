# Implement Queue using Stacks — LC #232

**Pattern:** Stack → Queue Simulation  
**Difficulty:** Easy  
**Companies:** Amazon, Microsoft  
**Link:** [LeetCode #232](https://leetcode.com/problems/implement-queue-using-stacks/)

---

## 🔑 Hook
> "Two stacks: push stack (input) and pop stack (output). Lazy transfer: only move input→output when output is empty."

---

## Approach 1 — Transfer on Every Pop — O(N) push or pop

Push: O(1). Pop: move all from s1→s2, pop, move back. Wasteful.

---

## Approach 2 — Lazy Transfer (Amortized O(1)) ⭐

```cpp
class MyQueue {
    stack<int> input, output;
    
    void transfer() {
        if (output.empty()) {
            while (!input.empty()) {
                output.push(input.top());
                input.pop();
            }
        }
    }
    
public:
    void push(int x) { input.push(x); }
    
    int pop() {
        transfer();
        int val = output.top();
        output.pop();
        return val;
    }
    
    int peek() {
        transfer();
        return output.top();
    }
    
    bool empty() { return input.empty() && output.empty(); }
};
```

| Operation | Amortized | Worst |
|-----------|-----------|-------|
| push | O(1) | O(1) |
| pop | O(1) | O(N) |
| peek | O(1) | O(N) |

Each element transferred at most once → amortized O(1).

## Related Patterns
- [Stack and Queue](../../Patterns/07_Stack_Monotonic.md)

# Daily Temperatures — LC #739

**Pattern:** Monotonic Stack  
**Difficulty:** Medium  
**Companies:** Amazon, Google, Meta, Microsoft  
**Link:** [LeetCode #739](https://leetcode.com/problems/daily-temperatures/)

---

## Problem Statement

Given an array of integers `temperatures` represents the daily temperatures, return an array `answer` such that `answer[i]` is the number of days you have to wait after the `i`th day to get a warmer temperature. If there is no future day for which this is possible, keep `answer[i] == 0`.

### Examples

**Example 1:**
```
Input:  temperatures = [73, 74, 75, 71, 69, 72, 76, 73]
Output:               [1,   1,  4,  2,  1,  1,  0,  0]
```

**Example 2:**
```
Input:  temperatures = [30, 40, 50, 60]
Output:               [1, 1, 1, 0]
```

**Example 3:**
```
Input:  temperatures = [30, 60, 90]
Output:               [1, 1, 0]
```

### Constraints
- `1 <= temperatures.length <= 10^5`
- `30 <= temperatures[i] <= 100`

---

## Intuition

> **🔑 Hook: "Monotonic decreasing stack — when you find something bigger, pop everyone it 'answers' for"**

This is the classic **Next Greater Element** pattern. For each day, we want to find the next day with a higher temperature.

**Brute force:** For each day, scan forward until you find a warmer day → O(N²).

**Monotonic stack insight:** Maintain a stack of indices whose answers we haven't found yet. The stack stores days in **decreasing temperature order** (top = most recent unresolved day).

When we encounter a warmer day `i`:
- Pop all days from the stack that are colder → we've found their answer!
- `answer[popped] = i - popped` (the distance)

```
╔═══════════════════════════════════════════════════════════════════╗
║  MONOTONIC DECREASING STACK FOR NEXT GREATER ELEMENT              ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  temps: [73, 74, 75, 71, 69, 72, 76, 73]                        ║
║  index:   0   1   2   3   4   5   6   7                          ║
║                                                                   ║
║  Stack stores INDICES (not values) in decreasing-temp order:     ║
║                                                                   ║
║  i=0: push 0         stack: [0]        (73)                      ║
║  i=1: 74>73 → pop 0, ans[0]=1-0=1                               ║
║       push 1         stack: [1]        (74)                      ║
║  i=2: 75>74 → pop 1, ans[1]=2-1=1                               ║
║       push 2         stack: [2]        (75)                      ║
║  i=3: 71<75 → push 3  stack: [2,3]    (75,71)                   ║
║  i=4: 69<71 → push 4  stack: [2,3,4]  (75,71,69) ← decreasing! ║
║  i=5: 72>69 → pop 4, ans[4]=5-4=1                               ║
║       72>71 → pop 3, ans[3]=5-3=2                                ║
║       72<75 → push 5  stack: [2,5]    (75,72)                   ║
║  i=6: 76>72 → pop 5, ans[5]=6-5=1                               ║
║       76>75 → pop 2, ans[2]=6-2=4                                ║
║       push 6         stack: [6]        (76)                      ║
║  i=7: 73<76 → push 7  stack: [6,7]    (76,73)                   ║
║                                                                   ║
║  Remaining in stack (6,7) → ans = 0 (no warmer day ahead)       ║
║                                                                   ║
║  Result: [1, 1, 4, 2, 1, 1, 0, 0] ✓                            ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝
```

### Why O(N)?
Each index is pushed once and popped at most once → total operations = 2N = O(N).

---

## Optimal — Monotonic Stack — O(N) time, O(N) space

```cpp
vector<int> dailyTemperatures(vector<int>& temps) {
    int n = temps.size();
    vector<int> ans(n, 0);          // Default: 0 (no warmer day)
    stack<int> st;                  // Stack of indices (decreasing temp order)
    
    for (int i = 0; i < n; i++) {
        // Pop all indices whose temperature is less than current
        while (!st.empty() && temps[i] > temps[st.top()]) {
            int prev = st.top(); st.pop();
            ans[prev] = i - prev;   // Distance from prev to current warmer day
        }
        st.push(i);                 // Push current index (not yet resolved)
    }
    
    // Remaining indices in stack → no warmer day exists → ans stays 0
    return ans;
}
```

---

## Dry Run — Visual

```
Input: [73, 74, 75, 71, 69, 72, 76, 73]

┌────────────────────────────────────────────────────────────────┐
│ i=0, temp=73:  stack empty → push 0                            │
│   stack: [0(73)]                                                │
│                                                                  │
│ i=1, temp=74:  74 > 73 → pop 0, ans[0] = 1-0 = 1              │
│   push 1. stack: [1(74)]                                        │
│                                                                  │
│ i=2, temp=75:  75 > 74 → pop 1, ans[1] = 2-1 = 1              │
│   push 2. stack: [2(75)]                                        │
│                                                                  │
│ i=3, temp=71:  71 < 75 → push 3                                │
│   stack: [2(75), 3(71)]                                         │
│                                                                  │
│ i=4, temp=69:  69 < 71 → push 4                                │
│   stack: [2(75), 3(71), 4(69)]                                  │
│                                                                  │
│ i=5, temp=72:  72 > 69 → pop 4, ans[4] = 5-4 = 1              │
│                72 > 71 → pop 3, ans[3] = 5-3 = 2              │
│                72 < 75 → stop. push 5                           │
│   stack: [2(75), 5(72)]                                         │
│                                                                  │
│ i=6, temp=76:  76 > 72 → pop 5, ans[5] = 6-5 = 1              │
│                76 > 75 → pop 2, ans[2] = 6-2 = 4              │
│   push 6. stack: [6(76)]                                        │
│                                                                  │
│ i=7, temp=73:  73 < 76 → push 7                                │
│   stack: [6(76), 7(73)]                                         │
│                                                                  │
│ Done. Remaining {6,7} → ans[6]=0, ans[7]=0                     │
│                                                                  │
│ Result: [1, 1, 4, 2, 1, 1, 0, 0] ✓                            │
└────────────────────────────────────────────────────────────────┘
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute Force | O(N²) | O(1) | Scan forward for each element |
| Monotonic Stack | O(N) | O(N) | Each element pushed/popped once |

---

## Similar Problems
- [Next Greater Element I (LC #496)](https://leetcode.com/problems/next-greater-element-i/)
- [Next Greater Element II (LC #503)](https://leetcode.com/problems/next-greater-element-ii/) — circular array
- [Online Stock Span (LC #901)](https://leetcode.com/problems/online-stock-span/)
- [Largest Rectangle in Histogram (LC #84)](https://leetcode.com/problems/largest-rectangle-in-histogram/)

## Related Patterns
- [Monotonic Stack](../../Patterns/11_Monotonic_Stack.md)

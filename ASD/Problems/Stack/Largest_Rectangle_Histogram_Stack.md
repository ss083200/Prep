# Largest Rectangle in Histogram — LC #84

**Pattern:** Monotonic Stack  
**Difficulty:** Hard  
**Companies:** Google, Amazon, Adobe, Microsoft  
**Link:** [LeetCode #84](https://leetcode.com/problems/largest-rectangle-in-histogram/)

---

## Problem Statement

Given an array of integers `heights` representing the histogram's bar height where the width of each bar is `1`, return the area of the largest rectangle in the histogram.

### Examples

**Example 1:**
```
Input:  heights = [2, 1, 5, 6, 2, 3]
Output: 10
Explanation: The largest rectangle has area = 10 (using bars at index 2 and 3, height 5, width 2).
```

```
     ┌─┐
   ┌─┤ │
   │ │ │   ┌─┐
┌─┐│ │ │┌─┐│ │
│ ││ │ ││ ││ │
│2│1│5│6│2│3│
└─┴─┴─┴─┴─┴─┘

Largest rectangle (height=5, width=2):
     ┌─┐
   ┌─┤ │
   │█│█│   ┌─┐
┌─┐│█│█│┌─┐│ │
│ ││█│█││ ││ │
│2│1│5│6│2│3│
Area = 5 × 2 = 10
```

**Example 2:**
```
Input:  heights = [2, 4]
Output: 4
```

### Constraints
- `1 <= heights.length <= 10^5`
- `0 <= heights[i] <= 10^4`

---

## Intuition

> **🔑 Hook: "For each bar, find how far LEFT and RIGHT it can extend without hitting a shorter bar. Monotonic stack finds these boundaries in O(N)."**

For a bar of height `h` at index `i`, the maximum rectangle using this height extends from the **first shorter bar on the left** to the **first shorter bar on the right**. The width = `right_boundary - left_boundary - 1`.

**Brute force:** For each bar, scan left and right to find boundaries → O(N²).

**Monotonic stack insight:** Maintain a stack in **increasing height order**. When we encounter a shorter bar, it acts as the right boundary for the taller bars on the stack.

```
╔═══════════════════════════════════════════════════════════════════╗
║  THE KEY INSIGHT                                                  ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  For each bar, the largest rectangle it participates in           ║
║  (as the SHORTEST bar) extends until it hits a shorter bar       ║
║  on either side.                                                  ║
║                                                                   ║
║  heights: [2, 1, 5, 6, 2, 3]                                    ║
║                                                                   ║
║  For bar h=5 at index 2:                                         ║
║    Left boundary: index 1 (height 1 < 5)                        ║
║    Right boundary: index 4 (height 2 < 5)                       ║
║    Width = 4 - 1 - 1 = 2                                        ║
║    Area = 5 × 2 = 10                                            ║
║                                                                   ║
║  For bar h=6 at index 3:                                         ║
║    Left boundary: index 2 (height 5 < 6)                        ║
║    Right boundary: index 4 (height 2 < 6)                       ║
║    Width = 4 - 2 - 1 = 1                                        ║
║    Area = 6 × 1 = 6                                             ║
║                                                                   ║
║  For bar h=1 at index 1:                                         ║
║    Left boundary: -1 (nothing shorter)                           ║
║    Right boundary: 6 (end of array)                              ║
║    Width = 6 - (-1) - 1 = 6                                     ║
║    Area = 1 × 6 = 6                                             ║
║                                                                   ║
║  Maximum = 10 ✓                                                  ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝
```

### How the Monotonic Stack Works Here

Stack maintains indices in **increasing height order**. When we see a shorter bar:
1. **Pop** the taller bar — it just found its right boundary (current index)
2. The new stack top is its left boundary
3. Calculate area for the popped bar
4. Keep popping until current bar can be pushed (maintains increasing order)

```
STACK INVARIANT: heights[stack[0]] < heights[stack[1]] < ... < heights[stack.top()]

When heights[i] < heights[stack.top()]:
  Pop → this bar's right boundary = i
                   left boundary = new stack.top() (or -1 if empty)
```

---

## Optimal — Monotonic Stack — O(N) time, O(N) space

```cpp
int largestRectangleArea(vector<int>& heights) {
    int n = heights.size();
    stack<int> st;       // Stack of indices in increasing height order
    int maxArea = 0;
    
    for (int i = 0; i <= n; i++) {
        // Use height 0 at index n to flush all remaining bars from stack
        int currHeight = (i == n) ? 0 : heights[i];
        
        while (!st.empty() && currHeight < heights[st.top()]) {
            int h = heights[st.top()];  // Height of the popped bar
            st.pop();
            
            // Width: from left boundary to right boundary
            // Left boundary = new stack top (or -1 if empty)
            // Right boundary = i (current index that triggered the pop)
            int width = st.empty() ? i : (i - st.top() - 1);
            
            maxArea = max(maxArea, h * width);
        }
        
        st.push(i);
    }
    
    return maxArea;
}
```

---

## Dry Run — Visual

```
heights = [2, 1, 5, 6, 2, 3], plus sentinel 0 at end

┌────────────────────────────────────────────────────────────────┐
│ i=0, h=2:  stack empty → push 0                               │
│   stack: [0]                                                    │
│                                                                  │
│ i=1, h=1:  1 < 2 → pop 0                                      │
│   Popped bar: h=2, left=-1(empty), right=1                     │
│   width = 1, area = 2×1 = 2. maxArea=2                        │
│   push 1. stack: [1]                                            │
│                                                                  │
│ i=2, h=5:  5 > 1 → push 2                                     │
│   stack: [1, 2]                                                 │
│                                                                  │
│ i=3, h=6:  6 > 5 → push 3                                     │
│   stack: [1, 2, 3]                                              │
│                                                                  │
│ i=4, h=2:  2 < 6 → pop 3                                      │
│   Popped: h=6, left=st.top()=2, right=4                        │
│   width = 4-2-1 = 1, area = 6×1 = 6. maxArea=6               │
│                                                                  │
│   2 < 5 → pop 2                                                │
│   Popped: h=5, left=st.top()=1, right=4                        │
│   width = 4-1-1 = 2, area = 5×2 = 10. maxArea=10             │
│                                                                  │
│   2 >= 1 → stop. push 4. stack: [1, 4]                        │
│                                                                  │
│ i=5, h=3:  3 > 2 → push 5                                     │
│   stack: [1, 4, 5]                                              │
│                                                                  │
│ i=6, h=0 (sentinel):  flush all                                │
│   pop 5: h=3, left=4, right=6, width=6-4-1=1, area=3          │
│   pop 4: h=2, left=1, right=6, width=6-1-1=4, area=8          │
│   pop 1: h=1, left=-1(empty), right=6, width=6, area=6        │
│                                                                  │
│ maxArea = 10 ✓                                                  │
└────────────────────────────────────────────────────────────────┘
```

---

## Why the Sentinel (height 0 at index n)?

Without it, bars remaining in the stack after the loop would need a separate cleanup phase. The sentinel (height 0) is shorter than everything, so it forces all remaining bars to pop — elegantly handling the right boundary = "end of array" case.

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute Force | O(N²) | O(1) | For each bar, scan left/right |
| Monotonic Stack | O(N) | O(N) | Each bar pushed/popped once |

---

## Similar Problems
- [Maximal Rectangle (LC #85)](https://leetcode.com/problems/maximal-rectangle/) — apply this per row
- [Trapping Rain Water (LC #42)](https://leetcode.com/problems/trapping-rain-water/)
- [Container With Most Water (LC #11)](https://leetcode.com/problems/container-with-most-water/)

## Related Patterns
- [Monotonic Stack](../../Patterns/11_Monotonic_Stack.md)

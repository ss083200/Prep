# 11 — Monotonic Stack

> **Recognize me when:** for each element you need the **next/previous greater or smaller** element, or you're computing spans/areas where a "while the stack top is dominated, pop" rule applies. Brute force is O(n²) (scan ahead for each element); a monotonic stack does it in **O(n)** — each element is pushed and popped at most once.

---

## The Idea

Keep a stack whose values are **monotonic** (strictly increasing or decreasing from bottom to top). Before pushing a new element, **pop everything it dominates** — those popped elements have just found their "next greater/smaller" answer.

```mermaid
flowchart LR
    note["Decreasing stack: when a bigger element arrives,<br/>pop all smaller tops → each popped element's<br/>NEXT GREATER is the incoming element."]
```

```mermaid
flowchart TD
    New["incoming x"] --> While{"stack not empty AND<br/>x 'beats' stack top?"}
    While -->|yes| Pop["pop top; record x as its answer"]
    Pop --> While
    While -->|no| Push["push x (or its index)"]
```

---

## Template — Next Greater Element

```cpp
// For each element, find the next strictly greater element to its right (-1 if none).
vector<int> nextGreater(vector<int>& a) {
    int n = a.size();
    vector<int> res(n, -1);
    stack<int> st;                       // stores indices, values decreasing
    for (int i = 0; i < n; i++) {
        while (!st.empty() && a[i] > a[st.top()]) {
            res[st.top()] = a[i];        // a[i] is next greater for st.top()
            st.pop();
        }
        st.push(i);
    }
    return res;
}
```

> **Index vs value:** push **indices** so you can also compute distances/spans (e.g. "how many days until a warmer temperature"). The stack stays decreasing in *value*.

### Direction & comparison cheat-sheet

| Want | Iterate | Pop while top is |
|---|---|---|
| Next greater (right) | left → right | ≤ incoming |
| Next smaller (right) | left → right | ≥ incoming |
| Previous greater (left) | left → right | ≤ incoming (answer = new top) |
| Previous smaller (left) | left → right | ≥ incoming |

---

## Worked Example — Largest Rectangle in Histogram (LC #84)

For each bar, the rectangle extends left/right until a **shorter** bar. A monotonic-increasing stack finds these boundaries in one pass.

```cpp
int largestRectangleArea(vector<int>& heights) {
    heights.push_back(0);  // sentinel bar of height 0 forces all remaining bars to be processed
    stack<int> indexStack;  // stores indices; heights at these indices are in increasing order
    int maxArea = 0;

    for (int i = 0; i < (int)heights.size(); i++) {
        // Pop bars that are TALLER than the current bar
        // Each popped bar can now calculate its maximum rectangle
        while (!indexStack.empty() && heights[i] < heights[indexStack.top()]) {
            int poppedHeight = heights[indexStack.top()];
            indexStack.pop();

            // Width extends from the bar after the new stack top, to just before i
            int width = indexStack.empty() ? i : i - indexStack.top() - 1;

            maxArea = max(maxArea, poppedHeight * width);
        }
        indexStack.push(i);
    }

    return maxArea;
}
```

```mermaid
flowchart LR
    note["When a shorter bar appears, the popped bar's rectangle is bounded:<br/>right = current index, left = new stack top + 1.<br/>Sentinel 0 at the end flushes all remaining bars."]
```

> **Sentinel trick:** appending a 0 (or using `i == n` as a virtual smaller element) guarantees every bar gets popped and measured — avoids a separate cleanup loop.

---

## Recognition Signals

- "Next/previous greater/smaller element."
- "Daily temperatures" / "stock span" / "how many days until..."
- "Largest rectangle in histogram" / "maximal rectangle" (per-row histogram).
- "Sum of subarray minimums/maximums" (contribution counting).
- "Remove K digits to make smallest number" / "remove duplicate letters" (greedy monotonic).
- "Trapping rain water" (alternative to two-pointer).

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Next Greater Element I (LC #496) | Easy | NGE + map |
| Daily Temperatures (LC #739) | Medium | NGE distance |
| Next Greater Element II (LC #503) | Medium | Circular NGE |
| Online Stock Span (LC #901) | Medium | Previous greater |
| Remove K Digits (LC #402) | Medium | Greedy monotonic |
| Sum of Subarray Minimums (LC #907) | Medium | Contribution counting |
| Largest Rectangle in Histogram (LC #84) | Hard | Increasing stack |
| Maximal Rectangle (LC #85) | Hard | Histogram per row |

---

## Related Files
- Patterns: [Monotonic Queue / Deque](12_Monotonic_Queue_Deque.md), [Expression Parsing Stack](13_Expression_Parsing_Stack.md)
- Concepts: [Stacks & Queues](../Concepts/Stacks_and_Queues.md)
- Problems: [Stack](../Problems/Stack/README.md)

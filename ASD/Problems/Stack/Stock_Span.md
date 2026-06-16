# Stock Span — LC #901

**Pattern:** Monotonic Stack  
**Difficulty:** Medium  
**Companies:** Amazon, De Shaw, Goldman Sachs  
**Link:** [LeetCode #901](https://leetcode.com/problems/online-stock-span/)

---

## Problem Statement

Design an algorithm that collects daily price quotes for some stock and returns the span of that stock's price for the current day.

The **span** of the stock's price in one day is the maximum number of consecutive days (starting from that day and going backward) for which the stock price was less than or equal to that day's price.

### Examples

```
Input:  ["StockSpanner", "next", "next", "next", "next", "next", "next", "next"]
        [[], [100], [80], [60], [70], [60], [75], [85]]
Output: [null, 1, 1, 1, 2, 1, 4, 6]

Explanation:
  next(100): span=1 (only today)
  next(80):  span=1 (80 < 100, stop)
  next(60):  span=1 (60 < 80, stop)
  next(70):  span=2 (70 >= 60, but 70 < 80, stop) → [60, 70]
  next(60):  span=1 (60 < 70, stop)
  next(75):  span=4 (75 >= 60, 75 >= 70, 75 >= 60, 75 < 80) → [60, 70, 60, 75]
  next(85):  span=6 (85 >= 75, 85 >= 60, 85 >= 70, 85 >= 60, 85 >= 80, 85 < 100)
```

### Constraints
- `1 <= price <= 10^5`
- At most `10^4` calls will be made to `next`.

---

## Intuition

> **🔑 Hook: "Previous Greater Element — span = distance to the last day with a HIGHER price. Monotonic decreasing stack!"**

This is the **Previous Greater Element (PGE)** problem in disguise. The span of day `i` = number of consecutive days before `i` (inclusive) where price ≤ price[i] = `i - index_of_previous_greater_element`.

```
╔═══════════════════════════════════════════════════════════════════╗
║  VISUALIZING SPAN AS PREVIOUS GREATER ELEMENT                     ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  Prices:  100  80  60  70  60  75  85                            ║
║  Index:     0   1   2   3   4   5   6                            ║
║                                                                   ║
║  PGE for each:                                                   ║
║    i=0: no PGE (100) → span = 0 - (-1) = 1                     ║
║    i=1: PGE at 0 (100 > 80) → span = 1 - 0 = 1                ║
║    i=2: PGE at 1 (80 > 60)  → span = 2 - 1 = 1                ║
║    i=3: PGE at 1 (80 > 70)  → span = 3 - 1 = 2                ║
║    i=4: PGE at 3 (70 > 60)  → span = 4 - 3 = 1                ║
║    i=5: PGE at 1 (80 > 75)  → span = 5 - 1 = 4                ║
║    i=6: PGE at 0 (100 > 85) → span = 6 - 0 = 6                ║
║                                                                   ║
║  Spans: [1, 1, 1, 2, 1, 4, 6] ✓                                ║
║                                                                   ║
║  ─────────────────────────────────────────────────────────────── ║
║                                                                   ║
║  Stack maintains DECREASING prices (with their indices).         ║
║  On each new price, pop everything ≤ current.                   ║
║  Stack top after popping = PGE index.                            ║
║  span = currentIndex - PGEIndex                                  ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Optimal — Monotonic Stack — O(1) amortized per call

```cpp
class StockSpanner {
    stack<pair<int, int>> st;  // {price, index}
    int idx = 0;                // Running day counter
    
public:
    StockSpanner() {}
    
    int next(int price) {
        // Pop all days with price <= current (they're "absorbed" into the span)
        while (!st.empty() && st.top().first <= price) {
            st.pop();
        }
        
        // Span = distance from previous greater element (or from the start)
        int span = st.empty() ? (idx + 1) : (idx - st.top().second);
        
        st.push({price, idx});
        idx++;
        
        return span;
    }
};
```

---

## Dry Run — Visual

```
Calls: next(100), next(80), next(60), next(70), next(60), next(75), next(85)

┌────────────────────────────────────────────────────────────────────┐
│ next(100), idx=0:                                                   │
│   stack empty → span = 0+1 = 1                                     │
│   push (100, 0). stack: [(100,0)]                                   │
│   Return 1                                                          │
│                                                                      │
│ next(80), idx=1:                                                    │
│   80 < 100 → don't pop. span = 1 - 0 = 1                          │
│   push (80, 1). stack: [(100,0), (80,1)]                            │
│   Return 1                                                          │
│                                                                      │
│ next(60), idx=2:                                                    │
│   60 < 80 → don't pop. span = 2 - 1 = 1                           │
│   push (60, 2). stack: [(100,0), (80,1), (60,2)]                    │
│   Return 1                                                          │
│                                                                      │
│ next(70), idx=3:                                                    │
│   70 >= 60 → pop (60,2). 70 < 80 → stop.                          │
│   span = 3 - 1 = 2                                                  │
│   push (70, 3). stack: [(100,0), (80,1), (70,3)]                    │
│   Return 2                                                          │
│                                                                      │
│ next(60), idx=4:                                                    │
│   60 < 70 → don't pop. span = 4 - 3 = 1                           │
│   push (60, 4). stack: [(100,0), (80,1), (70,3), (60,4)]           │
│   Return 1                                                          │
│                                                                      │
│ next(75), idx=5:                                                    │
│   75 >= 60 → pop (60,4). 75 >= 70 → pop (70,3). 75 < 80 → stop.  │
│   span = 5 - 1 = 4                                                  │
│   push (75, 5). stack: [(100,0), (80,1), (75,5)]                    │
│   Return 4                                                          │
│                                                                      │
│ next(85), idx=6:                                                    │
│   85 >= 75 → pop (75,5). 85 >= 80 → pop (80,1). 85 < 100 → stop. │
│   span = 6 - 0 = 6                                                  │
│   push (85, 6). stack: [(100,0), (85,6)]                            │
│   Return 6                                                          │
│                                                                      │
│ Results: [1, 1, 1, 2, 1, 4, 6] ✓                                   │
└────────────────────────────────────────────────────────────────────┘
```

---

## Complexity

| Metric | Value | Notes |
|--------|-------|-------|
| Time per call | O(1) amortized | Each element pushed/popped at most once across all calls |
| Space | O(N) | N = number of calls |

---

## Similar Problems
- [Daily Temperatures (LC #739)](https://leetcode.com/problems/daily-temperatures/)
- [Next Greater Element I (LC #496)](https://leetcode.com/problems/next-greater-element-i/)
- [Largest Rectangle in Histogram (LC #84)](https://leetcode.com/problems/largest-rectangle-in-histogram/)

## Related Patterns
- [Monotonic Stack](../../Patterns/11_Monotonic_Stack.md)

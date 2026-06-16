# Monotonic Stack & Queue — The Method

> **When to use:** "Next/Previous Greater/Smaller Element", "Largest Rectangle", "Sliding Window Maximum" — problems where you need to efficiently find relationships between elements based on relative order.

---

## The Core Insight

```
╔════════════════════════════════════════════════════════════════════════╗
║  MONOTONIC STACK: Maintains elements in strictly increasing or       ║
║  decreasing order. When a new element violates the order, we POP     ║
║  until the invariant is restored.                                     ║
║                                                                        ║
║  Each element is pushed ONCE and popped ONCE → O(n) total.           ║
║                                                                        ║
║  Key questions it answers:                                            ║
║    • What is the NEXT GREATER element to the right?                  ║
║    • What is the PREVIOUS SMALLER element to the left?               ║
║    • How far can I extend left/right while staying dominant?         ║
╚════════════════════════════════════════════════════════════════════════╝
```

```
Monotonic DECREASING stack (for Next Greater Element):

   Process:  [2, 1, 5, 6, 2, 3]
   
   Element 2: stack = [2]
   Element 1: stack = [2, 1]        (1 < 2, just push)
   Element 5: pop 1 → NGE(1) = 5   
              pop 2 → NGE(2) = 5   
              stack = [5]
   Element 6: pop 5 → NGE(5) = 6   
              stack = [6]
   Element 2: stack = [6, 2]        (2 < 6, just push)
   Element 3: pop 2 → NGE(2) = 3   
              stack = [6, 3]
   
   Remaining: NGE(6) = -1, NGE(3) = -1
```

---

## The Four Variants

| Stack Type | Maintains | Finds | Pop When |
|-----------|-----------|-------|----------|
| Decreasing | top is smallest | Next Greater | new > top |
| Increasing | top is largest | Next Smaller | new < top |
| Decreasing (left to right) | - | Previous Greater | new ≥ top |
| Increasing (left to right) | - | Previous Smaller | new ≤ top |

---

## Template: Next Greater Element

```cpp
vector<int> nextGreater(vector<int>& nums) {
    int n = nums.size();
    vector<int> result(n, -1);
    stack<int> st;  // stores INDICES
    
    for (int i = 0; i < n; i++) {
        // Pop all elements smaller than current → current is their NGE
        while (!st.empty() && nums[st.top()] < nums[i]) {
            result[st.top()] = nums[i];
            st.pop();
        }
        st.push(i);
    }
    
    return result;  // remaining elements have no NGE (default -1)
}
```

---

## Example 1: Daily Temperatures (LC 739) — Next Warmer Day

**Problem:** For each day, how many days until a warmer temperature?

```cpp
vector<int> dailyTemperatures(vector<int>& temperatures) {
    int n = temperatures.size();
    vector<int> result(n, 0);
    stack<int> st;  // indices of unresolved days (decreasing temps)
    
    for (int i = 0; i < n; i++) {
        // Current temp is warmer than stack top → resolve them
        while (!st.empty() && temperatures[i] > temperatures[st.top()]) {
            int prevDay = st.top(); st.pop();
            result[prevDay] = i - prevDay;  // days to wait
        }
        st.push(i);
    }
    
    return result;
}
```

**Link:** [Problem](../Problems/Stack/Daily_Temperatures.md) | [Pattern](../Patterns/11_Monotonic_Stack.md)

---

## Example 2: Largest Rectangle in Histogram (LC 84) — Classic Monotonic Stack

**Problem:** Find largest rectangular area in histogram.

**Key insight:** For each bar, find how far left and right it can extend (where it's the shortest bar).

```cpp
int largestRectangleArea(vector<int>& heights) {
    int n = heights.size();
    stack<int> st;
    int maxArea = 0;
    
    for (int i = 0; i <= n; i++) {
        int h = (i == n) ? 0 : heights[i];  // sentinel at end
        
        while (!st.empty() && h < heights[st.top()]) {
            int height = heights[st.top()]; st.pop();
            int width = st.empty() ? i : (i - st.top() - 1);
            maxArea = max(maxArea, height * width);
        }
        st.push(i);
    }
    
    return maxArea;
}
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  heights = [2, 1, 5, 6, 2, 3]                                        ║
║                                                                        ║
║  When we pop height=6 (at i=4, h=2):                                 ║
║    width = i - st.top() - 1 = 4 - 2 - 1 = 1                        ║
║    area = 6 × 1 = 6                                                  ║
║                                                                        ║
║  When we pop height=5 (still at i=4):                                ║
║    width = i - st.top() - 1 = 4 - 1 - 1 = 2                        ║
║    area = 5 × 2 = 10  ← answer!                                     ║
║                                                                        ║
║  The stack tells us: "the bar to my left in the stack is the         ║
║  nearest bar shorter than me on the left side."                       ║
║  Current i is the nearest shorter bar on the right.                  ║
║  Width = right boundary - left boundary - 1.                         ║
╚════════════════════════════════════════════════════════════════════════╝
```

**Link:** [Problem](../Problems/Stack/Largest_Rectangle_Histogram.md)

---

## Example 3: Maximal Rectangle (LC 85) — Histogram per Row

**Problem:** Find largest rectangle containing only 1's in a binary matrix.

**Builds on:** Largest Rectangle in Histogram. Treat each row as a histogram.

```cpp
int maximalRectangle(vector<vector<char>>& matrix) {
    if (matrix.empty()) return 0;
    int m = matrix.size(), n = matrix[0].size();
    vector<int> heights(n, 0);
    int maxArea = 0;
    
    for (int i = 0; i < m; i++) {
        // Build histogram heights for this row
        for (int j = 0; j < n; j++) {
            heights[j] = (matrix[i][j] == '1') ? heights[j] + 1 : 0;
        }
        
        // Apply Largest Rectangle in Histogram
        maxArea = max(maxArea, largestRectangleArea(heights));
    }
    
    return maxArea;
}
```

---

## Example 4: Trapping Rain Water (LC 42) — Monotonic Stack Approach

Alternative to Two Pointers — compute water trapped between bars using a stack.

```cpp
int trap(vector<int>& height) {
    stack<int> st;
    int water = 0;
    
    for (int i = 0; i < height.size(); i++) {
        // While current bar is taller than stack top
        while (!st.empty() && height[i] > height[st.top()]) {
            int bottom = st.top(); st.pop();
            if (st.empty()) break;
            
            int width = i - st.top() - 1;
            int h = min(height[i], height[st.top()]) - height[bottom];
            water += width * h;
        }
        st.push(i);
    }
    
    return water;
}
```

---

## Monotonic Queue — Sliding Window Maximum Pattern

> Monotonic **Deque** is used when we need both front-pop and back-pop.

### Example 5: Sliding Window Maximum (LC 239)

**Problem:** Find maximum in every window of size k.

```cpp
vector<int> maxSlidingWindow(vector<int>& nums, int k) {
    deque<int> dq;  // stores indices, decreasing order of values
    vector<int> result;
    
    for (int i = 0; i < nums.size(); i++) {
        // Remove elements outside window from front
        while (!dq.empty() && dq.front() <= i - k) {
            dq.pop_front();
        }
        
        // Remove smaller elements from back (they'll never be max)
        while (!dq.empty() && nums[dq.back()] <= nums[i]) {
            dq.pop_back();
        }
        
        dq.push_back(i);
        
        // Window is full, record answer
        if (i >= k - 1) {
            result.push_back(nums[dq.front()]);  // front is always the max
        }
    }
    
    return result;
}
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  nums = [1, 3, -1, -3, 5, 3, 6, 7], k = 3                          ║
║                                                                        ║
║  i=0: dq=[0]                                                         ║
║  i=1: dq=[1]       (remove 0 because nums[0]<nums[1])               ║
║  i=2: dq=[1,2]     result=[3]  (front=idx1, nums[1]=3)              ║
║  i=3: dq=[1,2,3]   → remove front 1 (out of window) → dq=[2,3]     ║
║        wait, nums[2]=-1, nums[3]=-3, keep both                       ║
║        result=[3,3] → actually front=1 is out of window [1,3]       ║
║  ...                                                                  ║
║                                                                        ║
║  INVARIANT: dq front is always the INDEX of the maximum in window.   ║
║  Smaller elements behind the max will NEVER be the answer while      ║
║  the max is in the window → remove them from the back.               ║
╚════════════════════════════════════════════════════════════════════════╝
```

**Link:** [Problem](../Problems/Sliding_Window/Sliding_Window_Maximum.md) | [Pattern](../Patterns/12_Monotonic_Queue_Deque.md)

---

## Example 6: Next Greater Element II (LC 503) — Circular Array

**Problem:** Same as NGE but array is circular.

**Trick:** Process array twice (2n iterations) to simulate circular behavior.

```cpp
vector<int> nextGreaterElements(vector<int>& nums) {
    int n = nums.size();
    vector<int> result(n, -1);
    stack<int> st;
    
    // Two passes to handle circular
    for (int i = 0; i < 2 * n; i++) {
        while (!st.empty() && nums[st.top()] < nums[i % n]) {
            result[st.top()] = nums[i % n];
            st.pop();
        }
        if (i < n) st.push(i);  // only push in first pass
    }
    
    return result;
}
```

---

## Stock Span Problem (LC 901) — Previous Greater

**Problem:** How many consecutive days before today had price ≤ today's price?

```cpp
class StockSpanner {
    stack<pair<int, int>> st;  // {price, span}
public:
    int next(int price) {
        int span = 1;
        
        // Pop all days with price ≤ current (they're "absorbed")
        while (!st.empty() && st.top().first <= price) {
            span += st.top().second;
            st.pop();
        }
        
        st.push({price, span});
        return span;
    }
};
```

---

## When to Use Monotonic Stack vs Queue

| Structure | Use Case | Operations |
|-----------|----------|------------|
| Monotonic **Stack** | Next/Prev Greater/Smaller | Push/pop from ONE end |
| Monotonic **Deque** | Sliding window min/max | Push back, pop front AND back |

---

## Problem List for Monotonic Stack/Queue

| Problem | Variant | Key Idea | Link |
|---------|---------|----------|------|
| Daily Temperatures | Next Greater | Days until warmer | [Problem](../Problems/Stack/Daily_Temperatures.md) |
| Largest Rectangle Histogram | Prev/Next Smaller | Extension width | [Problem](../Problems/Stack/Largest_Rectangle_Histogram.md) |
| Maximal Rectangle | Per-row histogram | Build histogram per row | [Problem](../Problems/Stack/Maximal_Rectangle.md) |
| Trapping Rain Water | Decreasing stack | Water between walls | [Problem](../Problems/Two_Pointers/Trapping_Rain_Water.md) |
| Sliding Window Maximum | Monotonic deque | Front = max of window | [Problem](../Problems/Sliding_Window/Sliding_Window_Maximum.md) |
| Next Greater Element I | Next Greater | Map result to query | [Problem](../Problems/Stack/Next_Greater_Element.md) |
| Next Greater Element II | Circular NGE | Process array twice | [Problem](../Problems/Stack/Next_Greater_Element_II.md) |
| Stock Span | Previous Greater | Absorb smaller days | [Problem](../Problems/Stack/Stock_Span.md) |
| Sum of Subarray Minimums | Prev/Next Smaller | Contribution of each element | [Problem](../Problems/Stack/Sum_Subarray_Minimums.md) |
| Remove K Digits | Monotonic increasing | Remove peaks | [Problem](../Problems/Stack/Remove_K_Digits.md) |

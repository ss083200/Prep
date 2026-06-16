# Trapping Rain Water — LC #42

**Pattern:** Two Pointers / Monotonic Stack  
**Difficulty:** Hard  
**Companies:** Google, Amazon, Microsoft  
**Link:** [LeetCode #42](https://leetcode.com/problems/trapping-rain-water/)

---

## Problem Statement

Given `n` non-negative integers representing an elevation map where the width of each bar is 1, compute how much water it can trap after raining.

### Examples

**Example 1:**
```
Input: height = [0,1,0,2,1,0,1,3,2,1,2,1]
Output: 6

Visualization:
       |
   |███|█|█|
   |█|█|█|█|█|
 _|_|_|_|_|_|_|_|_|_|_|_
 0 1 0 2 1 0 1 3 2 1 2 1

The █ characters represent trapped water (6 units total).
```

**Example 2:**
```
Input: height = [4,2,0,3,2,5]
Output: 9
```

### Constraints
- `n == height.length`
- `1 <= n <= 2 × 10⁴`
- `0 <= height[i] <= 10⁵`

---

## Intuition

Water trapped at any index `i` = `min(maxLeft[i], maxRight[i]) - height[i]`.

The water level at position `i` is determined by the shorter of the tallest bar to its left and the tallest bar to its right. The bar at `i` itself displaces that water.

Three approaches to compute this efficiently:
1. **Prefix max arrays** — precompute leftMax and rightMax.
2. **Monotonic stack** — process bars, compute water when popping shorter bars bounded by current and stack top.
3. **Two pointers** — the most space-efficient; process from both ends inward.

---

## Approach 1 — Prefix Max Arrays: O(N) time, O(N) space

**Idea:** Precompute `leftMax[i]` = max height in `[0..i]` and `rightMax[i]` = max height in `[i..n-1]`.

```cpp
int trap(vector<int>& h) {
    int n = h.size();
    vector<int> leftMax(n), rightMax(n);
    leftMax[0] = h[0];
    for (int i = 1; i < n; i++) leftMax[i] = max(leftMax[i - 1], h[i]);
    rightMax[n - 1] = h[n - 1];
    for (int i = n - 2; i >= 0; i--) rightMax[i] = max(rightMax[i + 1], h[i]);
    int water = 0;
    for (int i = 0; i < n; i++)
        water += min(leftMax[i], rightMax[i]) - h[i];
    return water;
}
```

**Explanation:** Each cell contributes `min(leftMax, rightMax) - height` water. If this value is 0 or negative, that cell is a "wall" not trapping anything.

---

## Approach 2 — Monotonic Stack: O(N) time, O(N) space

**Idea:** Maintain a decreasing stack of indices. When we find a bar taller than stack top, the top is "trapped" between the new bar and the element below it in the stack.

```cpp
int trap(vector<int>& h) {
    stack<int> stk;
    int water = 0;
    for (int i = 0; i < (int)h.size(); i++) {
        while (!stk.empty() && h[i] > h[stk.top()]) {
            int mid = stk.top(); stk.pop();
            if (stk.empty()) break;
            int width = i - stk.top() - 1;
            int bounded = min(h[i], h[stk.top()]) - h[mid];
            water += width * bounded;
        }
        stk.push(i);
    }
    return water;
}
```

**Explanation:** We compute water in horizontal "layers." When a bar is popped, it means we found a right boundary taller than it. The left boundary is the new stack top. Water = width × (min boundary - popped height).

---

## Optimal — Two Pointers: O(N) time, O(1) space

**Idea:** If `h[l] < h[r]`, then the water at `l` is bounded by `leftMax` (there's guaranteed something ≥ `h[r]` > `leftMax` on the right). So we can safely compute water at `l` and advance.

```cpp
int trap(vector<int>& h) {
    int l = 0, r = h.size() - 1;
    int leftMax = 0, rightMax = 0, water = 0;
    while (l < r) {
        if (h[l] < h[r]) {
            leftMax = max(leftMax, h[l]);
            water += leftMax - h[l];
            l++;
        } else {
            rightMax = max(rightMax, h[r]);
            water += rightMax - h[r];
            r--;
        }
    }
    return water;
}
```

### Dry Run
```
height = [0,1,0,2,1,0,1,3,2,1,2,1]
l=0, r=11, leftMax=0, rightMax=0

h[l]=0 < h[r]=1: leftMax=max(0,0)=0, water+=0-0=0, l=1
h[l]=1 >= h[r]=1: rightMax=max(0,1)=1, water+=1-1=0, r=10
h[l]=1 < h[r]=2: leftMax=max(0,1)=1, water+=1-1=0, l=2
h[l]=0 < h[r]=2: leftMax=1, water+=1-0=1, l=3
h[l]=2 >= h[r]=2: rightMax=max(1,2)=2, water+=2-2=0, r=9
h[l]=2 > h[r]=1: rightMax=2, water+=2-1=1, r=8
h[l]=2 >= h[r]=2: rightMax=2, water+=2-2=0, r=7
h[l]=2 < h[r]=3: leftMax=max(1,2)=2, water+=2-2=0, l=4
h[l]=1 < h[r]=3: leftMax=2, water+=2-1=1, l=5
h[l]=0 < h[r]=3: leftMax=2, water+=2-0=2, l=6
h[l]=1 < h[r]=3: leftMax=2, water+=2-1=1, l=7
l >= r → total water = 0+0+0+1+0+1+0+0+1+2+1 = 6 ✓
```

### Why two pointers work
When `h[l] < h[r]`, we know there exists a bar on the right (at index `r`) that's taller than `h[l]`. So `rightMax >= h[r] > h[l]`. The bottleneck at `l` is `leftMax`. We don't need to know the exact `rightMax` — it's guaranteed ≥ `leftMax`.

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Prefix arrays | O(N) | O(N) |
| Monotonic stack | O(N) | O(N) |
| Two pointers | O(N) | O(1) |

---

## Similar Problems
- Container With Most Water (LC #11)
- Largest Rectangle in Histogram (LC #84)
- Trapping Rain Water II (LC #407) — 3D, BFS + heap

---

## Related Patterns
- [Two Pointers](../../Patterns/01_Two_Pointers.md)
- [Monotonic Stack](../../Patterns/11_Monotonic_Stack.md)
- [Prefix Sum](../../Patterns/04_Prefix_Sum_Difference_Array.md)

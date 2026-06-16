# Trapping Rain Water — LC #42

**Pattern:** Two Pointers / Stack / DP  
**Difficulty:** Hard  
**Companies:** Google, Amazon, Meta, Microsoft, Goldman Sachs  
**Link:** [LeetCode #42](https://leetcode.com/problems/trapping-rain-water/)

---

## Problem Statement

Given elevation map (array of non-negative integers), compute how much water it can trap after raining.

### Examples

```
Input: height = [0,1,0,2,1,0,1,3,2,1,2,1]
Output: 6
```

---

## 🔑 Core Intuition

> "Water at position i = min(maxLeft, maxRight) - height[i]. Water level bounded by the shorter of the two walls."

```
╔═══════════════════════════════════════════╗
║      █                                     ║
║  █ W █ W W █ █ █   (W = water)           ║
║  █ W █ █ W █ █ █ █ W █                   ║
║  █ █ █ █ █ █ █ █ █ █ █ █                 ║
║  0 1 0 2 1 0 1 3 2 1 2 1                 ║
║                                           ║
║  water[i] = min(leftMax[i], rightMax[i])  ║
║             - height[i]                   ║
╚═══════════════════════════════════════════╝
```

---

## Approach 1 — DP (Precompute maxLeft/maxRight) — O(N) time, O(N) space

```cpp
int trap(vector<int>& height) {
    int n = height.size();
    if (n == 0) return 0;
    
    vector<int> leftMax(n), rightMax(n);
    leftMax[0] = height[0];
    for (int i = 1; i < n; i++) leftMax[i] = max(leftMax[i-1], height[i]);
    rightMax[n-1] = height[n-1];
    for (int i = n-2; i >= 0; i--) rightMax[i] = max(rightMax[i+1], height[i]);
    
    int water = 0;
    for (int i = 0; i < n; i++)
        water += min(leftMax[i], rightMax[i]) - height[i];
    
    return water;
}
```

---

## Approach 2 — Two Pointers — O(N) time, O(1) space ⭐ OPTIMAL

**Intuition:** Move from both sides. The shorter side determines water level. We only need to track maxLeft and maxRight as we go.

```cpp
int trap(vector<int>& height) {
    int left = 0, right = height.size() - 1;
    int leftMax = 0, rightMax = 0;
    int water = 0;
    
    while (left < right) {
        if (height[left] < height[right]) {
            // Left is the bottleneck
            leftMax = max(leftMax, height[left]);
            water += leftMax - height[left];
            left++;
        } else {
            // Right is the bottleneck
            rightMax = max(rightMax, height[right]);
            water += rightMax - height[right];
            right--;
        }
    }
    
    return water;
}
```

---

## Approach 3 — Monotonic Stack — O(N) time, O(N) space

```cpp
int trap(vector<int>& height) {
    stack<int> st;
    int water = 0;
    
    for (int i = 0; i < height.size(); i++) {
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

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| DP (prefix arrays) | O(N) | O(N) | Intuitive |
| Two Pointers | O(N) | O(1) | Optimal ⭐ |
| Monotonic Stack | O(N) | O(N) | Layer-by-layer |

---

## Similar Problems
- [Container With Most Water (LC #11)](https://leetcode.com/problems/container-with-most-water/)
- [Largest Rectangle in Histogram (LC #84)](https://leetcode.com/problems/largest-rectangle-in-histogram/)

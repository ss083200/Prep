# Container With Most Water — LC #11

**Pattern:** Two Pointers  
**Difficulty:** Medium  
**Companies:** Amazon, Google, Meta, Microsoft  
**Link:** [LeetCode #11](https://leetcode.com/problems/container-with-most-water/)

---

## Problem Statement

Given `n` vertical lines at positions `i` with heights `height[i]`, find two lines that together with x-axis form a container holding the most water.

### Examples

```
Input: height = [1,8,6,2,5,4,8,3,7]    Output: 49  (between index 1 and 8)
```

---

## 🔑 Core Intuition

> "Area = min(left, right) × width. Start with max width (both ends). Move the shorter pointer inward — only way to potentially increase area."

---

## Approach 1 — Brute Force — O(N²)

```cpp
int maxArea(vector<int>& height) {
    int maxWater = 0;
    for (int i = 0; i < height.size(); i++)
        for (int j = i + 1; j < height.size(); j++)
            maxWater = max(maxWater, min(height[i], height[j]) * (j - i));
    return maxWater;
}
```

## Approach 2 — Two Pointers — O(N) ⭐

```cpp
int maxArea(vector<int>& height) {
    int left = 0, right = height.size() - 1;
    int maxWater = 0;
    
    while (left < right) {
        int area = min(height[left], height[right]) * (right - left);
        maxWater = max(maxWater, area);
        
        // Move the shorter line inward
        if (height[left] < height[right]) left++;
        else right--;
    }
    
    return maxWater;
}
```

| Approach | Time | Space |
|----------|------|-------|
| Brute Force | O(N²) | O(1) |
| Two Pointers | O(N) | O(1) ⭐ |

**Why move shorter pointer?** Moving the taller one can only decrease area (shorter still limits height, width decreases). Moving shorter gives a chance of finding a taller line.

---

## Similar Problems
- [Trapping Rain Water (LC #42)](https://leetcode.com/problems/trapping-rain-water/)

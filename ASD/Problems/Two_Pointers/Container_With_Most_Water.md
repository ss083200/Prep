# Container With Most Water — LC #11

**Pattern:** Two Pointers (Opposite)  
**Difficulty:** Medium  
**Companies:** Amazon, Google, Meta  
**Link:** [LeetCode #11](https://leetcode.com/problems/container-with-most-water/)

---

## Problem Statement

You are given an integer array `height` of length `n`. There are `n` vertical lines drawn such that the two endpoints of the `i`th line are `(i, 0)` and `(i, height[i])`.

Find two lines that together with the x-axis form a container, such that the container contains the most water.

Return the maximum amount of water a container can store.

**Note:** You may not slant the container.

### Examples

**Example 1:**
```
Input: height = [1,8,6,2,5,4,8,3,7]
Output: 49
Explanation: The lines at index 1 (height=8) and index 8 (height=7) form a container.
Area = min(8, 7) × (8 - 1) = 7 × 7 = 49
```

```
    |         |
    |~~~~~~~~~|~~~~~|
    |  |      |     |
    |  |  |   |     |
    |  |  | | |     |
    |  |  | | | |   |
    |  |  | | | |   | |
 |  |  |  | | | | | |
 ___________________________
 0  1  2  3  4  5  6  7  8
```

**Example 2:**
```
Input: height = [1, 1]
Output: 1
```

### Constraints
- `n == height.length`
- `2 <= n <= 10⁵`
- `0 <= height[i] <= 10⁴`

---

## Intuition

The area of a container is `min(height[l], height[r]) × (r - l)`. We want to maximize this.

**Key Insight:** Start with the widest container (`l=0, r=n-1`). The only way to potentially increase area with a narrower container is to find taller lines. Since the shorter line limits the height, we should move the pointer at the shorter line inward — moving the taller one can never increase the height (it's already capped by the shorter one) and width decreases, so area must decrease.

**Why is this greedy approach correct?**
When we move the pointer at the shorter line, we might "miss" some containers. But every container we skip has a strictly smaller area than our current best, because:
- Width would be ≤ current width
- Height would still be capped by the shorter (same) line

---

## Brute Force — O(N²)

**Approach:** Check every pair of lines.

```cpp
int maxArea(vector<int>& h) {
    int best = 0;
    for (int i = 0; i < (int)h.size(); i++)
        for (int j = i + 1; j < (int)h.size(); j++)
            best = max(best, min(h[i], h[j]) * (j - i));
    return best;
}
```

---

## Optimal — O(N) time, O(1) space

```cpp
int maxArea(vector<int>& h) {
    int l = 0, r = h.size() - 1, best = 0;
    while (l < r) {
        int area = min(h[l], h[r]) * (r - l);
        best = max(best, area);
        if (h[l] < h[r]) l++;   // move the shorter line
        else              r--;
    }
    return best;
}
```

### Dry Run
```
height = [1, 8, 6, 2, 5, 4, 8, 3, 7]

l=0, r=8: area = min(1,7)×8 = 8.   best=8.   h[l]<h[r] → l++
l=1, r=8: area = min(8,7)×7 = 49.  best=49.  h[l]>h[r] → r--
l=1, r=7: area = min(8,3)×6 = 18.  best=49.  h[l]>h[r] → r--
l=1, r=6: area = min(8,8)×5 = 40.  best=49.  h[l]>=h[r] → r--
l=1, r=5: area = min(8,4)×4 = 16.  best=49.  h[l]>h[r] → r--
l=1, r=4: area = min(8,5)×3 = 15.  best=49.  h[l]>h[r] → r--
l=1, r=3: area = min(8,2)×2 = 4.   best=49.  h[l]>h[r] → r--
l=1, r=2: area = min(8,6)×1 = 6.   best=49.  h[l]>h[r] → r--
l >= r → return 49
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Brute Force | O(N²) | O(1) |
| Optimal | O(N) | O(1) |

---

## Similar Problems
- Trapping Rain Water (LC #42)
- Largest Rectangle in Histogram (LC #84)

---

## Related Patterns
- [Two Pointers](../../Patterns/01_Two_Pointers.md)

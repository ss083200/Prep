# Flood Fill — LC #733

**Pattern:** BFS / DFS  
**Difficulty:** Easy  
**Companies:** Amazon, Google  
**Link:** [LeetCode #733](https://leetcode.com/problems/flood-fill/)

---

## Problem Statement

An image is represented by an `m x n` integer grid `image` where `image[i][j]` represents the pixel value. Given a starting pixel `(sr, sc)` and a `color`, perform a flood fill: change the color of the starting pixel and all connected pixels with the same original color to the new color. Return the modified image.

### Examples

**Example 1:**
```
Input:  image = [[1,1,1],[1,1,0],[1,0,1]], sr = 1, sc = 1, color = 2
Output: [[2,2,2],[2,2,0],[2,0,1]]
```

```
Before:     After:
1 1 1       2 2 2
1 1 0  →    2 2 0
1 0 1       2 0 1
```

### Constraints
- `m == image.length`, `n == image[i].length`
- `1 <= m, n <= 50`
- `0 <= image[i][j], color < 2^16`

---

## Intuition

> **🔑 Hook: "Start at (sr,sc), DFS/BFS to all 4-connected cells with the same original color, paint them new color."**

Edge case: if the starting pixel already has the target color, return immediately (avoids infinite loop).

---

## Optimal — DFS

```cpp
class Solution {
    void dfs(vector<vector<int>>& image, int r, int c, int oldColor, int newColor) {
        if (r < 0 || r >= image.size() || c < 0 || c >= image[0].size())
            return;
        if (image[r][c] != oldColor) return;
        
        image[r][c] = newColor;
        dfs(image, r+1, c, oldColor, newColor);
        dfs(image, r-1, c, oldColor, newColor);
        dfs(image, r, c+1, oldColor, newColor);
        dfs(image, r, c-1, oldColor, newColor);
    }
    
public:
    vector<vector<int>> floodFill(vector<vector<int>>& image, int sr, int sc, int color) {
        if (image[sr][sc] == color) return image;  // Already the target color
        dfs(image, sr, sc, image[sr][sc], color);
        return image;
    }
};
```

---

## Complexity

| Approach | Time | Space |
|----------|------|-------|
| DFS/BFS | O(M×N) | O(M×N) |

---

## Similar Problems
- [Number of Islands (LC #200)](https://leetcode.com/problems/number-of-islands/)
- [Island Perimeter (LC #463)](https://leetcode.com/problems/island-perimeter/)

## Related Patterns
- [Graph BFS/DFS](../../Patterns/19_Graph_BFS_DFS.md)

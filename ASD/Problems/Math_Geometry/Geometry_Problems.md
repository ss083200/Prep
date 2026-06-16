# Detect Squares / Max Points on a Line / Convex Hull

**Pattern:** Geometry  
**Difficulty:** Medium-Hard  
**Companies:** Google, Amazon  

---

## Max Points on a Line (LC #149)

### Problem
Given array of points, find the maximum number of points on the same line.

### Intuition
> "For each point, compute slope to every other point. Points with same slope from same base are collinear. Use map to count slopes."

**Slope representation:** Use GCD to normalize (dx/gcd, dy/gcd) to avoid floating point.

```cpp
int maxPoints(vector<vector<int>>& points) {
    int n = points.size(), maxPts = 1;
    
    for (int i = 0; i < n; i++) {
        map<pair<int,int>, int> slopes;
        for (int j = i + 1; j < n; j++) {
            int dx = points[j][0] - points[i][0];
            int dy = points[j][1] - points[i][1];
            int g = __gcd(abs(dx), abs(dy));
            if (g != 0) { dx /= g; dy /= g; }
            if (dx < 0) { dx = -dx; dy = -dy; }  // Normalize sign
            if (dx == 0) dy = 1;   // Vertical line
            if (dy == 0) dx = 1;   // Horizontal line
            maxPts = max(maxPts, ++slopes[{dx, dy}] + 1);
        }
    }
    
    return maxPts;
}
```

| Time | Space |
|------|-------|
| O(N²) | O(N) |

---

## Detect Squares (LC #2013)

```cpp
class DetectSquares {
    map<pair<int,int>, int> pointCount;
    vector<pair<int,int>> points;
public:
    void add(vector<int> point) {
        pointCount[{point[0], point[1]}]++;
        points.push_back({point[0], point[1]});
    }
    
    int count(vector<int> point) {
        int px = point[0], py = point[1], result = 0;
        for (auto& [x, y] : points) {
            if (abs(px - x) != abs(py - y) || x == px || y == py) continue;
            // (px,py), (x,y) are diagonal → check other two corners
            result += pointCount[{px, y}] * pointCount[{x, py}];
        }
        return result;
    }
};
```

---

## Line Sweep Pattern (useful in geometry)

Used for: rectangle overlap, skyline problem, interval scheduling

```
Events sorted by x-coordinate, process left-to-right,
maintaining active set of segments/rectangles.
```

---

## Rectangle Overlap (LC #836)

```cpp
bool isRectangleOverlap(vector<int>& rec1, vector<int>& rec2) {
    // No overlap if one is left/right/above/below the other
    return !(rec1[2] <= rec2[0] || rec2[2] <= rec1[0] || 
             rec1[3] <= rec2[1] || rec2[3] <= rec1[1]);
}
```

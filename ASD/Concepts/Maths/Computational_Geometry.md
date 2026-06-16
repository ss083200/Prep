# Computational Geometry — Essential Concepts for CP

> **Goal:** Master the geometry primitives and algorithms that appear in competitive programming — cross products, convex hulls, line intersection, point-in-polygon, and area computations. Geometry problems are rare but high-value; knowing these basics lets you solve them confidently.

---

## 0. What Is This & Why Should You Care?

**What is Computational Geometry?**

Computational geometry is the study of algorithms for solving geometric problems — things involving points, lines, polygons, and distances in 2D (or 3D) space. It's about taking the geometry you learned in school and making it COMPUTABLE: how do you determine if two line segments cross? How do you find the smallest fence that encloses a set of nails? How do you test if a point is inside a polygon?

**Why does this matter for CP/DSA?**

1. **Geometry problems are high-value differentiators.** Many contestants skip geometry because it seems hard. If you know the fundamentals, you can solve problems others can't — giving you a massive edge in contests.

2. **The cross product is the foundation of EVERYTHING in 2D geometry.** Left/right turn detection, area computation, convex hull, segment intersection — they ALL use cross products. Learn this ONE operation and you unlock most geometry problems.

3. **Real-world applications:** Collision detection in games, GIS systems, robotics path planning, computer graphics — all use these algorithms.

4. **Surprising connections:** Some problems that don't LOOK geometric have geometric solutions (like "find the maximum rectangle in a histogram" being solvable with stack OR geometry).

**When will you use this?**

- **"Do these two line segments intersect?"** → Cross product orientation test
- **"Find the convex hull of points"** → Andrew's monotone chain or Graham scan
- **"Area of polygon given vertices"** → Shoelace formula
- **"Is point inside polygon?"** → Ray casting algorithm
- **"Closest pair of points"** → Divide and conquer O(n log n)
- **"Count lattice points inside polygon"** → Pick's theorem (Area = Interior + Boundary/2 - 1)
- **"Farthest pair of points"** → Convex hull + rotating calipers
- **"Minimum enclosing circle"** → Welzl's algorithm

**The mental model:** Almost all 2D geometry reduces to:
1. **Cross product** → determines left/right/collinear (orientation)
2. **Dot product** → determines angles and projections
3. **Everything else** is built on top of these two operations

**Floating point warning:** Geometry problems are notorious for precision issues. Whenever possible, use INTEGER arithmetic (cross products with long long) and avoid sqrt/division until the very end.

---

## 1. Points & Vectors — The Building Blocks

```
Point: (x, y) in 2D coordinate plane
Vector: directed segment from one point to another
  Vector AB = B - A = (Bx - Ax, By - Ay)

Operations on vectors:
  Addition:      (a,b) + (c,d) = (a+c, b+d)
  Scalar mult:   k × (a,b) = (ka, kb)
  Magnitude:     |(a,b)| = √(a² + b²)
  Dot product:   (a,b) · (c,d) = ac + bd
  Cross product: (a,b) × (c,d) = ad - bc  (scalar in 2D)
```

```cpp
struct Point {
    long long x, y;
    Point(long long x = 0, long long y = 0) : x(x), y(y) {}
    Point operator-(const Point& p) const { return {x - p.x, y - p.y}; }
    Point operator+(const Point& p) const { return {x + p.x, y + p.y}; }
    long long cross(const Point& p) const { return x * p.y - y * p.x; }
    long long dot(const Point& p) const { return x * p.x + y * p.y; }
    long long norm() const { return x * x + y * y; }  // |v|²
    bool operator<(const Point& p) const {
        return x < p.x || (x == p.x && y < p.y);
    }
};
```

---

## 2. Cross Product — The Geometry Swiss Army Knife

```
Cross product of vectors OA and OB:
  OA × OB = (A.x - O.x)(B.y - O.y) - (A.y - O.y)(B.x - O.x)

┌───────────────────────────────────────────────────────────────┐
│ CROSS PRODUCT TELLS YOU:                                       │
│                                                                │
│  cross > 0  →  B is to the LEFT of OA  (counter-clockwise)  │
│  cross = 0  →  O, A, B are COLLINEAR                        │
│  cross < 0  →  B is to the RIGHT of OA (clockwise)          │
│                                                                │
│  |cross| = area of parallelogram formed by OA and OB         │
│  |cross|/2 = area of triangle OAB                            │
└───────────────────────────────────────────────────────────────┘

         B                          B is LEFT of OA
        /                           cross(OA, OB) > 0
       /
      O --------→ A


      O --------→ A
       \
        \                           B is RIGHT of OA
         B                          cross(OA, OB) < 0
```

```cpp
// Orientation of three points: O, A, B
// Returns: +1 (CCW/left), -1 (CW/right), 0 (collinear)
int orientation(Point O, Point A, Point B) {
    long long cross = (A - O).cross(B - O);
    if (cross > 0) return 1;   // counter-clockwise
    if (cross < 0) return -1;  // clockwise
    return 0;                   // collinear
}
```

---

## 3. Dot Product — Projections & Angles

```
Dot product: A · B = |A| × |B| × cos(θ)

┌───────────────────────────────────────────────────────────────┐
│ DOT PRODUCT TELLS YOU:                                         │
│                                                                │
│  dot > 0  →  angle < 90° (acute, same general direction)     │
│  dot = 0  →  angle = 90° (perpendicular)                    │
│  dot < 0  →  angle > 90° (obtuse, opposite direction)        │
│                                                                │
│  Projection of A onto B = (A · B) / |B|                      │
└───────────────────────────────────────────────────────────────┘
```

---

## 4. Line Segment Intersection

```
Two segments P1P2 and P3P4 intersect if and only if:
  1. P1 and P2 are on OPPOSITE sides of line P3P4
     AND P3 and P4 are on OPPOSITE sides of line P1P2
  
  2. OR they are collinear and overlap (edge case)
```

```cpp
// Check if point P is on segment AB (given they're collinear)
bool onSegment(Point A, Point B, Point P) {
    return min(A.x, B.x) <= P.x && P.x <= max(A.x, B.x)
        && min(A.y, B.y) <= P.y && P.y <= max(A.y, B.y);
}

// Check if segments AB and CD intersect
bool segmentsIntersect(Point A, Point B, Point C, Point D) {
    int d1 = orientation(C, D, A);
    int d2 = orientation(C, D, B);
    int d3 = orientation(A, B, C);
    int d4 = orientation(A, B, D);
    
    // General case: opposite orientations
    if (d1 * d2 < 0 && d3 * d4 < 0) return true;
    
    // Collinear cases
    if (d1 == 0 && onSegment(C, D, A)) return true;
    if (d2 == 0 && onSegment(C, D, B)) return true;
    if (d3 == 0 && onSegment(A, B, C)) return true;
    if (d4 == 0 && onSegment(A, B, D)) return true;
    
    return false;
}
```

---

## 5. Area of Polygon (Shoelace Formula)

```
For polygon with vertices (x₁,y₁), (x₂,y₂), ..., (xₙ,yₙ) in order:

  2 × Area = |Σ (xᵢ × yᵢ₊₁ - xᵢ₊₁ × yᵢ)|  for i = 1..n (cyclic)

  This is the SHOELACE FORMULA.
  Sign: positive if vertices are counter-clockwise, negative if clockwise.
  Take absolute value for area.

Example: Triangle (0,0), (4,0), (2,3)
  2A = |0×0 - 4×0| + |4×3 - 2×0| + |2×0 - 0×3|
     = |0×0-4×0 + 4×3-2×0 + 2×0-0×3|
     = |0 + 12 + 0| = 12
  Area = 6
```

```cpp
// Area of polygon (vertices in order, either CW or CCW)
// Returns TWICE the area (avoids floating point)
long long polygonArea2(vector<Point>& poly) {
    long long area = 0;
    int n = poly.size();
    for (int i = 0; i < n; i++) {
        int j = (i + 1) % n;
        area += poly[i].x * poly[j].y;
        area -= poly[j].x * poly[i].y;
    }
    return abs(area);  // 2 × actual area
}
```

---

## 6. Convex Hull — Andrew's Monotone Chain O(n log n)

> Find the smallest convex polygon containing all given points.

```
Algorithm (Andrew's Monotone Chain):
  1. Sort points by x (break ties by y)
  2. Build LOWER hull: add points left→right, maintain CW turns
  3. Build UPPER hull: add points right→left, maintain CW turns
  4. Concatenate (removing duplicates at endpoints)

Visualization:
    *         *
   / \       /
  /   *-----*      ← upper hull
 /                  
*---------*---*     ← lower hull
```

```cpp
// Convex hull using Andrew's monotone chain
// Returns hull vertices in counter-clockwise order
vector<Point> convexHull(vector<Point> points) {
    int n = points.size();
    if (n < 3) return points;
    sort(points.begin(), points.end());
    
    vector<Point> hull;
    
    // Build lower hull
    for (int i = 0; i < n; i++) {
        while (hull.size() >= 2) {
            Point A = hull[hull.size()-2], B = hull[hull.size()-1];
            if ((B - A).cross(points[i] - A) <= 0)  // not left turn
                hull.pop_back();
            else break;
        }
        hull.push_back(points[i]);
    }
    
    // Build upper hull
    int lower_size = hull.size();
    for (int i = n - 2; i >= 0; i--) {
        while (hull.size() > lower_size) {
            Point A = hull[hull.size()-2], B = hull[hull.size()-1];
            if ((B - A).cross(points[i] - A) <= 0)
                hull.pop_back();
            else break;
        }
        hull.push_back(points[i]);
    }
    
    hull.pop_back();  // remove last point (same as first)
    return hull;
}
```

---

## 7. Point in Polygon — Ray Casting

```
Shoot a ray from the point in any direction (usually +x).
Count how many times it crosses the polygon boundary.
  • Odd crossings  → INSIDE
  • Even crossings → OUTSIDE

Handles concave polygons correctly!
```

```cpp
// Point in polygon (ray casting method)
bool pointInPolygon(Point p, vector<Point>& poly) {
    int n = poly.size();
    bool inside = false;
    for (int i = 0, j = n - 1; i < n; j = i++) {
        if ((poly[i].y > p.y) != (poly[j].y > p.y) &&
            p.x < (poly[j].x - poly[i].x) * (p.y - poly[i].y) 
                  / (poly[j].y - poly[i].y) + poly[i].x)
            inside = !inside;
    }
    return inside;
}
```

---

## 8. Distance Formulas

```
Point to point: d = √((x₂-x₁)² + (y₂-y₁)²)
  → Use squared distance to avoid floating point!

Point to line (ax + by + c = 0):
  d = |ax₀ + by₀ + c| / √(a² + b²)

Point to segment AB:
  1. Project point P onto line AB → get parameter t
  2. If 0 ≤ t ≤ 1: distance = perpendicular distance to line
  3. If t < 0: distance = |PA|
  4. If t > 1: distance = |PB|
```

```cpp
// Squared distance (avoid sqrt for comparisons)
long long dist2(Point A, Point B) {
    return (A.x - B.x) * (A.x - B.x) + (A.y - B.y) * (A.y - B.y);
}

// Distance from point P to segment AB
double pointToSegment(Point P, Point A, Point B) {
    Point AP = P - A, AB = B - A;
    double t = (double)AP.dot(AB) / AB.norm();
    t = max(0.0, min(1.0, t));
    Point closest = {A.x + t * AB.x, A.y + t * AB.y};
    return sqrt(dist2(P, closest));
}
```

---

## 9. Closest Pair of Points — O(n log n)

> Find the pair of points with minimum distance among n points.

```
Divide and conquer approach:
  1. Sort by x-coordinate
  2. Split into left and right halves
  3. Recursively find closest in each half → d = min(d_left, d_right)
  4. Check pairs that cross the dividing line (within strip of width 2d)
     → Only O(n) pairs to check in the strip!
```

```cpp
// Closest pair of points (simplified)
double closestPair(vector<Point>& points, int l, int r) {
    if (r - l <= 3) {
        // Brute force for small sets
        double minDist = 1e18;
        for (int i = l; i < r; i++)
            for (int j = i + 1; j < r; j++)
                minDist = min(minDist, (double)dist2(points[i], points[j]));
        return sqrt(minDist);
    }
    
    int mid = (l + r) / 2;
    long long midX = points[mid].x;
    double d = min(closestPair(points, l, mid), closestPair(points, mid, r));
    
    // Build strip
    vector<Point> strip;
    for (int i = l; i < r; i++)
        if (abs(points[i].x - midX) < d)
            strip.push_back(points[i]);
    
    sort(strip.begin(), strip.end(), [](const Point& a, const Point& b) {
        return a.y < b.y;
    });
    
    // Check strip (at most 7 points ahead)
    for (int i = 0; i < strip.size(); i++)
        for (int j = i + 1; j < strip.size() && (strip[j].y - strip[i].y) < d; j++)
            d = min(d, sqrt((double)dist2(strip[i], strip[j])));
    
    return d;
}
```

---

## 10. Pick's Theorem — Lattice Points

```
For a simple polygon with vertices at integer coordinates:

  Area = I + B/2 - 1

  Where:
    I = number of INTERIOR lattice points
    B = number of BOUNDARY lattice points
    Area = polygon area (from shoelace formula)

Boundary points on segment from (x₁,y₁) to (x₂,y₂):
  B_segment = GCD(|x₂-x₁|, |y₂-y₁|)
  (includes one endpoint, excludes the other to avoid double-counting)

Application: Given polygon, find number of interior integer points.
  I = Area - B/2 + 1
```

```cpp
// Count lattice points on boundary of polygon
long long boundaryPoints(vector<Point>& poly) {
    long long B = 0;
    int n = poly.size();
    for (int i = 0; i < n; i++) {
        int j = (i + 1) % n;
        B += __gcd(abs(poly[j].x - poly[i].x), abs(poly[j].y - poly[i].y));
    }
    return B;
}

// Interior lattice points using Pick's theorem
long long interiorPoints(vector<Point>& poly) {
    long long area2 = polygonArea2(poly);  // twice the area
    long long B = boundaryPoints(poly);
    // I = (2*Area - B + 2) / 2 = Area - B/2 + 1
    return (area2 - B + 2) / 2;
}
```

---

## 11. Common CP Geometry Problems

| Problem | Technique |
|---|---|
| Area of polygon | Shoelace formula |
| Convex hull | Andrew's monotone chain O(n log n) |
| Point in polygon | Ray casting |
| Segments intersect? | Cross product orientation |
| Closest pair of points | Divide & conquer O(n log n) |
| Lattice points in polygon | Pick's theorem |
| Maximum distance (diameter) | Rotating calipers on convex hull |
| Half-plane intersection | Sort + sweep |
| Line intersection point | Cross product formula |
| Circle-line intersection | Quadratic formula |

---

## 12. Floating Point Tips

```
┌───────────────────────────────────────────────────────────────┐
│ AVOID FLOATING POINT when possible:                           │
│   • Compare squared distances instead of distances           │
│   • Use cross products (integer!) instead of angles          │
│   • Use 2×Area (integer) instead of Area                    │
│                                                              │
│ When you MUST use doubles:                                   │
│   • Use EPS = 1e-9 for comparisons                          │
│   • Never compare doubles with ==                            │
│   • Use: abs(a - b) < EPS instead of a == b                 │
│   • Prefer long double over double when precision matters   │
└───────────────────────────────────────────────────────────────┘
```

---

## Related Topics

- [Number Theory](./Number_Theory.md) — GCD for Pick's theorem, lattice points
- [Combinatorics](./Combinatorics.md) — counting geometric configurations

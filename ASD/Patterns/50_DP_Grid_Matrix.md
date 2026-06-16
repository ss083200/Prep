# 50 — DP: Grid / Matrix (2-D DP)

> **Recognize me when:** you move through a **2-D grid** (usually right/down) and must **count paths**, find a **min/max path cost**, or accumulate a value — unique paths, min path sum, maximal square, cherry pickup, dungeon game. `dp[i][j]` depends on a few neighboring cells, so the grid itself is the DP table.

---

## The Idea

`dp[i][j]` = best/count to reach cell `(i, j)`. Because moves are restricted (commonly right and down), each cell only combines its **top** and **left** neighbors.

```mermaid
flowchart TD
    Top["dp[i-1][j] (from above)"] --> Cur["dp[i][j]"]
    Left["dp[i][j-1] (from left)"] --> Cur
    note["Right/down movement ⇒ dp[i][j] = f(dp[i-1][j], dp[i][j-1]) + grid[i][j]."]
```

> **The grid is the DP table.** No separate state design needed — the cell coordinates *are* the state. Decide the direction of movement, then read off which neighbors feed each cell.

---

## Worked Example — Unique Paths (LC #62)

Count ways from top-left to bottom-right moving only right/down. `dp[i][j] = dp[i-1][j] + dp[i][j-1]`.

```cpp
int uniquePaths(int m, int n) {
    vector<vector<int>> dp(m, vector<int>(n, 1));   // first row/col = 1 way
    for (int i = 1; i < m; i++)
        for (int j = 1; j < n; j++)
            dp[i][j] = dp[i-1][j] + dp[i][j-1];     // sum of two entry paths
    return dp[m-1][n-1];
}
```

### Space-Optimized to 1-D (one row)

```cpp
int uniquePaths1D(int m, int n) {
    vector<int> dp(n, 1);
    for (int i = 1; i < m; i++)
        for (int j = 1; j < n; j++)
            dp[j] += dp[j-1];        // dp[j]=old(top) + dp[j-1]=updated(left)
    return dp[n-1];
}
```

> **Why one row suffices:** when you overwrite `dp[j]`, the old value *is* the cell above and `dp[j-1]` *is* the cell to the left (already updated this pass). This collapses O(mn) space to O(n).

---

## Worked Example — Minimum Path Sum (LC #64)

Each cell has a cost; minimize total along a right/down path.

```cpp
int minPathSum(vector<vector<int>>& g) {
    int m = g.size(), n = g[0].size();
    vector<vector<int>> dp(m, vector<int>(n, 0));
    dp[0][0] = g[0][0];
    for (int j = 1; j < n; j++) dp[0][j] = dp[0][j-1] + g[0][j];  // top row
    for (int i = 1; i < m; i++) dp[i][0] = dp[i-1][0] + g[i][0];  // left col
    for (int i = 1; i < m; i++)
        for (int j = 1; j < n; j++)
            dp[i][j] = g[i][j] + min(dp[i-1][j], dp[i][j-1]);     // cheaper entry
    return dp[m-1][n-1];
}
```

```mermaid
flowchart LR
    note["Initialize the first row/col cumulatively (only one way in).<br/>Interior cells pick the cheaper of top/left, then add own cost."]
```

---

## Worked Example — Maximal Square (LC #221)

Largest all-1 square. `dp[i][j]` = side length of the largest square whose **bottom-right** corner is `(i,j)`.

```cpp
int maximalSquare(vector<vector<char>>& mat) {
    int m = mat.size(), n = mat[0].size(), best = 0;
    vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));
    for (int i = 1; i <= m; i++)
        for (int j = 1; j <= n; j++)
            if (mat[i-1][j-1] == '1') {
                dp[i][j] = 1 + min({ dp[i-1][j], dp[i][j-1], dp[i-1][j-1] });
                best = max(best, dp[i][j]);
            }
    return best * best;
}
```

```mermaid
flowchart LR
    note["A square can extend only if its top, left, AND top-left neighbors all support it.<br/>min of the three + 1 = the limiting square side."]
```

> **The `min` of three neighbors is the bottleneck idea.** A square at `(i,j)` is capped by the *smallest* square among its top, left, and diagonal neighbors — you can only be as big as your weakest supporting corner.

---

## Direction Variations

| Problem | Movement / twist |
|---|---|
| Unique Paths II (#63) | obstacles → blocked cells are 0 |
| Triangle (#120) | down + diagonal, bottom-up |
| Dungeon Game (#174) | fill **bottom-right → top-left** (need health) |
| Cherry Pickup (#741 / #1463) | two paths simultaneously → 3-D/4-D dp |
| Longest Increasing Path (#329) | any direction → memo DFS (a DAG) |

> **Direction dictates fill order.** Most grids fill top-left → bottom-right, but Dungeon Game needs the *reverse* because required health depends on future cells. Always confirm which neighbors a cell depends on before choosing iteration order.

---

## Recognition Signals

- "Count paths" / "min or max path sum" in a grid.
- "Largest square/rectangle of 1s."
- "Robot moving right/down," obstacles, or weighted cells.
- "Collect maximum (gold/cherries) along a path."
- 2-D input where each cell depends on adjacent cells.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Unique Paths (LC #62) | Medium | Count paths |
| Unique Paths II (LC #63) | Medium | Obstacles |
| Minimum Path Sum (LC #64) | Medium | Min cost |
| Triangle (LC #120) | Medium | Bottom-up |
| Maximal Square (LC #221) | Medium | Square via min-neighbor |
| Dungeon Game (LC #174) | Hard | Reverse fill |
| Cherry Pickup II (LC #1463) | Hard | Two simultaneous paths |

---

## Related Files
- Patterns: [DP Fibonacci/Linear](44_DP_Fibonacci_Linear.md), [Graph DP](27_Graph_DP.md), [Backtracking on Grid/Board](34_Backtracking_Grid_Board.md)
- Concepts: [Dynamic Programming Concepts](../Concepts/Dynamic_Programming_Concepts.md)
- Problems: [Dynamic Programming](../Problems/Dynamic_Programming/README.md)

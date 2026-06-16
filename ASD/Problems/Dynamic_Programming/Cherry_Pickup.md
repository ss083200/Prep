# Cherry Pickup — LC #741

**Pattern:** 3D DP / Grid DP  
**Difficulty:** Hard  
**Companies:** Google, Amazon  
**Link:** [LeetCode #741](https://leetcode.com/problems/cherry-pickup/)

---

## Problem Statement

Given an `n x n` grid with cherries (1), empty (0), or thorns (-1), go from (0,0) to (n-1,n-1) and back, collecting max cherries. Can only move right/down going, left/up returning. Each cherry collected once.

### Examples

```
Input: grid = [[0,1,-1],[1,0,-1],[1,1,1]]   Output: 5
```

---

## Intuition

> **🔑 Hook: "Instead of going there and back, simulate TWO people walking simultaneously from (0,0) to (n-1,n-1). Both move right/down. dp[r1][c1][r2] — c2 derived from step count."**

```
╔══════════════════════════════════════════════════════════════════╗
║  WHY two simultaneous walkers = there-and-back?                 ║
║                                                                  ║
║  The "go and return" path uses each cell at most once.          ║
║  Going: (0,0) → (n-1,n-1) using right/down moves               ║
║  Return: (n-1,n-1) → (0,0) using left/up moves                 ║
║         ≡ second walker (0,0) → (n-1,n-1) using right/down     ║
║                                                                  ║
║  Both walkers take exactly 2(n-1) steps total.                  ║
║  At step t: r + c = t for each walker.                          ║
║  → r1 + c1 = r2 + c2 = t                                       ║
║  → c2 = t - r2 = (r1 + c1) - r2                                ║
║  → c2 is DERIVED from (r1, c1, r2)! Only 3D state needed.      ║
║                                                                  ║
║  COLLECTING CHERRIES:                                            ║
║  If both walkers are at different cells: pick both.             ║
║  If same cell (r1==r2, c1==c2): pick only ONCE (one cherry).   ║
║                                                                  ║
║  4 MOVES at each step (each walker goes right or down):         ║
║    (r1+1,c1, r2+1,c2) → both go down                          ║
║    (r1+1,c1, r2,c2+1) → walker1 down, walker2 right           ║
║    (r1,c1+1, r2+1,c2) → walker1 right, walker2 down           ║
║    (r1,c1+1, r2,c2+1) → both go right                         ║
║                                                                  ║
║  THORN (-1) handling: if either walker hits -1, that path      ║
║  is invalid → return -1 (propagates up, max ignores it).       ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — Greedy (WRONG) ❌

**Why greedy fails:** Greedily picking max path forward and then max path back misses cases where a slightly sub-optimal forward path enables far more cherries on return.

---

## Approach 2 — Recursive with Memo — O(N³)

**Intuition:** Simulate two people walking simultaneously. State = (r1, c1, r2) since c2 = r1+c1-r2.

```cpp
int cherryPickup(vector<vector<int>>& grid) {
    int n = grid.size();
    vector<vector<vector<int>>> memo(n, vector<vector<int>>(n, vector<int>(n, INT_MIN)));
    return max(0, solve(grid, 0, 0, 0, memo));
}

int solve(vector<vector<int>>& grid, int r1, int c1, int r2, 
          vector<vector<vector<int>>>& memo) {
    int n = grid.size();
    int c2 = r1 + c1 - r2;
    
    if (r1 >= n || c1 >= n || r2 >= n || c2 >= n) return -1;
    if (grid[r1][c1] == -1 || grid[r2][c2] == -1) return -1;
    if (r1 == n-1 && c1 == n-1) return grid[r1][c1];
    if (memo[r1][c1][r2] != INT_MIN) return memo[r1][c1][r2];
    
    int cherries = grid[r1][c1];
    if (r1 != r2 || c1 != c2) cherries += grid[r2][c2];
    
    // 4 combinations: each person moves right or down
    int best = max({solve(grid, r1+1, c1, r2+1, memo),
                    solve(grid, r1+1, c1, r2, memo),
                    solve(grid, r1, c1+1, r2+1, memo),
                    solve(grid, r1, c1+1, r2, memo)});
    
    if (best < 0) return memo[r1][c1][r2] = -1;
    return memo[r1][c1][r2] = cherries + best;
}
```

| Time | Space |
|------|-------|
| O(N³) | O(N³) |

---

## Approach 3 — Bottom-Up 3D DP — O(N³) ⭐ OPTIMAL

```cpp
int cherryPickup(vector<vector<int>>& grid) {
    int n = grid.size();
    vector<vector<vector<int>>> dp(n, vector<vector<int>>(n, vector<int>(n, -1)));
    dp[0][0][0] = grid[0][0];
    
    for (int r1 = 0; r1 < n; r1++) {
        for (int c1 = 0; c1 < n; c1++) {
            for (int r2 = 0; r2 < n; r2++) {
                int c2 = r1 + c1 - r2;
                if (c2 < 0 || c2 >= n) continue;
                if (grid[r1][c1] == -1 || grid[r2][c2] == -1) continue;
                
                int best = -1;
                for (auto [pr1, pc1] : vector<pair<int,int>>{{r1-1,c1},{r1,c1-1}}) {
                    for (auto [pr2, pc2] : vector<pair<int,int>>{{r2-1,c2},{r2,c2-1}}) {
                        if (pr1 >= 0 && pc1 >= 0 && pr2 >= 0 && pc2 >= 0) {
                            int prev = dp[pr1][pc1][pr2];
                            if (prev >= 0) best = max(best, prev);
                        }
                    }
                }
                
                if (best < 0 && !(r1 == 0 && c1 == 0)) continue;
                
                int cherries = grid[r1][c1];
                if (r1 != r2 || c1 != c2) cherries += grid[r2][c2];
                
                dp[r1][c1][r2] = best + cherries;
            }
        }
    }
    
    return max(0, dp[n-1][n-1][n-1]);
}
```

| Time | Space |
|------|-------|
| O(N³) | O(N³) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Greedy | - | - | WRONG approach ❌ |
| Recursive + memo | O(N³) | O(N³) | Top-down |
| Bottom-up 3D DP | O(N³) | O(N³) | Optimal ⭐ |

---

## Similar Problems
- [Cherry Pickup II (LC #1463)](https://leetcode.com/problems/cherry-pickup-ii/)
- [Minimum Path Sum (LC #64)](https://leetcode.com/problems/minimum-path-sum/)

## Related Patterns
- [Grid DP](../../Patterns/46_Grid_DP.md)

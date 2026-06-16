# N-Queens — LC #51

**Pattern:** Constraint Backtracking
**Difficulty:** Hard
**Companies:** Amazon, Google, Microsoft, Apple
**Link:** [LeetCode #51](https://leetcode.com/problems/n-queens/)

---

## Problem Statement

Place `n` queens on an `n×n` chessboard so no two queens attack each other (same row, column, or diagonal). Return all distinct solutions.

### Examples

```
Input: n = 4
Output: [[".Q..","...Q","Q...","..Q."],
         ["..Q.","Q...","...Q",".Q.."]]
```

---

## 🔑 Hook

> "Place row by row. Each row gets exactly one queen. Track which columns and diagonals are attacked using hash sets or arrays."

---

## Approach 1 — Brute Force — O(N! × N²)

Try all N² positions for each queen, validate after placing all. Extremely wasteful.

---

## Approach 2 — Backtracking with Sets — O(N!) ⭐

**Idea:** Place queens row by row. For each row, try each column. Check if column, main diagonal (row-col), and anti-diagonal (row+col) are free.

```
╔═══════════════════════════════════════════════════════════════╗
║  Key insight for diagonals:                                   ║
║  • Main diagonal (↘): all cells share same (row - col)       ║
║  • Anti-diagonal (↗): all cells share same (row + col)       ║
║                                                               ║
║  If (row-col) or (row+col) is in our "attacked" set,        ║
║  that diagonal is blocked.                                    ║
╚═══════════════════════════════════════════════════════════════╝
```

```cpp
vector<vector<string>> solveNQueens(int n) {
    vector<vector<string>> result;
    vector<string> board(n, string(n, '.'));
  
    // Track attacked columns and diagonals
    unordered_set<int> cols, diag1, diag2;
    // diag1 = main diagonal (row - col)
    // diag2 = anti-diagonal (row + col)
  
    function<void(int)> backtrack = [&](int row) {
        if (row == n) {
            result.push_back(board);  // All queens placed
            return;
        }
      
        for (int col = 0; col < n; col++) {
            // Check if this position is safe
            if (cols.count(col) || diag1.count(row - col) || diag2.count(row + col))
                continue;
          
            // Place queen
            board[row][col] = 'Q';
            cols.insert(col);
            diag1.insert(row - col);
            diag2.insert(row + col);
          
            backtrack(row + 1);
          
            // Remove queen (backtrack)
            board[row][col] = '.';
            cols.erase(col);
            diag1.erase(row - col);
            diag2.erase(row + col);
        }
    };
  
    backtrack(0);
    return result;
}
```

| Time  | Space                            |
| ----- | -------------------------------- |
| O(N!) | O(N²) for board + O(N) for sets |

---

## Approach 3 — Bitmask Optimization — O(N!)

**Idea:** Replace hash sets with integers used as bitmasks for O(1) operations.

```cpp
vector<vector<string>> solveNQueens(int n) {
    vector<vector<string>> result;
    vector<string> board(n, string(n, '.'));
  
    // Bitmasks for columns, diag1 (row-col), diag2 (row+col)
    int colMask = 0, diag1Mask = 0, diag2Mask = 0;
  
    function<void(int)> backtrack = [&](int row) {
        if (row == n) {
            result.push_back(board);
            return;
        }
      
        // Available positions: NOT (attacked columns | diag1 | diag2)
        for (int col = 0; col < n; col++) {
            int d1 = row - col + n - 1;  // Shift to non-negative
            int d2 = row + col;
          
            if ((colMask >> col & 1) || (diag1Mask >> d1 & 1) || (diag2Mask >> d2 & 1))
                continue;
          
            board[row][col] = 'Q';
            colMask |= (1 << col);
            diag1Mask |= (1 << d1);
            diag2Mask |= (1 << d2);
          
            backtrack(row + 1);
          
            board[row][col] = '.';
            colMask ^= (1 << col);
            diag1Mask ^= (1 << d1);
            diag2Mask ^= (1 << d2);
        }
    };
  
    backtrack(0);
    return result;
}
```

| Time  | Space                     |
| ----- | ------------------------- |
| O(N!) | O(N²) board + O(1) masks |

---

## Visual Dry Run — n=4

```
Row 0: Try col=0
  Row 1: col=0 ✗(col), col=1 ✗(diag), col=2 → place
    Row 2: all blocked → backtrack
  Row 1: col=2 blocked, col=3 → place
    Row 2: col=1 → place
      Row 3: col=0 blocked, col=1 blocked, col=2 blocked, col=3 blocked → backtrack

Row 0: Try col=1
  Row 1: col=3 → place
    Row 2: col=0 → place
      Row 3: col=2 → place ✓ Solution: [.Q.., ...Q, Q..., ..Q.]

Row 0: Try col=2
  Row 1: col=0 → place
    Row 2: col=3 → place
      Row 3: col=1 → place ✓ Solution: [..Q., Q..., ...Q, .Q..]
```

---

## Complexity Summary

| Approach            | Time   | Space  | Notes                   |
| ------------------- | ------ | ------ | ----------------------- |
| Brute force         | O(N^N) | O(N²) | Try all positions       |
| Backtracking + Sets | O(N!)  | O(N²) | Standard                |
| Bitmask             | O(N!)  | O(N²) | Fastest constant factor |

---

## Similar Problems

- [N-Queens II (LC #52)](https://leetcode.com/problems/n-queens-ii/) — count only
- [Sudoku Solver (LC #37)](https://leetcode.com/problems/sudoku-solver/)

## Related Patterns

- [Backtracking Grid/Board](../../Patterns/34_Backtracking_Grid_Board.md)

# Sudoku Solver — LC #37

**Pattern:** Constraint Propagation + Backtracking  
**Difficulty:** Hard  
**Companies:** Amazon, Google, Microsoft  
**Link:** [LeetCode #37](https://leetcode.com/problems/sudoku-solver/)

---

## Problem Statement

Fill a 9×9 Sudoku board so every row, column, and 3×3 box contains digits 1-9 exactly once.

---

## 🔑 Hook
> "Try digits 1-9 in each empty cell. Validate using row/col/box sets. Backtrack on conflict. Optimize: pick cell with fewest candidates (MRV heuristic)."

---

## Approach 1 — Basic Backtracking — O(9^(empty cells))

Find first empty cell, try digits 1-9, validate, recurse.

```cpp
void solveSudoku(vector<vector<char>>& board) {
    solve(board);
}

bool solve(vector<vector<char>>& board) {
    for (int i = 0; i < 9; i++) {
        for (int j = 0; j < 9; j++) {
            if (board[i][j] == '.') {
                for (char c = '1'; c <= '9'; c++) {
                    if (isValid(board, i, j, c)) {
                        board[i][j] = c;
                        if (solve(board)) return true;
                        board[i][j] = '.';  // Backtrack
                    }
                }
                return false;  // No valid digit found
            }
        }
    }
    return true;  // All cells filled
}

bool isValid(vector<vector<char>>& board, int row, int col, char c) {
    for (int i = 0; i < 9; i++) {
        if (board[row][i] == c) return false;  // Row check
        if (board[i][col] == c) return false;  // Col check
        // Box check
        int boxRow = 3 * (row / 3) + i / 3;
        int boxCol = 3 * (col / 3) + i % 3;
        if (board[boxRow][boxCol] == c) return false;
    }
    return true;
}
```

| Time | Space |
|------|-------|
| O(9^M) where M=empty cells | O(M) recursion depth |

---

## Approach 2 — Optimized with Bitmask Sets — O(9^M) faster ⭐

Pre-compute which digits are available for each row/col/box using bitmasks. O(1) validity check.

```cpp
void solveSudoku(vector<vector<char>>& board) {
    // Bitmasks: bit i set means digit (i+1) is used
    int rows[9] = {}, cols[9] = {}, boxes[9] = {};
    
    // Initialize with existing digits
    for (int i = 0; i < 9; i++) {
        for (int j = 0; j < 9; j++) {
            if (board[i][j] != '.') {
                int bit = 1 << (board[i][j] - '1');
                rows[i] |= bit;
                cols[j] |= bit;
                boxes[(i/3)*3 + j/3] |= bit;
            }
        }
    }
    
    solve(board, rows, cols, boxes);
}

bool solve(vector<vector<char>>& board, int rows[], int cols[], int boxes[]) {
    for (int i = 0; i < 9; i++) {
        for (int j = 0; j < 9; j++) {
            if (board[i][j] == '.') {
                int boxIdx = (i/3)*3 + j/3;
                int used = rows[i] | cols[j] | boxes[boxIdx];
                
                for (int d = 0; d < 9; d++) {
                    int bit = 1 << d;
                    if (used & bit) continue;  // Digit already used
                    
                    board[i][j] = '1' + d;
                    rows[i] |= bit;
                    cols[j] |= bit;
                    boxes[boxIdx] |= bit;
                    
                    if (solve(board, rows, cols, boxes)) return true;
                    
                    board[i][j] = '.';
                    rows[i] ^= bit;
                    cols[j] ^= bit;
                    boxes[boxIdx] ^= bit;
                }
                return false;
            }
        }
    }
    return true;
}
```

| Time | Space |
|------|-------|
| O(9^M) with much better constants | O(M) + O(27) for masks |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Basic backtrack | O(9^M) | O(M) | O(9) per validity check |
| Bitmask | O(9^M) | O(M) | O(1) validity check |

---

## Similar Problems
- [Valid Sudoku (LC #36)](https://leetcode.com/problems/valid-sudoku/)
- [N-Queens (LC #51)](https://leetcode.com/problems/n-queens/)

## Related Patterns
- [Backtracking Grid/Board](../../Patterns/34_Backtracking_Grid_Board.md)

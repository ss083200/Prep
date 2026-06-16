# 34 — Backtracking on Grids & Boards

> **Recognize me when:** you must search a **2D board** or fill a constrained **board** (word search, N-Queens, Sudoku, maze paths, island flood with constraints). You explore in directions, mark cells as visited, recurse, and **un-mark** on the way back. Heavy **pruning** is what keeps it tractable.

---

## The Idea

Same *choose → recurse → un-choose* skeleton as classic backtracking, but the "state" is a cell (or board configuration). You mutate the grid in place to mark visited, then restore it.

```mermaid
flowchart TD
    Cell["enter cell (r,c)"] --> Mark["mark visited (mutate board)"]
    Mark --> Rec["recurse into valid neighbors / next placement"]
    Rec --> Found{"solution found?"}
    Found -->|yes| Ret["return true"]
    Found -->|no| Undo["restore cell (un-mark)"]
    Undo --> Back["backtrack to caller"]
```

> **In-place marking saves a visited array:** temporarily overwrite the cell (e.g. set to `#`), recurse, then write it back. Restore *exactly* what was there — saving the original char is safer than assuming it.

---

## Template A — Word Search (LC #79)

```cpp
bool dfs(vector<vector<char>>& board, const string& word, int idx, int r, int c) {
    if (idx == (int)word.size()) return true;                 // matched all chars
    if (r < 0 || r >= (int)board.size() || c < 0 || c >= (int)board[0].size())
        return false;
    if (board[r][c] != word[idx]) return false;               // mismatch → prune

    char saved = board[r][c];
    board[r][c] = '#';                                        // mark visited
    bool found = dfs(board, word, idx+1, r+1, c) ||
                 dfs(board, word, idx+1, r-1, c) ||
                 dfs(board, word, idx+1, r, c+1) ||
                 dfs(board, word, idx+1, r, c-1);
    board[r][c] = saved;                                      // un-mark (backtrack)
    return found;
}
bool exist(vector<vector<char>>& board, string word) {
    for (int r = 0; r < (int)board.size(); r++)
        for (int c = 0; c < (int)board[0].size(); c++)
            if (dfs(board, word, 0, r, c)) return true;
    return false;
}
```

> **Prune before marking:** check bounds and the character match *first*. Returning early on a mismatch keeps the search shallow — without it, grid backtracking explodes.

---

## Template B — N-Queens (LC #51)

Place one queen per row; track attacked columns and both diagonals with sets/arrays for O(1) validity checks.

```cpp
void solve(int row, int n, vector<int>& cols, vector<bool>& col,
           vector<bool>& diag, vector<bool>& anti, vector<vector<string>>& res) {
    if (row == n) { /* build board from cols, push to res */ return; }
    for (int c = 0; c < n; c++) {
        int d = row + c, a = row - c + n;                     // diagonal ids
        if (col[c] || diag[d] || anti[a]) continue;           // attacked → skip
        col[c] = diag[d] = anti[a] = true; cols[row] = c;     // place
        solve(row + 1, n, cols, col, diag, anti, res);        // recurse
        col[c] = diag[d] = anti[a] = false;                   // remove (backtrack)
    }
}
```

```mermaid
flowchart LR
    note["Diagonal id = row+col (↘), anti-diagonal id = row-col (↗).<br/>Three boolean arrays give O(1) 'is this square attacked?' checks."]
```

---

## Template C — Sudoku Solver (LC #37)

Find the next empty cell, try digits 1–9 that don't violate row/column/box, recurse; if stuck, **undo** and try the next digit.

```cpp
bool solve(vector<vector<char>>& b) {
    for (int r = 0; r < 9; r++)
        for (int c = 0; c < 9; c++)
            if (b[r][c] == '.') {
                for (char d = '1'; d <= '9'; d++) {
                    if (valid(b, r, c, d)) {
                        b[r][c] = d;                 // place
                        if (solve(b)) return true;   // recurse
                        b[r][c] = '.';               // backtrack
                    }
                }
                return false;                        // no digit works → dead end
            }
    return true;                                     // no empty cell → solved
}
```

---

## Recognition Signals

- "Search a word/path in a grid," "does a path exist with constraints."
- "Place N queens / pieces with no conflicts."
- "Solve Sudoku / fill the board legally."
- "Generate all maze paths / rat in a maze."
- Any 2D fill-and-revert with validity constraints and pruning.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Word Search (LC #79) | Medium | Grid DFS + in-place mark |
| Number of Islands (DFS flood) (LC #200) | Medium | Mark visited (often no undo) |
| N-Queens (LC #51) | Hard | Column/diagonal pruning |
| Sudoku Solver (LC #37) | Hard | Constraint backtracking |
| Word Search II (LC #212) | Hard | Trie + grid backtracking |
| Rat in a Maze (GFG) | Medium | Path enumeration |

---

## Related Files
- Patterns: [Backtracking: Subsets/Perms](33_Backtracking_Subsets_Perms.md), [Trie Operations](31_Trie_Operations.md), [Graph BFS/DFS](19_Graph_BFS_DFS.md)
- Concepts: [Graphs](../Concepts/Graphs.md)
- Problems: [Backtracking](../Problems/Backtracking/README.md), [Graphs](../Problems/Graphs/README.md)

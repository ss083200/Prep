# Word Search — LC #79

**Pattern:** Grid Backtracking  
**Difficulty:** Medium  
**Companies:** Amazon, Microsoft, Google  
**Link:** [LeetCode #79](https://leetcode.com/problems/word-search/)

---

## Problem Statement

Given an `m x n` board of characters and a string `word`, return `true` if the word exists in the grid. Word can be constructed from adjacent cells (horizontal/vertical), each cell used at most once per word.

### Examples

```
Input: board = [["A","B","C","E"],["S","F","C","S"],["A","D","E","E"]], word = "ABCCED"
Output: true

Input: same board, word = "SEE"   Output: true
Input: same board, word = "ABCB"  Output: false
```

---

## 🔑 Hook
> "DFS from every cell matching word[0]. Mark visited in-place (change to '#'), explore 4 directions, restore on backtrack."

---

## Approach 1 — Brute Force BFS/DFS with visited set — O(M×N × 3^L)

Start DFS from every cell. Use a `visited` set to track used cells.

```cpp
bool exist(vector<vector<char>>& board, string word) {
    int m = board.size(), n = board[0].size();
    
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++)
            if (board[i][j] == word[0] && dfs(board, word, i, j, 0))
                return true;
    return false;
}

bool dfs(vector<vector<char>>& board, string& word, int r, int c, int idx) {
    if (idx == word.size()) return true;
    if (r < 0 || r >= board.size() || c < 0 || c >= board[0].size()) return false;
    if (board[r][c] != word[idx]) return false;
    
    char tmp = board[r][c];
    board[r][c] = '#';  // Mark visited (in-place)
    
    bool found = dfs(board, word, r+1, c, idx+1) ||
                 dfs(board, word, r-1, c, idx+1) ||
                 dfs(board, word, r, c+1, idx+1) ||
                 dfs(board, word, r, c-1, idx+1);
    
    board[r][c] = tmp;  // Restore (backtrack)
    return found;
}
```

| Time | Space |
|------|-------|
| O(M × N × 3^L) | O(L) recursion depth |

Why 3^L not 4^L? After first step, you never go back to the cell you came from → 3 choices.

---

## Approach 2 — Optimized with Pruning — O(M×N × 3^L) ⭐

**Prunings to add:**
1. **Character frequency check:** If word has more of a character than board, early return false
2. **Reverse word:** If last character is rarer than first, search reversed word (fewer starting points)

```cpp
bool exist(vector<vector<char>>& board, string word) {
    int m = board.size(), n = board[0].size();
    
    // Pruning 1: Frequency check
    unordered_map<char, int> boardFreq;
    for (auto& row : board)
        for (char c : row)
            boardFreq[c]++;
    
    for (char c : word)
        if (--boardFreq[c] < 0) return false;
    
    // Pruning 2: Reverse if last char is rarer (fewer start points)
    if (boardFreq[word[0]] > boardFreq[word.back()])
        reverse(word.begin(), word.end());
    
    // Standard DFS
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++)
            if (board[i][j] == word[0] && dfs(board, word, i, j, 0))
                return true;
    return false;
}

bool dfs(vector<vector<char>>& board, string& word, int r, int c, int idx) {
    if (idx == word.size()) return true;
    if (r < 0 || r >= board.size() || c < 0 || c >= board[0].size()) return false;
    if (board[r][c] != word[idx]) return false;
    
    board[r][c] ^= 128;  // Mark visited using bit flip (faster than temp)
    
    bool found = dfs(board, word, r+1, c, idx+1) ||
                 dfs(board, word, r-1, c, idx+1) ||
                 dfs(board, word, r, c+1, idx+1) ||
                 dfs(board, word, r, c-1, idx+1);
    
    board[r][c] ^= 128;  // Restore
    return found;
}
```

| Time | Space |
|------|-------|
| O(M × N × 3^L) worst case | O(L) recursion depth |

---

## Visual Dry Run — "ABCCED"

```
Board:           word = "ABCCED"
A B C E
S F C S
A D E E

Start at (0,0)='A' matches word[0]:
  (0,0)→(0,1)='B' matches word[1]:
    (0,1)→(0,2)='C' matches word[2]:
      (0,2)→(1,2)='C' matches word[3]:
        (1,2)→(2,2)='E' matches word[4]:
          (2,2)→(2,1)='D' matches word[5]: idx=6=len → TRUE ✓
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Standard DFS | O(M×N × 3^L) | O(L) | In-place marking |
| Pruned DFS | O(M×N × 3^L) worst | O(L) | Freq check + reverse trick |

---

## Similar Problems
- [Word Search II (LC #212)](https://leetcode.com/problems/word-search-ii/) — Trie + backtracking
- [Path with Maximum Gold (LC #1219)](https://leetcode.com/problems/path-with-maximum-gold/)

## Related Patterns
- [Backtracking Grid/Board](../../Patterns/34_Backtracking_Grid_Board.md)

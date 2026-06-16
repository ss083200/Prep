# Rotate Image / Valid Sudoku / Game of Life — Matrix Problems

**Pattern:** Matrix / Geometry  
**Difficulty:** Medium  
**Companies:** Google, Amazon, Meta, Microsoft  

---

## Rotate Image 90° Clockwise (LC #48)

### Intuition
> "Transpose + Reverse each row = 90° clockwise. No extra space needed."

```
╔══════════════════════════════════════════════════╗
║  Original → Transpose → Reverse rows            ║
║                                                  ║
║  1 2 3      1 4 7      7 4 1                    ║
║  4 5 6  →   2 5 8  →   8 5 2                    ║
║  7 8 9      3 6 9      9 6 3                    ║
╚══════════════════════════════════════════════════╝
```

```cpp
void rotate(vector<vector<int>>& matrix) {
    int n = matrix.size();
    // Transpose
    for (int i = 0; i < n; i++)
        for (int j = i + 1; j < n; j++)
            swap(matrix[i][j], matrix[j][i]);
    // Reverse each row
    for (int i = 0; i < n; i++)
        reverse(matrix[i].begin(), matrix[i].end());
}
```

| Rotation | Trick |
|----------|-------|
| 90° clockwise | Transpose + Reverse rows |
| 90° counter-clockwise | Transpose + Reverse columns |
| 180° | Reverse rows + Reverse columns |

---

## Valid Sudoku (LC #36)

```cpp
bool isValidSudoku(vector<vector<char>>& board) {
    vector<unordered_set<int>> rows(9), cols(9), boxes(9);
    
    for (int i = 0; i < 9; i++) {
        for (int j = 0; j < 9; j++) {
            if (board[i][j] == '.') continue;
            int num = board[i][j] - '0';
            int boxIdx = (i / 3) * 3 + (j / 3);
            
            if (rows[i].count(num) || cols[j].count(num) || boxes[boxIdx].count(num))
                return false;
            
            rows[i].insert(num);
            cols[j].insert(num);
            boxes[boxIdx].insert(num);
        }
    }
    return true;
}
```

---

## Game of Life (LC #289)

### Intuition
> "In-place with encoding: use extra states. If cell was alive→dead, mark as 2. If dead→alive, mark as 3. Decode at end."

```cpp
void gameOfLife(vector<vector<int>>& board) {
    int m = board.size(), n = board[0].size();
    int dirs[8][2] = {{-1,-1},{-1,0},{-1,1},{0,-1},{0,1},{1,-1},{1,0},{1,1}};
    
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            int live = 0;
            for (auto& d : dirs) {
                int ni = i+d[0], nj = j+d[1];
                if (ni>=0 && ni<m && nj>=0 && nj<n && (board[ni][nj]==1 || board[ni][nj]==2))
                    live++;
            }
            if (board[i][j] == 1 && (live < 2 || live > 3)) board[i][j] = 2;  // alive→dead
            if (board[i][j] == 0 && live == 3) board[i][j] = 3;               // dead→alive
        }
    }
    
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++)
            board[i][j] %= 2;  // Decode: 0→0, 1→1, 2→0, 3→1
}
```

---

## K Closest Points to Origin (LC #973)

```cpp
vector<vector<int>> kClosest(vector<vector<int>>& points, int k) {
    auto cmp = [](vector<int>& a, vector<int>& b) {
        return a[0]*a[0]+a[1]*a[1] < b[0]*b[0]+b[1]*b[1];
    };
    priority_queue<vector<int>, vector<vector<int>>, decltype(cmp)> maxHeap(cmp);
    for (auto& p : points) {
        maxHeap.push(p);
        if (maxHeap.size() > k) maxHeap.pop();
    }
    vector<vector<int>> res;
    while (!maxHeap.empty()) { res.push_back(maxHeap.top()); maxHeap.pop(); }
    return res;
}
```

---

## Detect if Point Inside Rectangle/Circle

```cpp
// Point inside rectangle
bool insideRect(int px, int py, int x1, int y1, int x2, int y2) {
    return px >= x1 && px <= x2 && py >= y1 && py <= y2;
}

// Point inside circle
bool insideCircle(int px, int py, int cx, int cy, int r) {
    int dx = px - cx, dy = py - cy;
    return dx*dx + dy*dy <= r*r;  // Avoid sqrt
}

// Two circles overlap
bool circlesOverlap(int x1, int y1, int r1, int x2, int y2, int r2) {
    int dx = x1-x2, dy = y1-y2;
    return dx*dx + dy*dy <= (r1+r2)*(r1+r2);
}
```

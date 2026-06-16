# 19 — Graph BFS / DFS

> **Recognize me when:** you need to **explore connectivity** — count components/islands, flood fill, shortest path in an **unweighted** graph or grid, or multi-source spread. BFS gives shortest hop-count; DFS gives reachability/components. Both run in O(V + E).

---

## The Idea

- **BFS** (queue) explores in expanding rings → shortest path by number of edges.
- **DFS** (stack/recursion) dives deep → reachability, components, cycle detection.

```mermaid
flowchart LR
    note["BFS: process level by level → shortest unweighted distance.<br/>DFS: go deep, backtrack → connectivity & enumeration."]
```

> **Golden rule:** mark a node visited **when you enqueue it** (BFS) or **on entry** (DFS), never later — otherwise nodes get processed multiple times (wrong answers / TLE).

---

## Grid as an Implicit Graph

Most island/flood-fill problems are grids where each cell is a node and the 4 (or 8) adjacent cells are neighbors. Use a direction array.

```cpp
int dx[] = {-1, 1, 0, 0}, dy[] = {0, 0, -1, 1};   // up/down/left/right
```

### Number of Islands (LC #200) — DFS flood fill

```cpp
int numIslands(vector<vector<char>>& grid) {
    int rows = grid.size(), cols = grid[0].size();
    int islandCount = 0;

    function<void(int,int)> dfs = [&](int row, int col) {
        // Out of bounds or not land → stop
        if (row < 0 || row >= rows || col < 0 || col >= cols || grid[row][col] != '1') {
            return;
        }
        grid[row][col] = '0';  // mark visited (sink the land)

        // Explore all 4 directions
        dfs(row - 1, col);
        dfs(row + 1, col);
        dfs(row, col - 1);
        dfs(row, col + 1);
    };

    for (int row = 0; row < rows; row++) {
        for (int col = 0; col < cols; col++) {
            if (grid[row][col] == '1') {
                islandCount++;   // found a new island
                dfs(row, col);   // flood-fill the whole island
            }
        }
    }

    return islandCount;
}
```

```mermaid
flowchart TD
    Scan["scan every cell"] --> Land{"unvisited land?"}
    Land -->|yes| New["count++; flood-fill the whole island"]
    Land -->|no| Skip["skip"]
```

---

## Multi-Source BFS (Rotting Oranges, LC #994)

Seed the queue with **all** sources at once; BFS spreads them simultaneously, and the number of levels is the time for everything to be reached.

```cpp
int orangesRotting(vector<vector<int>>& grid) {
    int rows = grid.size(), cols = grid[0].size();
    int freshCount = 0, minutes = 0;
    queue<pair<int,int>> q;

    // Seed the queue with all initially rotten oranges
    for (int row = 0; row < rows; row++) {
        for (int col = 0; col < cols; col++) {
            if (grid[row][col] == 2) q.push({row, col});
            else if (grid[row][col] == 1) freshCount++;
        }
    }

    int dx[] = {-1, 1, 0, 0}, dy[] = {0, 0, -1, 1};

    // BFS level by level: each level = one minute of rotting
    while (!q.empty() && freshCount > 0) {
        int levelSize = q.size();

        for (int i = 0; i < levelSize; i++) {
            auto [row, col] = q.front();
            q.pop();

            for (int d = 0; d < 4; d++) {
                int newRow = row + dx[d];
                int newCol = col + dy[d];

                if (newRow >= 0 && newRow < rows && newCol >= 0 && newCol < cols
                    && grid[newRow][newCol] == 1) {
                    grid[newRow][newCol] = 2;  // rot this orange
                    freshCount--;
                    q.push({newRow, newCol});
                }
            }
        }

        minutes++;  // one level completed = one minute passed
    }

    return freshCount == 0 ? minutes : -1;
}
```

> **Multi-source BFS** answers "minimum distance from the nearest of several sources" — seed *all* sources before starting, and the BFS naturally computes the closest one for every cell.

---

## Word Ladder (LC #127) — BFS on an Implicit Word Graph

Words are nodes; an edge connects words differing by one letter. BFS finds the shortest transformation.

```cpp
int ladderLength(string begin, string end, vector<string>& wordList) {
    unordered_set<string> dict(wordList.begin(), wordList.end());
    if (!dict.count(end)) return 0;
    queue<string> q; q.push(begin);
    int steps = 1;
    while (!q.empty()) {
        int sz = q.size();
        for (int i = 0; i < sz; i++) {
            string w = q.front(); q.pop();
            if (w == end) return steps;
            for (int j = 0; j < (int)w.size(); j++) {
                char orig = w[j];
                for (char c = 'a'; c <= 'z'; c++) {
                    w[j] = c;
                    if (dict.count(w)) { q.push(w); dict.erase(w); }  // visited
                }
                w[j] = orig;
            }
        }
        steps++;
    }
    return 0;
}
```

---

## Recognition Signals

- "Number of islands / connected components / provinces."
- "Flood fill / surrounded regions / max area of island."
- "Shortest path in an unweighted graph or grid" → BFS.
- "Rotting oranges / walls and gates / 01 matrix" → multi-source BFS.
- "Word ladder / minimum genetic mutation" → BFS on implicit graph.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Flood Fill (LC #733) | Easy | DFS/BFS fill |
| Number of Islands (LC #200) | Medium | Component count |
| Max Area of Island (LC #695) | Medium | Component size |
| Rotting Oranges (LC #994) | Medium | Multi-source BFS |
| 01 Matrix (LC #542) | Medium | Multi-source BFS |
| Surrounded Regions (LC #130) | Medium | Border DFS |
| Word Ladder (LC #127) | Hard | Implicit graph BFS |
| Shortest Path in Binary Matrix (LC #1091) | Medium | 8-dir BFS |

---

## Related Files
- Patterns: [Topological Sort](20_Topological_Sort.md), [Shortest Path](23_Shortest_Path.md), [Tree BFS](14_Tree_BFS.md)
- Concepts: [Graphs](../Concepts/Graphs.md)
- Problems: [Graphs](../Problems/Graphs/README.md)

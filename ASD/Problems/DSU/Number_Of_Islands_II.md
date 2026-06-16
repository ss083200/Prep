# Number of Islands II — LC #305

**Pattern:** Union Find (Online Connectivity)  
**Difficulty:** Hard  
**Companies:** Google, Amazon, Meta  
**Link:** [LeetCode #305](https://leetcode.com/problems/number-of-islands-ii/)

---

## Problem Statement

You are given an empty `m × n` grid (initially all water). You receive a list of positions one by one — each position turns a water cell into land. After **each** land addition, return the total number of islands.

An island is a group of land cells connected 4-directionally (up/down/left/right).

### Examples

```
Input: m=3, n=3, positions=[[0,0],[0,1],[1,2],[2,1]]
Output: [1, 1, 2, 3]

Step-by-step:
  0 0 0      1 0 0      1 1 0      1 1 0      1 1 0
  0 0 0  →   0 0 0  →   0 0 0  →   0 0 1  →   0 0 1
  0 0 0      0 0 0      0 0 0      0 0 0      0 1 0
             islands=1   islands=1   islands=2   islands=3
```

### Constraints
- 1 ≤ m, n ≤ 10⁴
- 1 ≤ positions.length ≤ 10⁴

---

## 🔑 Hook
> "Online connectivity = DSU. Each new land → count++. Then union with adjacent land neighbors → count-- for each merge. DSU gives near O(1) per operation."

---

## Why is this problem different from Number of Islands (LC #200)?

```
╔══════════════════════════════════════════════════════════════════════╗
║  LC #200: Grid is STATIC → BFS/DFS once → O(MN)                    ║
║  LC #305: Grid is DYNAMIC (cells added one at a time)               ║
║                                                                      ║
║  Naive: After each addition, re-run BFS → O(Q × MN) → TLE          ║
║  Smart: Track connectivity INCREMENTALLY with DSU                    ║
║         Each addition: O(α(MN)) ≈ O(1) amortized                   ║
╚══════════════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — BFS/DFS per Query — O(Q × MN) ❌ TLE

**Idea:** After every land addition, run a fresh BFS/DFS over the entire grid to count connected components.

**Why it fails:**
- Q additions × full grid traversal O(MN) each time.
- For Q = 10⁴ and MN = 10⁸, this is 10¹² operations.

```cpp
// Pseudocode (DO NOT use — just for understanding why it's bad)
vector<int> numIslands2(int m, int n, vector<vector<int>>& positions) {
    vector<vector<int>> grid(m, vector<int>(n, 0));
    vector<int> result;
    
    for (auto& pos : positions) {
        grid[pos[0]][pos[1]] = 1;
        // Re-count ALL islands from scratch
        result.push_back(countIslandsBFS(grid, m, n));  // O(MN) each time!
    }
    return result;
}
```

| Time | Space |
|------|-------|
| O(Q × MN) | O(MN) |

---

## Approach 2 — Union Find (DSU) — O(Q × α(MN)) ⭐ OPTIMAL

### Intuition

Think of it this way:
1. **New land appears** → it's a brand new island → `count++`
2. **Check 4 neighbors** → if a neighbor is also land AND in a different island, merge them → `count--`
3. A new cell can merge with at most 4 existing islands, so count decreases by 0 to 4.

```
Example: Adding cell X with 3 adjacent islands (A, B, C):

  Before:        After:
  A . B          A X B     ← All merge into ONE island
  . . .    →     . . .        count went from 3 → 1
  . C .          . C .        (count++ for X, then count-- three times)
```

### Key Design Decisions

| Decision | Choice | Why |
|----------|--------|-----|
| How to represent 2D → 1D? | `id = row * n + col` | Flat array for DSU |
| How to know if cell is land? | `parent[id] != -1` | Initialize parent to -1 (water), set to self when land |
| How to handle duplicate positions? | Check `parent[id] != -1` first | Skip if already land |
| Path compression + union by rank? | Yes | Gives α(N) amortized |

### Implementation

```cpp
vector<int> numIslands2(int m, int n, vector<vector<int>>& positions) {
    // parent[i] = -1 means cell i is WATER
    // parent[i] = i means cell i is a root LAND cell
    // parent[i] = j (j != i) means cell i's parent is j
    vector<int> parent(m * n, -1);
    vector<int> rank_(m * n, 0);
    int count = 0;          // Current number of islands
    vector<int> result;
    int dirs[] = {0, 1, 0, -1, 0};  // Right, Down, Left, Up trick
    
    // Find with path compression
    function<int(int)> find = [&](int x) -> int {
        if (parent[x] != x)
            parent[x] = find(parent[x]);  // Path compression
        return parent[x];
    };
    
    for (auto& pos : positions) {
        int r = pos[0], c = pos[1];
        int id = r * n + c;  // 2D → 1D mapping
        
        // Handle duplicate: cell already turned to land before
        if (parent[id] != -1) {
            result.push_back(count);
            continue;
        }
        
        // Step 1: New land cell → new island
        parent[id] = id;  // Point to self (it's its own root)
        count++;           // One more island (tentatively)
        
        // Step 2: Check all 4 neighbors — merge if they're also land
        for (int d = 0; d < 4; d++) {
            int nr = r + dirs[d], nc = c + dirs[d + 1];
            int nid = nr * n + nc;
            
            // Bounds check + is neighbor actually land?
            if (nr >= 0 && nr < m && nc >= 0 && nc < n && parent[nid] != -1) {
                int rootNew = find(id);    // Root of newly added cell
                int rootNei = find(nid);   // Root of neighbor
                
                if (rootNew != rootNei) {
                    // They're in different islands → MERGE
                    count--;  // Two islands become one
                    
                    // Union by rank (attach smaller tree under larger)
                    if (rank_[rootNew] < rank_[rootNei]) swap(rootNew, rootNei);
                    parent[rootNei] = rootNew;
                    if (rank_[rootNew] == rank_[rootNei]) rank_[rootNew]++;
                }
            }
        }
        
        result.push_back(count);
    }
    
    return result;
}
```

| Time | Space |
|------|-------|
| O(Q × α(MN)) ≈ O(Q) amortized | O(MN) |

Where Q = number of positions, α = inverse Ackermann (practically ≤ 5 for any real input).

---

## Visual Dry Run

```
m=3, n=3, positions = [[0,0], [0,1], [1,2], [2,1]]

Grid IDs:
  0  1  2
  3  4  5
  6  7  8

─────────────────────────────────────────────────
Step 1: Add (0,0) → id=0
  parent[0] = 0, count = 1
  Neighbors: right(0,1)=water, down(1,0)=water
  No merges.
  → result = [1]

  Grid:  L . .
         . . .
         . . .

─────────────────────────────────────────────────
Step 2: Add (0,1) → id=1
  parent[1] = 1, count = 2
  Neighbors: left(0,0) = LAND! → find(1)=1, find(0)=0 → different → MERGE
    count = 1, parent[0] = 1  (union)
  Neighbors: right(0,2)=water, down(1,1)=water
  → result = [1, 1]

  Grid:  L L .       (one island of size 2)
         . . .
         . . .

─────────────────────────────────────────────────
Step 3: Add (1,2) → id=5
  parent[5] = 5, count = 2
  Neighbors: up(0,2)=water, left(1,1)=water, down(2,2)=water
  No land neighbors → no merges.
  → result = [1, 1, 2]

  Grid:  L L .
         . . L       (two islands)
         . . .

─────────────────────────────────────────────────
Step 4: Add (2,1) → id=7
  parent[7] = 7, count = 3
  Neighbors: up(1,1)=water, left(2,0)=water, right(2,2)=water, down=OOB
  No land neighbors → no merges.
  → result = [1, 1, 2, 3]

  Grid:  L L .
         . . L       (three islands)
         . L .
```

---

## Edge Cases

1. **Duplicate positions:** Same cell added twice → skip (already land)
2. **Cell merges multiple islands:** A single addition can merge up to 4 separate islands into 1
3. **All cells eventually land:** Final count = 1 (one big island)

---

## Why DSU is the ONLY efficient approach here

| Aspect | BFS/DFS | DSU |
|--------|---------|-----|
| Single query cost | O(MN) full scan | O(α(MN)) ≈ O(1) |
| Total for Q queries | O(Q × MN) | O(Q × α(MN)) |
| Handles incremental updates | No (must re-scan) | Yes (designed for it) |
| This is called... | Offline/static | **Online connectivity** |

DSU is the canonical data structure for "online connectivity" — answering "are X and Y connected?" and "merge X and Y" as events arrive one at a time.

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| BFS per query | O(Q × MN) | O(MN) | TLE — re-scans entire grid |
| Union Find | O(Q × α(MN)) | O(MN) | Optimal — near-constant per query |

---

## Similar Problems
- [Number of Islands (LC #200)](https://leetcode.com/problems/number-of-islands/) — static version, BFS/DFS works
- [Making A Large Island (LC #827)](https://leetcode.com/problems/making-a-large-island/) — similar DSU on grid

## Related Patterns
- [Union Find / DSU](../../Patterns/21_Union_Find_DSU.md)
- [Graph BFS/DFS](../../Patterns/19_Graph_BFS.md)

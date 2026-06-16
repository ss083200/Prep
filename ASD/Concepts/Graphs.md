# Graphs — Representations & C++ Internals

> **Goal:** Understand the three graph representations and their trade-offs, how to build them in C++, the terminology that shows up in problem statements, and the traversal scaffolding (BFS/DFS) that every graph algorithm builds on.

---

## 1. What Is a Graph?

A set of **vertices (nodes)** connected by **edges**. Unlike trees, graphs can have **cycles**, **disconnected components**, and **multiple paths** between nodes.

```mermaid
flowchart LR
    A((A)) --- B((B))
    A --- C((C))
    B --- D((D))
    C --- D
    D --- E((E))
    note["Undirected, connected, has a cycle A-B-D-C-A"]
```

### Terminology

| Term | Meaning |
|---|---|
| Directed | Edges have direction (A→B ≠ B→A) |
| Undirected | Edges are bidirectional |
| Weighted | Edges carry a cost/weight |
| Cyclic / Acyclic | Contains a cycle or not (DAG = Directed Acyclic Graph) |
| Connected | A path exists between every pair (undirected) |
| Degree | Number of edges at a vertex (in-degree / out-degree for directed) |
| Sparse / Dense | Few edges (E ≈ V) / many edges (E ≈ V²) |

---

## 2. Three Representations

### A. Adjacency Matrix
A `V × V` grid where `mat[u][v]` = 1 (or weight) if an edge exists.

```mermaid
flowchart LR
    note["For V=3, edges 0-1, 1-2:<br/>  0 1 2<br/>0[0 1 0]<br/>1[1 0 1]<br/>2[0 1 0]"]
```

```cpp
int V = n;
vector<vector<int>> mat(V, vector<int>(V, 0));
mat[u][v] = 1;                  // undirected: also mat[v][u] = 1
```

- **Edge lookup `(u,v)`: O(1).**
- **Space: O(V²)** — wasteful for sparse graphs.
- Good when the graph is **dense** or you frequently query "is there an edge?".

### B. Adjacency List (the default)
Each vertex stores a list of its neighbors. **Space O(V + E)** — ideal for sparse graphs (most interview graphs).

```mermaid
flowchart LR
    V0["0"] --> N0["→ 1 → 2"]
    V1["1"] --> N1["→ 0 → 3"]
    V2["2"] --> N2["→ 0"]
    V3["3"] --> N3["→ 1"]
```

```cpp
int V = n;
vector<vector<int>> adj(V);
// add undirected edge u-v
adj[u].push_back(v);
adj[v].push_back(u);

// weighted: store {neighbor, weight}
vector<vector<pair<int,int>>> wadj(V);
wadj[u].push_back({v, w});
```

- **Iterate neighbors of u: O(degree(u)).**
- **Edge lookup `(u,v)`: O(degree(u))** — slower than matrix.

### C. Edge List
Just a list of `(u, v, weight)` triples. Compact; used by **Kruskal's MST** and **Bellman-Ford**.

```cpp
struct Edge { int u, v, w; };
vector<Edge> edges;
edges.push_back({u, v, w});
```

### Choosing a representation

| | Adjacency Matrix | Adjacency List | Edge List |
|---|---|---|---|
| Space | O(V²) | O(V+E) | O(E) |
| Edge query (u,v) | O(1) | O(deg) | O(E) |
| Iterate neighbors | O(V) | O(deg) | O(E) |
| Best for | Dense, edge queries | Sparse (default) | Kruskal, Bellman-Ford |

---

## 3. BFS — Breadth-First Search

Explore level by level using a **queue**. Finds **shortest path in unweighted graphs**.

```mermaid
stateDiagram-v2
    [*] --> Unvisited
    Unvisited --> InQueue: discovered (mark visited)
    InQueue --> Processed: dequeued, neighbors enqueued
    Processed --> [*]
    note right of InQueue
        Mark visited when ENQUEUING,
        not when dequeuing — avoids
        adding the same node twice.
    end note
```

```cpp
vector<int> bfs(int start, vector<vector<int>>& adj) {
    int V = adj.size();
    vector<int> dist(V, -1);
    queue<int> q;
    dist[start] = 0;
    q.push(start);
    while (!q.empty()) {
        int u = q.front(); q.pop();
        for (int v : adj[u]) {
            if (dist[v] == -1) {          // unvisited
                dist[v] = dist[u] + 1;    // shortest #edges from start
                q.push(v);
            }
        }
    }
    return dist;
}
```

> **Critical rule:** Mark a node visited **when you enqueue it**, not when you dequeue it. Otherwise it can be enqueued multiple times before processing → wrong results / TLE.

---

## 4. DFS — Depth-First Search

Go as deep as possible before backtracking. Recursion (implicit stack) or explicit stack.

```cpp
void dfs(int u, vector<vector<int>>& adj, vector<bool>& vis) {
    vis[u] = true;
    // process u (pre-order)
    for (int v : adj[u])
        if (!vis[v]) dfs(v, adj, vis);
}

// Iterative DFS
void dfsIter(int start, vector<vector<int>>& adj, vector<bool>& vis) {
    stack<int> st;
    st.push(start);
    while (!st.empty()) {
        int u = st.top(); st.pop();
        if (vis[u]) continue;
        vis[u] = true;
        for (int v : adj[u]) if (!vis[v]) st.push(v);
    }
}
```

**Uses:** connected components, cycle detection, topological sort, path finding, flood fill.

### Counting connected components

```cpp
int countComponents(int V, vector<vector<int>>& adj) {
    vector<bool> vis(V, false);
    int count = 0;
    for (int i = 0; i < V; i++)
        if (!vis[i]) { dfs(i, adj, vis); count++; }   // each DFS = 1 component
    return count;
}
```

---

## 5. Grid Graphs (Implicit Graphs)

Many problems present a 2D grid where each cell is a node and adjacent cells are edges. No explicit `adj` needed — neighbors are computed with direction offsets.

```cpp
int rows = grid.size(), cols = grid[0].size();
int dx[] = {-1, 1, 0, 0};      // up, down, left, right
int dy[] = {0, 0, -1, 1};

void bfsGrid(int sr, int sc, vector<vector<int>>& grid) {
    queue<pair<int,int>> q;
    q.push({sr, sc});
    vector<vector<bool>> vis(rows, vector<bool>(cols, false));
    vis[sr][sc] = true;
    while (!q.empty()) {
        auto [r, c] = q.front(); q.pop();
        for (int d = 0; d < 4; d++) {
            int nr = r + dx[d], nc = c + dy[d];
            if (nr >= 0 && nr < rows && nc >= 0 && nc < cols
                && !vis[nr][nc] && grid[nr][nc] == 1) {
                vis[nr][nc] = true;
                q.push({nr, nc});
            }
        }
    }
}
```

> **Direction-array idiom:** `dx[]/dy[]` lets one loop handle all 4 (or 8 with diagonals) neighbors. Memorize it — islands, rotting oranges, flood fill, shortest-path-in-grid all use it.

---

## 6. Directed Graph Specifics

- **In-degree / out-degree** matter (topological sort uses in-degrees).
- **Cycle detection** differs: undirected uses "visited + parent"; directed uses a **recursion-stack / 3-color** marking.

```cpp
// Directed cycle detection (3-color DFS)
// 0 = white(unvisited), 1 = gray(in progress), 2 = black(done)
bool hasCycle(int u, vector<vector<int>>& adj, vector<int>& color) {
    color[u] = 1;                       // gray
    for (int v : adj[u]) {
        if (color[v] == 1) return true; // back edge → cycle
        if (color[v] == 0 && hasCycle(v, adj, color)) return true;
    }
    color[u] = 2;                       // black
    return false;
}
```

```mermaid
stateDiagram-v2
    white --> gray: enter DFS
    gray --> black: finish DFS
    gray --> gray: re-encounter gray = CYCLE
```

---

## 7. Complexity Recap

| Algorithm | Adjacency List | Adjacency Matrix |
|---|---|---|
| BFS / DFS | O(V + E) | O(V²) |
| Build graph | O(V + E) | O(V²) |
| Edge query | O(deg) | O(1) |
| Space | O(V + E) | O(V²) |

> **Default choice:** adjacency list + BFS/DFS in O(V+E). Reach for a matrix only when the graph is dense or you do many O(1) edge queries (e.g. Floyd-Warshall).

---

## Related Files
- Patterns: [Graph BFS/DFS](../Patterns/19_Graph_BFS_DFS.md), [Topological Sort](../Patterns/20_Topological_Sort.md), [Shortest Path](../Patterns/23_Shortest_Path.md), [MST](../Patterns/22_Minimum_Spanning_Tree.md)
- Concepts: [Union-Find / DSU](Union_Find_DSU.md)
- Problems: [Graphs](../Problems/Graphs/README.md)

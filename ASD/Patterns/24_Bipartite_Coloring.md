# 24 — Bipartite Graph Coloring

> **Recognize me when:** you must check whether a graph can be **2-colored** so no edge joins same-colored nodes — i.e. split into two groups with all edges crossing between them ("possible bipartition," "is graph bipartite," matching-style grouping). BFS/DFS coloring runs in O(V + E).

---

## The Idea

Try to color every node with one of two colors so that **adjacent nodes differ**. A graph is bipartite **iff it has no odd-length cycle**. BFS/DFS propagates colors; a conflict means not bipartite.

```mermaid
flowchart LR
    A((A:red)) --- B((B:blue))
    A --- C((C:blue))
    B --- D((D:red))
    C --- D
    note["Alternate colors along edges. A 4-cycle is bipartite;<br/>any odd cycle forces a same-color edge → fails."]
```

---

## Template — BFS Coloring (LC #785)

```cpp
bool isBipartite(vector<vector<int>>& adj) {
    int n = adj.size();
    vector<int> color(n, -1);                 // -1 = uncolored
    for (int start = 0; start < n; start++) {
        if (color[start] != -1) continue;     // handle disconnected components
        queue<int> q;
        color[start] = 0;
        q.push(start);
        while (!q.empty()) {
            int u = q.front(); q.pop();
            for (int v : adj[u]) {
                if (color[v] == -1) {
                    color[v] = color[u] ^ 1;  // opposite color
                    q.push(v);
                } else if (color[v] == color[u]) {
                    return false;             // same color on an edge → conflict
                }
            }
        }
    }
    return true;
}
```

```mermaid
flowchart TD
    Start["pick uncolored node, color 0"] --> BFS["BFS: neighbor gets opposite color"]
    BFS --> Conflict{"neighbor already same color?"}
    Conflict -->|yes| Fail["not bipartite"]
    Conflict -->|no| Cont["continue"]
    Cont --> More{"more components?"}
    More -->|yes| Start
```

> **Two musts:** (1) loop over **all** start nodes — the graph may be disconnected; (2) the conflict check is "already colored **and** same color as the current node."

---

## DFS Coloring Variant

```cpp
bool dfsColor(int u, int c, vector<vector<int>>& adj, vector<int>& color) {
    color[u] = c;
    for (int v : adj[u]) {
        if (color[v] == -1) {
            if (!dfsColor(v, c ^ 1, adj, color)) return false;
        } else if (color[v] == c) {
            return false;                     // conflict
        }
    }
    return true;
}
```

---

## Worked Example — Possible Bipartition (LC #886)

"Split N people into two groups so that disliked pairs are separated." Build a graph where dislikes are edges, then check bipartite. A valid 2-coloring **is** the partition.

```mermaid
flowchart LR
    note["Each 'dislike' = an edge.<br/>Bipartite ⇔ a valid two-group split exists.<br/>Odd cycle of dislikes ⇒ impossible."]
```

```cpp
bool possibleBipartition(int n, vector<vector<int>>& dislikes) {
    vector<vector<int>> adj(n + 1);
    for (auto& d : dislikes) {
        adj[d[0]].push_back(d[1]);
        adj[d[1]].push_back(d[0]);
    }
    vector<int> color(n + 1, -1);
    for (int i = 1; i <= n; i++)
        if (color[i] == -1 && !dfsColor(i, 0, adj, color)) return false;
    return true;
}
```

---

## Connection to Odd Cycles & DSU

- A graph is bipartite **iff** it contains **no odd-length cycle**.
- Bipartiteness can also be checked with a **parity DSU** (union nodes with a "same/different group" relation; a contradiction means an odd cycle). See [Concepts: Union-Find / DSU](../Concepts/Union_Find_DSU.md) (parity DSU).

---

## Recognition Signals

- "Is the graph bipartite / can it be 2-colored?"
- "Split into two groups so that conflicting pairs are separated."
- "Possible bipartition / dislikes / enemy groups."
- Detecting an **odd cycle** in an undirected graph.
- Bipartite matching setup (then run Hopcroft-Karp / Hungarian — advanced).

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Is Graph Bipartite? (LC #785) | Medium | BFS/DFS coloring |
| Possible Bipartition (LC #886) | Medium | Build graph + color |
| Flower Planting With No Adjacent (LC #1042) | Medium | Greedy k-coloring |
| Divide Nodes Into Max Groups (LC #2493) | Hard | Bipartite + BFS layering |

---

## Related Files
- Patterns: [Graph BFS/DFS](19_Graph_BFS_DFS.md), [Union-Find (DSU)](21_Union_Find_DSU.md)
- Concepts: [Graphs](../Concepts/Graphs.md), [Union-Find / DSU](../Concepts/Union_Find_DSU.md)
- Problems: [Graphs](../Problems/Graphs/README.md)

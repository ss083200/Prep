# Detect Cycle — Directed/Undirected Graph

**Pattern:** DFS / BFS / DSU  
**Difficulty:** Medium  
**Companies:** Amazon, Microsoft, Google  
**Link:** [GFG - Directed](https://www.geeksforgeeks.org/problems/detect-cycle-in-a-directed-graph/1) / [GFG - Undirected](https://www.geeksforgeeks.org/problems/detect-cycle-in-an-undirected-graph/1)

---

## Problem Statement

### Undirected Graph
Given an undirected graph with V vertices and E edges, check whether it contains any cycle.

### Directed Graph
Given a directed graph with V vertices and E edges, check whether it contains any cycle.

---

## Intuition

> **🔑 Undirected: "If DFS visits an already-visited node that's NOT the parent → cycle."**  
> **🔑 Directed: "If DFS visits a node that's currently IN the recursion stack (IN_PROGRESS) → back edge → cycle."**

```
╔═══════════════════════════════════════════════════════════════════╗
║  UNDIRECTED vs DIRECTED — KEY DIFFERENCE                          ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  UNDIRECTED: 1 — 2 — 3 — 1  (cycle)                             ║
║    DFS from 1: visit 2, visit 3, see 1 (visited, NOT parent) ✓  ║
║                                                                   ║
║  DIRECTED:  1 → 2 → 3 → 1  (cycle)                              ║
║    Need 3 states: UNVISITED, IN_PROGRESS, DONE                   ║
║    If we reach IN_PROGRESS node → back edge → cycle              ║
║    If we reach DONE node → cross edge → NOT a cycle              ║
║                                                                   ║
║  Why 3 states for directed?                                       ║
║    1 → 2 → 3                                                    ║
║    1 → 3                                                         ║
║    When processing 1→3, node 3 is DONE (from 1→2→3 path)       ║
║    This is NOT a cycle! Just two paths to same node.             ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Undirected — DFS with Parent Tracking

```cpp
bool hasCycleDFS(int node, int parent, vector<vector<int>>& adj, vector<bool>& visited) {
    visited[node] = true;
    
    for (int neighbor : adj[node]) {
        if (!visited[neighbor]) {
            if (hasCycleDFS(neighbor, node, adj, visited)) return true;
        }
        else if (neighbor != parent) {
            return true;  // Visited and not parent → cycle!
        }
    }
    return false;
}

bool isCyclic(int V, vector<vector<int>>& adj) {
    vector<bool> visited(V, false);
    for (int i = 0; i < V; i++) {
        if (!visited[i]) {
            if (hasCycleDFS(i, -1, adj, visited)) return true;
        }
    }
    return false;
}
```

## Undirected — BFS with Parent

```cpp
bool isCyclicBFS(int V, vector<vector<int>>& adj) {
    vector<bool> visited(V, false);
    
    for (int i = 0; i < V; i++) {
        if (visited[i]) continue;
        
        queue<pair<int,int>> q;  // {node, parent}
        q.push({i, -1});
        visited[i] = true;
        
        while (!q.empty()) {
            auto [node, parent] = q.front(); q.pop();
            for (int nb : adj[node]) {
                if (!visited[nb]) {
                    visited[nb] = true;
                    q.push({nb, node});
                } else if (nb != parent) {
                    return true;  // Cycle!
                }
            }
        }
    }
    return false;
}
```

## Directed — DFS with 3 States

```cpp
enum State { UNVISITED, IN_PROGRESS, DONE };

bool dfsCycle(int node, vector<vector<int>>& adj, vector<State>& state) {
    state[node] = IN_PROGRESS;
    
    for (int next : adj[node]) {
        if (state[next] == IN_PROGRESS) return true;   // Back edge → cycle!
        if (state[next] == UNVISITED) {
            if (dfsCycle(next, adj, state)) return true;
        }
        // DONE → skip (cross/forward edge, no cycle)
    }
    
    state[node] = DONE;
    return false;
}

bool isCyclic(int V, vector<vector<int>>& adj) {
    vector<State> state(V, UNVISITED);
    for (int i = 0; i < V; i++) {
        if (state[i] == UNVISITED) {
            if (dfsCycle(i, adj, state)) return true;
        }
    }
    return false;
}
```

## Directed — Kahn's (BFS Topological Sort)

```cpp
bool isCyclic(int V, vector<vector<int>>& adj) {
    vector<int> indegree(V, 0);
    for (int u = 0; u < V; u++)
        for (int v : adj[u])
            indegree[v]++;
    
    queue<int> q;
    for (int i = 0; i < V; i++)
        if (indegree[i] == 0) q.push(i);
    
    int processed = 0;
    while (!q.empty()) {
        int node = q.front(); q.pop();
        processed++;
        for (int next : adj[node])
            if (--indegree[next] == 0) q.push(next);
    }
    
    return processed != V;  // If not all processed → cycle exists
}
```

---

## Complexity

| Approach | Time | Space |
|----------|------|-------|
| DFS | O(V + E) | O(V) |
| BFS (Kahn's) | O(V + E) | O(V + E) |
| DSU (undirected only) | O(E × α(V)) | O(V) |

---

## Similar Problems
- [Course Schedule (LC #207)](https://leetcode.com/problems/course-schedule/) — directed cycle = impossible
- [Redundant Connection (LC #684)](https://leetcode.com/problems/redundant-connection/)
- [Graph Valid Tree (LC #261)](https://leetcode.com/problems/graph-valid-tree/)

## Related Patterns
- [Graph BFS/DFS](../../Patterns/19_Graph_BFS_DFS.md)
- [Union Find / DSU](../../Patterns/21_Union_Find_DSU.md)

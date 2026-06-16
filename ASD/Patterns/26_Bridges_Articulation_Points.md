# 26 — Bridges & Articulation Points (Tarjan)

> **Recognize me when:** in an **undirected** graph you must find **critical edges** (removing one disconnects the graph = a bridge) or **critical vertices** (removing one disconnects the graph = an articulation point). Tarjan's single DFS with discovery/low times finds all of them in O(V + E).

---

## The Idea

During DFS, track for each node:
- `disc[u]` — the time it was first discovered.
- `low[u]` — the lowest discovery time reachable from `u`'s subtree using tree edges plus **at most one** back edge.

An edge or vertex is "critical" when the subtree below it **cannot reach back** above its parent.

```mermaid
flowchart LR
    note["low[u] = min(disc[u], low[children], disc[back-edge targets]).<br/>If a child can't loop back above u → u is critical (and the edge is a bridge)."]
```

---

## Bridges (Critical Connections, LC #1192)

Edge `(u, v)` is a **bridge** if `low[v] > disc[u]` — the subtree rooted at `v` has no back edge reaching `u` or above, so removing the edge disconnects `v`'s subtree.

```cpp
int timer = 0;
vector<int> disc, low;
vector<vector<int>> bridges;

void dfsBridges(int node, int parent, vector<vector<int>>& adj) {
    disc[node] = low[node] = timer++;

    for (int neighbor : adj[node]) {
        if (neighbor == parent) {
            continue;  // don't go back along the same edge we came from
        }

        if (disc[neighbor] == -1) {
            // Tree edge: recurse into unvisited neighbor
            dfsBridges(neighbor, node, adj);
            low[node] = min(low[node], low[neighbor]);

            // If neighbor's subtree cannot reach node or above, this edge is a bridge
            if (low[neighbor] > disc[node]) {
                bridges.push_back({node, neighbor});
            }
        } else {
            // Back edge: neighbor already visited, update low
            low[node] = min(low[node], disc[neighbor]);
        }
    }
}

vector<vector<int>> criticalConnections(int numNodes, vector<vector<int>>& connections) {
    disc.assign(numNodes, -1);
    low.assign(numNodes, -1);

    // Build adjacency list
    vector<vector<int>> adj(numNodes);
    for (auto& edge : connections) {
        adj[edge[0]].push_back(edge[1]);
        adj[edge[1]].push_back(edge[0]);
    }

    // Run DFS from each unvisited node (handles disconnected graphs)
    for (int i = 0; i < numNodes; i++) {
        if (disc[i] == -1) {
            dfsBridges(i, -1, adj);
        }
    }

    return bridges;
}
```

```mermaid
flowchart TD
    Tree["tree edge u→v"] --> Rec["recurse, update low[u]=min(low[u],low[v])"]
    Rec --> Bridge{"low[v] > disc[u]?"}
    Bridge -->|yes| B["(u,v) is a BRIDGE"]
    Bridge -->|no| Cont["part of a cycle, not a bridge"]
```

> **Bridge condition `low[v] > disc[u]` (strict):** the subtree has no alternative route back. For articulation points the condition is `low[v] >= disc[u]` (non-strict) — the subtle but crucial difference.

---

## Articulation Points (Cut Vertices)

A non-root vertex `u` is an articulation point if **some child `v`** has `low[v] >= disc[u]` (its subtree can't bypass `u`). The **root** is an articulation point iff it has **more than one DFS child**.

```cpp
int timer = 0;
vector<int> disc, low;
vector<bool> isArticulationPoint;

void dfsAP(int node, int parent, vector<vector<int>>& adj) {
    disc[node] = low[node] = timer++;
    int childCount = 0;

    for (int neighbor : adj[node]) {
        if (neighbor == parent) {
            continue;
        }

        if (disc[neighbor] == -1) {
            // Tree edge: this is a DFS child
            childCount++;
            dfsAP(neighbor, node, adj);
            low[node] = min(low[node], low[neighbor]);

            // Non-root condition: child's subtree can't bypass this node
            if (parent != -1 && low[neighbor] >= disc[node]) {
                isArticulationPoint[node] = true;
            }
        } else {
            // Back edge: update low with neighbor's discovery time
            low[node] = min(low[node], disc[neighbor]);
        }
    }

    // Root special case: AP if it has more than one DFS child
    if (parent == -1 && childCount > 1) {
        isArticulationPoint[node] = true;
    }
}
```

```mermaid
flowchart LR
    note["Non-root u is a cut vertex if any child v has low[v] >= disc[u].<br/>Root is a cut vertex iff it has ≥ 2 DFS children."]
```

---

## Bridge vs Articulation Point — Side by Side

| | Bridge (edge) | Articulation Point (vertex) |
|---|---|---|
| Condition (non-root) | `low[v] > disc[u]` | `low[v] >= disc[u]` |
| Root special case | none | AP iff > 1 child |
| Removing it | disconnects graph | disconnects graph |
| Use | critical links, network reliability | critical routers/servers |

---

## Recognition Signals

- "Critical connections / critical edges whose removal disconnects the network."
- "Find all bridges / cut edges in an undirected graph."
- "Articulation points / cut vertices."
- "Minimum number of edges to make a graph 2-edge-connected" (uses bridges).
- Network reliability / single-point-of-failure analysis.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Critical Connections in a Network (LC #1192) | Hard | Bridges |
| Articulation Points (GFG) | Hard | Cut vertices |
| Minimize Malware Spread (LC #924/#928) | Hard | Component + cut analysis |

---

## Related Files
- Patterns: [SCC (Tarjan/Kosaraju)](25_SCC_Tarjan_Kosaraju.md), [Graph BFS/DFS](19_Graph_BFS_DFS.md), [Union-Find (DSU)](21_Union_Find_DSU.md)
- Concepts: [Graphs](../Concepts/Graphs.md)
- Problems: [Graphs](../Problems/Graphs/README.md)

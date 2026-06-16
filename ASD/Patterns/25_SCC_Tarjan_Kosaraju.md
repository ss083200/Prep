# 25 — Strongly Connected Components (Tarjan & Kosaraju)

> **Recognize me when:** in a **directed** graph you must find maximal groups where **every node reaches every other** (mutual reachability), condense cycles into super-nodes, or analyze module/dependency cycles. Tarjan and Kosaraju both find all SCCs in O(V + E).

---

## The Idea

A **Strongly Connected Component (SCC)** is a maximal set of vertices where each vertex can reach every other (and back). Collapsing each SCC into one node yields a **DAG** (the condensation graph).

```mermaid
flowchart LR
    subgraph SCC1
    A((A)) --> B((B)) --> C((C)) --> A
    end
    subgraph SCC2
    D((D)) --> E((E)) --> D
    end
    C --> D
    note["{A,B,C} and {D,E} are SCCs. Condensed graph: SCC1 → SCC2 (a DAG)."]
```

---

## Kosaraju's Algorithm — Two Passes

1. DFS the graph, pushing nodes onto a stack in **finish order**.
2. DFS the **transposed** graph (all edges reversed) in reverse finish order — each DFS tree is one SCC.

```mermaid
flowchart TD
    P1["Pass 1: DFS original, record finish order"] --> Rev["Reverse all edges"]
    Rev --> P2["Pass 2: DFS in reverse finish order on transposed graph"]
    P2 --> Out["each DFS forest tree = one SCC"]
```

```cpp
// Pass 1: DFS on original graph, record finish order
void dfsForward(int node, vector<vector<int>>& adj, vector<bool>& visited, vector<int>& finishOrder) {
    visited[node] = true;
    for (int neighbor : adj[node]) {
        if (!visited[neighbor]) {
            dfsForward(neighbor, adj, visited, finishOrder);
        }
    }
    finishOrder.push_back(node);  // node finishes after all descendants
}

// Pass 2: DFS on reversed graph, collect one SCC
void dfsReverse(int node, vector<vector<int>>& reverseAdj, vector<bool>& visited, vector<int>& component) {
    visited[node] = true;
    component.push_back(node);
    for (int neighbor : reverseAdj[node]) {
        if (!visited[neighbor]) {
            dfsReverse(neighbor, reverseAdj, visited, component);
        }
    }
}

vector<vector<int>> kosaraju(int numNodes, vector<vector<int>>& adj) {
    // Build the reverse (transposed) graph
    vector<vector<int>> reverseAdj(numNodes);
    for (int node = 0; node < numNodes; node++) {
        for (int neighbor : adj[node]) {
            reverseAdj[neighbor].push_back(node);
        }
    }

    // Pass 1: DFS on original graph to get finish order
    vector<bool> visited(numNodes, false);
    vector<int> finishOrder;
    for (int i = 0; i < numNodes; i++) {
        if (!visited[i]) {
            dfsForward(i, adj, visited, finishOrder);
        }
    }

    // Pass 2: Process nodes in reverse finish order on transposed graph
    fill(visited.begin(), visited.end(), false);
    vector<vector<int>> allSCCs;

    for (int i = numNodes - 1; i >= 0; i--) {
        int node = finishOrder[i];
        if (!visited[node]) {
            vector<int> component;
            dfsReverse(node, reverseAdj, visited, component);
            allSCCs.push_back(component);
        }
    }

    return allSCCs;
}
```

---

## Tarjan's Algorithm — One Pass

Single DFS tracking each node's `disc` (discovery time) and `low` (lowest disc reachable). A node with `low == disc` is an SCC root; pop the stack down to it.

```cpp
int timer = 0;
vector<int> disc, low;
vector<bool> onStack;
stack<int> nodeStack;
vector<vector<int>> allSCCs;

void tarjan(int node, vector<vector<int>>& adj) {
    disc[node] = low[node] = timer++;
    nodeStack.push(node);
    onStack[node] = true;

    for (int neighbor : adj[node]) {
        if (disc[neighbor] == -1) {
            // Unvisited: tree edge — recurse and update low
            tarjan(neighbor, adj);
            low[node] = min(low[node], low[neighbor]);
        } else if (onStack[neighbor]) {
            // Back edge to a node still in the current SCC candidate
            low[node] = min(low[node], disc[neighbor]);
        }
    }

    // If low equals disc, this node is the ROOT of an SCC
    if (low[node] == disc[node]) {
        vector<int> component;
        while (true) {
            int top = nodeStack.top();
            nodeStack.pop();
            onStack[top] = false;
            component.push_back(top);
            if (top == node) break;
        }
        allSCCs.push_back(component);
    }
}
```

```mermaid
flowchart LR
    note["low[u] = lowest discovery time reachable from u's subtree (incl. back edges).<br/>If low[u] == disc[u], u roots an SCC → pop stack to u."]
```

> **Tarjan vs Kosaraju:** Tarjan is one DFS (slightly faster, no transpose) but trickier; Kosaraju is two simple DFS passes and easier to remember. Both O(V+E).

---

## Application — Critical Connections / Bridges (related)

The same `disc`/`low` machinery finds **bridges** and **articulation points** in undirected graphs (see [Bridges & Articulation Points](26_Bridges_Articulation_Points.md)). SCC condensation is also used in **2-SAT** solving.

---

## Recognition Signals

- "Strongly connected components" / "mutually reachable groups" in a directed graph.
- "Condense the graph" / "minimum nodes to make graph strongly connected."
- "2-SAT" satisfiability (implication graph → SCC).
- "Find cycles / cyclic dependencies" in directed module graphs.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Critical Connections in a Network (LC #1192) | Hard | Tarjan bridges |
| Strongly Connected Components (GFG) | Hard | Kosaraju/Tarjan |
| Number of SCCs / condensation | Hard | SCC |
| Checking Existence of Edge Length Limited Paths (LC #1697) | Hard | (DSU offline; related) |

---

## Related Files
- Patterns: [Bridges & Articulation Points](26_Bridges_Articulation_Points.md), [Topological Sort](20_Topological_Sort.md), [Graph BFS/DFS](19_Graph_BFS_DFS.md)
- Concepts: [Graphs](../Concepts/Graphs.md)
- Problems: [Graphs](../Problems/Graphs/README.md)

# 20 — Topological Sort

> **Recognize me when:** you must **order tasks with dependencies** ("must do X before Y"), detect whether such an ordering is even possible (cycle = impossible), or process a **DAG** in dependency order. Two approaches — Kahn's BFS (in-degrees) and DFS post-order — both O(V + E).

---

## The Idea

A **topological order** lists vertices so every directed edge `u → v` has `u` before `v`. It exists **iff the graph is a DAG** (no cycle).

```mermaid
flowchart LR
    A["A"] --> B["B"]
    A --> C["C"]
    B --> D["D"]
    C --> D
    note["Valid order: A, B, C, D (or A, C, B, D).<br/>A before B/C; B,C before D."]
```

---

## Approach 1 — Kahn's Algorithm (BFS on in-degrees)

Repeatedly remove nodes with **in-degree 0** (no remaining prerequisites). If you can't remove all nodes, a cycle exists.

```mermaid
flowchart TD
    Init["compute in-degree of every node"] --> Q["enqueue all in-degree-0 nodes"]
    Q --> Pop["pop u → append to order"]
    Pop --> Dec["for each u→v: in-degree[v]--; if 0, enqueue v"]
    Dec --> Check{"queue empty?"}
    Check -->|no| Pop
    Check -->|yes| Done{"order has all V nodes?"}
    Done -->|yes| Valid["topological order"]
    Done -->|no| Cycle["cycle detected"]
```

```cpp
// Course Schedule II (LC #210): return a valid order, or empty if impossible.
vector<int> findOrder(int numCourses, vector<vector<int>>& prereq) {
    vector<vector<int>> adj(numCourses);
    vector<int> inDegree(numCourses, 0);

    // Build graph: prereq[1] must come before prereq[0]
    for (auto& pair : prereq) {
        adj[pair[1]].push_back(pair[0]);
        inDegree[pair[0]]++;
    }

    // Start with all courses that have no prerequisites
    queue<int> ready;
    for (int i = 0; i < numCourses; i++) {
        if (inDegree[i] == 0) ready.push(i);
    }

    vector<int> order;
    while (!ready.empty()) {
        int course = ready.front();
        ready.pop();
        order.push_back(course);

        // "Taking" this course reduces in-degree of dependent courses
        for (int dependent : adj[course]) {
            if (--inDegree[dependent] == 0) {
                ready.push(dependent);  // all prereqs now satisfied
            }
        }
    }

    // If we couldn't process all courses, there's a cycle
    return (int)order.size() == numCourses ? order : vector<int>{};
}
```

> **Cycle detection for free:** if Kahn's processes fewer than V nodes, the leftover nodes are stuck in a cycle. This is the cleanest way to answer "can all courses be finished?"

---

## Approach 2 — DFS Post-Order

Finish a node (all its descendants done) then **prepend** it. The reversed finish order is a valid topological sort. Use 3-color marking to detect cycles.

```cpp
// 0=unvisited, 1=in-progress(gray), 2=done(black)
bool dfs(int node, vector<vector<int>>& adj, vector<int>& color, vector<int>& order) {
    color[node] = 1;  // mark as in-progress

    for (int neighbor : adj[node]) {
        if (color[neighbor] == 1) return false;   // back edge → cycle!
        if (color[neighbor] == 0 && !dfs(neighbor, adj, color, order)) {
            return false;
        }
    }

    color[node] = 2;          // fully processed
    order.push_back(node);    // finished → add (reverse later)
    return true;
}

vector<int> topoSortDFS(int numNodes, vector<vector<int>>& adj) {
    vector<int> color(numNodes, 0), order;

    for (int i = 0; i < numNodes; i++) {
        if (color[i] == 0 && !dfs(i, adj, color, order)) {
            return {};  // cycle detected
        }
    }

    reverse(order.begin(), order.end());
    return order;
}
```

---

## Worked Example — Alien Dictionary (LC #269)

Given words sorted in an unknown alphabet, derive the letter order. Build edges from the **first differing character** between adjacent words, then topologically sort the letters.

```mermaid
flowchart LR
    note["Compare adjacent words; first differing char gives an edge (c1 → c2).<br/>Topo-sort the 26-letter graph. Cycle ⇒ invalid ordering."]
```

This is the canonical "build the graph from constraints, then topo-sort" problem.

---

## Recognition Signals

- "Course schedule / can finish all tasks / task ordering with prerequisites."
- "Build order / compilation order / dependency resolution."
- "Alien dictionary" / derive ordering from constraints.
- "Detect a cycle in a **directed** graph."
- DAG + "longest path / count paths" → topo order then DP ([Graph DP](27_Graph_DP.md)).

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Course Schedule (LC #207) | Medium | Cycle check |
| Course Schedule II (LC #210) | Medium | Return order |
| Minimum Height Trees (LC #310) | Medium | Trim leaves (topo-like) |
| Alien Dictionary (LC #269) | Hard | Build graph + topo |
| Parallel Courses (LC #1136) | Medium | Topo levels |
| Sequence Reconstruction (LC #444) | Medium | Unique topo order |

---

## Related Files
- Patterns: [Graph BFS/DFS](19_Graph_BFS_DFS.md), [Graph DP](27_Graph_DP.md)
- Concepts: [Graphs](../Concepts/Graphs.md)
- Problems: [Graphs](../Problems/Graphs/README.md)

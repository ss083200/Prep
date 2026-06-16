# 27 — Graph DP (DP on DAGs)

> **Recognize me when:** you need to **count paths**, find the **longest/shortest path**, or accumulate values over a **Directed Acyclic Graph** — or a grid/matrix that's implicitly a DAG. Process nodes in **topological order** so each node's answer uses already-finalized predecessors. O(V + E).

---

## The Idea

In a DAG there are no cycles, so subproblems have a clear dependency order. Compute `dp[node]` after **all its predecessors** are done — exactly the topological order (or memoized DFS).

```mermaid
flowchart LR
    A["A"] --> B["B"]
    A --> C["C"]
    B --> D["D"]
    C --> D
    note["dp[D] needs dp[B] and dp[C].<br/>Topo order A,B,C,D guarantees predecessors finished first."]
```

> **Why DAG + DP:** the "no overlapping subproblems → can't cache" worry vanishes because the DAG structure *is* the subproblem DAG. Cycles would make `dp` ill-defined; acyclicity makes it well-founded.

---

## Pattern A — Longest Path in a DAG

The general longest-path problem is NP-hard, but on a **DAG** it's linear: relax edges in topological order.

```cpp
int longestPath(int numNodes, vector<vector<int>>& adj) {
    // Compute in-degrees for Kahn's topological order
    vector<int> inDegree(numNodes, 0);
    for (int node = 0; node < numNodes; node++) {
        for (int neighbor : adj[node]) {
            inDegree[neighbor]++;
        }
    }

    // Start with all nodes that have no incoming edges
    queue<int> ready;
    for (int i = 0; i < numNodes; i++) {
        if (inDegree[i] == 0) ready.push(i);
    }

    vector<int> dp(numNodes, 0);  // longest path ending at each node
    int longestPathLen = 0;

    while (!ready.empty()) {
        int node = ready.front();
        ready.pop();

        for (int neighbor : adj[node]) {
            // Try extending the path through this node
            dp[neighbor] = max(dp[neighbor], dp[node] + 1);
            longestPathLen = max(longestPathLen, dp[neighbor]);

            if (--inDegree[neighbor] == 0) {
                ready.push(neighbor);
            }
        }
    }

    return longestPathLen;
}
```

---

## Pattern B — Memoized DFS on an Implicit DAG

When the DAG is implicit (e.g. a matrix where you may only move to larger neighbors), DFS + memo is cleanest. **Longest Increasing Path in a Matrix (LC #329):**

```cpp
int longestIncreasingPath(vector<vector<int>>& mat) {
    int rows = mat.size(), cols = mat[0].size();
    vector<vector<int>> memo(rows, vector<int>(cols, 0));
    int dx[] = {-1, 1, 0, 0}, dy[] = {0, 0, -1, 1};

    function<int(int,int)> dfs = [&](int row, int col) -> int {
        if (memo[row][col]) return memo[row][col];

        int longestFromHere = 1;  // at minimum, the cell itself

        for (int d = 0; d < 4; d++) {
            int newRow = row + dx[d];
            int newCol = col + dy[d];

            // Only move to cells with strictly larger values (makes it a DAG)
            if (newRow >= 0 && newRow < rows && newCol >= 0 && newCol < cols
                && mat[newRow][newCol] > mat[row][col]) {
                longestFromHere = max(longestFromHere, 1 + dfs(newRow, newCol));
            }
        }

        return memo[row][col] = longestFromHere;
    };

    int answer = 0;
    for (int row = 0; row < rows; row++) {
        for (int col = 0; col < cols; col++) {
            answer = max(answer, dfs(row, col));
        }
    }
    return answer;
}
```

```mermaid
flowchart LR
    note["'Move only to a strictly larger cell' makes the grid a DAG (no cycles).<br/>memo[r][c] caches the longest increasing path starting here."]
```

---

## Pattern C — Counting Paths in a DAG

`paths[v] = Σ paths[u]` over all predecessors `u` (or successors, depending on direction). Process in topo order.

```cpp
// Number of distinct paths from src to dst in a DAG
int countPaths(int n, int src, int dst, vector<vector<int>>& adj) {
    vector<int> memo(n, -1);
    function<int(int)> dfs = [&](int u) -> int {
        if (u == dst) return 1;
        if (memo[u] != -1) return memo[u];
        int total = 0;
        for (int v : adj[u]) total += dfs(v);
        return memo[u] = total;
    };
    return dfs(src);
}
```

Related: LC #1976 (Number of Ways to Arrive at Destination) combines Dijkstra with path counting on the shortest-path DAG.

---

## Recognition Signals

- "Longest path / longest increasing path" in a DAG or matrix.
- "Number of ways / count paths" from A to B in a DAG.
- "Process tasks in dependency order and accumulate a value."
- "Parallel courses / minimum semesters" (topo levels + DP).
- Shortest path in a DAG (relax in topo order — handles negative weights too).

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Longest Increasing Path in a Matrix (LC #329) | Hard | Memo DFS on DAG |
| Course Schedule III / Parallel Courses (LC #1136) | Medium | Topo + DP |
| Number of Ways to Arrive at Destination (LC #1976) | Medium | Shortest-path DAG counting |
| All Paths From Source to Target (LC #797) | Medium | DAG path enumeration |
| Largest Color Value in a Directed Graph (LC #1857) | Hard | Topo + DP over colors |

---

## Related Files
- Patterns: [Topological Sort](20_Topological_Sort.md), [Shortest Path](23_Shortest_Path.md), [2D DP / Grid](50_DP_Grid_Matrix.md)
- Concepts: [Graphs](../Concepts/Graphs.md), [Dynamic Programming Concepts](../Concepts/Dynamic_Programming_Concepts.md)
- Problems: [Graphs](../Problems/Graphs/README.md)

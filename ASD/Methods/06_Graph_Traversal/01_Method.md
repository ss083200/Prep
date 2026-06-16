# Graph Traversal Patterns — The Method

> **When to use:** Problems involving nodes and edges — shortest path, connectivity, cycle detection, ordering dependencies, level-by-level processing.

---

## The Core Algorithms

```
╔════════════════════════════════════════════════════════════════════════╗
║  BFS (Breadth-First Search):                                          ║
║    • Uses QUEUE (FIFO)                                                ║
║    • Explores level by level                                         ║
║    • Finds SHORTEST PATH in unweighted graphs                        ║
║    • O(V + E) time, O(V) space                                       ║
║                                                                        ║
║  DFS (Depth-First Search):                                            ║
║    • Uses STACK or RECURSION                                          ║
║    • Explores as deep as possible first                              ║
║    • Finds connected components, cycles, topological order           ║
║    • O(V + E) time, O(V) space                                       ║
║                                                                        ║
║  When to use which:                                                   ║
║    BFS → shortest path, level-order, minimum steps                   ║
║    DFS → connectivity, paths, cycles, topological sort               ║
╚════════════════════════════════════════════════════════════════════════╝
```

---

## Decision Framework

```mermaid
flowchart TD
    A["Graph Problem"] --> B{"What to find?"}
    B -->|"Shortest path<br/>(unweighted)"| C["BFS"]
    B -->|"Shortest path<br/>(weighted)"| D["Dijkstra / Bellman-Ford"]
    B -->|"Connected components"| E["DFS / Union-Find"]
    B -->|"Cycle detection"| F{"Directed or<br/>undirected?"}
    F -->|"Directed"| G["DFS with colors<br/>or Topological Sort"]
    F -->|"Undirected"| H["DFS with parent<br/>or Union-Find"]
    B -->|"Ordering dependencies"| I["Topological Sort<br/>(BFS Kahn's or DFS)"]
    B -->|"Minimum steps/transforms"| J["BFS (each step = 1 edge)"]
    B -->|"All paths"| K["DFS + backtracking"]
```

---

## Template 1: BFS — Shortest Path / Level Order

```cpp
int bfs(graph, start, target) {
    queue<int> q;
    unordered_set<int> visited;
    
    q.push(start);
    visited.insert(start);
    int level = 0;
    
    while (!q.empty()) {
        int size = q.size();  // process one level at a time
        
        for (int i = 0; i < size; i++) {
            int node = q.front(); q.pop();
            
            if (node == target) return level;
            
            for (int neighbor : graph[node]) {
                if (!visited.count(neighbor)) {
                    visited.insert(neighbor);
                    q.push(neighbor);
                }
            }
        }
        level++;
    }
    
    return -1;  // not reachable
}
```

## Template 2: DFS — Recursion

```cpp
void dfs(int node, vector<vector<int>>& graph, vector<bool>& visited) {
    visited[node] = true;
    
    for (int neighbor : graph[node]) {
        if (!visited[neighbor]) {
            dfs(neighbor, graph, visited);
        }
    }
}
```

## Template 3: Topological Sort — Kahn's Algorithm (BFS)

```cpp
vector<int> topologicalSort(int n, vector<vector<int>>& graph) {
    vector<int> indegree(n, 0);
    for (int u = 0; u < n; u++)
        for (int v : graph[u])
            indegree[v]++;
    
    queue<int> q;
    for (int i = 0; i < n; i++)
        if (indegree[i] == 0) q.push(i);
    
    vector<int> order;
    while (!q.empty()) {
        int node = q.front(); q.pop();
        order.push_back(node);
        
        for (int neighbor : graph[node]) {
            if (--indegree[neighbor] == 0) {
                q.push(neighbor);
            }
        }
    }
    
    // If order.size() < n → cycle exists!
    return order;
}
```

---

## Example 1: Number of Islands (LC 200) — BFS/DFS on Grid

**Problem:** Count connected components of '1's in a grid.

```cpp
int numIslands(vector<vector<char>>& grid) {
    int m = grid.size(), n = grid[0].size();
    int islands = 0;
    
    function<void(int, int)> dfs = [&](int r, int c) {
        if (r < 0 || r >= m || c < 0 || c >= n || grid[r][c] != '1') return;
        
        grid[r][c] = '0';  // mark visited (sink the island)
        dfs(r + 1, c);
        dfs(r - 1, c);
        dfs(r, c + 1);
        dfs(r, c - 1);
    };
    
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            if (grid[i][j] == '1') {
                islands++;
                dfs(i, j);
            }
        }
    }
    
    return islands;
}
```

**Link:** [Problem](../Problems/Graphs/Number_of_Islands.md)

---

## Example 2: Word Ladder (LC 127) — BFS Shortest Transformation

**Problem:** Transform one word to another, changing one letter at a time, minimum steps.

**Key insight:** Each word is a node, edge exists if words differ by one letter. BFS = shortest path.

```cpp
int ladderLength(string beginWord, string endWord, vector<string>& wordList) {
    unordered_set<string> wordSet(wordList.begin(), wordList.end());
    if (!wordSet.count(endWord)) return 0;
    
    queue<string> q;
    q.push(beginWord);
    wordSet.erase(beginWord);
    int steps = 1;
    
    while (!q.empty()) {
        int size = q.size();
        for (int i = 0; i < size; i++) {
            string word = q.front(); q.pop();
            
            // Try changing each position to each letter
            for (int j = 0; j < word.size(); j++) {
                char original = word[j];
                for (char c = 'a'; c <= 'z'; c++) {
                    if (c == original) continue;
                    word[j] = c;
                    
                    if (word == endWord) return steps + 1;
                    
                    if (wordSet.count(word)) {
                        wordSet.erase(word);  // mark visited
                        q.push(word);
                    }
                }
                word[j] = original;  // restore
            }
        }
        steps++;
    }
    
    return 0;
}
```

**Link:** [Problem](../Problems/Graphs/Word_Ladder.md)

---

## Example 3: Course Schedule II (LC 210) — Topological Sort

**Problem:** Find valid course order given prerequisites.

```cpp
vector<int> findOrder(int numCourses, vector<vector<int>>& prerequisites) {
    vector<vector<int>> graph(numCourses);
    vector<int> indegree(numCourses, 0);
    
    for (auto& p : prerequisites) {
        graph[p[1]].push_back(p[0]);  // p[1] → p[0]
        indegree[p[0]]++;
    }
    
    queue<int> q;
    for (int i = 0; i < numCourses; i++)
        if (indegree[i] == 0) q.push(i);
    
    vector<int> order;
    while (!q.empty()) {
        int course = q.front(); q.pop();
        order.push_back(course);
        
        for (int next : graph[course]) {
            if (--indegree[next] == 0) q.push(next);
        }
    }
    
    return order.size() == numCourses ? order : vector<int>{};
}
```

**Link:** [Problem](../Problems/Graphs/Course_Schedule_II.md) | [Pattern](../Patterns/19_Topological_Sort.md)

---

## Example 4: Clone Graph (LC 133) — BFS/DFS with HashMap

```cpp
Node* cloneGraph(Node* node) {
    if (!node) return nullptr;
    
    unordered_map<Node*, Node*> cloned;  // old → new mapping
    queue<Node*> q;
    
    cloned[node] = new Node(node->val);
    q.push(node);
    
    while (!q.empty()) {
        Node* curr = q.front(); q.pop();
        
        for (Node* neighbor : curr->neighbors) {
            if (!cloned.count(neighbor)) {
                cloned[neighbor] = new Node(neighbor->val);
                q.push(neighbor);
            }
            cloned[curr]->neighbors.push_back(cloned[neighbor]);
        }
    }
    
    return cloned[node];
}
```

---

## Example 5: Dijkstra — Shortest Path in Weighted Graph

**Problem:** Find shortest path from source to all nodes (non-negative weights).

```cpp
vector<int> dijkstra(int n, vector<vector<pair<int,int>>>& graph, int src) {
    vector<int> dist(n, INT_MAX);
    // min-heap: {distance, node}
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<>> pq;
    
    dist[src] = 0;
    pq.push({0, src});
    
    while (!pq.empty()) {
        auto [d, u] = pq.top(); pq.pop();
        
        if (d > dist[u]) continue;  // skip outdated entries
        
        for (auto [v, weight] : graph[u]) {
            if (dist[u] + weight < dist[v]) {
                dist[v] = dist[u] + weight;
                pq.push({dist[v], v});
            }
        }
    }
    
    return dist;
}
```

**Time:** O((V + E) log V) with binary heap.

**Link:** [Pattern](../Patterns/20_Shortest_Path_Algorithms.md)

---

## Example 6: Detect Cycle in Directed Graph — DFS with 3 Colors

```cpp
bool hasCycle(int n, vector<vector<int>>& graph) {
    // 0 = white (unvisited), 1 = gray (in current path), 2 = black (done)
    vector<int> color(n, 0);
    
    function<bool(int)> dfs = [&](int u) -> bool {
        color[u] = 1;  // start processing
        
        for (int v : graph[u]) {
            if (color[v] == 1) return true;   // back edge → cycle!
            if (color[v] == 0 && dfs(v)) return true;
        }
        
        color[u] = 2;  // done processing
        return false;
    };
    
    for (int i = 0; i < n; i++)
        if (color[i] == 0 && dfs(i)) return true;
    
    return false;
}
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  THE THREE COLORS:                                                    ║
║                                                                        ║
║  WHITE (0): Not yet discovered                                       ║
║  GRAY (1):  Currently being explored (on the current DFS path)       ║
║  BLACK (2): Fully explored (all descendants done)                    ║
║                                                                        ║
║  A GRAY→GRAY edge means we found a node on our current path         ║
║  → that's a CYCLE!                                                   ║
║                                                                        ║
║  A GRAY→BLACK edge is just a cross/forward edge — no cycle.         ║
╚════════════════════════════════════════════════════════════════════════╝
```

---

## Multi-Source BFS Pattern

Used when: Multiple starting points, find minimum distance from ANY source.

```cpp
// Example: 01 Matrix (LC 542) — distance of each cell to nearest 0
vector<vector<int>> updateMatrix(vector<vector<int>>& mat) {
    int m = mat.size(), n = mat[0].size();
    vector<vector<int>> dist(m, vector<int>(n, INT_MAX));
    queue<pair<int,int>> q;
    
    // Add ALL sources (0-cells) at once
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++)
            if (mat[i][j] == 0) {
                dist[i][j] = 0;
                q.push({i, j});
            }
    
    // BFS from all sources simultaneously
    int dirs[4][2] = {{1,0},{-1,0},{0,1},{0,-1}};
    while (!q.empty()) {
        auto [r, c] = q.front(); q.pop();
        for (auto& d : dirs) {
            int nr = r + d[0], nc = c + d[1];
            if (nr >= 0 && nr < m && nc >= 0 && nc < n && dist[nr][nc] > dist[r][c] + 1) {
                dist[nr][nc] = dist[r][c] + 1;
                q.push({nr, nc});
            }
        }
    }
    
    return dist;
}
```

---

## When to Use Which Algorithm

| Scenario | Algorithm | Why |
|----------|-----------|-----|
| Shortest path (unweighted) | BFS | Each edge = 1 step |
| Shortest path (weighted, no negative) | Dijkstra | Greedy + priority queue |
| Shortest path (negative weights) | Bellman-Ford | Relaxes all edges V-1 times |
| All-pairs shortest path | Floyd-Warshall | O(V³) DP |
| Connected components | DFS / Union-Find | Traverse all reachable |
| Cycle (directed) | DFS 3-color / Topo sort | Gray-to-gray edge |
| Cycle (undirected) | DFS with parent / Union-Find | Back edge to non-parent |
| Dependency order | Topological Sort | Kahn's BFS or DFS post-order |
| MST | Kruskal / Prim | Greedy edge/vertex selection |
| Level-order processing | BFS | Queue + level size |

---

## Problem List for Graphs

| Problem | Algorithm | Key Idea | Link |
|---------|-----------|----------|------|
| Number of Islands | DFS/BFS on grid | Sink visited cells | [Problem](../Problems/Graphs/Number_of_Islands.md) |
| Word Ladder | BFS | Each transformation = 1 step | [Problem](../Problems/Graphs/Word_Ladder.md) |
| Course Schedule | Topological Sort | Detect cycle in prereqs | [Problem](../Problems/Graphs/Course_Schedule.md) |
| Clone Graph | BFS/DFS + map | Old→new mapping | [Problem](../Problems/Graphs/Clone_Graph.md) |
| Pacific Atlantic Water Flow | Multi-source DFS | Start from edges inward | [Problem](../Problems/Graphs/Pacific_Atlantic.md) |
| Rotting Oranges | Multi-source BFS | All rotten at once | [Problem](../Problems/Graphs/Rotting_Oranges.md) |
| Network Delay Time | Dijkstra | Min time to reach all nodes | [Problem](../Problems/Graphs/Network_Delay_Time.md) |
| Alien Dictionary | Topological Sort | Compare adjacent words | [Problem](../Problems/Graphs/Alien_Dictionary.md) |
| Graph Valid Tree | DFS/Union-Find | Connected + no cycle | [Problem](../Problems/Graphs/Graph_Valid_Tree.md) |
| Surrounded Regions | BFS from border | Mark border-connected 'O's | [Problem](../Problems/Graphs/Surrounded_Regions.md) |

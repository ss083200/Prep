# Bipartite Graph — LC #785

**Pattern:** BFS/DFS Graph Coloring  
**Difficulty:** Medium  
**Companies:** Amazon, Google  
**Link:** [LeetCode #785](https://leetcode.com/problems/is-graph-bipartite/)

---

## Problem Statement

Given an undirected graph represented as adjacency list, determine if it is bipartite. A graph is bipartite if nodes can be split into two groups such that every edge connects a node in one group to one in the other.

### Examples

```
Input:  graph = [[1,2,3],[0,2],[0,1,3],[0,2]]
Output: false (triangle 0-1-2 can't be 2-colored)

Input:  graph = [[1,3],[0,2],[1,3],[0,2]]
Output: true (Group A: {0,2}, Group B: {1,3})
```

---

## Intuition

> **🔑 Hook: "2-color the graph with BFS/DFS. If neighbor has same color → not bipartite. (No odd-length cycles = bipartite)"**

```
╔═══════════════════════════════════════════════════════════════╗
║  GRAPH COLORING — BFS/DFS                                     ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  Bipartite = can 2-color graph (no adjacent same-color)      ║
║            = no odd-length cycle                              ║
║                                                               ║
║  BFS/DFS: color node 0 as RED, all neighbors BLUE,           ║
║  all their neighbors RED, etc.                               ║
║  If we encounter an already-colored neighbor with SAME        ║
║  color → conflict → not bipartite                            ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

---

## Optimal — BFS

```cpp
bool isBipartite(vector<vector<int>>& graph) {
    int n = graph.size();
    vector<int> color(n, -1);  // -1 = uncolored, 0 or 1 = color
    
    for (int i = 0; i < n; i++) {
        if (color[i] != -1) continue;  // Already colored
        
        queue<int> q;
        q.push(i);
        color[i] = 0;
        
        while (!q.empty()) {
            int node = q.front(); q.pop();
            for (int nb : graph[node]) {
                if (color[nb] == -1) {
                    color[nb] = 1 - color[node];  // Opposite color
                    q.push(nb);
                } else if (color[nb] == color[node]) {
                    return false;  // Same color = conflict!
                }
            }
        }
    }
    
    return true;
}
```

---

## Complexity

| Approach | Time | Space |
|----------|------|-------|
| BFS/DFS | O(V + E) | O(V) |

---

## Similar Problems
- [Possible Bipartition (LC #886)](https://leetcode.com/problems/possible-bipartition/)
- [Graph Coloring](https://www.geeksforgeeks.org/problems/graph-coloring/1)

## Related Patterns
- [Graph BFS/DFS](../../Patterns/19_Graph_BFS_DFS.md)

# Network Delay Time — LC #743

**Pattern:** Dijkstra's Algorithm  
**Difficulty:** Medium  
**Companies:** Amazon, Google  
**Link:** [LeetCode #743](https://leetcode.com/problems/network-delay-time/)

---

## Problem Statement

You are given a network of `n` nodes, labeled from `1` to `n`. Given `times[i] = (ui, vi, wi)` — a directed edge from `ui` to `vi` with travel time `wi`. Given a starting node `k`, return the minimum time for all `n` nodes to receive the signal. Return `-1` if not all nodes are reachable.

### Examples

**Example 1:**
```
Input:  times = [[2,1,1],[2,3,1],[3,4,1]], n = 4, k = 2
Output: 2
```
```
    1 ←── 2 ──→ 3 ──→ 4
      (1)    (1)    (1)
    
Signal from node 2:
  t=0: node 2
  t=1: nodes 1, 3
  t=2: node 4
  
All reached at t=2 ✓
```

### Constraints
- `1 <= k <= n <= 100`
- `1 <= times.length <= 6000`
- `1 <= wi <= 100`

---

## Intuition

> **🔑 Hook: "Dijkstra from source k — find shortest path to every node. Answer = maximum of all shortest paths."**

This is the classic **single-source shortest path** problem. The time for ALL nodes to receive the signal = the longest shortest path from k (the last node to be reached).

```
╔═══════════════════════════════════════════════════════════════════╗
║  DIJKSTRA'S — GREEDY SHORTEST PATH                                ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  Key Idea: Always process the CLOSEST unvisited node next.       ║
║  Use a min-heap (priority queue) to efficiently find it.         ║
║                                                                   ║
║  From node 2:                                                    ║
║    dist = [INF, INF, 0, INF, INF]  (1-indexed)                  ║
║                                                                   ║
║  Process node 2 (dist=0):                                        ║
║    → node 1: dist[1] = min(INF, 0+1) = 1                       ║
║    → node 3: dist[3] = min(INF, 0+1) = 1                       ║
║                                                                   ║
║  Process node 1 (dist=1): no outgoing edges                      ║
║                                                                   ║
║  Process node 3 (dist=1):                                        ║
║    → node 4: dist[4] = min(INF, 1+1) = 2                       ║
║                                                                   ║
║  Process node 4 (dist=2): no outgoing edges                      ║
║                                                                   ║
║  dist = [_, 1, 0, 1, 2]                                         ║
║  Answer = max(1, 0, 1, 2) = 2 ✓                                 ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Optimal — Dijkstra's Algorithm

```cpp
int networkDelayTime(vector<vector<int>>& times, int n, int k) {
    // Build adjacency list: node → [(neighbor, weight)]
    vector<vector<pair<int,int>>> adj(n + 1);
    for (auto& t : times) {
        adj[t[0]].push_back({t[1], t[2]});
    }
    
    // dist[i] = shortest distance from k to i
    vector<int> dist(n + 1, INT_MAX);
    dist[k] = 0;
    
    // Min-heap: (distance, node)
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<>> pq;
    pq.push({0, k});
    
    while (!pq.empty()) {
        auto [d, u] = pq.top(); pq.pop();
        
        // Skip if we already found a shorter path to u
        if (d > dist[u]) continue;
        
        // Relax neighbors
        for (auto& [v, w] : adj[u]) {
            if (dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
                pq.push({dist[v], v});
            }
        }
    }
    
    // Answer = max of all shortest distances
    int ans = 0;
    for (int i = 1; i <= n; i++) {
        if (dist[i] == INT_MAX) return -1;  // Unreachable node
        ans = max(ans, dist[i]);
    }
    
    return ans;
}
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Dijkstra (min-heap) | O(E log V) | O(V + E) | E=edges, V=nodes |
| Bellman-Ford | O(V × E) | O(V) | Works with negative edges (not needed here) |

---

## Similar Problems
- [Cheapest Flights Within K Stops (LC #787)](https://leetcode.com/problems/cheapest-flights-within-k-stops/)
- [Path With Minimum Effort (LC #1631)](https://leetcode.com/problems/path-with-minimum-effort/)
- [Swim in Rising Water (LC #778)](https://leetcode.com/problems/swim-in-rising-water/)

## Related Patterns
- [Graph BFS/DFS](../../Patterns/19_Graph_BFS_DFS.md)

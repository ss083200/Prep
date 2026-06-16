# Cheapest Flights Within K Stops — LC #787

**Pattern:** Bellman-Ford / Modified BFS  
**Difficulty:** Medium  
**Companies:** Amazon, Google  
**Link:** [LeetCode #787](https://leetcode.com/problems/cheapest-flights-within-k-stops/)

---

## Problem Statement

There are `n` cities connected by flights. Given `flights[i] = [from, to, price]`, find the cheapest price from `src` to `dst` with at most `k` stops. Return `-1` if impossible.

### Examples

```
Input:  n=4, flights=[[0,1,100],[1,2,100],[2,0,100],[1,3,600],[2,3,200]], src=0, dst=3, k=1
Output: 700 (0→1→3, price=100+600=700)
Note: 0→1→2→3 costs 400 but uses 2 stops
```

### Constraints
- `1 <= n <= 100`
- `0 <= flights.length <= n*(n-1)/2`
- `0 <= k < n - 1`

---

## Intuition

> **🔑 Hook: "Modified Bellman-Ford — run exactly k+1 iterations (k stops = k+1 edges). Each iteration relaxes all edges using PREVIOUS iteration's distances (not current!)."**

Standard Dijkstra fails because it doesn't account for the "at most k stops" constraint (it might find a shorter path with more stops). Bellman-Ford with k+1 iterations naturally handles this.

```
╔═══════════════════════════════════════════════════════════════════╗
║  WHY BELLMAN-FORD WORKS WITH K STOPS                              ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  After iteration i, dist[] has shortest paths using ≤ i edges   ║
║  k stops = at most k+1 edges → run k+1 iterations              ║
║                                                                   ║
║  CRITICAL: Use a COPY of distances from previous iteration!      ║
║  Otherwise we might use paths from the current iteration         ║
║  (allowing more edges than intended)                             ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Optimal — Modified Bellman-Ford

```cpp
int findCheapestPrice(int n, vector<vector<int>>& flights, int src, int dst, int k) {
    vector<int> dist(n, INT_MAX);
    dist[src] = 0;
    
    // k stops = at most k+1 edges
    for (int i = 0; i <= k; i++) {
        vector<int> prev = dist;  // COPY! Use previous iteration's values
        
        for (auto& f : flights) {
            int u = f[0], v = f[1], w = f[2];
            if (prev[u] != INT_MAX) {
                dist[v] = min(dist[v], prev[u] + w);
            }
        }
    }
    
    return dist[dst] == INT_MAX ? -1 : dist[dst];
}
```

## Alternative — BFS with level tracking

```cpp
int findCheapestPrice(int n, vector<vector<int>>& flights, int src, int dst, int k) {
    vector<vector<pair<int,int>>> adj(n);
    for (auto& f : flights) adj[f[0]].push_back({f[1], f[2]});
    
    vector<int> dist(n, INT_MAX);
    dist[src] = 0;
    
    queue<pair<int,int>> q;  // {node, cost}
    q.push({src, 0});
    int stops = 0;
    
    while (!q.empty() && stops <= k) {
        int size = q.size();
        for (int i = 0; i < size; i++) {
            auto [node, cost] = q.front(); q.pop();
            for (auto& [next, price] : adj[node]) {
                if (cost + price < dist[next]) {
                    dist[next] = cost + price;
                    q.push({next, dist[next]});
                }
            }
        }
        stops++;
    }
    
    return dist[dst] == INT_MAX ? -1 : dist[dst];
}
```

---

## Complexity

| Approach | Time | Space |
|----------|------|-------|
| Bellman-Ford | O(K × E) | O(V) |
| BFS | O(K × E) | O(V) |

---

## Similar Problems
- [Network Delay Time (LC #743)](https://leetcode.com/problems/network-delay-time/)
- [Path With Minimum Effort (LC #1631)](https://leetcode.com/problems/path-with-minimum-effort/)

## Related Patterns
- [Graph BFS/DFS](../../Patterns/19_Graph_BFS_DFS.md)

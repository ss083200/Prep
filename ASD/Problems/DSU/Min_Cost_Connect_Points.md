# Min Cost to Connect All Points — LC #1584

**Pattern:** MST (Kruskal with DSU)  
**Difficulty:** Medium  
**Companies:** Amazon, Google  
**Link:** [LeetCode #1584](https://leetcode.com/problems/min-cost-to-connect-all-points/)

---

## Problem Statement

Given array of points, return minimum cost to connect all points. Cost between two points = Manhattan distance |xi-xj| + |yi-yj|. Connect all with minimum total edge cost.

---

## 🔑 Hook
> "Minimum Spanning Tree. Two approaches: Kruskal (sort edges + DSU) or Prim (priority queue from any node)."

---

## Approach 1 — Kruskal's with DSU — O(N² log N) ⭐

```cpp
int minCostConnectPoints(vector<vector<int>>& points) {
    int n = points.size();
    
    // Generate all edges
    vector<array<int,3>> edges;  // {cost, i, j}
    for (int i = 0; i < n; i++)
        for (int j = i + 1; j < n; j++) {
            int cost = abs(points[i][0] - points[j][0]) + abs(points[i][1] - points[j][1]);
            edges.push_back({cost, i, j});
        }
    
    sort(edges.begin(), edges.end());
    
    // DSU
    vector<int> parent(n), rank_(n, 0);
    iota(parent.begin(), parent.end(), 0);
    function<int(int)> find = [&](int x) {
        return parent[x] == x ? x : parent[x] = find(parent[x]);
    };
    
    int totalCost = 0, edgesUsed = 0;
    for (auto& [cost, u, v] : edges) {
        int pu = find(u), pv = find(v);
        if (pu != pv) {
            parent[pu] = pv;
            totalCost += cost;
            if (++edgesUsed == n - 1) break;
        }
    }
    
    return totalCost;
}
```

| Time | Space |
|------|-------|
| O(N² log N) | O(N²) for edges |

---

## Approach 2 — Prim's Algorithm — O(N²) ⭐

```cpp
int minCostConnectPoints(vector<vector<int>>& points) {
    int n = points.size();
    vector<int> minDist(n, INT_MAX);
    vector<bool> inMST(n, false);
    minDist[0] = 0;
    int totalCost = 0;
    
    for (int added = 0; added < n; added++) {
        // Find min-cost node not yet in MST
        int u = -1;
        for (int i = 0; i < n; i++) {
            if (!inMST[i] && (u == -1 || minDist[i] < minDist[u]))
                u = i;
        }
        
        inMST[u] = true;
        totalCost += minDist[u];
        
        // Update distances to MST
        for (int v = 0; v < n; v++) {
            if (!inMST[v]) {
                int d = abs(points[u][0] - points[v][0]) + abs(points[u][1] - points[v][1]);
                minDist[v] = min(minDist[v], d);
            }
        }
    }
    
    return totalCost;
}
```

| Time | Space |
|------|-------|
| O(N²) | O(N) |

---

## Approach 3 — Prim's with Priority Queue — O(N² log N)

```cpp
int minCostConnectPoints(vector<vector<int>>& points) {
    int n = points.size();
    vector<bool> inMST(n, false);
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<>> pq;
    pq.push({0, 0});
    int totalCost = 0, added = 0;
    
    while (added < n) {
        auto [cost, u] = pq.top(); pq.pop();
        if (inMST[u]) continue;
        inMST[u] = true;
        totalCost += cost;
        added++;
        
        for (int v = 0; v < n; v++) {
            if (!inMST[v]) {
                int d = abs(points[u][0] - points[v][0]) + abs(points[u][1] - points[v][1]);
                pq.push({d, v});
            }
        }
    }
    return totalCost;
}
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Kruskal | O(N² log N) | O(N²) | Sort all edges |
| Prim (array) | O(N²) | O(N) | Best for dense graphs |
| Prim (heap) | O(N² log N) | O(N²) | Heap overhead |

## Related Patterns
- [Union Find / DSU](../../Patterns/21_Union_Find_DSU.md)
- [Graph Shortest Path / MST](../../Patterns/22_Shortest_Path.md)

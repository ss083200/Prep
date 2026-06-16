# Minimum Spanning Tree — Kruskal's & Prim's

**Pattern:** Greedy + DSU (Kruskal) / Priority Queue (Prim)  
**Difficulty:** Medium  
**Companies:** Amazon, De Shaw, Google  
**Link:** [GeeksforGeeks](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1)

---

## Problem Statement

Given a weighted, undirected, connected graph with `V` vertices and `E` edges, find the sum of weights of the Minimum Spanning Tree (MST). An MST connects all vertices with minimum total edge weight and no cycles.

### Examples

```
Input: V=3, edges=[(0,1,5),(1,2,3),(0,2,1)]
Output: 4  (edges 0-2(1) + 1-2(3) = 4)
```

---

## Intuition

> **🔑 Kruskal's: "Sort edges by weight, greedily add smallest edge if it doesn't create a cycle (DSU check)."**  
> **🔑 Prim's: "Start from any node, always add the cheapest edge connecting a new node to the tree."**

```
╔═══════════════════════════════════════════════════════════════════╗
║  KRUSKAL'S — Sort edges, use DSU                                  ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  Sort: (0,2,1), (1,2,3), (0,1,5)                                ║
║                                                                   ║
║  Add (0,2,1): 0 and 2 different components → add. MST cost=1    ║
║  Add (1,2,3): 1 and 2 different components → add. MST cost=4    ║
║  Skip (0,1,5): 0 and 1 same component already → skip           ║
║                                                                   ║
║  MST has V-1 = 2 edges. Cost = 4 ✓                              ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Kruskal's Algorithm

```cpp
struct Edge { int u, v, w; };

int kruskalMST(int V, vector<Edge>& edges) {
    sort(edges.begin(), edges.end(), [](auto& a, auto& b) {
        return a.w < b.w;
    });
    
    vector<int> parent(V);
    iota(parent.begin(), parent.end(), 0);
    vector<int> rank_(V, 0);
    
    function<int(int)> find = [&](int x) {
        return parent[x] == x ? x : parent[x] = find(parent[x]);
    };
    
    int mstCost = 0, edgesUsed = 0;
    
    for (auto& [u, v, w] : edges) {
        int pu = find(u), pv = find(v);
        if (pu != pv) {
            // Union
            if (rank_[pu] < rank_[pv]) swap(pu, pv);
            parent[pv] = pu;
            if (rank_[pu] == rank_[pv]) rank_[pu]++;
            
            mstCost += w;
            if (++edgesUsed == V - 1) break;  // MST complete
        }
    }
    
    return mstCost;
}
```

## Prim's Algorithm

```cpp
int primMST(int V, vector<vector<pair<int,int>>>& adj) {
    vector<bool> inMST(V, false);
    // Min-heap: (weight, node)
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<>> pq;
    pq.push({0, 0});  // Start from node 0
    
    int mstCost = 0;
    
    while (!pq.empty()) {
        auto [w, u] = pq.top(); pq.pop();
        
        if (inMST[u]) continue;  // Already in MST
        inMST[u] = true;
        mstCost += w;
        
        for (auto& [v, weight] : adj[u]) {
            if (!inMST[v]) {
                pq.push({weight, v});
            }
        }
    }
    
    return mstCost;
}
```

---

## Complexity

| Algorithm | Time | Space | Best for |
|-----------|------|-------|----------|
| Kruskal's | O(E log E) | O(V) | Sparse graphs |
| Prim's (heap) | O(E log V) | O(V + E) | Dense graphs |

---

## Similar Problems
- [Connecting Cities With Minimum Cost (LC #1135)](https://leetcode.com/problems/connecting-cities-with-minimum-cost/)
- [Min Cost to Connect All Points (LC #1584)](https://leetcode.com/problems/min-cost-to-connect-all-points/)

## Related Patterns
- [Union Find / DSU](../../Patterns/21_Union_Find_DSU.md)
- [Greedy](../../Patterns/35_Greedy_Interval_Scheduling.md)

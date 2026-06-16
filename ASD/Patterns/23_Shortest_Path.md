# 23 — Shortest Path Algorithms

> **Recognize me when:** you need the **shortest/cheapest path** in a **weighted** graph. The right algorithm depends on the weights: Dijkstra (non-negative), Bellman-Ford (negative edges / detect negative cycles), Floyd-Warshall (all-pairs), 0-1 BFS (weights 0/1), and topo-order DP (DAG).

---

## Choosing the Algorithm

```mermaid
flowchart TD
    Start["shortest path?"] --> W{"edge weights?"}
    W -->|"unweighted"| BFS["plain BFS — O(V+E)"]
    W -->|"0 or 1 only"| ZO["0-1 BFS (deque) — O(V+E)"]
    W -->|"non-negative"| DJK["Dijkstra (min-heap) — O(E log V)"]
    W -->|"may be negative"| BF["Bellman-Ford — O(VE), detects neg cycle"]
    Start --> AllPairs{"all pairs?"}
    AllPairs -->|yes| FW["Floyd-Warshall — O(V³)"]
    Start --> Dag{"graph is a DAG?"}
    Dag -->|yes| Topo["topo order + relax — O(V+E)"]
```

| Algorithm | Weights | Scope | Time |
|---|---|---|---|
| BFS | unweighted | single source | O(V+E) |
| 0-1 BFS | 0/1 | single source | O(V+E) |
| Dijkstra | ≥ 0 | single source | O(E log V) |
| Bellman-Ford | any | single source | O(VE) |
| Floyd-Warshall | any (no neg cycle) | all pairs | O(V³) |

---

## Dijkstra — Non-Negative Weights

Greedily expand the closest unsettled node using a **min-heap**. Once popped, a node's distance is final.

```mermaid
flowchart TD
    Init["dist[src]=0, push {0,src}"] --> Pop["pop nearest {d,u}"]
    Pop --> Stale{"d > dist[u]? (stale)"}
    Stale -->|yes| Pop
    Stale -->|no| Relax["for u→v: if dist[u]+w < dist[v], update & push"]
    Relax --> Pop
```

```cpp
vector<long long> dijkstra(int numNodes, int source, vector<vector<pair<int,int>>>& adj) {
    // adj[u] = list of {neighbor, edgeWeight}
    vector<long long> dist(numNodes, LLONG_MAX);

    // Min-heap: {distance, node} — processes closest unvisited node first
    priority_queue<pair<long long,int>,
                   vector<pair<long long,int>>, greater<>> minHeap;

    dist[source] = 0;
    minHeap.push({0, source});

    while (!minHeap.empty()) {
        auto [currentDist, node] = minHeap.top();
        minHeap.pop();

        // Skip stale entries (we already found a shorter path to this node)
        if (currentDist > dist[node]) continue;

        // Try to relax all neighbors
        for (auto& [neighbor, edgeWeight] : adj[node]) {
            long long newDist = dist[node] + edgeWeight;
            if (newDist < dist[neighbor]) {
                dist[neighbor] = newDist;
                minHeap.push({newDist, neighbor});
            }
        }
    }

    return dist;
}
```

> **Why Dijkstra fails on negative edges:** it assumes once you pop a node its distance can't improve. A later negative edge could shorten it — violating the greedy invariant. Use Bellman-Ford instead.

---

## Bellman-Ford — Handles Negative Edges

Relax **all edges V−1 times**. A further relaxation on the Vth pass signals a **negative cycle**.

```cpp
// Returns false if a negative cycle is reachable from source
bool bellmanFord(int numNodes, int source, vector<array<int,3>>& edges, vector<long long>& dist) {
    dist.assign(numNodes, LLONG_MAX);
    dist[source] = 0;

    // Relax all edges V-1 times
    // After k rounds, shortest paths using at most k edges are correct
    for (int round = 0; round < numNodes - 1; round++) {
        for (auto& [from, to, weight] : edges) {
            if (dist[from] != LLONG_MAX && dist[from] + weight < dist[to]) {
                dist[to] = dist[from] + weight;
            }
        }
    }

    // Vth round: if any edge can still be relaxed, there's a negative cycle
    for (auto& [from, to, weight] : edges) {
        if (dist[from] != LLONG_MAX && dist[from] + weight < dist[to]) {
            return false;  // negative cycle detected
        }
    }

    return true;
}
```

---

## 0-1 BFS — Weights 0 or 1 (deque)

Push 0-weight edges to the **front** and 1-weight edges to the **back** of a deque → O(V+E) without a heap. Great for grids where some moves are free.

```cpp
int zeroOneBFS(int numNodes, int source, int destination, vector<vector<pair<int,int>>>& adj) {
    vector<int> dist(numNodes, INT_MAX);
    deque<int> dq;

    dist[source] = 0;
    dq.push_front(source);

    while (!dq.empty()) {
        int node = dq.front();
        dq.pop_front();

        for (auto& [neighbor, edgeWeight] : adj[node]) {
            int newDist = dist[node] + edgeWeight;
            if (newDist < dist[neighbor]) {
                dist[neighbor] = newDist;

                // 0-weight edge → push to front (treat like "free" move)
                // 1-weight edge → push to back (normal cost)
                if (edgeWeight == 0) {
                    dq.push_front(neighbor);
                } else {
                    dq.push_back(neighbor);
                }
            }
        }
    }

    return dist[destination];
}
```

---

## Floyd-Warshall — All Pairs

Try every node `k` as an intermediate; `dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j])`. O(V³), good for small dense graphs.

```cpp
void floydWarshall(vector<vector<long long>>& dist) {
    // dist[i][j] initialized with direct edge weights (or INF if no edge)
    int numNodes = dist.size();

    // Try every node as an intermediate point
    for (int intermediate = 0; intermediate < numNodes; intermediate++) {
        for (int from = 0; from < numNodes; from++) {
            for (int to = 0; to < numNodes; to++) {
                // Can we get a shorter path by going through 'intermediate'?
                long long throughIntermediate = dist[from][intermediate] + dist[intermediate][to];
                if (throughIntermediate < dist[from][to]) {
                    dist[from][to] = throughIntermediate;
                }
            }
        }
    }
}
```

---

## Recognition Signals

- "Cheapest/shortest path with **weights**" → Dijkstra (non-neg) or Bellman-Ford (neg).
- "Network delay time / cheapest flight within K stops."
- "All-pairs shortest path / smallest distance between every pair" → Floyd-Warshall.
- "Grid where some moves cost 0" → 0-1 BFS.
- "Detect a negative cycle" → Bellman-Ford.

---

## Problems

| Problem | Difficulty | Algorithm |
|---|---|---|
| Network Delay Time (LC #743) | Medium | Dijkstra |
| Cheapest Flights Within K Stops (LC #787) | Medium | Bellman-Ford / BFS levels |
| Path With Minimum Effort (LC #1631) | Medium | Dijkstra variant |
| Swim in Rising Water (LC #778) | Hard | Dijkstra / binary search |
| Find the City With Smallest Reachable (LC #1334) | Medium | Floyd-Warshall |
| Minimum Cost to Make Grid Valid (LC #1368) | Hard | 0-1 BFS |

---

## Related Files
- Patterns: [Graph BFS/DFS](19_Graph_BFS_DFS.md), [Minimum Spanning Tree](22_Minimum_Spanning_Tree.md), [Graph DP](27_Graph_DP.md)
- Concepts: [Graphs](../Concepts/Graphs.md), [Heaps & Priority Queue](../Concepts/Heaps_Priority_Queue.md)
- Problems: [Graphs](../Problems/Graphs/README.md)

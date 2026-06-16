# 22 — Minimum Spanning Tree (Kruskal & Prim)

> **Recognize me when:** you must connect all nodes with **minimum total edge weight** (cheapest network/roads/cables), or partition into clusters by cutting the largest MST edges. Two algorithms: **Kruskal** (sort edges + DSU) in O(E log E), **Prim** (grow from a node + min-heap) in O(E log V).

---

## The Idea

A **Minimum Spanning Tree** of a connected weighted graph is a subset of edges connecting all V vertices with no cycle and **minimum total weight** (exactly V−1 edges).

```mermaid
flowchart LR
    A((A)) ---|1| B((B))
    A ---|4| C((C))
    B ---|2| C
    B ---|3| D((D))
    C ---|5| D
    note["MST picks A-B(1), B-C(2), B-D(3) = weight 6.<br/>Avoids the heavier A-C(4), C-D(5)."]
```

---

## Kruskal's Algorithm — Sort Edges + DSU

Greedily add the **cheapest edge** that doesn't form a cycle (use DSU to test). Stop after V−1 edges.

```mermaid
flowchart TD
    Sort["sort all edges by weight"] --> Pick["take next cheapest edge (u,v)"]
    Pick --> Cyc{"u, v already connected? (DSU)"}
    Cyc -->|no| Add["add edge; union(u,v); count++"]
    Cyc -->|yes| Skip["skip (would form cycle)"]
    Add --> Done{"count == V-1?"}
    Skip --> Done
    Done -->|no| Pick
```

```cpp
struct DSU {
    vector<int> parent, rank;
    // rank[i] = upper bound on the height of the subtree rooted at i.
    // It represents the "depth level" of a tree — NOT the number of nodes.
    // We always attach the SHORTER tree under the TALLER tree to keep things flat.

    DSU(int n) : parent(n), rank(n, 0) {
        // Initially every node is its own root with rank 0 (a single node = height 0)
        iota(parent.begin(), parent.end(), 0);
    }

    int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]);  // path compression
        return parent[x];
    }

    bool unite(int a, int b) {
        a = find(a);  // find root of a's component
        b = find(b);  // find root of b's component
        if (a == b) return false;  // already in the same component

        // Union by rank: attach shorter tree under taller tree
        // WHY: if we attach tall under short, the tree gets deeper → slower finds
        if (rank[a] < rank[b]) {
            swap(a, b);  // ensure 'a' is the taller (or equal) root
        }
        parent[b] = a;  // b's tree goes under a

        // Only increase rank when both trees have the SAME height
        // (merging two height-2 trees creates a height-3 tree)
        // If rank[a] > rank[b], the combined height doesn't change
        if (rank[a] == rank[b]) {
            rank[a]++;
        }
        return true;
    }
};

struct Edge {
    int src, dest, weight;
};

int kruskalMST(int numNodes, vector<Edge>& edges) {
    // Step 1: Sort all edges by weight (ascending)
    sort(edges.begin(), edges.end(), [](const Edge& a, const Edge& b) {
        return a.weight < b.weight;
    });

    // Step 2: Initialize DSU to detect cycles
    DSU dsu(numNodes);

    int totalWeight = 0;
    int edgesUsed = 0;

    // Step 3: Greedily pick edges that don't form a cycle
    for (const Edge& edge : edges) {
        // If src and dest are in different components, adding this edge is safe
        if (dsu.unite(edge.src, edge.dest)) {
            totalWeight += edge.weight;
            edgesUsed++;

            // MST is complete when we have exactly V-1 edges
            if (edgesUsed == numNodes - 1) {
                break;
            }
        }
        // If they're already connected, skip (would form a cycle)
    }

    return totalWeight;
}
```

> **Why greedy works (cut property):** the lightest edge crossing any partition of the vertices is always safe to include in some MST. Kruskal repeatedly takes the globally lightest safe edge.

---

## Prim's Algorithm — Grow + Min-Heap

Start from any node; repeatedly add the **cheapest edge leaving the current tree** to a new node. Use a min-heap of candidate edges.

```cpp
int primMST(int numNodes, vector<vector<pair<int,int>>>& adj) {
    // adj[u] = list of {neighbor, edgeWeight}

    vector<bool> inMST(numNodes, false);

    // Min-heap: {edgeWeight, node}
    // Smallest weight on top so we always pick the cheapest fringe edge
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<>> minHeap;

    // Start from node 0 with cost 0
    minHeap.push({0, 0});

    int totalWeight = 0;
    int nodesAdded = 0;

    while (!minHeap.empty() && nodesAdded < numNodes) {
        auto [edgeWeight, node] = minHeap.top();
        minHeap.pop();

        // Skip if this node is already part of our MST
        if (inMST[node]) {
            continue;
        }

        // Add this node to the MST
        inMST[node] = true;
        totalWeight += edgeWeight;
        nodesAdded++;

        // Push all edges from this node to nodes NOT yet in MST
        for (auto& [neighbor, weight] : adj[node]) {
            if (!inMST[neighbor]) {
                minHeap.push({weight, neighbor});
            }
        }
    }

    return totalWeight;
}
```

```mermaid
flowchart LR
    note["Prim grows ONE tree, always pulling the cheapest fringe edge.<br/>Kruskal merges MANY forests by global cheapest edge."]
```

---

## Kruskal vs Prim

| | Kruskal | Prim |
|---|---|---|
| Strategy | Global cheapest edge + DSU | Cheapest fringe edge + heap |
| Best for | **Sparse** graphs (edge list) | **Dense** graphs (adjacency) |
| Complexity | O(E log E) | O(E log V) |
| Needs | DSU | Min-heap + adjacency |

For interviews, **Kruskal is usually simpler** (sort + DSU) and pairs naturally with the union-find pattern.

---

## Application — Connecting Cities / Min Cost (LC #1135, #1584)

"Min cost to connect all points": build all pairwise edges (or Manhattan distances), then run Kruskal/Prim. For LC #1584, edges = Manhattan distance between every pair of points.

```mermaid
flowchart LR
    note["Min Cost to Connect All Points:<br/>edge weight = |x1-x2| + |y1-y2| for every pair, then MST."]
```

---

## Recognition Signals

- "Minimum cost to connect all nodes / cities / points / computers."
- "Build roads/cables so everything is connected, minimize total length."
- "Critical/pseudo-critical edges in MST."
- "Cluster points by cutting the k−1 largest MST edges."

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Min Cost to Connect All Points (LC #1584) | Medium | Prim/Kruskal on complete graph |
| Connecting Cities With Minimum Cost (LC #1135) | Medium | Kruskal |
| Optimize Water Distribution (LC #1168) | Hard | Virtual node + MST |
| Find Critical and Pseudo-Critical Edges (LC #1489) | Hard | MST + edge analysis |

---

## Related Files
- Patterns: [Union-Find (DSU)](21_Union_Find_DSU.md), [Shortest Path](23_Shortest_Path.md)
- Concepts: [Union-Find / DSU](../Concepts/Union_Find_DSU.md), [Graphs](../Concepts/Graphs.md), [Heaps & Priority Queue](../Concepts/Heaps_Priority_Queue.md)
- Problems: [Graphs](../Problems/Graphs/README.md)

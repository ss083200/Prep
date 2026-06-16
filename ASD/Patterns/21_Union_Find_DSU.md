# 21 — Union-Find (DSU) Pattern

> **Recognize me when:** you must answer **"are these connected?"** or **merge groups** dynamically, detect a cycle in an **undirected** graph, count connected components as edges are added, or group items transitively (accounts, emails, friends). With path compression + union by rank, each operation is ~O(1) (inverse Ackermann).

---

## The Idea

Each element points to a representative ("root"). Two elements are connected ⇔ same root. `union` merges two roots; `find` returns a root with path compression flattening the tree.

```mermaid
flowchart LR
    note["find(x): follow parents to root (compress along the way).<br/>union(a,b): attach smaller tree under larger root.<br/>connected(a,b): find(a) == find(b)."]
```

See the full data-structure deep dive in [Concepts: Union-Find / DSU](../Concepts/Union_Find_DSU.md). This file focuses on **when and how to apply it**.

---

## Template

```cpp
struct DSU {
    vector<int> parent, rank;
    int components;
    // rank[i] = upper bound on height of the subtree rooted at i.
    // NOT the number of nodes — it's the "tree depth level".
    // Purpose: always attach shorter tree under taller tree to keep finds fast.

    DSU(int n) : parent(n), rank(n, 0), components(n) {
        // Every node starts as its own root (rank 0 = single node, height 0)
        iota(parent.begin(), parent.end(), 0);
    }

    int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]);  // path compression
        return parent[x];
    }

    bool unite(int a, int b) {
        a = find(a);  // root of a's component
        b = find(b);  // root of b's component
        if (a == b) return false;  // already in same component

        // Union by rank: attach the shorter tree under the taller one
        // Example: rank[a]=2, rank[b]=1 → attach b under a (height stays 2)
        //          rank[a]=2, rank[b]=2 → attach b under a (height becomes 3)
        if (rank[a] < rank[b]) {
            swap(a, b);  // make 'a' the taller (or equal) root
        }
        parent[b] = a;  // shorter tree goes under taller tree

        // Rank only increases when merging two trees of EQUAL height
        // (because putting a height-k tree under another height-k tree makes height k+1)
        if (rank[a] == rank[b]) {
            rank[a]++;
        }

        components--;
        return true;
    }
};
```

> **`unite` returns false ⇒ both endpoints already share a root ⇒ this edge creates a cycle.** That single fact solves "redundant connection" and undirected cycle detection.

---

## Pattern A — Cycle Detection / Redundant Connection (LC #684)

Add edges one by one; the first edge whose `unite` returns false is the redundant one closing a cycle.

```cpp
vector<int> findRedundantConnection(vector<vector<int>>& edges) {
    DSU dsu(edges.size() + 1);
    for (auto& e : edges)
        if (!dsu.unite(e[0], e[1])) return e;   // edge that forms a cycle
    return {};
}
```

```mermaid
flowchart TD
    Edge["process edge (u,v)"] --> U{"unite(u,v) succeeds?"}
    U -->|yes| Cont["edge joins two components"]
    U -->|no| Cyc["u,v already connected → this edge is redundant"]
```

---

## Pattern B — Counting Connected Components (LC #323)

Start with `n` components; each successful `unite` decrements the count.

```cpp
int countComponents(int n, vector<vector<int>>& edges) {
    DSU dsu(n);
    for (auto& e : edges) dsu.unite(e[0], e[1]);
    return dsu.components;
}
```

---

## Pattern C — Transitive Grouping (Accounts Merge, LC #721)

When items must be grouped by a transitive relation (emails sharing an account, points connected by edges), union them, then collect elements by root.

```mermaid
flowchart LR
    note["Map each email→an id, union emails within the same account row,<br/>then bucket all emails by their root → merged accounts."]
```

```cpp
// Sketch: union all emails in each account, then group by find().
unordered_map<string,int> emailId;
unordered_map<string,string> emailName;
// ...assign ids, union within each account...
unordered_map<int, vector<string>> groups;
for (auto& [email, id] : emailId)
    groups[dsu.find(id)].push_back(email);   // group by representative
// sort each group's emails, prepend the owner's name → result
```

---

## DSU vs BFS/DFS — Which to Use?

| Situation | Prefer |
|---|---|
| Edges arrive **incrementally**, query connectivity along the way | **DSU** |
| Static graph, need actual paths/distances | BFS/DFS |
| "Number of components after each union" | DSU |
| Undirected cycle detection (simple) | DSU |
| Need shortest path / traversal order | BFS/DFS |

> DSU shines for **dynamic connectivity** (unions interleaved with queries). It cannot easily *split* a set — for deletions, process queries offline in reverse.

---

## Recognition Signals

- "Are A and B connected?" with edges added over time.
- "Number of connected components / provinces / friend circles."
- "Redundant connection / detect cycle in undirected graph."
- "Accounts merge / similar string groups / number of islands II."
- "Most stones removed" / "satisfiability of equality equations."

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Number of Provinces (LC #547) | Medium | Component count |
| Number of Connected Components (LC #323) | Medium | Component count |
| Redundant Connection (LC #684) | Medium | Cycle edge |
| Accounts Merge (LC #721) | Medium | Transitive grouping |
| Satisfiability of Equality Equations (LC #990) | Medium | Constraint DSU |
| Number of Islands II (LC #305) | Hard | Dynamic union |
| Most Stones Removed (LC #947) | Medium | Grouping by row/col |

---

## Related Files
- Patterns: [Minimum Spanning Tree](22_Minimum_Spanning_Tree.md), [Graph BFS/DFS](19_Graph_BFS_DFS.md)
- Concepts: [Union-Find / DSU](../Concepts/Union_Find_DSU.md), [Graphs](../Concepts/Graphs.md)
- Problems: [DSU](../Problems/DSU/README.md)

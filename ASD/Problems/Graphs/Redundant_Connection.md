# Redundant Connection — LC #684

**Pattern:** Union Find (DSU)  
**Difficulty:** Medium  
**Companies:** Google, Amazon  
**Link:** [LeetCode #684](https://leetcode.com/problems/redundant-connection/)

---

## Problem Statement

A tree with `n` nodes has exactly `n-1` edges. Given a graph that started as a tree with one additional edge added, find that edge. Return the edge that, if removed, results in a tree. If multiple answers, return the one that occurs last in the input.

### Examples

```
Input:  edges = [[1,2],[1,3],[2,3]]
Output: [2,3]

Input:  edges = [[1,2],[2,3],[3,4],[1,4],[1,5]]
Output: [1,4]
```

### Constraints
- `n == edges.length`
- `3 <= n <= 1000`
- No self-loops or repeated edges

---

## Intuition

> **🔑 Hook: "Process edges one by one with DSU. The first edge that connects two already-connected nodes creates the cycle — that's the redundant edge."**

A tree with `n` nodes has `n-1` edges. Adding one more edge creates exactly one cycle. The redundant edge is the one that completes the cycle.

```
╔═══════════════════════════════════════════════════════════════╗
║  DSU — DETECT THE CYCLE-FORMING EDGE                          ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  edges = [[1,2], [1,3], [2,3]]                               ║
║                                                               ║
║  Process [1,2]: union(1,2) → components: {1,2}, {3}          ║
║  Process [1,3]: union(1,3) → components: {1,2,3}             ║
║  Process [2,3]: find(2)=1, find(3)=1 → SAME COMPONENT!      ║
║    → [2,3] is redundant ✓                                    ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

---

## Optimal — Union Find

```cpp
class DSU {
    vector<int> parent, rank_;
public:
    DSU(int n) : parent(n + 1), rank_(n + 1, 0) {
        iota(parent.begin(), parent.end(), 0);
    }
    
    int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]);
        return parent[x];
    }
    
    bool unite(int x, int y) {
        int px = find(x), py = find(y);
        if (px == py) return false;  // Already connected!
        if (rank_[px] < rank_[py]) swap(px, py);
        parent[py] = px;
        if (rank_[px] == rank_[py]) rank_[px]++;
        return true;
    }
};

vector<int> findRedundantConnection(vector<vector<int>>& edges) {
    int n = edges.size();
    DSU dsu(n);
    
    for (auto& e : edges) {
        if (!dsu.unite(e[0], e[1])) {
            return e;  // This edge connects already-connected nodes
        }
    }
    
    return {};  // Should never reach here
}
```

---

## Complexity

| Approach | Time | Space |
|----------|------|-------|
| DSU | O(N × α(N)) ≈ O(N) | O(N) |

---

## Similar Problems
- [Redundant Connection II (LC #685)](https://leetcode.com/problems/redundant-connection-ii/) — directed graph
- [Graph Valid Tree (LC #261)](https://leetcode.com/problems/graph-valid-tree/)
- [Number of Connected Components (LC #323)](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/)

## Related Patterns
- [Union Find / DSU](../../Patterns/21_Union_Find_DSU.md)

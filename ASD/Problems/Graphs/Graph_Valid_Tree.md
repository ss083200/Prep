# Graph Valid Tree — LC #261

**Pattern:** DFS / DSU  
**Difficulty:** Medium  
**Companies:** Google, Amazon  
**Link:** [LeetCode #261](https://leetcode.com/problems/graph-valid-tree/)

---

## Problem Statement

Given `n` nodes labeled `0` to `n-1` and a list of undirected edges, determine if these edges form a valid tree.

A valid tree: connected graph with no cycles (equivalently: `n-1` edges and connected).

### Examples

```
Input: n=5, edges=[[0,1],[0,2],[0,3],[1,4]]    Output: true
Input: n=5, edges=[[0,1],[1,2],[2,3],[1,3],[1,4]]  Output: false (cycle)
```

---

## Intuition

> **🔑 Hook: "Valid tree = exactly n-1 edges AND connected. Or equivalently: add edges with DSU — if any edge creates a cycle, not a tree."**

```
Two conditions for a tree:
1. edges.size() == n - 1
2. Graph is connected (all nodes in one component)

OR: Process edges with DSU. If any unite() finds same component → cycle → false.
```

---

## Optimal — DSU

```cpp
bool validTree(int n, vector<vector<int>>& edges) {
    if (edges.size() != n - 1) return false;  // Quick check
    
    vector<int> parent(n);
    iota(parent.begin(), parent.end(), 0);
    
    function<int(int)> find = [&](int x) {
        return parent[x] == x ? x : parent[x] = find(parent[x]);
    };
    
    for (auto& e : edges) {
        int px = find(e[0]), py = find(e[1]);
        if (px == py) return false;  // Cycle!
        parent[px] = py;
    }
    
    return true;  // n-1 edges, no cycle → tree
}
```

---

## Complexity

| Approach | Time | Space |
|----------|------|-------|
| DSU | O(N × α(N)) | O(N) |
| DFS | O(N + E) | O(N + E) |

---

## Similar Problems
- [Redundant Connection (LC #684)](https://leetcode.com/problems/redundant-connection/)
- [Number of Connected Components (LC #323)](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/)

## Related Patterns
- [Union Find / DSU](../../Patterns/21_Union_Find_DSU.md)

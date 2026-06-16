# 18 — Tree DP (Dynamic Programming on Trees)

> **Recognize me when:** an optimal value for a tree depends on **optimal values of subtrees**, often with a per-node **state** (include/exclude this node), or you need an answer **for every node as if it were the root** (rerooting). DFS computes subtree DP in O(n); rerooting computes all-roots answers in O(n).

---

## The Idea

Run a post-order DFS where each node returns a small **DP state** summarizing its subtree. The parent combines children's states to form its own.

```mermaid
flowchart TD
    Node["dp(node) returns state"] --> L["combine dp(child1)"]
    Node --> R["combine dp(child2)"]
    L --> Out["node's state = f(children states, node value)"]
    R --> Out
```

> **State design is everything:** decide what minimal information each node must pass up. Common shape: `{best if node included, best if node excluded}`.

---

## Pattern A — Include/Exclude (House Robber III, LC #337)

You can't rob a node and its child together. Each node returns two values: max money **if robbed** and **if not robbed**.

```cpp
// returns {rob this node, skip this node}
pair<int,int> rob(TreeNode* node) {
    if (!node) return {0, 0};
    auto [lRob, lSkip] = rob(node->left);
    auto [rRob, rSkip] = rob(node->right);
    int robHere  = node->val + lSkip + rSkip;          // children must be skipped
    int skipHere = max(lRob, lSkip) + max(rRob, rSkip); // children free to choose
    return {robHere, skipHere};
}
int robTree(TreeNode* root) {
    auto [a, b] = rob(root);
    return max(a, b);
}
```

```mermaid
flowchart LR
    note["robHere = val + (skip both children)<br/>skipHere = best(child) + best(child)<br/>Answer = max(robRoot, skipRoot)."]
```

---

## Pattern B — Counting / Aggregating on Subtrees

Many problems just need each subtree's size, sum, or count. Compute bottom-up.

```cpp
// Count subtrees / sum, e.g. "sum of distances" preprocessing
int subtreeSize[100000];
long long subtreeSum[100000];
void dfs(int u, int parent, vector<vector<int>>& adj, vector<int>& val) {
    subtreeSize[u] = 1;
    subtreeSum[u]  = val[u];
    for (int v : adj[u]) if (v != parent) {
        dfs(v, u, adj, val);
        subtreeSize[u] += subtreeSize[v];
        subtreeSum[u]  += subtreeSum[v];
    }
}
```

Used for: tree diameter, longest path, "number of good leaf pairs," subtree queries.

---

## Pattern C — Rerooting (All-Roots DP)

When you need an answer **for every node as the root** (e.g. "sum of distances from each node to all others," LC #834), a naive per-root DFS is O(n²). **Rerooting** does it in O(n) with two passes:

1. **Down pass:** compute each subtree's contribution rooted at node 0.
2. **Up pass:** transfer the parent's answer into each child by "moving the root one edge."

```mermaid
flowchart LR
    note["ans[child] = ans[parent] adjusted:<br/>nodes in child's subtree get 1 step closer,<br/>the rest get 1 step farther."]
```

```cpp
// Sum of Distances in Tree (LC #834)
int n;
vector<int> sz, ans;
void dfsDown(int u, int p, vector<vector<int>>& adj) {
    sz[u] = 1;
    for (int v : adj[u]) if (v != p) {
        dfsDown(v, u, adj);
        sz[u] += sz[v];
        ans[u] += ans[v] + sz[v];        // distance accumulation
    }
}
void dfsUp(int u, int p, vector<vector<int>>& adj) {
    for (int v : adj[u]) if (v != p) {
        // move root from u to v:
        ans[v] = ans[u] - sz[v] + (n - sz[v]);
        dfsUp(v, u, adj);
    }
}
vector<int> sumOfDistances(int N, vector<vector<int>>& edges) {
    n = N; sz.assign(n, 0); ans.assign(n, 0);
    vector<vector<int>> adj(n);
    for (auto& e : edges) { adj[e[0]].push_back(e[1]); adj[e[1]].push_back(e[0]); }
    dfsDown(0, -1, adj);
    dfsUp(0, -1, adj);
    return ans;
}
```

> **The reroot transition:** when shifting the root from `u` to neighbor `v`, the `sz[v]` nodes in v's subtree each get 1 closer (−sz[v]) and the other `n − sz[v]` nodes each get 1 farther (+(n − sz[v])).

---

## Recognition Signals

- "Maximum independent set / robber on a tree" → include/exclude state.
- "Diameter / longest path" in a tree → DFS returning two longest branches.
- "Compute an answer for every node as root" → rerooting (two DFS passes).
- "Tree matching / minimum vertex cover on a tree."
- Subtree aggregates (size, sum, count) feeding a larger formula.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Diameter of Binary Tree (LC #543) | Easy | Two-branch DFS |
| House Robber III (LC #337) | Medium | Include/exclude |
| Binary Tree Cameras (LC #968) | Hard | State machine on tree |
| Sum of Distances in Tree (LC #834) | Hard | Rerooting |
| Distribute Coins in Binary Tree (LC #979) | Medium | Flow accumulation |
| Longest Path with Different Adjacent Chars (LC #2246) | Hard | Two-branch DFS |

---

## Related Files
- Patterns: [Tree DFS](15_Tree_DFS.md), [Graph DP](27_Graph_DP.md), [1D DP](44_DP_Fibonacci_Linear.md)
- Concepts: [Trees, Binary Trees & BST](../Concepts/Trees_Binary_Trees_BST.md), [Dynamic Programming Concepts](../Concepts/Dynamic_Programming_Concepts.md)
- Problems: [Trees](../Problems/Trees/README.md)

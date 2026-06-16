# Count Good Nodes / Count Nodes in Complete Tree — LC #1448 / #222

**Pattern:** Tree DFS  
**Difficulty:** Medium  
**Companies:** Amazon, Microsoft, Google  
**Links:** [LC #1448](https://leetcode.com/problems/count-good-nodes-in-binary-tree/) / [LC #222](https://leetcode.com/problems/count-complete-tree-nodes/)

---

## Good Nodes (LC #1448)

A node is "good" if no node on the path from root to it has a value greater than it.

### Deep Intuition

> "DFS while passing down the maximum value seen so far on the path. If current node's value ≥ maxSoFar, it's a good node. Update maxSoFar and recurse."

```
╔══════════════════════════════════════════════════╗
║         3 (good: 3 >= -∞)                        ║
║        / \                                       ║
║       1   4 (good: 4 >= 3)                       ║
║      /   / \                                     ║
║     3   1   5 (good: 5 >= 4)                    ║
║  (good)  (not good: 1 < 4)                      ║
║                                                  ║
║  Good nodes: 3, 3, 4, 5 → count = 4            ║
╚══════════════════════════════════════════════════╝
```

### Solution — DFS

```cpp
int goodNodes(TreeNode* root) {
    return dfs(root, INT_MIN);
}

int dfs(TreeNode* node, int maxSoFar) {
    if (!node) return 0;
    int count = (node->val >= maxSoFar) ? 1 : 0;  // Is this a good node?
    maxSoFar = max(maxSoFar, node->val);           // Update path maximum
    return count + dfs(node->left, maxSoFar) + dfs(node->right, maxSoFar);
}
```

### BFS Alternative

```cpp
int goodNodes(TreeNode* root) {
    int count = 0;
    queue<pair<TreeNode*, int>> q;  // {node, maxSoFar}
    q.push({root, INT_MIN});
    while (!q.empty()) {
        auto [node, maxVal] = q.front(); q.pop();
        if (node->val >= maxVal) count++;
        int newMax = max(maxVal, node->val);
        if (node->left) q.push({node->left, newMax});
        if (node->right) q.push({node->right, newMax});
    }
    return count;
}
```

| Time: O(N) | Space: O(H) DFS / O(W) BFS |

---

## Count Complete Tree Nodes (LC #222)

Complete binary tree: all levels full except possibly last (filled left to right).

### Deep Intuition

> "A complete tree is ALMOST perfect. Check if left height == right height. If yes → the tree is perfect, answer = 2^h - 1. If not → recurse on BOTH children. The key insight: at each level, at least ONE child is perfect (terminates in O(1)). So total recursion depth = O(log N), each level costs O(log N) for height checks = O(log²N)."

```
╔══════════════════════════════════════════════════════════════════╗
║  Complete tree with 6 nodes:                                      ║
║           1          leftH=3, rightH=2 (not equal)               ║
║          / \                                                      ║
║         2   3        Left subtree: leftH=2, rightH=2 → PERFECT! ║
║        / \  /        → 2² - 1 = 3 nodes (no recursion needed)   ║
║       4  5 6         Right subtree: recurse (only 1 node → base)║
║                                                                   ║
║  Answer: 1 + 3 + 2 = 6  ✓                                       ║
╚══════════════════════════════════════════════════════════════════╝
```

### Brute Force — O(N)
```cpp
int countNodes(TreeNode* root) {
    if (!root) return 0;
    return 1 + countNodes(root->left) + countNodes(root->right);
}
```

### Optimal — O(log²N) ⭐

```cpp
int countNodes(TreeNode* root) {
    if (!root) return 0;
    
    int leftH = 0, rightH = 0;
    TreeNode* l = root, *r = root;
    while (l) { leftH++; l = l->left; }
    while (r) { rightH++; r = r->right; }
    
    // If leftmost and rightmost paths same length → perfect tree
    if (leftH == rightH) return (1 << leftH) - 1;
    
    // Otherwise recurse — but one child will be perfect (fast exit)
    return 1 + countNodes(root->left) + countNodes(root->right);
}
```

### Why O(log²N) and not O(N)?
At each recursive call, we check heights (O(log N)). But crucially, only ONE branch recurses further (the other is perfect and returns immediately). So we have at most O(log N) recursive calls × O(log N) height check each = O(log²N).

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute Force | O(N) | O(log N) | Visit all nodes |
| Height Check | O(log²N) | O(log N) | Optimal ⭐ |

---

## Similar Problems
- [Binary Tree Level Order Traversal (LC #102)](https://leetcode.com/problems/binary-tree-level-order-traversal/)
- [Maximum Depth of Binary Tree (LC #104)](https://leetcode.com/problems/maximum-depth-of-binary-tree/)

# Lowest Common Ancestor of a Binary Tree — LC #236

**Pattern:** Tree DFS  
**Difficulty:** Medium  
**Companies:** Amazon, Meta, Microsoft, Google, Apple  
**Link:** [LeetCode #236](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/)

---

## Problem Statement

Given a binary tree, find the lowest common ancestor (LCA) of two given nodes `p` and `q`. LCA is the lowest node that has both p and q as descendants (a node can be a descendant of itself).

### Examples

```
Input: root = [3,5,1,6,2,0,8,null,null,7,4], p = 5, q = 1
Output: 3

Input: root = [3,5,1,6,2,0,8,null,null,7,4], p = 5, q = 4
Output: 5  (p is ancestor of q)

         3
        / \
       5   1
      / \ / \
     6  2 0  8
       / \
      7   4
```

---

## 🔑 Core Intuition

> "Post-order DFS: if left subtree returns non-null AND right subtree returns non-null → current node is the LCA. If only one side returns non-null → propagate it up."

```
╔═══════════════════════════════════════════════════════════════════╗
║  LCA LOGIC (3 cases):                                             ║
║                                                                   ║
║  1. Node IS p or q → return it (found!)                          ║
║  2. Left returns non-null AND right returns non-null → this is   ║
║     the LCA (p and q are in different subtrees)                  ║
║  3. Only one side returns non-null → LCA is deeper, propagate up ║
║                                                                   ║
║  Example: p=5, q=4                                               ║
║         3                                                        ║
║        / \                                                        ║
║      [5]  1    ← node 5 IS p, return 5                          ║
║      / \ / \      (q=4 is below 5, so 5 is LCA)                 ║
║     6  2 0  8                                                    ║
║       / \                                                        ║
║      7  [4]                                                      ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — Recursive DFS — O(N) ⭐ OPTIMAL

```cpp
TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
    // Base case: null or found p or q
    if (!root || root == p || root == q) return root;
    
    // Search in left and right subtrees
    TreeNode* left = lowestCommonAncestor(root->left, p, q);
    TreeNode* right = lowestCommonAncestor(root->right, p, q);
    
    // If both sides found something → root is LCA
    if (left && right) return root;
    
    // Otherwise propagate the non-null result
    return left ? left : right;
}
```

| Time | Space |
|------|-------|
| O(N) | O(H) stack |

---

## Approach 2 — Iterative with Parent Pointers — O(N)

**Idea:** Build parent map via BFS, then trace ancestors of p. Check which ancestor q reaches first.

```cpp
TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
    unordered_map<TreeNode*, TreeNode*> parent;
    parent[root] = nullptr;
    
    // BFS to find parents of all nodes
    queue<TreeNode*> bfsQ;
    bfsQ.push(root);
    while (!parent.count(p) || !parent.count(q)) {
        TreeNode* node = bfsQ.front(); bfsQ.pop();
        if (node->left) { parent[node->left] = node; bfsQ.push(node->left); }
        if (node->right) { parent[node->right] = node; bfsQ.push(node->right); }
    }
    
    // Collect all ancestors of p
    unordered_set<TreeNode*> ancestors;
    while (p) {
        ancestors.insert(p);
        p = parent[p];
    }
    
    // First ancestor of q that is also ancestor of p = LCA
    while (!ancestors.count(q))
        q = parent[q];
    
    return q;
}
```

| Time | Space |
|------|-------|
| O(N) | O(N) parent map + ancestors set |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Recursive DFS | O(N) | O(H) | Elegant, interview standard ⭐ |
| Iterative parent map | O(N) | O(N) | When recursion not allowed |

---

## Similar Problems
- [LCA of BST (LC #235)](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/) — use BST property
- [LCA with Parent Pointers (LC #1650)](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree-iii/)
- [Distance Between Two Nodes](https://leetcode.com/problems/find-distance-in-a-binary-tree/)

## Related Patterns
- [Tree DFS](../../Patterns/16_Tree_DFS.md)

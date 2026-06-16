# Invert Binary Tree — LC #226

**Pattern:** Tree DFS/BFS  
**Difficulty:** Easy  
**Companies:** Google, Amazon  
**Link:** [LeetCode #226](https://leetcode.com/problems/invert-binary-tree/)

---

## Problem Statement

Given the root of a binary tree, invert the tree and return its root.

### Examples

```
Input:       4              Output:     4
           /   \                      /   \
          2     7           →        7     2
         / \   / \                  / \   / \
        1   3 6   9                9   6 3   1
```

---

## Approach 1 — Recursive DFS — O(N) ⭐

```cpp
TreeNode* invertTree(TreeNode* root) {
    if (!root) return nullptr;
    swap(root->left, root->right);
    invertTree(root->left);
    invertTree(root->right);
    return root;
}
```

---

## Approach 2 — Iterative BFS — O(N)

```cpp
TreeNode* invertTree(TreeNode* root) {
    if (!root) return nullptr;
    queue<TreeNode*> q;
    q.push(root);
    
    while (!q.empty()) {
        TreeNode* node = q.front(); q.pop();
        swap(node->left, node->right);
        if (node->left) q.push(node->left);
        if (node->right) q.push(node->right);
    }
    
    return root;
}
```

---

## Complexity Summary

| Approach | Time | Space |
|----------|------|-------|
| Recursive | O(N) | O(H) |
| BFS | O(N) | O(N) |

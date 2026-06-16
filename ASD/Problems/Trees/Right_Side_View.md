# Binary Tree Right Side View — LC #199

**Pattern:** BFS / DFS  
**Difficulty:** Medium  
**Companies:** Meta, Amazon, Microsoft  
**Link:** [LeetCode #199](https://leetcode.com/problems/binary-tree-right-side-view/)

---

## Problem Statement

Given the root of a binary tree, imagine yourself standing on the right side. Return the values of nodes you can see from top to bottom.

### Examples

```
Input: [1,2,3,null,5,null,4]    Output: [1,3,4]
       1          ← see 1
      / \
     2   3        ← see 3
      \   \
       5   4      ← see 4
```

---

## 🔑 Core Intuition

> "BFS level-order: take the LAST element of each level. Or DFS: visit right before left, first node at each depth = right side view."

---

## Approach 1 — BFS (Last of each level) — O(N)

```cpp
vector<int> rightSideView(TreeNode* root) {
    vector<int> result;
    if (!root) return result;
    
    queue<TreeNode*> q;
    q.push(root);
    
    while (!q.empty()) {
        int sz = q.size();
        for (int i = 0; i < sz; i++) {
            TreeNode* node = q.front(); q.pop();
            if (i == sz - 1) result.push_back(node->val);  // Last in level
            if (node->left) q.push(node->left);
            if (node->right) q.push(node->right);
        }
    }
    
    return result;
}
```

---

## Approach 2 — DFS (Right-first traversal) — O(N)

```cpp
vector<int> rightSideView(TreeNode* root) {
    vector<int> result;
    dfs(root, 0, result);
    return result;
}

void dfs(TreeNode* node, int depth, vector<int>& result) {
    if (!node) return;
    if (depth == result.size()) result.push_back(node->val);  // First node at this depth
    dfs(node->right, depth + 1, result);  // Visit right FIRST
    dfs(node->left, depth + 1, result);
}
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| BFS | O(N) | O(N) | Level-order, take last |
| DFS | O(N) | O(H) | Right-first, space efficient |

# Symmetric Tree / Same Tree — LC #101 / #100

**Pattern:** Tree DFS  
**Difficulty:** Easy  
**Companies:** Amazon, Microsoft, Meta  
**Link:** [LC #101](https://leetcode.com/problems/symmetric-tree/) / [LC #100](https://leetcode.com/problems/same-tree/)

---

## Problem Statement

### Symmetric Tree (LC #101)
Given the root of a binary tree, check whether it is a mirror of itself (i.e., symmetric around its center).

### Same Tree (LC #100)
Given the roots of two binary trees, check if they are the same.

### Examples

```
Symmetric:          Not Symmetric:
    1                   1
   / \                 / \
  2   2               2   2
 / \ / \               \   \
3  4 4  3               3   3
  ✓ (mirror)            ✗
```

---

## Same Tree — O(N)

```cpp
bool isSameTree(TreeNode* p, TreeNode* q) {
    if (!p && !q) return true;
    if (!p || !q) return false;
    return p->val == q->val && 
           isSameTree(p->left, q->left) && 
           isSameTree(p->right, q->right);
}
```

---

## Symmetric Tree

### Approach 1 — Recursive — O(N)

```cpp
bool isSymmetric(TreeNode* root) {
    if (!root) return true;
    return isMirror(root->left, root->right);
}

bool isMirror(TreeNode* left, TreeNode* right) {
    if (!left && !right) return true;
    if (!left || !right) return false;
    return left->val == right->val &&
           isMirror(left->left, right->right) &&   // Outer pair
           isMirror(left->right, right->left);     // Inner pair
}
```

| Time | Space |
|------|-------|
| O(N) | O(H) |

### Approach 2 — Iterative BFS — O(N)

```cpp
bool isSymmetric(TreeNode* root) {
    if (!root) return true;
    queue<TreeNode*> q;
    q.push(root->left);
    q.push(root->right);
    
    while (!q.empty()) {
        TreeNode* left = q.front(); q.pop();
        TreeNode* right = q.front(); q.pop();
        
        if (!left && !right) continue;
        if (!left || !right) return false;
        if (left->val != right->val) return false;
        
        q.push(left->left);   q.push(right->right);  // Outer
        q.push(left->right);  q.push(right->left);   // Inner
    }
    
    return true;
}
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Recursive | O(N) | O(H) | Clean |
| Iterative BFS | O(N) | O(N) | No recursion |

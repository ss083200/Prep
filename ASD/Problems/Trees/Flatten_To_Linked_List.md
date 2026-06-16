# Flatten Binary Tree to Linked List — LC #114

**Pattern:** Tree DFS / Morris  
**Difficulty:** Medium  
**Companies:** Meta, Amazon, Microsoft  
**Link:** [LeetCode #114](https://leetcode.com/problems/flatten-binary-tree-to-linked-list/)

---

## Problem Statement

Flatten a binary tree to a linked list in-place. The linked list should use the same `TreeNode` class where `right` points to next and `left` is always null. Order should be preorder traversal.

### Examples

```
Input:      1           Output:  1→2→3→4→5→6  (via right pointers)
           / \
          2   5
         / \   \
        3   4   6
```

---

## 🔑 Core Intuition

> "Process in REVERSE preorder (right→left→root). Keep track of prev node. Each node's right = prev, left = null."

---

## Approach 1 — Recursive (Reverse Preorder) — O(N)

```cpp
TreeNode* prev = nullptr;

void flatten(TreeNode* root) {
    if (!root) return;
    flatten(root->right);  // Process right first
    flatten(root->left);   // Then left
    root->right = prev;    // Point to previously processed node
    root->left = nullptr;
    prev = root;
}
```

---

## Approach 2 — Iterative (Morris-like) — O(N) time, O(1) space ⭐

**Intuition:** For each node with a left child, find the rightmost node of left subtree (predecessor in preorder), connect it to current's right, then move left subtree to right.

```cpp
void flatten(TreeNode* root) {
    TreeNode* curr = root;
    while (curr) {
        if (curr->left) {
            // Find rightmost of left subtree
            TreeNode* pred = curr->left;
            while (pred->right) pred = pred->right;
            
            // Connect predecessor to current's right
            pred->right = curr->right;
            // Move left subtree to right
            curr->right = curr->left;
            curr->left = nullptr;
        }
        curr = curr->right;
    }
}
```

| Time | Space |
|------|-------|
| O(N) | O(1) — no stack/recursion! |

---

## Approach 3 — Stack (Preorder simulation) — O(N)

```cpp
void flatten(TreeNode* root) {
    if (!root) return;
    stack<TreeNode*> st;
    st.push(root);
    
    while (!st.empty()) {
        TreeNode* node = st.top(); st.pop();
        if (node->right) st.push(node->right);
        if (node->left) st.push(node->left);
        node->left = nullptr;
        node->right = st.empty() ? nullptr : st.top();
    }
}
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Recursive reverse preorder | O(N) | O(H) | Uses global var |
| Morris-like iterative | O(N) | O(1) | Optimal ⭐ |
| Stack | O(N) | O(N) | Straightforward |

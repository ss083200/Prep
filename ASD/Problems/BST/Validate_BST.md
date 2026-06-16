# Validate Binary Search Tree — LC #98

**Pattern:** Inorder / Range Check  
**Difficulty:** Medium  
**Companies:** Amazon, Meta, Microsoft, Google  
**Link:** [LeetCode #98](https://leetcode.com/problems/validate-binary-search-tree/)

---

## Problem Statement

Determine if a binary tree is a valid BST. Every node's left subtree has values < node, right subtree has values > node.

---

## 🔑 Hook
> "Two approaches: (1) Pass valid range [low, high] down recursively. (2) Inorder traversal must produce strictly increasing sequence."

---

## Approach 1 — Range Validation (DFS) — O(N) ⭐

```cpp
bool isValidBST(TreeNode* root) {
    return validate(root, LONG_MIN, LONG_MAX);
}

bool validate(TreeNode* node, long low, long high) {
    if (!node) return true;
    if (node->val <= low || node->val >= high) return false;
    
    return validate(node->left, low, node->val) &&    // Left: must be < node
           validate(node->right, node->val, high);    // Right: must be > node
}
```

| Time | Space |
|------|-------|
| O(N) | O(H) recursion — O(N) worst, O(log N) balanced |

---

## Approach 2 — Inorder Traversal — O(N) ⭐

BST inorder = sorted. Track previous value and verify strictly increasing.

```cpp
bool isValidBST(TreeNode* root) {
    TreeNode* prev = nullptr;
    return inorder(root, prev);
}

bool inorder(TreeNode* node, TreeNode*& prev) {
    if (!node) return true;
    
    if (!inorder(node->left, prev)) return false;
    
    if (prev && node->val <= prev->val) return false;
    prev = node;
    
    return inorder(node->right, prev);
}
```

| Time | Space |
|------|-------|
| O(N) | O(H) |

---

## Approach 3 — Iterative Inorder (Stack) — O(N)

```cpp
bool isValidBST(TreeNode* root) {
    stack<TreeNode*> st;
    TreeNode* prev = nullptr;
    
    while (root || !st.empty()) {
        while (root) {
            st.push(root);
            root = root->left;
        }
        root = st.top(); st.pop();
        if (prev && root->val <= prev->val) return false;
        prev = root;
        root = root->right;
    }
    return true;
}
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Range DFS | O(N) | O(H) | Pass bounds down |
| Inorder recursive | O(N) | O(H) | Check sorted order |
| Inorder iterative | O(N) | O(H) | Stack-based |

## Related Patterns
- [Tree DFS](../../Patterns/15_Tree_DFS.md)

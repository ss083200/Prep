# Trim a BST — LC #669

**Pattern:** Recursive BST  
**Difficulty:** Medium  
**Companies:** Amazon  
**Link:** [LeetCode #669](https://leetcode.com/problems/trim-a-binary-search-tree/)

---

## Problem Statement

Given BST and range [low, high], trim tree so all node values are within range. Return the new root.

---

## 🔑 Hook
> "If node < low: entire left subtree is useless, recurse on right. If node > high: entire right subtree is useless, recurse on left. Otherwise keep node and trim both sides."

---

## Optimal — Recursive — O(N)

```cpp
TreeNode* trimBST(TreeNode* root, int low, int high) {
    if (!root) return nullptr;
    
    if (root->val < low) return trimBST(root->right, low, high);
    if (root->val > high) return trimBST(root->left, low, high);
    
    // root is in range
    root->left = trimBST(root->left, low, high);
    root->right = trimBST(root->right, low, high);
    return root;
}
```

| Time | Space |
|------|-------|
| O(N) | O(H) |

## Related Patterns
- [Tree DFS](../../Patterns/15_Tree_DFS.md)

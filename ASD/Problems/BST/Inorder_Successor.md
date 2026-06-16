# Inorder Successor in BST — LC #285 / GFG

**Pattern:** BST Property  
**Difficulty:** Medium  
**Companies:** Amazon, Microsoft  
**Link:** [LeetCode #285](https://leetcode.com/problems/inorder-successor-in-bst/) | [GFG](https://www.geeksforgeeks.org/problems/inorder-successor-in-bst/1)

---

## 🔑 Hook
> "If node has right subtree: successor = leftmost of right subtree. Otherwise: successor = last ancestor for which node is in left subtree."

---

## Approach 1 — Inorder Traversal — O(N)

Full inorder, find node, return next.

---

## Approach 2 — BST Property — O(H) ⭐

```cpp
TreeNode* inorderSuccessor(TreeNode* root, TreeNode* p) {
    TreeNode* successor = nullptr;
    
    while (root) {
        if (p->val < root->val) {
            successor = root;      // This could be the successor
            root = root->left;     // Look for closer (smaller) ancestor
        } else {
            root = root->right;    // Go right (successor is higher)
        }
    }
    
    return successor;
}
```

| Time | Space |
|------|-------|
| O(H) | O(1) |

---

## Complexity Summary

| Approach | Time | Space |
|----------|------|-------|
| Inorder full | O(N) | O(N) |
| BST search | O(H) | O(1) |

## Related Patterns
- [Tree DFS](../../Patterns/15_Tree_DFS.md)

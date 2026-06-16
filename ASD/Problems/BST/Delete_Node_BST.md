# Delete Node in BST — LC #450

**Pattern:** BST Operations  
**Difficulty:** Medium  
**Companies:** Amazon, Microsoft  
**Link:** [LeetCode #450](https://leetcode.com/problems/delete-node-in-a-bst/)

---

## Problem Statement

Delete a node with given key from BST and return the root.

---

## 🔑 Hook
> "Three cases: (1) Leaf → remove. (2) One child → replace with child. (3) Two children → replace value with inorder successor (smallest in right subtree), then delete successor."

---

## Optimal — Recursive — O(H)

```cpp
TreeNode* deleteNode(TreeNode* root, int key) {
    if (!root) return nullptr;
    
    if (key < root->val) {
        root->left = deleteNode(root->left, key);
    } else if (key > root->val) {
        root->right = deleteNode(root->right, key);
    } else {
        // Found node to delete
        if (!root->left) return root->right;   // Case 1 & 2
        if (!root->right) return root->left;   // Case 2
        
        // Case 3: Two children
        // Find inorder successor (smallest in right subtree)
        TreeNode* successor = root->right;
        while (successor->left) successor = successor->left;
        
        root->val = successor->val;  // Replace value
        root->right = deleteNode(root->right, successor->val);  // Delete successor
    }
    return root;
}
```

| Time | Space |
|------|-------|
| O(H) | O(H) recursion |

## Related Patterns
- [Tree DFS](../../Patterns/15_Tree_DFS.md)

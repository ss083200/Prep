# Search in BST — LC #700

**Pattern:** BST Property  
**Difficulty:** Easy  
**Companies:** Amazon  
**Link:** [LeetCode #700](https://leetcode.com/problems/search-in-a-binary-search-tree/)

---

## Optimal — O(H)

```cpp
TreeNode* searchBST(TreeNode* root, int val) {
    while (root && root->val != val)
        root = val < root->val ? root->left : root->right;
    return root;
}
```

| Time | Space |
|------|-------|
| O(H) | O(1) |

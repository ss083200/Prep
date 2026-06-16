# BST from Preorder Traversal — LC #1008

**Pattern:** Upper Bound / Stack  
**Difficulty:** Medium  
**Companies:** Amazon, Google  
**Link:** [LeetCode #1008](https://leetcode.com/problems/construct-binary-search-tree-from-preorder-traversal/)

---

## 🔑 Hook
> "Preorder: root comes first, then left subtree (all < root), then right subtree (all > root). Use upper bound to know when left subtree ends."

---

## Approach 1 — Recursive with Bounds — O(N) ⭐

```cpp
TreeNode* bstFromPreorder(vector<int>& preorder) {
    int idx = 0;
    return build(preorder, idx, INT_MAX);
}

TreeNode* build(vector<int>& pre, int& idx, int bound) {
    if (idx >= pre.size() || pre[idx] > bound) return nullptr;
    
    TreeNode* node = new TreeNode(pre[idx++]);
    node->left = build(pre, idx, node->val);   // Left: bound is current val
    node->right = build(pre, idx, bound);       // Right: bound from parent
    return node;
}
```

| Time | Space |
|------|-------|
| O(N) | O(H) |

---

## Approach 2 — Monotonic Stack — O(N)

```cpp
TreeNode* bstFromPreorder(vector<int>& preorder) {
    TreeNode* root = new TreeNode(preorder[0]);
    stack<TreeNode*> st;
    st.push(root);
    
    for (int i = 1; i < preorder.size(); i++) {
        TreeNode* node = new TreeNode(preorder[i]);
        if (preorder[i] < st.top()->val) {
            st.top()->left = node;
        } else {
            TreeNode* parent = nullptr;
            while (!st.empty() && preorder[i] > st.top()->val) {
                parent = st.top(); st.pop();
            }
            parent->right = node;
        }
        st.push(node);
    }
    return root;
}
```

---

## Complexity Summary

| Approach | Time | Space |
|----------|------|-------|
| Recursive bounds | O(N) | O(H) |
| Stack | O(N) | O(N) |

## Related Patterns
- [Tree Construction/LCA](../../Patterns/17_Tree_Construction_LCA.md)

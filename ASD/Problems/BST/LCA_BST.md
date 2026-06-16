# LCA of BST — LC #235

**Pattern:** BST Split Point  
**Difficulty:** Medium  
**Companies:** Meta, Amazon  
**Link:** [LeetCode #235](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/)

---

## Problem Statement

Given BST and two nodes p, q, find their Lowest Common Ancestor. (LCA = deepest node that is ancestor of both.)

---

## 🔑 Hook
> "Exploit BST property: if both p,q < node → go left. Both > node → go right. Split point (one on each side) → that's the LCA."

---

## Approach 1 — Generic LCA (ignoring BST property) — O(N)

```cpp
TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
    if (!root || root == p || root == q) return root;
    auto left = lowestCommonAncestor(root->left, p, q);
    auto right = lowestCommonAncestor(root->right, p, q);
    if (left && right) return root;
    return left ? left : right;
}
```

| Time | Space |
|------|-------|
| O(N) | O(N) worst |

---

## Approach 2 — BST Property (Recursive) — O(H) ⭐

```cpp
TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
    if (p->val < root->val && q->val < root->val)
        return lowestCommonAncestor(root->left, p, q);
    if (p->val > root->val && q->val > root->val)
        return lowestCommonAncestor(root->right, p, q);
    return root;  // Split point
}
```

---

## Approach 3 — BST Property (Iterative) — O(H) ⭐ OPTIMAL

```cpp
TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
    while (root) {
        if (p->val < root->val && q->val < root->val) root = root->left;
        else if (p->val > root->val && q->val > root->val) root = root->right;
        else return root;
    }
    return nullptr;
}
```

| Time | Space |
|------|-------|
| O(H) | O(1) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Generic LCA | O(N) | O(N) | Doesn't use BST |
| BST recursive | O(H) | O(H) | Uses ordering |
| BST iterative | O(H) | O(1) | Optimal |

## Related Patterns
- [Tree Construction/LCA](../../Patterns/17_Tree_Construction_LCA.md)

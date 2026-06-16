# Kth Smallest Element in BST — LC #230

**Pattern:** Inorder Traversal  
**Difficulty:** Medium  
**Companies:** Amazon, Meta, Google  
**Link:** [LeetCode #230](https://leetcode.com/problems/kth-smallest-element-in-a-bst/)

---

## Problem Statement

Given BST root and integer k, return the kth smallest value (1-indexed).

---

## 🔑 Hook
> "Inorder traversal of BST = sorted order. Do inorder, count to k, return that element. Early termination saves time."

---

## Approach 1 — Full Inorder + Index — O(N)

```cpp
int kthSmallest(TreeNode* root, int k) {
    vector<int> sorted;
    inorder(root, sorted);
    return sorted[k - 1];
}
void inorder(TreeNode* node, vector<int>& arr) {
    if (!node) return;
    inorder(node->left, arr);
    arr.push_back(node->val);
    inorder(node->right, arr);
}
```

| Time | Space |
|------|-------|
| O(N) | O(N) |

---

## Approach 2 — Inorder with Early Stop — O(H + k) ⭐

```cpp
int kthSmallest(TreeNode* root, int k) {
    int result = 0, count = 0;
    
    function<void(TreeNode*)> inorder = [&](TreeNode* node) {
        if (!node || count >= k) return;
        inorder(node->left);
        if (++count == k) { result = node->val; return; }
        inorder(node->right);
    };
    
    inorder(root);
    return result;
}
```

| Time | Space |
|------|-------|
| O(H + k) | O(H) |

---

## Approach 3 — Iterative Stack — O(H + k) ⭐

```cpp
int kthSmallest(TreeNode* root, int k) {
    stack<TreeNode*> st;
    
    while (true) {
        while (root) {
            st.push(root);
            root = root->left;
        }
        root = st.top(); st.pop();
        if (--k == 0) return root->val;
        root = root->right;
    }
}
```

---

## Approach 4 — Augmented BST (for frequent queries) — O(H)

Store subtree sizes. Navigate: if left size ≥ k go left, if left size = k-1 return root, else go right with k -= leftSize+1.

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Full inorder | O(N) | O(N) | Wasteful |
| Early stop | O(H + k) | O(H) | Optimal for single query |
| Augmented BST | O(H) | O(N) | Best for repeated queries |

## Related Patterns
- [Tree DFS](../../Patterns/15_Tree_DFS.md)

# BST Iterator — LC #173

**Pattern:** Controlled Inorder  
**Difficulty:** Medium  
**Companies:** Meta, Google, Amazon  
**Link:** [LeetCode #173](https://leetcode.com/problems/binary-search-tree-iterator/)

---

## Problem Statement

Implement BSTIterator with `next()` (return next smallest) and `hasNext()` operations, both in O(1) average time and O(H) memory.

---

## 🔑 Hook
> "Controlled inorder using a stack. Push all left children. On next(), pop top, push all lefts of its right child."

---

## Approach 1 — Flatten to Array — O(N) space

```cpp
class BSTIterator {
    vector<int> arr;
    int idx = 0;
public:
    BSTIterator(TreeNode* root) { inorder(root); }
    void inorder(TreeNode* n) {
        if (!n) return;
        inorder(n->left); arr.push_back(n->val); inorder(n->right);
    }
    int next() { return arr[idx++]; }
    bool hasNext() { return idx < arr.size(); }
};
```

| Time | Space |
|------|-------|
| O(1) next/hasNext | O(N) |

---

## Approach 2 — Controlled Stack — O(H) space ⭐ OPTIMAL

```cpp
class BSTIterator {
    stack<TreeNode*> st;
    
    void pushAllLeft(TreeNode* node) {
        while (node) {
            st.push(node);
            node = node->left;
        }
    }
    
public:
    BSTIterator(TreeNode* root) {
        pushAllLeft(root);
    }
    
    int next() {
        TreeNode* top = st.top(); st.pop();
        pushAllLeft(top->right);  // Process right subtree
        return top->val;
    }
    
    bool hasNext() {
        return !st.empty();
    }
};
```

| Time | Space |
|------|-------|
| O(1) amortized | O(H) |

---

## Complexity Summary

| Approach | Time (next) | Space | Notes |
|----------|-------------|-------|-------|
| Flatten | O(1) | O(N) | Simple but wasteful |
| Stack | O(1) amortized | O(H) | Optimal |

## Related Patterns
- [Tree DFS](../../Patterns/15_Tree_DFS.md)

# Recover Binary Search Tree — LC #99

**Pattern:** Morris Inorder  
**Difficulty:** Hard  
**Companies:** Amazon, Google  
**Link:** [LeetCode #99](https://leetcode.com/problems/recover-binary-search-tree/)

---

## Problem Statement

Two nodes of a BST are swapped by mistake. Recover the tree (fix it in-place) without changing its structure.

---

## 🔑 Hook
> "Inorder of valid BST is sorted. Two swapped elements create at most 2 inversions. Find the two violating nodes and swap their values."

```
Valid:   1 2 [3] 4 [5] 6 7
Swapped: 1 2 [5] 4 [3] 6 7
               ^       ^
        first violation  second violation
First bad: 5 (first element of first inversion)
Second bad: 3 (second element of last inversion)
```

---

## Approach 1 — Inorder to Array, Find Swapped — O(N) time, O(N) space

```cpp
void recoverTree(TreeNode* root) {
    vector<TreeNode*> nodes;
    inorder(root, nodes);
    
    TreeNode *first = nullptr, *second = nullptr;
    for (int i = 0; i < nodes.size() - 1; i++) {
        if (nodes[i]->val > nodes[i+1]->val) {
            if (!first) first = nodes[i];
            second = nodes[i+1];
        }
    }
    swap(first->val, second->val);
}
```

| Time | Space |
|------|-------|
| O(N) | O(N) |

---

## Approach 2 — Inorder with O(1) tracking (recursive) — O(N) time, O(H) space

```cpp
void recoverTree(TreeNode* root) {
    TreeNode *first = nullptr, *second = nullptr, *prev = nullptr;
    
    function<void(TreeNode*)> inorder = [&](TreeNode* node) {
        if (!node) return;
        inorder(node->left);
        
        if (prev && node->val < prev->val) {
            if (!first) first = prev;  // First bad element
            second = node;              // Second (update on each violation)
        }
        prev = node;
        
        inorder(node->right);
    };
    
    inorder(root);
    swap(first->val, second->val);
}
```

| Time | Space |
|------|-------|
| O(N) | O(H) stack |

---

## Approach 3 — Morris Traversal — O(N) time, O(1) space ⭐ OPTIMAL

Morris inorder traversal modifies tree temporarily (threading) but restores it. No recursion stack needed.

```cpp
void recoverTree(TreeNode* root) {
    TreeNode *first = nullptr, *second = nullptr, *prev = nullptr;
    TreeNode* curr = root;
    
    while (curr) {
        if (!curr->left) {
            // Visit curr
            if (prev && curr->val < prev->val) {
                if (!first) first = prev;
                second = curr;
            }
            prev = curr;
            curr = curr->right;
        } else {
            // Find inorder predecessor
            TreeNode* pred = curr->left;
            while (pred->right && pred->right != curr)
                pred = pred->right;
            
            if (!pred->right) {
                pred->right = curr;  // Create thread
                curr = curr->left;
            } else {
                pred->right = nullptr;  // Remove thread
                // Visit curr
                if (prev && curr->val < prev->val) {
                    if (!first) first = prev;
                    second = curr;
                }
                prev = curr;
                curr = curr->right;
            }
        }
    }
    
    swap(first->val, second->val);
}
```

| Time | Space |
|------|-------|
| O(N) | O(1) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Inorder to array | O(N) | O(N) | Simple |
| Recursive inorder | O(N) | O(H) | Track first/second |
| Morris traversal | O(N) | O(1) | Optimal space |

## Related Patterns
- [Tree DFS](../../Patterns/15_Tree_DFS.md)

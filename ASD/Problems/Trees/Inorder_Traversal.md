# Binary Tree Inorder Traversal — LC #94

**Pattern:** Tree Traversal  
**Difficulty:** Easy  
**Companies:** Amazon, Microsoft, Google  
**Link:** [LeetCode #94](https://leetcode.com/problems/binary-tree-inorder-traversal/)

---

## Problem Statement

Given the root of a binary tree, return the inorder traversal of its nodes' values. (Left → Root → Right)

### Examples

```
Input: root = [1,null,2,3]      Output: [1,3,2]
     1
      \
       2
      /
     3

Input: root = [1,2,3,4,5]      Output: [4,2,5,1,3]
        1
       / \
      2   3
     / \
    4   5
```

---

## 🔑 Core Intuition

> "Inorder = Left-Root-Right. For BST, inorder gives sorted order. Three ways to implement: recursive (trivial), iterative stack (simulate recursion), Morris (O(1) space using threaded tree)."

```
╔═══════════════════════════════════════════════════════════════════╗
║  ALL THREE TRAVERSALS (know the pattern):                         ║
║                                                                   ║
║  Preorder:  ROOT → Left → Right   (used for serialization)      ║
║  Inorder:   Left → ROOT → Right   (gives sorted for BST)        ║
║  Postorder: Left → Right → ROOT   (used for deletion/eval)      ║
║                                                                   ║
║  Example:     1                                                  ║
║              / \                                                  ║
║             2   3     Preorder:  [1,2,4,5,3]                     ║
║            / \        Inorder:   [4,2,5,1,3]                     ║
║           4   5       Postorder: [4,5,2,3,1]                     ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — Recursive — O(N) time, O(H) space

```cpp
vector<int> inorderTraversal(TreeNode* root) {
    vector<int> result;
    inorder(root, result);
    return result;
}

void inorder(TreeNode* node, vector<int>& result) {
    if (!node) return;
    inorder(node->left, result);   // L
    result.push_back(node->val);   // Root
    inorder(node->right, result);  // R
}
```

| Time | Space |
|------|-------|
| O(N) | O(H) stack — H=log N balanced, H=N skewed |

---

## Approach 2 — Iterative with Stack — O(N) time, O(H) space

**Intuition:** Go as far left as possible (push to stack), then pop (visit), then go right.

```cpp
vector<int> inorderTraversal(TreeNode* root) {
    vector<int> result;
    stack<TreeNode*> st;
    TreeNode* curr = root;
    
    while (curr || !st.empty()) {
        // Go to the leftmost node
        while (curr) {
            st.push(curr);
            curr = curr->left;
        }
        // Visit the node
        curr = st.top(); st.pop();
        result.push_back(curr->val);
        // Move to right subtree
        curr = curr->right;
    }
    
    return result;
}
```

| Time | Space |
|------|-------|
| O(N) | O(H) |

---

## Approach 3 — Morris Traversal — O(N) time, O(1) space ⭐

**Intuition:** Temporarily thread the tree: make the rightmost node of left subtree point back to current node. This eliminates the need for a stack.

```cpp
vector<int> inorderTraversal(TreeNode* root) {
    vector<int> result;
    TreeNode* curr = root;
    
    while (curr) {
        if (!curr->left) {
            result.push_back(curr->val);  // Visit
            curr = curr->right;
        } else {
            // Find inorder predecessor (rightmost in left subtree)
            TreeNode* pred = curr->left;
            while (pred->right && pred->right != curr)
                pred = pred->right;
            
            if (!pred->right) {
                // Create thread: predecessor → current
                pred->right = curr;
                curr = curr->left;
            } else {
                // Thread exists: we've returned. Remove thread, visit.
                pred->right = nullptr;
                result.push_back(curr->val);
                curr = curr->right;
            }
        }
    }
    
    return result;
}
```

| Time | Space |
|------|-------|
| O(N) | O(1) — no stack, no recursion |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Recursive | O(N) | O(H) | Simplest, interview default |
| Iterative stack | O(N) | O(H) | Follow-up if asked "no recursion" |
| Morris | O(N) | O(1) | O(1) space — impressive in interview |

---

## Similar Problems
- [Preorder Traversal (LC #144)](https://leetcode.com/problems/binary-tree-preorder-traversal/)
- [Postorder Traversal (LC #145)](https://leetcode.com/problems/binary-tree-postorder-traversal/)
- [Kth Smallest in BST (LC #230)](https://leetcode.com/problems/kth-smallest-element-in-a-bst/)

## Related Patterns
- [Tree Traversal](../../Patterns/15_Tree_Traversal.md)

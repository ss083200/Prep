# Construct Binary Tree from Preorder and Inorder — LC #105

**Pattern:** Tree Construction  
**Difficulty:** Medium  
**Companies:** Amazon, Meta, Google, Microsoft  
**Link:** [LeetCode #105](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/)

---

## Problem Statement

Given two integer arrays `preorder` and `inorder` where `preorder` is the preorder traversal and `inorder` is the inorder traversal, construct and return the binary tree.

### Examples

```
Input: preorder = [3,9,20,15,7], inorder = [9,3,15,20,7]
Output:
       3
      / \
     9  20
       /  \
      15   7
```

---

## 🔑 Core Intuition

> "Preorder's first element = root. Find root in inorder → everything LEFT of it = left subtree, everything RIGHT = right subtree. Recurse."

```
╔═══════════════════════════════════════════════════════════════════╗
║  preorder: [3, 9, 20, 15, 7]    inorder: [9, 3, 15, 20, 7]    ║
║             ^root                              ^root position    ║
║                                                                   ║
║  In inorder, root at index 1:                                    ║
║    Left subtree inorder:  [9]        (elements before root)      ║
║    Right subtree inorder: [15,20,7]  (elements after root)       ║
║                                                                   ║
║  Left subtree size = 1                                           ║
║    Left preorder: [9]                                            ║
║    Right preorder: [20, 15, 7]                                   ║
║                                                                   ║
║  Recurse on each subtree with their respective slices!           ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — Recursive with HashMap — O(N) ⭐

```cpp
TreeNode* buildTree(vector<int>& preorder, vector<int>& inorder) {
    unordered_map<int, int> inMap;  // value → index in inorder
    for (int i = 0; i < inorder.size(); i++)
        inMap[inorder[i]] = i;
    
    int preIdx = 0;
    return build(preorder, preIdx, inMap, 0, inorder.size() - 1);
}

TreeNode* build(vector<int>& preorder, int& preIdx, 
                unordered_map<int, int>& inMap, int inLeft, int inRight) {
    if (inLeft > inRight) return nullptr;
    
    int rootVal = preorder[preIdx++];
    TreeNode* root = new TreeNode(rootVal);
    
    int inIdx = inMap[rootVal];  // Root's position in inorder
    
    root->left = build(preorder, preIdx, inMap, inLeft, inIdx - 1);
    root->right = build(preorder, preIdx, inMap, inIdx + 1, inRight);
    
    return root;
}
```

| Time | Space |
|------|-------|
| O(N) | O(N) map + O(H) stack |

---

## Approach 2 — Without HashMap (O(N²) per lookup)

```cpp
TreeNode* buildTree(vector<int>& preorder, vector<int>& inorder) {
    int preIdx = 0;
    return build(preorder, inorder, preIdx, 0, inorder.size() - 1);
}

TreeNode* build(vector<int>& preorder, vector<int>& inorder,
                int& preIdx, int inLeft, int inRight) {
    if (inLeft > inRight) return nullptr;
    
    int rootVal = preorder[preIdx++];
    TreeNode* root = new TreeNode(rootVal);
    
    // Linear search for root in inorder (O(N) per call → O(N²) total)
    int inIdx = inLeft;
    while (inorder[inIdx] != rootVal) inIdx++;
    
    root->left = build(preorder, inorder, preIdx, inLeft, inIdx - 1);
    root->right = build(preorder, inorder, preIdx, inIdx + 1, inRight);
    
    return root;
}
```

| Time | Space |
|------|-------|
| O(N²) worst | O(H) stack |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| HashMap + recursive | O(N) | O(N) | Optimal ⭐ |
| Linear search | O(N²) | O(H) | Simpler but slower |

---

## Similar Problems
- [Construct from Inorder+Postorder (LC #106)](https://leetcode.com/problems/construct-binary-tree-from-inorder-and-postorder-traversal/)
- [Construct BST from Preorder (LC #1008)](https://leetcode.com/problems/construct-binary-search-tree-from-preorder-traversal/)

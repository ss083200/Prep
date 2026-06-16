# Balanced Binary Tree — LC #110

**Pattern:** Tree DFS  
**Difficulty:** Easy  
**Companies:** Amazon, Google, Meta  
**Link:** [LeetCode #110](https://leetcode.com/problems/balanced-binary-tree/)

---

## Problem Statement

Given a binary tree, determine if it is height-balanced (difference of heights of left and right subtrees of every node ≤ 1).

### Examples

```
Input: [3,9,20,null,null,15,7]    Output: true
       3
      / \
     9  20     |height(left)=1, height(right)=2| → diff=1 ≤ 1 ✓
       /  \
      15   7

Input: [1,2,2,3,3,null,null,4,4]  Output: false
```

---

## Approach 1 — Top-Down (Naive) — O(N²)

**Idea:** For each node, compute height of left and right. Check balance. Problem: recomputes heights.

```cpp
bool isBalanced(TreeNode* root) {
    if (!root) return true;
    int lh = height(root->left);
    int rh = height(root->right);
    return abs(lh - rh) <= 1 && isBalanced(root->left) && isBalanced(root->right);
}

int height(TreeNode* node) {
    if (!node) return 0;
    return 1 + max(height(node->left), height(node->right));
}
```

| Time | Space |
|------|-------|
| O(N²) — height called for each node | O(N) |

---

## Approach 2 — Bottom-Up (Optimal) — O(N) ⭐

**Intuition:** Compute height and check balance in SAME recursion. Return -1 if unbalanced.

```cpp
bool isBalanced(TreeNode* root) {
    return checkHeight(root) != -1;
}

int checkHeight(TreeNode* node) {
    if (!node) return 0;
    
    int leftH = checkHeight(node->left);
    if (leftH == -1) return -1;  // Left subtree unbalanced
    
    int rightH = checkHeight(node->right);
    if (rightH == -1) return -1; // Right subtree unbalanced
    
    if (abs(leftH - rightH) > 1) return -1;  // Current node unbalanced
    
    return 1 + max(leftH, rightH);
}
```

| Time | Space |
|------|-------|
| O(N) — each node visited once | O(H) stack |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Top-down | O(N²) | O(N) | Recomputes heights |
| Bottom-up | O(N) | O(H) | Optimal ⭐ |

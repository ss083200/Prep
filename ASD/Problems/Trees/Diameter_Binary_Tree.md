# Diameter of Binary Tree — LC #543

**Pattern:** Tree DFS  
**Difficulty:** Easy  
**Companies:** Meta, Amazon, Google, Microsoft  
**Link:** [LeetCode #543](https://leetcode.com/problems/diameter-of-binary-tree/)

---

## Problem Statement

Given the root of a binary tree, return the length of the **diameter** of the tree. The diameter is the length of the longest path between any two nodes (may or may not pass through root). Length = number of edges.

### Examples

```
Input: root = [1,2,3,4,5]    Output: 3  (path: 4→2→1→3 or 5→2→1→3)

         1
        / \
       2   3       Diameter = leftHeight(2) + rightHeight(2) at node 1
      / \             = 2 + 1 = 3 edges
     4   5
```

---

## 🔑 Core Intuition

> "At each node, the longest path THROUGH it = leftHeight + rightHeight. Diameter = max of this across all nodes. Compute heights post-order, tracking global max."

```
╔═══════════════════════════════════════════════════════════════════╗
║  KEY: Diameter might not pass through root!                       ║
║                                                                   ║
║         1             Here diameter passes through node 2:       ║
║        /              path = 5→3→2→4→6 = 4 edges               ║
║       2                                                          ║
║      / \              At node 2: leftH=2, rightH=2              ║
║     3   4             diameter through 2 = 2+2 = 4              ║
║    /     \                                                       ║
║   5       6           At node 1: leftH=3, rightH=0              ║
║                       diameter through 1 = 3+0 = 3 (less!)      ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — DFS with Global Variable — O(N) ⭐

```cpp
int diameterOfBinaryTree(TreeNode* root) {
    int diameter = 0;
    height(root, diameter);
    return diameter;
}

int height(TreeNode* node, int& diameter) {
    if (!node) return 0;
    
    int leftH = height(node->left, diameter);
    int rightH = height(node->right, diameter);
    
    // Update diameter: longest path through this node
    diameter = max(diameter, leftH + rightH);
    
    // Return height of this subtree
    return 1 + max(leftH, rightH);
}
```

| Time | Space |
|------|-------|
| O(N) | O(H) stack |

---

## Approach 2 — Iterative Post-Order — O(N)

```cpp
int diameterOfBinaryTree(TreeNode* root) {
    if (!root) return 0;
    int diameter = 0;
    unordered_map<TreeNode*, int> heights;
    heights[nullptr] = 0;
    
    stack<TreeNode*> st;
    st.push(root);
    TreeNode* prev = nullptr;
    
    while (!st.empty()) {
        TreeNode* curr = st.top();
        if ((!curr->left && !curr->right) ||
            (prev && (prev == curr->left || prev == curr->right))) {
            st.pop();
            int lh = heights[curr->left];
            int rh = heights[curr->right];
            heights[curr] = 1 + max(lh, rh);
            diameter = max(diameter, lh + rh);
            prev = curr;
        } else {
            if (curr->right) st.push(curr->right);
            if (curr->left) st.push(curr->left);
        }
    }
    
    return diameter;
}
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| DFS recursive | O(N) | O(H) | Clean, standard ⭐ |
| Iterative post-order | O(N) | O(N) | When recursion not allowed |

---

## Similar Problems
- [Binary Tree Maximum Path Sum (LC #124)](https://leetcode.com/problems/binary-tree-maximum-path-sum/)
- [Longest Univalue Path (LC #687)](https://leetcode.com/problems/longest-univalue-path/)

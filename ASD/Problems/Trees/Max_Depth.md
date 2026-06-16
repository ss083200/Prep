# Maximum Depth of Binary Tree — LC #104

**Pattern:** Tree DFS/BFS  
**Difficulty:** Easy  
**Companies:** Amazon, Microsoft, Google, Meta  
**Link:** [LeetCode #104](https://leetcode.com/problems/maximum-depth-of-binary-tree/)

---

## Problem Statement

Given the root of a binary tree, return its maximum depth. A tree's maximum depth is the number of nodes along the longest path from the root to the farthest leaf.

### Examples

```
Input: root = [3,9,20,null,null,15,7]    Output: 3
       3          depth 1
      / \
     9  20        depth 2
       /  \
      15   7      depth 3
```

---

## 🔑 Core Intuition

> "Depth = 1 + max(left_depth, right_depth). Base case: null node has depth 0."

---

## Approach 1 — DFS Recursive — O(N)

```cpp
int maxDepth(TreeNode* root) {
    if (!root) return 0;
    return 1 + max(maxDepth(root->left), maxDepth(root->right));
}
```

| Time | Space |
|------|-------|
| O(N) | O(H) stack |

---

## Approach 2 — BFS Level Order — O(N)

```cpp
int maxDepth(TreeNode* root) {
    if (!root) return 0;
    queue<TreeNode*> q;
    q.push(root);
    int depth = 0;
    
    while (!q.empty()) {
        depth++;
        int sz = q.size();
        for (int i = 0; i < sz; i++) {
            TreeNode* node = q.front(); q.pop();
            if (node->left) q.push(node->left);
            if (node->right) q.push(node->right);
        }
    }
    
    return depth;
}
```

| Time | Space |
|------|-------|
| O(N) | O(N) queue (worst case full level) |

---

## Approach 3 — Iterative DFS with Stack — O(N)

```cpp
int maxDepth(TreeNode* root) {
    if (!root) return 0;
    stack<pair<TreeNode*, int>> st;
    st.push({root, 1});
    int maxD = 0;
    
    while (!st.empty()) {
        auto [node, depth] = st.top(); st.pop();
        maxD = max(maxD, depth);
        if (node->left) st.push({node->left, depth + 1});
        if (node->right) st.push({node->right, depth + 1});
    }
    
    return maxD;
}
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| DFS recursive | O(N) | O(H) | Cleanest |
| BFS level-order | O(N) | O(N) | Counts levels |
| Iterative DFS | O(N) | O(H) | No recursion |

---

## Similar Problems
- [Minimum Depth (LC #111)](https://leetcode.com/problems/minimum-depth-of-binary-tree/)
- [Balanced Binary Tree (LC #110)](https://leetcode.com/problems/balanced-binary-tree/)
- [Diameter of Binary Tree (LC #543)](https://leetcode.com/problems/diameter-of-binary-tree/)

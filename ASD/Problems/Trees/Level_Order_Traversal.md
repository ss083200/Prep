# Level Order Traversal — LC #102

**Pattern:** BFS  
**Difficulty:** Medium  
**Companies:** Amazon, Meta, Microsoft, Google  
**Link:** [LeetCode #102](https://leetcode.com/problems/binary-tree-level-order-traversal/)

---

## Problem Statement

Given the root of a binary tree, return the level order traversal of its nodes' values (i.e., from left to right, level by level).

### Examples

```
Input: root = [3,9,20,null,null,15,7]
Output: [[3],[9,20],[15,7]]

       3         ← level 0: [3]
      / \
     9  20       ← level 1: [9, 20]
       /  \
      15   7     ← level 2: [15, 7]
```

---

## 🔑 Core Intuition

> "BFS with size-tracking: at each level, process exactly queue.size() nodes (the entire level), then advance."

---

## Approach 1 — BFS with Queue — O(N) ⭐ STANDARD

```cpp
vector<vector<int>> levelOrder(TreeNode* root) {
    vector<vector<int>> result;
    if (!root) return result;
    
    queue<TreeNode*> q;
    q.push(root);
    
    while (!q.empty()) {
        int sz = q.size();  // Number of nodes at current level
        vector<int> level;
        
        for (int i = 0; i < sz; i++) {
            TreeNode* node = q.front(); q.pop();
            level.push_back(node->val);
            if (node->left) q.push(node->left);
            if (node->right) q.push(node->right);
        }
        
        result.push_back(level);
    }
    
    return result;
}
```

| Time | Space |
|------|-------|
| O(N) | O(N) — queue holds at most one level |

---

## Approach 2 — DFS Recursive (track depth) — O(N)

```cpp
vector<vector<int>> levelOrder(TreeNode* root) {
    vector<vector<int>> result;
    dfs(root, 0, result);
    return result;
}

void dfs(TreeNode* node, int depth, vector<vector<int>>& result) {
    if (!node) return;
    if (depth == result.size()) result.push_back({});  // New level
    result[depth].push_back(node->val);
    dfs(node->left, depth + 1, result);
    dfs(node->right, depth + 1, result);
}
```

| Time | Space |
|------|-------|
| O(N) | O(H) stack + O(N) result |

---

## Variants (Same BFS template)

| Problem | Modification |
|---------|-------------|
| Zigzag Level Order (LC #103) | Alternate left→right, right→left |
| Bottom-up Level Order (LC #107) | Reverse final result |
| Right Side View (LC #199) | Take last element of each level |
| Average of Levels (LC #637) | Compute average per level |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| BFS queue | O(N) | O(N) | Standard for level-order |
| DFS recursive | O(N) | O(H) | Works but less intuitive |

---

## Similar Problems
- [Zigzag Level Order (LC #103)](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/)
- [Right Side View (LC #199)](https://leetcode.com/problems/binary-tree-right-side-view/)
- [Vertical Order Traversal (LC #987)](https://leetcode.com/problems/vertical-order-traversal-of-a-binary-tree/)

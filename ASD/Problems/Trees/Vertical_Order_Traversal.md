# Vertical Order Traversal — LC #987

**Pattern:** BFS/DFS + Sorting  
**Difficulty:** Hard  
**Companies:** Meta, Amazon, Google  
**Link:** [LeetCode #987](https://leetcode.com/problems/vertical-order-traversal-of-a-binary-tree/)

---

## Problem Statement

Given the root of a binary tree, return the vertical order traversal. For each column from left to right, report values from top to bottom (if same row and column, sort by value).

### Examples

```
Input: [3,9,20,null,null,15,7]
         3        (col=0, row=0)
        / \
       9  20      (col=-1,row=1) (col=1,row=1)
         /  \
        15   7    (col=0,row=2) (col=2,row=2)

Output: [[9],[3,15],[20],[7]]
         col:-1  col:0  col:1  col:2
```

---

## 🔑 Core Intuition

> "Assign (column, row) coordinates to each node. Root = (0,0). Left child = (col-1, row+1). Right = (col+1, row+1). Group by column, sort by row then value."

---

## Approach — BFS/DFS + Map — O(N log N)

```cpp
vector<vector<int>> verticalTraversal(TreeNode* root) {
    // map: column → vector of (row, value) pairs
    map<int, vector<pair<int,int>>> colMap;  // sorted by column
    
    // BFS with coordinates
    queue<tuple<TreeNode*, int, int>> q;  // node, col, row
    q.push({root, 0, 0});
    
    while (!q.empty()) {
        auto [node, col, row] = q.front(); q.pop();
        colMap[col].push_back({row, node->val});
        if (node->left) q.push({node->left, col-1, row+1});
        if (node->right) q.push({node->right, col+1, row+1});
    }
    
    vector<vector<int>> result;
    for (auto& [col, nodes] : colMap) {
        sort(nodes.begin(), nodes.end());  // Sort by (row, value)
        vector<int> colVals;
        for (auto& [row, val] : nodes) colVals.push_back(val);
        result.push_back(colVals);
    }
    
    return result;
}
```

| Time | Space |
|------|-------|
| O(N log N) | O(N) |

---

## Similar Problems
- [Binary Tree Right Side View (LC #199)](https://leetcode.com/problems/binary-tree-right-side-view/)
- [Top View / Bottom View of Binary Tree](https://www.geeksforgeeks.org/print-nodes-top-view-binary-tree/)

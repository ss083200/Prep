# Zigzag Level Order / Boundary Traversal — LC #103 / LC #545

**Pattern:** BFS / Tree Traversal  
**Difficulty:** Medium  
**Companies:** Google, Amazon, Meta, Microsoft  

---

## Zigzag Level Order Traversal (LC #103)

### Problem
Return zigzag level order: left-to-right, then right-to-left, alternating.

### Intuition
> "Standard BFS but reverse every other level. Or use a deque to add from alternating ends."

```cpp
vector<vector<int>> zigzagLevelOrder(TreeNode* root) {
    if (!root) return {};
    vector<vector<int>> result;
    queue<TreeNode*> q;
    q.push(root);
    bool leftToRight = true;
    
    while (!q.empty()) {
        int size = q.size();
        vector<int> level(size);
        
        for (int i = 0; i < size; i++) {
            TreeNode* node = q.front(); q.pop();
            int idx = leftToRight ? i : size - 1 - i;
            level[idx] = node->val;
            if (node->left) q.push(node->left);
            if (node->right) q.push(node->right);
        }
        
        result.push_back(level);
        leftToRight = !leftToRight;
    }
    
    return result;
}
```

| Time | Space |
|------|-------|
| O(N) | O(N) |

---

## Boundary of Binary Tree (LC #545)

### Problem
Return boundary values in anti-clockwise: left boundary + leaves + right boundary (reversed).

### Intuition
> "Three parts: (1) left boundary (top-down, exclude leaf), (2) all leaves (left-to-right), (3) right boundary (bottom-up, exclude leaf). Be careful not to double-count."

```cpp
vector<int> boundaryOfBinaryTree(TreeNode* root) {
    if (!root) return {};
    vector<int> result = {root->val};
    
    // Left boundary (excluding root and leaf)
    TreeNode* node = root->left;
    while (node) {
        if (!isLeaf(node)) result.push_back(node->val);
        node = node->left ? node->left : node->right;
    }
    
    // Leaves (left to right)
    addLeaves(root, result);
    
    // Right boundary (bottom-up, excluding root and leaf)
    vector<int> rightBound;
    node = root->right;
    while (node) {
        if (!isLeaf(node)) rightBound.push_back(node->val);
        node = node->right ? node->right : node->left;
    }
    reverse(rightBound.begin(), rightBound.end());
    result.insert(result.end(), rightBound.begin(), rightBound.end());
    
    return result;
}

bool isLeaf(TreeNode* node) { return !node->left && !node->right; }

void addLeaves(TreeNode* node, vector<int>& result) {
    if (!node) return;
    if (isLeaf(node)) { result.push_back(node->val); return; }
    addLeaves(node->left, result);
    addLeaves(node->right, result);
}
```

| Time | Space |
|------|-------|
| O(N) | O(N) |

---

## Populating Next Right Pointers (LC #116 / #117)

### Problem
Connect each node to its next right node at same level.

### Approach 1 — BFS (works for any tree)

```cpp
Node* connect(Node* root) {
    if (!root) return nullptr;
    queue<Node*> q;
    q.push(root);
    
    while (!q.empty()) {
        int size = q.size();
        for (int i = 0; i < size; i++) {
            Node* node = q.front(); q.pop();
            node->next = (i < size - 1) ? q.front() : nullptr;
            if (node->left) q.push(node->left);
            if (node->right) q.push(node->right);
        }
    }
    return root;
}
```

### Approach 2 — O(1) Space (Perfect Binary Tree only, LC #116)

```cpp
Node* connect(Node* root) {
    Node* level = root;
    while (level && level->left) {
        Node* curr = level;
        while (curr) {
            curr->left->next = curr->right;
            if (curr->next) curr->right->next = curr->next->left;
            curr = curr->next;
        }
        level = level->left;
    }
    return root;
}
```

| Approach | Time | Space |
|----------|------|-------|
| BFS | O(N) | O(N) |
| Level pointer | O(N) | O(1) ⭐ |

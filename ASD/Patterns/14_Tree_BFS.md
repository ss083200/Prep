# 14 — Tree BFS (Level Order Traversal)

> **Recognize me when:** you need to process a tree **level by level** — level order output, zigzag, right/left side view, level averages, connecting nodes on the same level, or finding the minimum depth. A queue processes nodes breadth-first in O(n).

---

## The Idea

Use a **queue**. Process the tree one level at a time by capturing the queue size *before* expanding a level — that size is exactly the number of nodes on the current level.

```mermaid
flowchart TD
    R["root"] --> A["level 0: [root]"]
    A --> B["level 1: root's children"]
    B --> C["level 2: grandchildren"]
    note["At each step, levelSize = queue.size() BEFORE expanding."]
```

---

## Template — Level Order (LC #102)

```cpp
vector<vector<int>> levelOrder(TreeNode* root) {
    vector<vector<int>> res;
    if (!root) return res;
    queue<TreeNode*> q;
    q.push(root);
    while (!q.empty()) {
        int levelSize = q.size();        // nodes on this level
        vector<int> level;
        for (int i = 0; i < levelSize; i++) {
            TreeNode* node = q.front(); q.pop();
            level.push_back(node->val);
            if (node->left)  q.push(node->left);
            if (node->right) q.push(node->right);
        }
        res.push_back(level);
    }
    return res;
}
```

> **The `levelSize` snapshot is the whole trick:** freeze the count before the inner loop so newly enqueued children belong to the *next* level, not this one.

---

## Variant — Zigzag (LC #103)

Alternate left-to-right and right-to-left per level — just reverse on odd levels.

```cpp
vector<vector<int>> zigzag(TreeNode* root) {
    vector<vector<int>> res;
    if (!root) return res;
    queue<TreeNode*> q; q.push(root);
    bool leftToRight = true;
    while (!q.empty()) {
        int n = q.size();
        vector<int> level(n);
        for (int i = 0; i < n; i++) {
            TreeNode* node = q.front(); q.pop();
            int idx = leftToRight ? i : n - 1 - i;   // fill from the correct end
            level[idx] = node->val;
            if (node->left)  q.push(node->left);
            if (node->right) q.push(node->right);
        }
        res.push_back(level);
        leftToRight = !leftToRight;
    }
    return res;
}
```

---

## Variant — Right Side View (LC #199)

The **last node** dequeued on each level is the rightmost visible node.

```cpp
vector<int> rightSideView(TreeNode* root) {
    vector<int> res;
    if (!root) return res;
    queue<TreeNode*> q; q.push(root);
    while (!q.empty()) {
        int n = q.size();
        for (int i = 0; i < n; i++) {
            TreeNode* node = q.front(); q.pop();
            if (i == n - 1) res.push_back(node->val);   // last = rightmost
            if (node->left)  q.push(node->left);
            if (node->right) q.push(node->right);
        }
    }
    return res;
}
```

```mermaid
flowchart LR
    note["Right view = last node per level.<br/>Left view = first node per level (i == 0)."]
```

---

## Variant — Minimum Depth (LC #111)

BFS finds the **shallowest leaf** first, so you can return early — faster than DFS for wide trees.

```cpp
int minDepth(TreeNode* root) {
    if (!root) return 0;
    queue<TreeNode*> q; q.push(root);
    int depth = 1;
    while (!q.empty()) {
        int n = q.size();
        for (int i = 0; i < n; i++) {
            TreeNode* node = q.front(); q.pop();
            if (!node->left && !node->right) return depth;   // first leaf
            if (node->left)  q.push(node->left);
            if (node->right) q.push(node->right);
        }
        depth++;
    }
    return depth;
}
```

---

## Recognition Signals

- "Level order / level-by-level" processing or output.
- "Zigzag / spiral" traversal.
- "Right/left side view," "average/largest of each level."
- "Connect nodes at the same level" (populate next pointers).
- "Minimum depth" / shortest path to a leaf → BFS short-circuits.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Binary Tree Level Order Traversal (LC #102) | Medium | Classic |
| Average of Levels (LC #637) | Easy | Per-level aggregate |
| Minimum Depth of Binary Tree (LC #111) | Easy | Early exit |
| Binary Tree Right Side View (LC #199) | Medium | Last per level |
| Binary Tree Zigzag Level Order (LC #103) | Medium | Alternate direction |
| Populating Next Right Pointers (LC #116/#117) | Medium | Connect level |
| Find Largest Value in Each Tree Row (LC #515) | Medium | Per-level max |

---

## Related Files
- Patterns: [Tree DFS](15_Tree_DFS.md), [Tree Views & Traversals](16_Tree_Views_Traversals.md), [Graph BFS/DFS](19_Graph_BFS_DFS.md)
- Concepts: [Trees, Binary Trees & BST](../Concepts/Trees_Binary_Trees_BST.md)
- Problems: [Trees](../Problems/Trees/README.md)

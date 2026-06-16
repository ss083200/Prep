# 16 — Tree Views & Special Traversals

> **Recognize me when:** you need a **projection** of the tree — top view, bottom view, left/right view, vertical order, boundary, or diagonal — or an **inorder/preorder** traversal with O(1) space (Morris). These combine BFS/DFS with a coordinate or ordering key.

---

## The Idea — Coordinate-Keyed Traversal

Assign each node a coordinate (horizontal distance, column, depth) and **group nodes by that key**. BFS guarantees a consistent top-to-bottom, level-order tie-breaking.

```mermaid
flowchart TD
    R["root (hd=0)"] --> L["left (hd=-1)"]
    R --> Ri["right (hd=+1)"]
    L --> LL["(hd=-2)"]
    Ri --> RR["(hd=+2)"]
    note["Horizontal distance (hd): left = hd-1, right = hd+1.<br/>Group by hd for vertical/top/bottom views."]
```

---

## Vertical Order Traversal (LC #314 / #987)

Group by **column (horizontal distance)**. Use BFS so nodes higher up come first; within a column at the same row, sort by value (LC #987).

```cpp
vector<vector<int>> verticalOrder(TreeNode* root) {
    vector<vector<int>> res;
    if (!root) return res;
    map<int, vector<int>> cols;                 // hd → values (map keeps order)
    queue<pair<TreeNode*,int>> q;
    q.push({root, 0});
    while (!q.empty()) {
        auto [node, hd] = q.front(); q.pop();
        cols[hd].push_back(node->val);
        if (node->left)  q.push({node->left,  hd - 1});
        if (node->right) q.push({node->right, hd + 1});
    }
    for (auto& [hd, vals] : cols) res.push_back(vals);
    return res;
}
```

---

## Top View & Bottom View

- **Top view:** the *first* node seen at each horizontal distance (BFS).
- **Bottom view:** the *last* node seen at each horizontal distance (BFS overwrites).

```cpp
vector<int> bottomView(TreeNode* root) {
    map<int,int> hdToVal;                        // hd → latest value
    queue<pair<TreeNode*,int>> q;
    if (root) q.push({root, 0});
    while (!q.empty()) {
        auto [node, hd] = q.front(); q.pop();
        hdToVal[hd] = node->val;                 // overwrite → keeps lowest
        if (node->left)  q.push({node->left,  hd - 1});
        if (node->right) q.push({node->right, hd + 1});
    }
    vector<int> res;
    for (auto& [hd, v] : hdToVal) res.push_back(v);
    return res;
}
```

> **Top vs bottom = "keep first" vs "keep last"** at each horizontal distance. For top view, only insert if `hd` not already present; for bottom view, always overwrite.

---

## Morris Inorder Traversal — O(1) Space (LC #99 / #94)

Threads the tree temporarily to avoid a stack or recursion. For each node with a left child, find its inorder predecessor and create a temporary link back.

```cpp
vector<int> morrisInorder(TreeNode* root) {
    vector<int> res;
    TreeNode* cur = root;
    while (cur) {
        if (!cur->left) {
            res.push_back(cur->val);             // visit
            cur = cur->right;
        } else {
            TreeNode* pred = cur->left;          // inorder predecessor
            while (pred->right && pred->right != cur) pred = pred->right;
            if (!pred->right) {
                pred->right = cur;               // create thread
                cur = cur->left;
            } else {
                pred->right = nullptr;           // remove thread
                res.push_back(cur->val);         // visit
                cur = cur->right;
            }
        }
    }
    return res;
}
```

```mermaid
flowchart LR
    note["Thread the predecessor's right pointer back to the current node.<br/>Second visit removes the thread → O(1) space, O(n) time."]
```

---

## Boundary Traversal (LC #545)

Concatenate: left boundary (top-down, excluding leaves) + all leaves (left-to-right) + right boundary (bottom-up, excluding leaves). Handle root once.

```mermaid
flowchart LR
    note["Boundary = left edge ↓ + leaves → + right edge ↑.<br/>Careful not to double-count root or leaves."]
```

---

## Recognition Signals

- "Top/bottom/left/right view of the tree."
- "Vertical order traversal" / "column-wise" output.
- "Diagonal traversal" (group by `row - col` style key).
- "Boundary traversal" of the tree.
- "Inorder/preorder with O(1) space" → Morris threading.

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Binary Tree Inorder Traversal (LC #94) | Easy | Morris / stack |
| Binary Tree Right Side View (LC #199) | Medium | Last per level |
| Vertical Order Traversal (LC #314 / #987) | Medium / Hard | Column key |
| Top View of Binary Tree (GFG) | Medium | First per hd |
| Bottom View of Binary Tree (GFG) | Medium | Last per hd |
| Boundary of Binary Tree (LC #545) | Medium | Composite |
| Recover Binary Search Tree (LC #99) | Medium | Morris inorder |

---

## Related Files
- Patterns: [Tree BFS](14_Tree_BFS.md), [Tree DFS](15_Tree_DFS.md)
- Concepts: [Trees, Binary Trees & BST](../Concepts/Trees_Binary_Trees_BST.md) (Morris details)
- Problems: [Trees](../Problems/Trees/README.md)

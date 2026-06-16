# 17 — Tree Construction & Lowest Common Ancestor

> **Recognize me when:** you must **build a tree** from traversal arrays, **serialize/deserialize**, or find the **Lowest Common Ancestor (LCA)** / kth ancestor. These rely on traversal properties and (for repeated ancestor queries) binary lifting.

---

## Part A — Build Tree from Traversals

### From Preorder + Inorder (LC #105)

**Preorder** gives the root first; **inorder** splits left/right subtrees around that root. Recurse.

```mermaid
flowchart LR
    note["preorder[0] = root. Find root in inorder →<br/>everything left of it = left subtree, right = right subtree."]
```

```cpp
unordered_map<int,int> idx;              // value → index in inorder
int pre = 0;
TreeNode* build(vector<int>& preorder, vector<int>& inorder, int lo, int hi) {
    if (lo > hi) return nullptr;
    int rootVal = preorder[pre++];
    TreeNode* root = new TreeNode(rootVal);
    int mid = idx[rootVal];              // split point in inorder
    root->left  = build(preorder, inorder, lo, mid - 1);
    root->right = build(preorder, inorder, mid + 1, hi);
    return root;
}
TreeNode* buildTree(vector<int>& preorder, vector<int>& inorder) {
    for (int i = 0; i < (int)inorder.size(); i++) idx[inorder[i]] = i;
    return build(preorder, inorder, 0, inorder.size() - 1);
}
```

> **Why a hashmap:** locating the root in inorder is O(1) instead of O(n) per call, dropping construction from O(n²) to O(n). Postorder+inorder is symmetric (consume postorder from the back, build right before left).

---

## Part B — Serialize & Deserialize (LC #297)

Preorder with explicit null markers makes the structure unambiguous.

```cpp
void serialize(TreeNode* root, string& out) {
    if (!root) { out += "#,"; return; }  // null marker
    out += to_string(root->val) + ",";
    serialize(root->left, out);
    serialize(root->right, out);
}
TreeNode* deserialize(istringstream& in) {
    string token; getline(in, token, ',');
    if (token == "#") return nullptr;
    TreeNode* node = new TreeNode(stoi(token));
    node->left  = deserialize(in);       // same preorder consumption order
    node->right = deserialize(in);
    return node;
}
```

---

## Part C — Lowest Common Ancestor

### General Binary Tree (LC #236)

The LCA is the node where the two targets "split" — found in one subtree each, or one of them *is* the ancestor.

```cpp
TreeNode* lca(TreeNode* root, TreeNode* p, TreeNode* q) {
    if (!root || root == p || root == q) return root;   // found a target / null
    TreeNode* L = lca(root->left, p, q);
    TreeNode* R = lca(root->right, p, q);
    if (L && R) return root;             // p and q on different sides → here
    return L ? L : R;                    // both on one side → propagate up
}
```

```mermaid
flowchart TD
    C{"found p or q here?"}
    C -->|yes| Ret["return this node"]
    C -->|no| Rec["L = lca(left), R = lca(right)"]
    Rec --> Both{"both non-null?"}
    Both -->|yes| Split["this node is the LCA"]
    Both -->|no| Up["return whichever is non-null"]
```

### BST LCA (LC #235) — Simpler

In a BST, walk down: if both targets are smaller go left, if both larger go right; otherwise you've split → that's the LCA. O(height).

```cpp
TreeNode* lcaBST(TreeNode* root, TreeNode* p, TreeNode* q) {
    while (root) {
        if (p->val < root->val && q->val < root->val) root = root->left;
        else if (p->val > root->val && q->val > root->val) root = root->right;
        else return root;                // split point = LCA
    }
    return nullptr;
}
```

---

## Part D — Binary Lifting (kth Ancestor, repeated LCA queries)

Precompute `up[node][j]` = the 2ʲ-th ancestor. Then any kth ancestor or LCA query runs in O(log n) by jumping in powers of two.

```cpp
// up[v][j] = 2^j-th ancestor of v. LOG ≈ ceil(log2(n)).
int kthAncestor(int node, int k, vector<vector<int>>& up, int LOG) {
    for (int j = 0; j < LOG && node != -1; j++)
        if (k & (1 << j)) node = up[node][j];   // jump 2^j when bit set
    return node;
}
```

```mermaid
flowchart LR
    note["Decompose k into powers of two.<br/>up[v][j] = up[ up[v][j-1] ][j-1] (jump halfway twice)."]
```

Used in LC #1483 (Kth Ancestor) and to answer many LCA queries fast after O(n log n) preprocessing.

---

## Recognition Signals

- "Construct binary tree from preorder/inorder/postorder/level order."
- "Serialize and deserialize a tree."
- "Lowest common ancestor" (BST → walk; general → post-order; many queries → binary lifting).
- "Kth ancestor of a node" / "distance between two nodes in a tree."

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| LCA of a BST (LC #235) | Easy | Walk down |
| Construct from Preorder + Inorder (LC #105) | Medium | Split recursion |
| Construct from Inorder + Postorder (LC #106) | Medium | Reverse consume |
| LCA of a Binary Tree (LC #236) | Medium | Post-order split |
| Serialize and Deserialize (LC #297) | Hard | Preorder + nulls |
| Kth Ancestor of a Tree Node (LC #1483) | Hard | Binary lifting |

---

## Related Files
- Patterns: [Tree DFS](15_Tree_DFS.md), [Tree BFS](14_Tree_BFS.md)
- Concepts: [Trees, Binary Trees & BST](../Concepts/Trees_Binary_Trees_BST.md)
- Problems: [Trees](../Problems/Trees/README.md), [BST](../Problems/BST/README.md)

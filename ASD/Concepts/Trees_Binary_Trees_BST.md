# Trees, Binary Trees & BST — C++ Internals

> **Goal:** Build a complete mental model of tree structures, master every traversal (recursive, iterative, **Morris O(1)-space**), understand BST operations and balancing concepts (AVL, Red-Black). Trees are ~30% of interview questions — this is foundational.

---

## 1. Terminology in One Diagram

```mermaid
flowchart TD
    A["A (root, depth 0)"] --> B["B (internal)"]
    A --> C["C"]
    B --> D["D (leaf)"]
    B --> E["E (leaf)"]
    C --> F["F (leaf)"]
    note["Height of tree = longest root→leaf path = 2 edges.<br/>D,E,F are leaves. B,C are children of A.<br/>Subtree rooted at B = {B,D,E}."]
```

- **Root**: top node, no parent.
- **Leaf**: node with no children.
- **Height of a node**: edges on the longest path down to a leaf. **Height of tree** = height of root.
- **Depth of a node**: edges from root to that node.
- **Binary tree**: each node has ≤ 2 children.
- **Complete tree**: all levels full except possibly the last, filled left-to-right (heaps use this).
- **Balanced tree**: height = O(log n) (heights of subtrees differ by ≤ 1 at every node for AVL).

---

## 2. The Node Structure

```cpp
struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};
```

---

## 3. Depth-First Traversals (DFS)

Three orders, distinguished by **when you visit the node relative to its children**:

```mermaid
flowchart TD
    R["1"] --> L["2"]
    R --> Rt["3"]
    L --> LL["4"]
    L --> LR["5"]
    note["Preorder:  1 2 4 5 3  (Node, Left, Right)<br/>Inorder:   4 2 5 1 3  (Left, Node, Right)<br/>Postorder: 4 5 2 3 1  (Left, Right, Node)"]
```

### Recursive (the clean way)

```cpp
void preorder(TreeNode* root, vector<int>& out) {
    if (!root) return;
    out.push_back(root->val);          // visit
    preorder(root->left, out);
    preorder(root->right, out);
}
void inorder(TreeNode* root, vector<int>& out) {
    if (!root) return;
    inorder(root->left, out);
    out.push_back(root->val);          // visit between children
    inorder(root->right, out);
}
void postorder(TreeNode* root, vector<int>& out) {
    if (!root) return;
    postorder(root->left, out);
    postorder(root->right, out);
    out.push_back(root->val);          // visit after children
}
```

### Iterative (using an explicit stack)

```cpp
// Iterative inorder
vector<int> inorderIter(TreeNode* root) {
    vector<int> out;
    stack<TreeNode*> st;
    TreeNode* cur = root;
    while (cur || !st.empty()) {
        while (cur) { st.push(cur); cur = cur->left; }  // go all the way left
        cur = st.top(); st.pop();
        out.push_back(cur->val);                        // visit
        cur = cur->right;                               // then right
    }
    return out;
}

// Iterative preorder
vector<int> preorderIter(TreeNode* root) {
    vector<int> out;
    if (!root) return out;
    stack<TreeNode*> st;
    st.push(root);
    while (!st.empty()) {
        TreeNode* n = st.top(); st.pop();
        out.push_back(n->val);
        if (n->right) st.push(n->right);   // push right first
        if (n->left)  st.push(n->left);    // so left pops first
    }
    return out;
}
```

> **Why iterative?** Deep/skewed trees can blow the recursion stack (stack overflow). Iterative versions use the heap. Interviewers sometimes require the iterative form.

---

## 4. Morris Traversal — O(1) Space

**The trick:** Temporarily thread the tree using the *inorder predecessor's* right pointer, so you can return to a node without a stack. Then undo the thread.

```mermaid
flowchart TD
    A["1"] --> B["2"]
    A --> C["3"]
    B --> D["4"]
    B --> E["5"]
    note["For node 1, predecessor is 5 (rightmost of left subtree).<br/>Thread 5.right → 1 temporarily,<br/>traverse left, then follow thread back to 1, undo it."]
```

```cpp
vector<int> morrisInorder(TreeNode* root) {
    vector<int> out;
    TreeNode* cur = root;
    while (cur) {
        if (!cur->left) {
            out.push_back(cur->val);     // no left → visit, go right
            cur = cur->right;
        } else {
            TreeNode* pred = cur->left;
            while (pred->right && pred->right != cur) pred = pred->right;
            if (!pred->right) {
                pred->right = cur;       // create thread
                cur = cur->left;
            } else {
                pred->right = nullptr;   // undo thread
                out.push_back(cur->val); // visit
                cur = cur->right;
            }
        }
    }
    return out;
}
```

**O(n) time, O(1) space.** Each edge is traversed at most 3 times. Used when memory is constrained (e.g. LC #99 Recover BST with O(1) space).

---

## 5. Breadth-First Traversal (Level Order)

Use a queue; process level by level. Foundation for level-order, zigzag, right-side view, min-depth.

```mermaid
sequenceDiagram
    participant Q as Queue
    Note over Q: BFS of tree 1→(2,3)→(4,5)
    Q->>Q: enqueue 1
    Q->>Q: dequeue 1, enqueue 2,3 (level 0 done)
    Q->>Q: dequeue 2, enqueue 4,5
    Q->>Q: dequeue 3 (level 1 done)
    Q->>Q: dequeue 4, dequeue 5 (level 2 done)
```

```cpp
vector<vector<int>> levelOrder(TreeNode* root) {
    vector<vector<int>> res;
    if (!root) return res;
    queue<TreeNode*> q;
    q.push(root);
    while (!q.empty()) {
        int sz = q.size();             // fix the level boundary
        vector<int> level;
        for (int i = 0; i < sz; i++) {
            TreeNode* n = q.front(); q.pop();
            level.push_back(n->val);
            if (n->left)  q.push(n->left);
            if (n->right) q.push(n->right);
        }
        res.push_back(level);
    }
    return res;
}
```

> **Key idiom:** Capture `int sz = q.size()` **before** the inner loop — that's the number of nodes on the current level. This separates levels cleanly.

---

## 6. Binary Search Tree (BST)

**Invariant:** for every node, `left subtree < node < right subtree`. This makes search/insert/delete **O(h)** where h is the height (O(log n) if balanced, O(n) if degenerate).

```mermaid
flowchart TD
    Eight["8"] --> Three["3"]
    Eight --> Ten["10"]
    Three --> One["1"]
    Three --> Six["6"]
    Ten --> Fourteen["14"]
    note["Inorder traversal of a BST yields SORTED order:<br/>1 3 6 8 10 14"]
```

> **The single most useful BST fact:** *Inorder traversal of a BST is sorted.* Many BST problems (validate, kth smallest, two-sum) reduce to "do an inorder walk."

### Search

```cpp
TreeNode* search(TreeNode* root, int key) {
    while (root && root->val != key)
        root = key < root->val ? root->left : root->right;
    return root;
}
```

### Insert

```cpp
TreeNode* insert(TreeNode* root, int key) {
    if (!root) return new TreeNode(key);
    if (key < root->val) root->left  = insert(root->left, key);
    else                 root->right = insert(root->right, key);
    return root;
}
```

### Delete (three cases)

```mermaid
flowchart TD
    Start["Delete node X"] --> C1{"Children?"}
    C1 -->|0: leaf| Del["just remove it"]
    C1 -->|1 child| Promote["replace X with its child"]
    C1 -->|2 children| Succ["replace X.val with inorder successor<br/>(min of right subtree),<br/>then delete that successor"]
```

```cpp
TreeNode* findMin(TreeNode* node) {
    while (node->left) node = node->left;
    return node;
}
TreeNode* deleteNode(TreeNode* root, int key) {
    if (!root) return nullptr;
    if (key < root->val)      root->left  = deleteNode(root->left, key);
    else if (key > root->val) root->right = deleteNode(root->right, key);
    else {
        if (!root->left)  { TreeNode* r = root->right; delete root; return r; }
        if (!root->right) { TreeNode* l = root->left;  delete root; return l; }
        TreeNode* succ = findMin(root->right);   // 2 children
        root->val = succ->val;
        root->right = deleteNode(root->right, succ->val);
    }
    return root;
}
```

---

## 7. Why Balancing Matters

A BST built from sorted input degenerates into a linked list → O(n) operations.

```mermaid
flowchart TD
    subgraph Degenerate["Insert 1,2,3,4 in order → O(n)"]
    D1["1"] --> D2["2"] --> D3["3"] --> D4["4"]
    end
```

**Self-balancing trees** keep height O(log n) by rotating after insertions/deletions.

### AVL Trees (strict balance)
- **Balance factor** = height(left) − height(right) ∈ {−1, 0, +1} for every node.
- After insert/delete, if a node's balance factor becomes ±2, perform **rotations** (LL, RR, LR, RL) to restore it.
- **Guarantees** the tightest balance → fastest lookups, but more rotations on updates.

```mermaid
flowchart LR
    subgraph Before["Right rotation (LL case)"]
    Z["z"] --> Y["y"]
    Y --> X["x"]
    end
    subgraph After
    Y2["y"] --> X2["x"]
    Y2 --> Z2["z"]
    end
```

### Red-Black Trees (looser balance, fewer rotations)
- Nodes colored red/black; rules ensure the longest path ≤ 2× the shortest.
- **Looser** balance than AVL → fewer rotations on updates → better for insert/delete-heavy workloads.
- **`std::map`, `std::set`, `std::multimap` are red-black trees** under the hood → all operations O(log n), iteration in sorted order.

| | AVL | Red-Black |
|---|---|---|
| Balance | Strict (±1) | Loose (≤ 2× path) |
| Lookups | Faster | Slightly slower |
| Insert/delete | More rotations | Fewer rotations |
| Used by | DBs needing fast reads | `std::map`/`std::set` |

> **Interview depth:** You rarely implement AVL/RB from scratch, but you must explain *why* they exist (avoid O(n) degeneration) and that `std::map`/`std::set` give you a balanced BST for free.

---

## 8. Useful Tree Computations

```cpp
int height(TreeNode* root) {
    if (!root) return 0;
    return 1 + max(height(root->left), height(root->right));
}
int countNodes(TreeNode* root) {
    if (!root) return 0;
    return 1 + countNodes(root->left) + countNodes(root->right);
}
bool isBST(TreeNode* root, long lo = LONG_MIN, long hi = LONG_MAX) {
    if (!root) return true;
    if (root->val <= lo || root->val >= hi) return false;
    return isBST(root->left, lo, root->val) &&
           isBST(root->right, root->val, hi);
}
```

---

## 9. Complexity Recap

| Operation | Balanced BST | Unbalanced BST | `std::map`/`set` |
|---|---|---|---|
| Search | O(log n) | O(n) | O(log n) |
| Insert | O(log n) | O(n) | O(log n) |
| Delete | O(log n) | O(n) | O(log n) |
| Inorder (sorted) | O(n) | O(n) | O(n) |
| Traversals | O(n) | O(n) | — |

---

## Related Files
- Patterns: [Tree BFS](../Patterns/14_Tree_BFS.md), [Tree DFS](../Patterns/15_Tree_DFS.md), [Tree Views](../Patterns/16_Tree_Views_Traversals.md), [Construction & LCA](../Patterns/17_Tree_Construction_LCA.md)
- Problems: [Trees](../Problems/Trees/README.md), [BST](../Problems/BST/README.md)

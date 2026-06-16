# 15 — Tree DFS (Recursive Traversal)

> **Recognize me when:** a tree problem reduces to "**combine answers from the left and right subtrees**" — depth, diameter, path sums, validation, or any value computed bottom-up. DFS via recursion visits every node once in O(n) and is the workhorse of tree problems.

---

## The Idea

Define what each node should **return to its parent**, then combine the children's returns. The recursion naturally walks down (pre-order work) and back up (post-order work).

```mermaid
flowchart TD
    Node["solve(node)"] --> L["L = solve(node.left)"]
    Node --> R["R = solve(node.right)"]
    L --> Combine["combine L, R, node.val → return to parent"]
    R --> Combine
```

> **The mental shift:** stop thinking "traverse the tree." Instead ask: *"If my children already gave me their answers, how do I compute mine?"* That recurrence is the whole solution.

---

## Template — Maximum Depth (LC #104)

```cpp
int maxDepth(TreeNode* root) {
    if (!root) return 0;                              // base: empty = depth 0
    return 1 + max(maxDepth(root->left), maxDepth(root->right));
}
```

---

## The "Return One Thing, Track Another" Pattern

Many hard tree problems need a value that **passes through** a node differently than the value **returned** to the parent. Use a reference accumulator.

### Diameter (LC #543)

A node returns its **height**, but updates a global **diameter** = left height + right height.

```cpp
int diameter = 0;
int height(TreeNode* node) {
    if (!node) return 0;
    int L = height(node->left);
    int R = height(node->right);
    diameter = max(diameter, L + R);     // path THROUGH this node
    return 1 + max(L, R);                // height returned UPWARD
}
int diameterOfBinaryTree(TreeNode* root) {
    height(root);
    return diameter;
}
```

```mermaid
flowchart LR
    note["Returned upward: 1 + max(L,R) (a single downward path).<br/>Tracked globally: L + R (the path bending at this node)."]
```

### Max Path Sum (LC #124)

Same idea: return the best **single-branch** downward sum, but track the best **bent** path (left + node + right).

```cpp
int best = INT_MIN;
int gain(TreeNode* node) {
    if (!node) return 0;
    int L = max(0, gain(node->left));    // ignore negative branches
    int R = max(0, gain(node->right));
    best = max(best, node->val + L + R); // path bending here
    return node->val + max(L, R);        // extend ONE branch to parent
}
int maxPathSum(TreeNode* root) { gain(root); return best; }
```

> **Why `max(0, ...)`:** a subtree contributing a negative sum should be dropped (contribute 0), since you can always choose not to include it.

---

## Validation via DFS — Validate BST (LC #98)

Pass down the allowed `(min, max)` range; each node must fall strictly inside it.

```cpp
bool isValidBST(TreeNode* node, long lo = LONG_MIN, long hi = LONG_MAX) {
    if (!node) return true;
    if (node->val <= lo || node->val >= hi) return false;
    return isValidBST(node->left, lo, node->val)      // tighten upper bound
        && isValidBST(node->right, node->val, hi);    // tighten lower bound
}
```

---

## Recognition Signals

- "Depth/height/diameter of the tree."
- "Path sum" (root-to-leaf, any-path, count paths summing to target).
- "Is this a valid BST / balanced / symmetric tree?"
- "Lowest common ancestor" (post-order combine).
- Anything where a node's answer = f(left answer, right answer, node value).

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Maximum Depth of Binary Tree (LC #104) | Easy | Height |
| Same Tree (LC #100) | Easy | Parallel DFS |
| Symmetric Tree (LC #101) | Easy | Mirror DFS |
| Path Sum (LC #112) | Easy | Root-to-leaf |
| Diameter of Binary Tree (LC #543) | Easy | Height + global |
| Balanced Binary Tree (LC #110) | Easy | Height + check |
| Validate Binary Search Tree (LC #98) | Medium | Range passing |
| Path Sum II / III (LC #113/#437) | Medium | Path collection / prefix sum |
| Binary Tree Maximum Path Sum (LC #124) | Hard | Return one, track bent |

---

## Related Files
- Patterns: [Tree BFS](14_Tree_BFS.md), [Tree Construction & LCA](17_Tree_Construction_LCA.md), [Tree DP](18_Tree_DP.md)
- Concepts: [Trees, Binary Trees & BST](../Concepts/Trees_Binary_Trees_BST.md)
- Problems: [Trees](../Problems/Trees/README.md)

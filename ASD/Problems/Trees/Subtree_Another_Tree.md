# Subtree of Another Tree — LC #572

**Pattern:** Tree DFS  
**Difficulty:** Easy  
**Companies:** Amazon, Meta, Google  
**Link:** [LeetCode #572](https://leetcode.com/problems/subtree-of-another-tree/)

---

## Problem Statement

Given roots of two binary trees `root` and `subRoot`, return `true` if there is a subtree of `root` with the same structure and node values of `subRoot`.

---

## Approach 1 — DFS + Same Tree Check — O(M×N)

```cpp
bool isSubtree(TreeNode* root, TreeNode* subRoot) {
    if (!root) return false;
    if (isSame(root, subRoot)) return true;
    return isSubtree(root->left, subRoot) || isSubtree(root->right, subRoot);
}

bool isSame(TreeNode* a, TreeNode* b) {
    if (!a && !b) return true;
    if (!a || !b) return false;
    return a->val == b->val && isSame(a->left, b->left) && isSame(a->right, b->right);
}
```

| Time | Space |
|------|-------|
| O(M × N) | O(H) |

---

## Approach 2 — Serialize + KMP/String Match — O(M + N)

Serialize both trees (preorder with null markers), then check if subRoot's serialization is a substring.

```cpp
bool isSubtree(TreeNode* root, TreeNode* subRoot) {
    string s = serialize(root);
    string t = serialize(subRoot);
    return s.find(t) != string::npos;
}

string serialize(TreeNode* node) {
    if (!node) return "#";
    return "," + to_string(node->val) + serialize(node->left) + serialize(node->right);
}
```

| Time | Space |
|------|-------|
| O(M + N) with KMP | O(M + N) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| DFS + isSame | O(M×N) | O(H) | Simple, interview default |
| Serialize + match | O(M+N) | O(M+N) | Optimal time |

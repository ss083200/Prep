# Serialize and Deserialize BST — LC #449

**Pattern:** Preorder + BST Property  
**Difficulty:** Medium  
**Companies:** Amazon, Google  
**Link:** [LeetCode #449](https://leetcode.com/problems/serialize-and-deserialize-bst/)

---

## 🔑 Hook
> "For BST, preorder alone is sufficient (no need for null markers). Deserialize using upper bound to determine subtree boundaries."

---

## Approach 1 — Preorder with Null Markers (generic tree) — O(N)

Works for any binary tree, not BST-specific. Uses extra space for null markers.

```cpp
string serialize(TreeNode* root) {
    if (!root) return "#";
    return to_string(root->val) + "," + serialize(root->left) + "," + serialize(root->right);
}
```

---

## Approach 2 — Preorder + Upper Bound (BST-specific) — O(N) ⭐

No null markers needed — BST property tells us structure.

```cpp
class Codec {
public:
    string serialize(TreeNode* root) {
        string s;
        serializeHelper(root, s);
        return s;
    }
    
    void serializeHelper(TreeNode* node, string& s) {
        if (!node) return;
        s += to_string(node->val) + ",";
        serializeHelper(node->left, s);
        serializeHelper(node->right, s);
    }
    
    TreeNode* deserialize(string data) {
        if (data.empty()) return nullptr;
        queue<int> q;
        stringstream ss(data);
        string token;
        while (getline(ss, token, ',')) {
            if (!token.empty()) q.push(stoi(token));
        }
        return build(q, INT_MIN, INT_MAX);
    }
    
    TreeNode* build(queue<int>& q, int lo, int hi) {
        if (q.empty() || q.front() < lo || q.front() > hi) return nullptr;
        int val = q.front(); q.pop();
        TreeNode* node = new TreeNode(val);
        node->left = build(q, lo, val);
        node->right = build(q, val, hi);
        return node;
    }
};
```

| Time | Space |
|------|-------|
| O(N) | O(N) |

---

## Approach 3 — Postorder (compact encoding)

Encode postorder. Deserialize by popping from end (root is last). Even more compact.

---

## Complexity Summary

| Approach | Time | Space | Encoding Size |
|----------|------|-------|---------------|
| With null markers | O(N) | O(N) | Larger (has #'s) |
| BST preorder bounds | O(N) | O(N) | Compact |

## Related Patterns
- [Tree Construction/LCA](../../Patterns/17_Tree_Construction_LCA.md)

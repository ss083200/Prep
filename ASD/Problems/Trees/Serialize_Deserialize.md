# Serialize and Deserialize Binary Tree — LC #297

**Pattern:** Tree BFS/DFS  
**Difficulty:** Hard  
**Companies:** Meta, Amazon, Google, Microsoft, Apple  
**Link:** [LeetCode #297](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/)

---

## Problem Statement

Design an algorithm to serialize a binary tree into a string and deserialize it back.

### Examples

```
Input: root = [1,2,3,null,null,4,5]
         1
        / \
       2   3
          / \
         4   5
Serialized: "1,2,null,null,3,4,null,null,5,null,null" (preorder)
```

---

## 🔑 Core Intuition

> "Preorder (root, left, right) with null markers gives unique structure. Serialize: DFS printing nodes and 'null' for empty children. Deserialize: read values in same order, recursively build tree."

---

## Approach 1 — DFS Preorder — O(N) ⭐

```cpp
class Codec {
public:
    // Serialize: preorder traversal with null markers
    string serialize(TreeNode* root) {
        if (!root) return "null";
        return to_string(root->val) + "," + 
               serialize(root->left) + "," + 
               serialize(root->right);
    }
    
    // Deserialize: read preorder stream
    TreeNode* deserialize(string data) {
        queue<string> tokens;
        stringstream ss(data);
        string token;
        while (getline(ss, token, ',')) tokens.push(token);
        return build(tokens);
    }
    
private:
    TreeNode* build(queue<string>& tokens) {
        string val = tokens.front(); tokens.pop();
        if (val == "null") return nullptr;
        
        TreeNode* node = new TreeNode(stoi(val));
        node->left = build(tokens);
        node->right = build(tokens);
        return node;
    }
};
```

| Time | Space |
|------|-------|
| O(N) | O(N) |

---

## Approach 2 — BFS Level Order — O(N)

```cpp
class Codec {
public:
    string serialize(TreeNode* root) {
        if (!root) return "";
        string result;
        queue<TreeNode*> q;
        q.push(root);
        
        while (!q.empty()) {
            TreeNode* node = q.front(); q.pop();
            if (node) {
                result += to_string(node->val) + ",";
                q.push(node->left);
                q.push(node->right);
            } else {
                result += "null,";
            }
        }
        return result;
    }
    
    TreeNode* deserialize(string data) {
        if (data.empty()) return nullptr;
        
        vector<string> tokens;
        stringstream ss(data);
        string token;
        while (getline(ss, token, ',')) tokens.push_back(token);
        
        TreeNode* root = new TreeNode(stoi(tokens[0]));
        queue<TreeNode*> q;
        q.push(root);
        int i = 1;
        
        while (!q.empty() && i < tokens.size()) {
            TreeNode* node = q.front(); q.pop();
            if (tokens[i] != "null") {
                node->left = new TreeNode(stoi(tokens[i]));
                q.push(node->left);
            }
            i++;
            if (i < tokens.size() && tokens[i] != "null") {
                node->right = new TreeNode(stoi(tokens[i]));
                q.push(node->right);
            }
            i++;
        }
        
        return root;
    }
};
```

| Time | Space |
|------|-------|
| O(N) | O(N) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| DFS preorder | O(N) | O(N) | Recursive, elegant |
| BFS level-order | O(N) | O(N) | Iterative, matches LC output format |

---

## Similar Problems
- [Serialize BST (LC #449)](https://leetcode.com/problems/serialize-and-deserialize-bst/)
- [Construct from Preorder+Inorder (LC #105)](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/)

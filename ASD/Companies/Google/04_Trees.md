# Google — Trees & BST (12 Problems)

---

## Problem 51: Binary Tree Maximum Path Sum (LC #124) ⭐⭐⭐⭐⭐

**Frequency:** Top 5 tree problems at Google

### Problem
Find the maximum path sum in a binary tree. A path goes from any node to any node (doesn't need to pass through root).

**Example:**
```
      -10
      /  \
     9    20
         /  \
        15    7

Output: 42   (15 → 20 → 7)
```

### Approach 1: Brute Force O(N²) — for every node as path root, DFS both sides
> "For each node, compute path through it by running DFS on both children. O(N²) because we recompute subtrees."

### Approach 2: Single DFS O(N) ⭐
> "At each node, I can form a path going through it (left + node + right) OR extend upward (node + max(left, right)). Track global max vs what I RETURN to parent."

```
╔══════════════════════════════════════════════════════════════╗
║  KEY INSIGHT:                                                ║
║                                                              ║
║  At each node:                                               ║
║  • maxGain = node.val + max(0, leftGain) + max(0, rightGain)║
║    → This is a COMPLETE path through this node               ║
║    → Update global answer                                    ║
║                                                              ║
║  • Return to parent: node.val + max(0, max(leftGain, rightGain))║
║    → Can only extend ONE side upward (path can't fork)       ║
║                                                              ║
║  max(0, ...) handles negative subtrees — don't include them  ║
╚══════════════════════════════════════════════════════════════╝
```

```cpp
int maxPathSum(TreeNode* root) {
    int globalMax = INT_MIN;
    maxGain(root, globalMax);
    return globalMax;
}

int maxGain(TreeNode* node, int& globalMax) {
    if (!node) return 0;
    int left = max(0, maxGain(node->left, globalMax));    // Ignore negative paths
    int right = max(0, maxGain(node->right, globalMax));
    globalMax = max(globalMax, node->val + left + right);  // Path through this node
    return node->val + max(left, right);                   // Extend one side to parent
}
```

| Time: O(N) | Space: O(H) |

---

## Problem 52: Lowest Common Ancestor (LC #236) ⭐⭐⭐⭐⭐

### Intuition
> "If left subtree has one target and right subtree has the other, CURRENT node is LCA. If both are in one subtree, LCA is deeper."

```cpp
TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
    if (!root || root == p || root == q) return root;
    TreeNode* left = lowestCommonAncestor(root->left, p, q);
    TreeNode* right = lowestCommonAncestor(root->right, p, q);
    if (left && right) return root;  // One on each side → I'm the LCA
    return left ? left : right;
}
```

---

## Problem 53: Serialize and Deserialize Binary Tree (LC #297) ⭐⭐⭐⭐⭐

**Very frequently asked at Google** — tests design + tree traversal

### Intuition
> "Preorder traversal with null markers. Serialize: node,left,right with '#' for null. Deserialize: read tokens in preorder, recursively build."

```cpp
class Codec {
public:
    string serialize(TreeNode* root) {
        if (!root) return "#";
        return to_string(root->val) + "," + serialize(root->left) + "," + serialize(root->right);
    }
    
    TreeNode* deserialize(string data) {
        istringstream ss(data);
        return build(ss);
    }
    
    TreeNode* build(istringstream& ss) {
        string token;
        getline(ss, token, ',');
        if (token == "#") return nullptr;
        TreeNode* node = new TreeNode(stoi(token));
        node->left = build(ss);
        node->right = build(ss);
        return node;
    }
};
```

---

## Problem 54: Count Complete Tree Nodes (LC #222) ⭐⭐⭐⭐

### Intuition
> "In a complete tree, either left or right subtree is a PERFECT tree. Check heights: if leftHeight == rightHeight, LEFT subtree is perfect (2^h - 1 nodes + recurse right). Else RIGHT subtree is perfect at one level less + recurse left."

```cpp
int countNodes(TreeNode* root) {
    if (!root) return 0;
    int leftH = 0, rightH = 0;
    TreeNode *l = root, *r = root;
    while (l) { leftH++; l = l->left; }
    while (r) { rightH++; r = r->right; }
    if (leftH == rightH) return (1 << leftH) - 1;  // Perfect tree
    return 1 + countNodes(root->left) + countNodes(root->right);
}
```

| Time: O(log²N) | Space: O(log N) |

---

## Problem 55: Binary Tree Right Side View (LC #199) ⭐⭐⭐⭐

### Intuition
> "Level-order traversal: last node at each level is visible from right side."

```cpp
vector<int> rightSideView(TreeNode* root) {
    if (!root) return {};
    vector<int> result;
    queue<TreeNode*> q; q.push(root);
    while (!q.empty()) {
        int size = q.size();
        for (int i = 0; i < size; i++) {
            TreeNode* node = q.front(); q.pop();
            if (i == size - 1) result.push_back(node->val);  // Last in level
            if (node->left) q.push(node->left);
            if (node->right) q.push(node->right);
        }
    }
    return result;
}
```

---

## Problem 56: Validate BST (LC #98) ⭐⭐⭐⭐

### Intuition
> "Each node has a valid range [min, max]. Root: (-∞, ∞). Left child: (min, parent). Right child: (parent, max). Violating range = invalid."

```cpp
bool isValidBST(TreeNode* root) { return check(root, LONG_MIN, LONG_MAX); }

bool check(TreeNode* node, long lo, long hi) {
    if (!node) return true;
    if (node->val <= lo || node->val >= hi) return false;
    return check(node->left, lo, node->val) && check(node->right, node->val, hi);
}
```

---

## Problem 57: Step-By-Step Directions (LC #2096) ⭐⭐⭐⭐

**Very frequently asked at Google 2023-2025**

### Intuition
> "Find paths from root to source and destination. LCA = where paths diverge. Steps: go UP from source to LCA + go DOWN from LCA to destination."

```cpp
string getDirections(TreeNode* root, int startValue, int destValue) {
    string pathToStart, pathToDest;
    findPath(root, startValue, pathToStart);
    findPath(root, destValue, pathToDest);
    
    // Find LCA (common prefix)
    int i = 0;
    while (i < pathToStart.size() && i < pathToDest.size() && pathToStart[i] == pathToDest[i])
        i++;
    
    // Steps from start to LCA (all 'U') + steps from LCA to dest
    return string(pathToStart.size() - i, 'U') + pathToDest.substr(i);
}

bool findPath(TreeNode* node, int target, string& path) {
    if (!node) return false;
    if (node->val == target) return true;
    path += 'L';
    if (findPath(node->left, target, path)) return true;
    path.pop_back();
    path += 'R';
    if (findPath(node->right, target, path)) return true;
    path.pop_back();
    return false;
}
```

---

## Problem 58: Vertical Order Traversal (LC #987) ⭐⭐⭐⭐

### Intuition
> "Assign coordinates (col, row) to each node. Group by column, sort by row within column, then by value for same position."

```cpp
vector<vector<int>> verticalTraversal(TreeNode* root) {
    map<int, vector<pair<int,int>>> columns;  // col → [(row, val)]
    queue<tuple<TreeNode*,int,int>> q; q.push({root, 0, 0});
    
    while (!q.empty()) {
        auto [node, row, col] = q.front(); q.pop();
        columns[col].push_back({row, node->val});
        if (node->left) q.push({node->left, row+1, col-1});
        if (node->right) q.push({node->right, row+1, col+1});
    }
    
    vector<vector<int>> result;
    for (auto& [col, nodes] : columns) {
        sort(nodes.begin(), nodes.end());  // Sort by (row, val)
        vector<int> colVals;
        for (auto& [r, v] : nodes) colVals.push_back(v);
        result.push_back(colVals);
    }
    return result;
}
```

---

## Problem 59: Diameter of Binary Tree (LC #543) ⭐⭐⭐

### Intuition
> "Diameter passes through some node. At that node: diameter = leftHeight + rightHeight. Track max while computing heights."

```cpp
int diameterOfBinaryTree(TreeNode* root) {
    int diameter = 0;
    height(root, diameter);
    return diameter;
}

int height(TreeNode* node, int& diameter) {
    if (!node) return 0;
    int left = height(node->left, diameter);
    int right = height(node->right, diameter);
    diameter = max(diameter, left + right);
    return 1 + max(left, right);
}
```

---

## Problem 60: Flatten Binary Tree to Linked List (LC #114) ⭐⭐⭐

### Intuition
> "Morris-style: for each node, connect left subtree's rightmost to right child. Then move left subtree to right, null left."

```cpp
void flatten(TreeNode* root) {
    TreeNode* curr = root;
    while (curr) {
        if (curr->left) {
            TreeNode* rightmost = curr->left;
            while (rightmost->right) rightmost = rightmost->right;
            rightmost->right = curr->right;
            curr->right = curr->left;
            curr->left = nullptr;
        }
        curr = curr->right;
    }
}
```

---

## Problem 61: Inorder Successor in BST (LC #285) ⭐⭐⭐

### Intuition
> "If p has right child → leftmost in right subtree. Else → last ancestor where we went LEFT."

```cpp
TreeNode* inorderSuccessor(TreeNode* root, TreeNode* p) {
    TreeNode* successor = nullptr;
    while (root) {
        if (p->val < root->val) {
            successor = root;  // Potential answer
            root = root->left;
        } else {
            root = root->right;
        }
    }
    return successor;
}
```

---

## Problem 62: Binary Tree Boundary (LC #545) ⭐⭐⭐

### Intuition
> "Three parts: left boundary (top-down, non-leaf), leaves (left-right), right boundary (bottom-up, non-leaf)."

```cpp
vector<int> boundaryOfBinaryTree(TreeNode* root) {
    if (!root) return {};
    vector<int> result = {root->val};
    
    // Left boundary (exclude leaf)
    TreeNode* cur = root->left;
    while (cur) {
        if (cur->left || cur->right) result.push_back(cur->val);
        cur = cur->left ? cur->left : cur->right;
    }
    
    // Leaves
    addLeaves(root, result);
    
    // Right boundary (reversed, exclude leaf)
    vector<int> rightB;
    cur = root->right;
    while (cur) {
        if (cur->left || cur->right) rightB.push_back(cur->val);
        cur = cur->right ? cur->right : cur->left;
    }
    reverse(rightB.begin(), rightB.end());
    result.insert(result.end(), rightB.begin(), rightB.end());
    return result;
}

void addLeaves(TreeNode* node, vector<int>& result) {
    if (!node) return;
    if (!node->left && !node->right) { result.push_back(node->val); return; }
    addLeaves(node->left, result);
    addLeaves(node->right, result);
}
```

# Path Sum I, II, III — LC #112, #113, #437

**Pattern:** Tree DFS  
**Difficulty:** Easy/Medium  
**Companies:** Amazon, Meta, Microsoft  
**Link:** [LC #112](https://leetcode.com/problems/path-sum/) / [LC #113](https://leetcode.com/problems/path-sum-ii/) / [LC #437](https://leetcode.com/problems/path-sum-iii/)

---

## Problem Statement

- **I (LC #112):** Does root-to-leaf path with given sum exist?
- **II (LC #113):** Return all root-to-leaf paths with given sum.
- **III (LC #437):** Count ALL paths summing to target (any start/end, must go downward).

---

## Path Sum I — Simple DFS

```cpp
bool hasPathSum(TreeNode* root, int targetSum) {
    if (!root) return false;
    if (!root->left && !root->right) return root->val == targetSum;  // Leaf check
    return hasPathSum(root->left, targetSum - root->val) ||
           hasPathSum(root->right, targetSum - root->val);
}
```

---

## Path Sum II — DFS + Backtracking

```cpp
vector<vector<int>> pathSum(TreeNode* root, int targetSum) {
    vector<vector<int>> result;
    vector<int> path;
    dfs(root, targetSum, path, result);
    return result;
}

void dfs(TreeNode* node, int remaining, vector<int>& path, vector<vector<int>>& result) {
    if (!node) return;
    path.push_back(node->val);
    
    if (!node->left && !node->right && remaining == node->val)
        result.push_back(path);
    
    dfs(node->left, remaining - node->val, path, result);
    dfs(node->right, remaining - node->val, path, result);
    path.pop_back();  // Backtrack
}
```

---

## Path Sum III — Prefix Sum + DFS ⭐ IMPORTANT

> "Like subarray sum equals K! Use prefix sum map: count of prefix sums seen. At each node, check if (currentSum - target) exists in map."

```cpp
int pathSum(TreeNode* root, int targetSum) {
    unordered_map<long long, int> prefixMap;
    prefixMap[0] = 1;  // Empty path has sum 0
    return dfs(root, 0, targetSum, prefixMap);
}

int dfs(TreeNode* node, long long currSum, int target, unordered_map<long long, int>& prefixMap) {
    if (!node) return 0;
    
    currSum += node->val;
    int count = 0;
    
    // Check if (currSum - target) exists as a prefix sum
    if (prefixMap.count(currSum - target))
        count = prefixMap[currSum - target];
    
    prefixMap[currSum]++;
    count += dfs(node->left, currSum, target, prefixMap);
    count += dfs(node->right, currSum, target, prefixMap);
    prefixMap[currSum]--;  // Backtrack (leave this path)
    
    return count;
}
```

---

## Complexity Summary

| Problem | Time | Space | Technique |
|---------|------|-------|-----------|
| Path Sum I | O(N) | O(H) | Simple DFS |
| Path Sum II | O(N²) | O(N) | DFS + backtrack |
| Path Sum III | O(N) | O(N) | Prefix sum map ⭐ |

---

## Similar Problems
- [Subarray Sum Equals K (LC #560)](https://leetcode.com/problems/subarray-sum-equals-k/)
- [Max Path Sum (LC #124)](https://leetcode.com/problems/binary-tree-maximum-path-sum/)

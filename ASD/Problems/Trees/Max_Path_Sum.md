# Binary Tree Maximum Path Sum — LC #124

**Pattern:** Tree DFS  
**Difficulty:** Hard  
**Companies:** Meta, Google, Amazon, Microsoft  
**Link:** [LeetCode #124](https://leetcode.com/problems/binary-tree-maximum-path-sum/)

---

## Problem Statement

A path in a binary tree is a sequence of nodes where each pair of adjacent nodes has an edge. A node can only appear in the sequence at most once. The path does not need to pass through the root. Return the maximum path sum.

### Examples

```
Input: root = [1,2,3]    Output: 6  (path: 2→1→3)
       1
      / \
     2   3

Input: root = [-10,9,20,null,null,15,7]   Output: 42  (path: 15→20→7)
       -10
       /  \
      9   20
         /  \
        15   7
```

---

## 🔑 Core Intuition

> "Like diameter but with VALUES. At each node: max path through it = node.val + max(0, leftGain) + max(0, rightGain). Return to parent: node.val + max(0, max(leftGain, rightGain)) — can only extend ONE direction upward."

```
╔═══════════════════════════════════════════════════════════════════╗
║  TWO DIFFERENT THINGS WE COMPUTE AT EACH NODE:                    ║
║                                                                   ║
║  1. PATH THROUGH this node (can use both children):              ║
║     val + max(0, left) + max(0, right)                           ║
║     → update global maximum                                      ║
║                                                                   ║
║  2. CONTRIBUTION to parent (can use only ONE child):             ║
║     val + max(0, max(left, right))                               ║
║     → return this to parent                                      ║
║                                                                   ║
║  Why max(0, ...)? If subtree sum is negative, DON'T include it.  ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — DFS with Global Max — O(N) ⭐

```cpp
int maxPathSum(TreeNode* root) {
    int maxSum = INT_MIN;
    gain(root, maxSum);
    return maxSum;
}

int gain(TreeNode* node, int& maxSum) {
    if (!node) return 0;
    
    // Max gain from left/right subtrees (ignore negatives)
    int leftGain = max(0, gain(node->left, maxSum));
    int rightGain = max(0, gain(node->right, maxSum));
    
    // Path THROUGH this node (uses both children)
    int pathThroughNode = node->val + leftGain + rightGain;
    maxSum = max(maxSum, pathThroughNode);
    
    // Return contribution to parent (only ONE direction)
    return node->val + max(leftGain, rightGain);
}
```

| Time | Space |
|------|-------|
| O(N) | O(H) stack |

---

## Dry Run

```
Tree: [-10, 9, 20, null, null, 15, 7]

         -10
        /    \
       9     20
            /  \
           15   7

gain(15) = 15, gain(7) = 7
gain(20): leftGain=15, rightGain=7
  pathThrough = 20+15+7 = 42 → maxSum = 42
  return 20 + max(15,7) = 35

gain(9) = 9
gain(-10): leftGain=max(0,9)=9, rightGain=max(0,35)=35
  pathThrough = -10+9+35 = 34 → maxSum stays 42
  return -10 + max(9,35) = 25

Answer: 42 ✓
```

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| DFS with global max | O(N) | O(H) | Only approach needed ⭐ |

---

## Similar Problems
- [Diameter of Binary Tree (LC #543)](https://leetcode.com/problems/diameter-of-binary-tree/) — same pattern, simpler
- [Longest Univalue Path (LC #687)](https://leetcode.com/problems/longest-univalue-path/)
- [Path Sum III (LC #437)](https://leetcode.com/problems/path-sum-iii/)

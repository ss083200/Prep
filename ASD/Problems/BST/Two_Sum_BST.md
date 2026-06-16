# Two Sum IV — BST — LC #653

**Pattern:** BST + Two Pointers / HashSet  
**Difficulty:** Easy  
**Companies:** Amazon, Microsoft  
**Link:** [LeetCode #653](https://leetcode.com/problems/two-sum-iv-input-is-a-bst/)

---

## 🔑 Hook
> "Three approaches: (1) HashSet + DFS. (2) Flatten to sorted array + two pointers. (3) BST iterator from both ends."

---

## Approach 1 — HashSet + DFS — O(N)

```cpp
bool findTarget(TreeNode* root, int k) {
    unordered_set<int> seen;
    return dfs(root, k, seen);
}
bool dfs(TreeNode* node, int k, unordered_set<int>& seen) {
    if (!node) return false;
    if (seen.count(k - node->val)) return true;
    seen.insert(node->val);
    return dfs(node->left, k, seen) || dfs(node->right, k, seen);
}
```

| Time | Space |
|------|-------|
| O(N) | O(N) |

---

## Approach 2 — Inorder + Two Pointers — O(N) time, O(N) space

```cpp
bool findTarget(TreeNode* root, int k) {
    vector<int> arr;
    inorder(root, arr);
    int lo = 0, hi = arr.size() - 1;
    while (lo < hi) {
        int sum = arr[lo] + arr[hi];
        if (sum == k) return true;
        else if (sum < k) lo++;
        else hi--;
    }
    return false;
}
```

---

## Approach 3 — Two BST Iterators — O(N) time, O(H) space ⭐

Use forward iterator (next smallest) and backward iterator (next largest).

```cpp
bool findTarget(TreeNode* root, int k) {
    stack<TreeNode*> left_st, right_st;
    pushLeft(root, left_st);
    pushRight(root, right_st);
    
    int lo = nextLeft(left_st), hi = nextRight(right_st);
    
    while (lo < hi) {
        if (lo + hi == k) return true;
        if (lo + hi < k) lo = nextLeft(left_st);
        else hi = nextRight(right_st);
    }
    return false;
}
```

| Time | Space |
|------|-------|
| O(N) | O(H) |

---

## Complexity Summary

| Approach | Time | Space |
|----------|------|-------|
| HashSet | O(N) | O(N) |
| Flatten + 2ptr | O(N) | O(N) |
| Dual iterators | O(N) | O(H) |

## Related Patterns
- [Two Pointers](../../Patterns/03_Two_Pointers.md)

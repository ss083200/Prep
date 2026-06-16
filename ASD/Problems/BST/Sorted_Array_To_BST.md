# Convert Sorted Array to BST — LC #108

**Pattern:** Divide & Conquer  
**Difficulty:** Easy  
**Companies:** Amazon  
**Link:** [LeetCode #108](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree/)

---

## 🔑 Hook
> "Pick middle element as root (ensures height-balanced). Recurse on left half → left subtree, right half → right subtree."

---

## Optimal — Recursive Midpoint — O(N)

```cpp
TreeNode* sortedArrayToBST(vector<int>& nums) {
    return build(nums, 0, nums.size() - 1);
}

TreeNode* build(vector<int>& nums, int lo, int hi) {
    if (lo > hi) return nullptr;
    int mid = lo + (hi - lo) / 2;
    
    TreeNode* node = new TreeNode(nums[mid]);
    node->left = build(nums, lo, mid - 1);
    node->right = build(nums, mid + 1, hi);
    return node;
}
```

| Time | Space |
|------|-------|
| O(N) | O(log N) recursion stack |

---

## Follow-up: Convert Sorted Linked List to BST — LC #109

Use slow/fast pointer to find middle.

```cpp
TreeNode* sortedListToBST(ListNode* head) {
    if (!head) return nullptr;
    if (!head->next) return new TreeNode(head->val);
    
    // Find middle (slow) and prev
    ListNode *slow = head, *fast = head, *prev = nullptr;
    while (fast && fast->next) {
        prev = slow;
        slow = slow->next;
        fast = fast->next->next;
    }
    if (prev) prev->next = nullptr;  // Cut left half
    
    TreeNode* root = new TreeNode(slow->val);
    root->left = sortedListToBST(head);
    root->right = sortedListToBST(slow->next);
    return root;
}
```

| Time | Space |
|------|-------|
| O(N log N) | O(log N) |

## Related Patterns
- [Tree Construction/LCA](../../Patterns/17_Tree_Construction_LCA.md)

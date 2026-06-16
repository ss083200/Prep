# Floor and Ceil in BST — GFG

**Pattern:** BST Search  
**Difficulty:** Easy-Medium  
**Companies:** Amazon, Microsoft  
**Link:** [GFG Floor](https://www.geeksforgeeks.org/problems/floor-in-bst/1) | [GFG Ceil](https://www.geeksforgeeks.org/problems/implementing-ceil-in-bst/1)

---

## 🔑 Hook
> "Floor = largest value ≤ key. Ceil = smallest value ≥ key. Binary search in BST tracking candidate."

---

## Floor — O(H)

```cpp
int floor(TreeNode* root, int key) {
    int ans = -1;  // -1 if no floor exists
    while (root) {
        if (root->val == key) return key;
        if (root->val < key) {
            ans = root->val;  // Candidate floor
            root = root->right;
        } else {
            root = root->left;
        }
    }
    return ans;
}
```

## Ceil — O(H)

```cpp
int ceil(TreeNode* root, int key) {
    int ans = -1;  // -1 if no ceil exists
    while (root) {
        if (root->val == key) return key;
        if (root->val > key) {
            ans = root->val;  // Candidate ceil
            root = root->left;
        } else {
            root = root->right;
        }
    }
    return ans;
}
```

| Time | Space |
|------|-------|
| O(H) | O(1) |

---

## Visual Dry Run

```
BST:     10
        /    \
       5      15
      / \    /  \
     2   7  12   20

floor(6):  5 → go right → 7>6 go left → null. ans=5 ✓
ceil(6):   10>6 ans=10 go left → 5<6 go right → 7≥6 ans=7 go left → null. ans=7 ✓
```

## Related Patterns
- [Binary Search](../../Patterns/04_Binary_Search.md)

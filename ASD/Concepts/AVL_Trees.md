# AVL Trees — Self-Balancing BST (Full Implementation)

> **Goal:** Understand AVL trees deeply — why they exist, how rotations work, and implement insert/delete with full rebalancing in C++. AVL guarantees O(log n) height at all times.

---

## 1. Why AVL Trees?

A regular BST can degenerate into a linked list if elements are inserted in sorted order:

```
Insert: 1, 2, 3, 4, 5 into regular BST:

    1                          3
     \                        / \
      2         AVL keeps:   2   4
       \                    /     \
        3                  1       5
         \
          4        Height: O(log n) = 2
           \       instead of O(n) = 4
            5
```

**AVL Invariant:** For EVERY node, |height(left) - height(right)| ≤ 1

---

## 2. Balance Factor

```
Balance Factor (BF) = height(left subtree) - height(right subtree)

Valid BF values: {-1, 0, +1}
If BF = +2 or -2 → VIOLATION → must rotate!

Example:
        30 (BF=+2) ← VIOLATION!
       /
      20 (BF=+1)
     /
    10 (BF=0)
    
After rotation:
      20 (BF=0) ← balanced!
     /  \
    10   30
```

---

## 3. The Four Rotation Cases

### Case 1: Left-Left (LL) → Right Rotation

```
Trigger: node.BF = +2 AND node.left.BF ≥ 0

Before:              After (Right Rotate z):
      z (+2)              y (0)
     /                   / \
    y (+1)              x   z
   /
  x

Steps: 
  1. y becomes new root
  2. z becomes y's right child
  3. y's old right child becomes z's left child
```

### Case 2: Right-Right (RR) → Left Rotation

```
Trigger: node.BF = -2 AND node.right.BF ≤ 0

Before:              After (Left Rotate z):
  z (-2)                  y (0)
   \                     / \
    y (-1)              z   x
     \
      x

Steps:
  1. y becomes new root
  2. z becomes y's left child
  3. y's old left child becomes z's right child
```

### Case 3: Left-Right (LR) → Left Rotate child, then Right Rotate node

```
Trigger: node.BF = +2 AND node.left.BF = -1

Before:           After Left Rotate y:     After Right Rotate z:
    z (+2)            z (+2)                    x (0)
   /                 /                         / \
  y (-1)            x (+1)                    y   z
   \               /
    x             y

Two steps needed because single rotation doesn't fix it.
```

### Case 4: Right-Left (RL) → Right Rotate child, then Left Rotate node

```
Trigger: node.BF = -2 AND node.right.BF = +1

Before:           After Right Rotate y:    After Left Rotate z:
  z (-2)            z (-2)                     x (0)
   \                 \                        / \
    y (+1)            x (-1)                 z   y
   /                   \
  x                     y
```

---

## 4. Summary of When to Rotate

```
┌──────────────────────────────────────────────────────────────┐
│  Node BF  │  Child BF  │  Case  │  Action                   │
├───────────┼────────────┼────────┼───────────────────────────┤
│    +2     │    ≥ 0     │   LL   │  Right Rotate(node)       │
│    +2     │    -1      │   LR   │  Left Rotate(left child)  │
│           │            │        │  + Right Rotate(node)     │
│    -2     │    ≤ 0     │   RR   │  Left Rotate(node)        │
│    -2     │    +1      │   RL   │  Right Rotate(right child)│
│           │            │        │  + Left Rotate(node)      │
└──────────────────────────────────────────────────────────────┘
```

---

## 5. Insertion Walkthrough

```
Insert 10, 20, 30, 40, 50, 25 into AVL tree:

Step 1: Insert 10       Step 2: Insert 20      Step 3: Insert 30
    10                      10                      10 (BF=-2) RR!
                             \                       \
                              20                      20
                                                       \
                                                        30
After RR rotation:
        20
       /  \
      10   30

Step 4: Insert 40          Step 5: Insert 50
        20                          20
       /  \                        /  \
      10   30 (BF=-2) RR!        10   40
              \                       /  \
               40                    30   50
After RR on 30:
        20
       /  \
      10   40
          /  \
         30   50

Step 6: Insert 25
        20 (BF=-2)
       /  \
      10   40 (BF=+1) → RL case!
          /  \
         30   50
        /
       25

Right Rotate 40:           Then Left Rotate 20:
        20                          30
       /  \                        /  \
      10   30                     20   40
            \                    /  \    \
             40                 10  25   50
            /  \
           25   50
Wait, let me redo this more carefully...

After inserting 25:
            20
           /  \
          10   40
              /  \
             30   50
            /
           25

BF(20) = h(left)-h(right) = 1-3 = -2 → imbalanced at 20
BF(40) = h(left)-h(right) = 2-1 = +1 → RL case!

Step 1: Right Rotate 40 around 30:
            20
           /  \
          10   30
                \
                 40
                /  \
               25   50
Hmm, that's not right either. Let me be precise:

Right rotate at 40 (child of 20's right):
  30 becomes new root of that subtree
  40 becomes 30's right child
  30's right child (null) becomes 40's left
  But 25 was 30's left child...

Actually the correct way:
  Right rotate at 40:
    30's right → 40's left  (30.right was null, 40.left becomes null)
    40 → 30's right child   (30.right = 40)
    30 takes 40's position  (20.right = 30)
    25 stays as 30's left child

Result:
            20
           /  \
          10   30
              /  \
             25   40
                   \
                    50

Step 2: Left Rotate 20:
            30
           /  \
          20   40
         /  \    \
        10  25   50

Final tree balanced! All BF ∈ {-1, 0, +1} ✓
```

---

## 6. Complete C++ Implementation

```cpp
#include <bits/stdc++.h>
using namespace std;

struct AVLNode {
    int key, height;
    AVLNode *left, *right;
    AVLNode(int k) : key(k), height(1), left(nullptr), right(nullptr) {}
};

class AVLTree {
private:
    AVLNode* root;
    
    int height(AVLNode* n) {
        return n ? n->height : 0;
    }
    
    int balanceFactor(AVLNode* n) {
        return n ? height(n->left) - height(n->right) : 0;
    }
    
    void updateHeight(AVLNode* n) {
        if (n) n->height = 1 + max(height(n->left), height(n->right));
    }
    
    // Right rotation (LL case)
    AVLNode* rightRotate(AVLNode* z) {
        AVLNode* y = z->left;
        AVLNode* T3 = y->right;
        
        y->right = z;
        z->left = T3;
        
        updateHeight(z);
        updateHeight(y);
        return y;  // new root of subtree
    }
    
    // Left rotation (RR case)
    AVLNode* leftRotate(AVLNode* z) {
        AVLNode* y = z->right;
        AVLNode* T2 = y->left;
        
        y->left = z;
        z->right = T2;
        
        updateHeight(z);
        updateHeight(y);
        return y;  // new root of subtree
    }
    
    // Balance a node after insert/delete
    AVLNode* balance(AVLNode* node) {
        updateHeight(node);
        int bf = balanceFactor(node);
        
        // Left heavy
        if (bf > 1) {
            if (balanceFactor(node->left) < 0)  // LR case
                node->left = leftRotate(node->left);
            return rightRotate(node);            // LL case
        }
        
        // Right heavy
        if (bf < -1) {
            if (balanceFactor(node->right) > 0)  // RL case
                node->right = rightRotate(node->right);
            return leftRotate(node);             // RR case
        }
        
        return node;  // already balanced
    }
    
    AVLNode* insert(AVLNode* node, int key) {
        if (!node) return new AVLNode(key);
        
        if (key < node->key)
            node->left = insert(node->left, key);
        else if (key > node->key)
            node->right = insert(node->right, key);
        else
            return node;  // duplicate, no insert
        
        return balance(node);
    }
    
    AVLNode* findMin(AVLNode* node) {
        while (node->left) node = node->left;
        return node;
    }
    
    AVLNode* deleteNode(AVLNode* node, int key) {
        if (!node) return nullptr;
        
        if (key < node->key)
            node->left = deleteNode(node->left, key);
        else if (key > node->key)
            node->right = deleteNode(node->right, key);
        else {
            // Found the node to delete
            if (!node->left || !node->right) {
                AVLNode* child = node->left ? node->left : node->right;
                delete node;
                return child;
            }
            // Two children: replace with inorder successor
            AVLNode* successor = findMin(node->right);
            node->key = successor->key;
            node->right = deleteNode(node->right, successor->key);
        }
        
        return balance(node);
    }
    
    void inorder(AVLNode* node, vector<int>& result) {
        if (!node) return;
        inorder(node->left, result);
        result.push_back(node->key);
        inorder(node->right, result);
    }

public:
    AVLTree() : root(nullptr) {}
    
    void insert(int key) { root = insert(root, key); }
    void remove(int key) { root = deleteNode(root, key); }
    
    bool search(int key) {
        AVLNode* curr = root;
        while (curr) {
            if (key == curr->key) return true;
            curr = (key < curr->key) ? curr->left : curr->right;
        }
        return false;
    }
    
    vector<int> getSorted() {
        vector<int> result;
        inorder(root, result);
        return result;
    }
    
    int getHeight() { return height(root); }
};

int main() {
    AVLTree tree;
    vector<int> keys = {10, 20, 30, 40, 50, 25};
    
    for (int k : keys) {
        tree.insert(k);
        cout << "Insert " << k << " → height: " << tree.getHeight() << "\n";
    }
    
    cout << "Sorted: ";
    for (int x : tree.getSorted()) cout << x << " ";
    cout << "\n";
    
    tree.remove(30);
    cout << "After removing 30, height: " << tree.getHeight() << "\n";
    
    return 0;
}
```

---

## 7. Deletion in AVL

Deletion follows BST delete (find node, handle 0/1/2 children, use inorder successor for 2 children), then rebalance walking back up:

```
Delete 20 from:
        30              After BST delete:      After rebalance:
       /  \                  30                     40
      20   40               /  \                   /  \
          /  \             25   40                30   50
         35   50               /  \              /  \
        /                     35   50           25   35
       25                    /
                            25

Wait—let me simplify. After deletion, walk up the ancestors 
and call balance() on each one. The balance() function handles
all four rotation cases automatically.
```

---

## 8. Complexity

| Operation | Time | Explanation |
|-----------|------|-------------|
| Search | O(log n) | Height always ≤ 1.44 log₂(n) |
| Insert | O(log n) | Walk down + at most 2 rotations |
| Delete | O(log n) | Walk down + up to O(log n) rotations |
| Space | O(n) | One node per element |

**Height bound:** For n nodes, AVL height ≤ 1.44 × log₂(n + 2). This is tighter than Red-Black trees.

---

## 9. AVL vs Other Balanced Trees

```
┌────────────────┬───────────────────┬────────────────────┐
│                │ AVL               │ Red-Black          │
├────────────────┼───────────────────┼────────────────────┤
│ Balance        │ Strict (BF ≤ 1)  │ Loose (≤ 2× paths)│
│ Height         │ ≤ 1.44 log n     │ ≤ 2 log n         │
│ Search speed   │ Faster            │ Slightly slower    │
│ Insert cost    │ ≤ 2 rotations     │ ≤ 2 rotations     │
│ Delete cost    │ O(log n) rotations│ ≤ 3 rotations     │
│ Best for       │ Read-heavy        │ Write-heavy        │
│ Used in        │ Databases         │ std::map/std::set  │
└────────────────┴───────────────────┴────────────────────┘
```

---

## 10. Key Takeaways

- AVL tree = BST + balance invariant (|BF| ≤ 1 at every node)
- After every insert/delete, walk up and rebalance with rotations
- Only 4 cases: LL, RR, LR, RL — memorize the trigger conditions
- The `balance()` function handles everything: check BF, rotate if needed
- Guarantees O(log n) for ALL operations — no worst case degeneration
- In interviews: know the concept and rotations; implement if asked
- In practice: use `std::set`/`std::map` (Red-Black tree) or policy-based trees

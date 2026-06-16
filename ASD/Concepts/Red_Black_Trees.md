# Red-Black Trees — Self-Balancing BST (Full Implementation)

> **Goal:** Understand Red-Black trees — the balancing strategy behind `std::map`/`std::set` in C++. Learn the 5 properties, insertion fixing (3 cases), deletion fixing (4 cases), and implement from scratch.

---

## 1. Why Red-Black Trees?

AVL trees are strictly balanced but require more rotations on insert/delete. Red-Black trees use a **looser** balance guarantee with coloring rules, resulting in:
- Fewer rotations per operation (max 2 for insert, max 3 for delete)
- Better for write-heavy workloads
- Used in: `std::map`, `std::set`, Linux kernel (CFS scheduler), Java `TreeMap`

---

## 2. The Five Properties

```
╔══════════════════════════════════════════════════════════════╗
║  Every Red-Black Tree satisfies ALL of these:               ║
║                                                              ║
║  1. Every node is RED or BLACK                              ║
║  2. Root is always BLACK                                    ║
║  3. Every NULL leaf (NIL) is BLACK                          ║
║  4. If a node is RED, both children must be BLACK           ║
║     (no two consecutive reds on any path)                   ║
║  5. All paths from any node to its NIL descendants          ║
║     have the SAME number of black nodes (black-height)      ║
╚══════════════════════════════════════════════════════════════╝

These guarantee: longest path ≤ 2 × shortest path
→ Height ≤ 2 × log₂(n+1) → O(log n) operations
```

---

## 3. Visual Example

```
A valid Red-Black Tree:

          [13 B]
         /      \
      [8 R]     [17 R]
      /   \      /    \
   [1 B] [11 B] [15 B] [25 B]
    \              \      /
   [6 R]         [NIL] [22 R]

Black-height from root = 2 (count black nodes on any path to NIL)
Path: 13→8→1→NIL   = B,R,B,B → black count = 3 (including NIL) ✓
Path: 13→17→25→22→NIL = B,R,B,R,B → black count = 3 ✓

Property 4: Red nodes (8, 17, 6, 22) all have black children ✓
```

---

## 4. Insertion — Overview

```
INSERT ALGORITHM:
1. Insert as in regular BST (new node is RED)
2. Fix violations by walking up the tree

Why insert as RED?
  - Inserting BLACK would violate property 5 (black-height changes)
  - Inserting RED might violate property 4 (red parent + red child)
  - Property 4 violations are easier to fix (recolor or rotate)
```

---

## 5. Insertion Fix-Up — Three Cases

After inserting a RED node, if its parent is also RED → violation! Let's call:
- **z** = newly inserted node (red)
- **p** = parent of z (red — that's the problem)
- **g** = grandparent of z (must be black, since p is red)
- **u** = uncle of z (sibling of p)

```
┌─────────────────────────────────────────────────────────────────┐
│  CASE 1: Uncle is RED                                           │
│  Action: Recolor (p=black, u=black, g=red), move z up to g    │
│                                                                  │
│       [g B]              [g R] ← new z (may violate above)     │
│      /     \    →       /     \                                  │
│    [p R]  [u R]       [p B]  [u B]                              │
│    /                  /                                          │
│  [z R]              [z R]                                        │
│                                                                  │
│  This pushes the problem UP the tree. Repeat until fixed.       │
├─────────────────────────────────────────────────────────────────┤
│  CASE 2: Uncle is BLACK, z is "inner" child (triangle shape)   │
│  Action: Rotate p to make it Case 3                             │
│                                                                  │
│       [g B]              [g B]                                   │
│      /     \    →       /     \                                  │
│    [p R]  [u B]       [z R]  [u B]                              │
│       \               /                                          │
│      [z R]          [p R]  ← now it's Case 3                   │
│                                                                  │
│  Left-rotate p (if z is right child of left p)                  │
│  Right-rotate p (if z is left child of right p)                 │
├─────────────────────────────────────────────────────────────────┤
│  CASE 3: Uncle is BLACK, z is "outer" child (line shape)       │
│  Action: Rotate g + recolor                                     │
│                                                                  │
│       [g B]              [p B]                                   │
│      /     \    →       /     \                                  │
│    [p R]  [u B]       [z R]  [g R]                              │
│    /                              \                              │
│  [z R]                           [u B]                           │
│                                                                  │
│  Right-rotate g + swap colors of p and g                        │
│  DONE! No more violations.                                      │
└─────────────────────────────────────────────────────────────────┘
```

---

## 6. Insertion Example — Step by Step

```
Insert: 10, 20, 30, 15, 25

Insert 10: root, color BLACK
    [10 B]

Insert 20: parent(10) is BLACK → no violation
    [10 B]
       \
      [20 R]

Insert 30: parent(20) is RED, uncle(NIL) is BLACK, outer child → Case 3
    [10 B]              Left-rotate 10:        [20 B]
       \                                       /    \
      [20 R]            →                   [10 R] [30 R]
         \
        [30 R]

Insert 15: parent(10) is RED, uncle(30) is RED → Case 1 (recolor)
      [20 B]              Recolor:            [20 B]
      /    \                                  /    \
   [10 R] [30 R]         →                [10 B] [30 B]
      \                                       \
     [15 R]                                  [15 R]
     
  After recolor, 20 is root (already black) → done!

Insert 25: parent(30) is BLACK → no violation!
      [20 B]
      /    \
   [10 B] [30 B]
      \    /
    [15 R][25 R]

Final tree is valid. ✓
```

---

## 7. Complete C++ Implementation

```cpp
#include <bits/stdc++.h>
using namespace std;

enum Color { RED, BLACK };

struct RBNode {
    int key;
    Color color;
    RBNode *left, *right, *parent;
    
    RBNode(int k) : key(k), color(RED), left(nullptr), right(nullptr), parent(nullptr) {}
};

class RedBlackTree {
private:
    RBNode* root;
    RBNode* NIL;  // sentinel for null leaves
    
    void leftRotate(RBNode* x) {
        RBNode* y = x->right;
        x->right = y->left;
        if (y->left != NIL) y->left->parent = x;
        y->parent = x->parent;
        if (x->parent == nullptr) root = y;
        else if (x == x->parent->left) x->parent->left = y;
        else x->parent->right = y;
        y->left = x;
        x->parent = y;
    }
    
    void rightRotate(RBNode* y) {
        RBNode* x = y->left;
        y->left = x->right;
        if (x->right != NIL) x->right->parent = y;
        x->parent = y->parent;
        if (y->parent == nullptr) root = x;
        else if (y == y->parent->left) y->parent->left = x;
        else y->parent->right = x;
        x->right = y;
        y->parent = x;
    }
    
    void insertFixup(RBNode* z) {
        while (z->parent && z->parent->color == RED) {
            if (z->parent == z->parent->parent->left) {
                RBNode* uncle = z->parent->parent->right;
                
                if (uncle->color == RED) {
                    // Case 1: Uncle is red → recolor
                    z->parent->color = BLACK;
                    uncle->color = BLACK;
                    z->parent->parent->color = RED;
                    z = z->parent->parent;
                } else {
                    if (z == z->parent->right) {
                        // Case 2: Uncle black, z is right child → rotate to Case 3
                        z = z->parent;
                        leftRotate(z);
                    }
                    // Case 3: Uncle black, z is left child → rotate + recolor
                    z->parent->color = BLACK;
                    z->parent->parent->color = RED;
                    rightRotate(z->parent->parent);
                }
            } else {
                // Mirror: parent is right child of grandparent
                RBNode* uncle = z->parent->parent->left;
                
                if (uncle->color == RED) {
                    z->parent->color = BLACK;
                    uncle->color = BLACK;
                    z->parent->parent->color = RED;
                    z = z->parent->parent;
                } else {
                    if (z == z->parent->left) {
                        z = z->parent;
                        rightRotate(z);
                    }
                    z->parent->color = BLACK;
                    z->parent->parent->color = RED;
                    leftRotate(z->parent->parent);
                }
            }
        }
        root->color = BLACK;
    }
    
    void transplant(RBNode* u, RBNode* v) {
        if (u->parent == nullptr) root = v;
        else if (u == u->parent->left) u->parent->left = v;
        else u->parent->right = v;
        v->parent = u->parent;
    }
    
    RBNode* minimum(RBNode* node) {
        while (node->left != NIL) node = node->left;
        return node;
    }
    
    void deleteFixup(RBNode* x) {
        while (x != root && x->color == BLACK) {
            if (x == x->parent->left) {
                RBNode* w = x->parent->right;  // sibling
                
                // Case 1: Sibling is RED
                if (w->color == RED) {
                    w->color = BLACK;
                    x->parent->color = RED;
                    leftRotate(x->parent);
                    w = x->parent->right;
                }
                
                // Case 2: Sibling black, both children black
                if (w->left->color == BLACK && w->right->color == BLACK) {
                    w->color = RED;
                    x = x->parent;
                }
                // Case 3: Sibling black, left child red, right child black
                else {
                    if (w->right->color == BLACK) {
                        w->left->color = BLACK;
                        w->color = RED;
                        rightRotate(w);
                        w = x->parent->right;
                    }
                    // Case 4: Sibling black, right child red
                    w->color = x->parent->color;
                    x->parent->color = BLACK;
                    w->right->color = BLACK;
                    leftRotate(x->parent);
                    x = root;
                }
            } else {
                // Mirror cases
                RBNode* w = x->parent->left;
                
                if (w->color == RED) {
                    w->color = BLACK;
                    x->parent->color = RED;
                    rightRotate(x->parent);
                    w = x->parent->left;
                }
                
                if (w->right->color == BLACK && w->left->color == BLACK) {
                    w->color = RED;
                    x = x->parent;
                } else {
                    if (w->left->color == BLACK) {
                        w->right->color = BLACK;
                        w->color = RED;
                        leftRotate(w);
                        w = x->parent->left;
                    }
                    w->color = x->parent->color;
                    x->parent->color = BLACK;
                    w->left->color = BLACK;
                    rightRotate(x->parent);
                    x = root;
                }
            }
        }
        x->color = BLACK;
    }
    
    void inorder(RBNode* node, vector<pair<int,char>>& result) {
        if (node == NIL) return;
        inorder(node->left, result);
        result.push_back({node->key, node->color == RED ? 'R' : 'B'});
        inorder(node->right, result);
    }

public:
    RedBlackTree() {
        NIL = new RBNode(0);
        NIL->color = BLACK;
        NIL->left = NIL->right = NIL;
        root = NIL;
    }
    
    void insert(int key) {
        RBNode* z = new RBNode(key);
        z->left = z->right = NIL;
        
        RBNode* y = nullptr;
        RBNode* x = root;
        
        while (x != NIL) {
            y = x;
            if (key < x->key) x = x->left;
            else x = x->right;
        }
        
        z->parent = y;
        if (y == nullptr) root = z;
        else if (key < y->key) y->left = z;
        else y->right = z;
        
        insertFixup(z);
    }
    
    void remove(int key) {
        RBNode* z = root;
        while (z != NIL) {
            if (key == z->key) break;
            z = (key < z->key) ? z->left : z->right;
        }
        if (z == NIL) return;  // not found
        
        RBNode* y = z;
        Color yOrigColor = y->color;
        RBNode* x;
        
        if (z->left == NIL) {
            x = z->right;
            transplant(z, z->right);
        } else if (z->right == NIL) {
            x = z->left;
            transplant(z, z->left);
        } else {
            y = minimum(z->right);
            yOrigColor = y->color;
            x = y->right;
            
            if (y->parent == z) {
                x->parent = y;
            } else {
                transplant(y, y->right);
                y->right = z->right;
                y->right->parent = y;
            }
            
            transplant(z, y);
            y->left = z->left;
            y->left->parent = y;
            y->color = z->color;
        }
        
        delete z;
        if (yOrigColor == BLACK)
            deleteFixup(x);
    }
    
    bool search(int key) {
        RBNode* curr = root;
        while (curr != NIL) {
            if (key == curr->key) return true;
            curr = (key < curr->key) ? curr->left : curr->right;
        }
        return false;
    }
    
    void print() {
        vector<pair<int,char>> result;
        inorder(root, result);
        for (auto [k, c] : result)
            cout << k << "(" << c << ") ";
        cout << "\n";
    }
};

int main() {
    RedBlackTree tree;
    for (int x : {10, 20, 30, 15, 25, 5, 1})
        tree.insert(x);
    
    cout << "Inorder: ";
    tree.print();
    
    tree.remove(20);
    cout << "After removing 20: ";
    tree.print();
    
    return 0;
}
```

---

## 8. Deletion Fix-Up — The Four Cases

```
When we delete a BLACK node, we create a "double-black" at x.
Fix by transferring the extra black up or sideways:

Case 1: Sibling w is RED
  → Rotate parent, recolor → converts to case 2/3/4

Case 2: Sibling w is BLACK, both w's children are BLACK
  → Remove one black from both x and w (w becomes RED)
  → Push double-black up to parent

Case 3: Sibling w is BLACK, w's far child is BLACK, near child is RED
  → Rotate w, recolor → converts to case 4

Case 4: Sibling w is BLACK, w's far child is RED
  → Rotate parent, recolor → DONE (extra black absorbed)
```

---

## 9. Complexity

| Operation | Time | Rotations |
|-----------|------|-----------|
| Search | O(log n) | 0 |
| Insert | O(log n) | ≤ 2 |
| Delete | O(log n) | ≤ 3 |
| Space | O(n) | — |

Height bound: ≤ 2 × log₂(n + 1)

---

## 10. Key Takeaways

- Red-Black tree = BST + coloring rules that ensure approximate balance
- **5 properties** guarantee height ≤ 2 log(n)
- Insertion: insert RED, fix with recolor (Case 1) or rotate (Cases 2-3)
- Deletion: more complex but at most 3 rotations
- In C++: `std::map`, `std::set`, `std::multiset` are all Red-Black trees
- In interviews: understand WHY they work (properties → height bound), know rotation counts
- vs AVL: Red-Black is better for insert/delete heavy; AVL better for search-heavy

# Treap (Tree + Heap) / Randomized BST

> **When to use:** A balanced BST that uses random priorities to maintain O(log N) height WITH simple code. Supports split/merge operations that enable powerful sequence manipulations: reverse a subarray, insert at position, cut-and-paste ranges.

---

## 1. What Is a Treap?

A Treap is a binary tree where each node has:
- A **key** (BST property: left < root < right)
- A random **priority** (Heap property: parent priority > children priorities)

The random priorities ensure the tree stays balanced (expected height O(log N)) without rotations!

```
╔══════════════════════════════════════════════════════════════════╗
║  WHY TREAP?                                                      ║
║                                                                  ║
║  - BST: O(log N) search, insert, delete                        ║
║  - Balance guaranteed probabilistically (no AVL/RB rotations!) ║
║  - Split/Merge operations: incredibly powerful for sequences    ║
║  - Simpler code than AVL/Red-Black trees                        ║
║  - Supports implicit keys (array-like operations on trees)     ║
╚══════════════════════════════════════════════════════════════════╝
```

```
Example Treap (key, priority):
         (5, 90)          ← highest priority = root
        /        \
    (2, 70)    (8, 80)
    /   \        /
 (1,30) (3,50) (7,60)

BST on keys:  1 < 2 < 3 < 5 < 7 < 8  ✓
Heap on prio: 90 > 70, 80; 70 > 30, 50; 80 > 60  ✓
```

---

## 2. The Two Core Operations: Split & Merge

Everything in a Treap is built from these two operations:

### Split(t, key) → (left, right)
Split tree `t` into two trees: `left` (all keys ≤ key) and `right` (all keys > key).

```
Split(tree, key=4):

Before:        (5, 90)               After:
              /        \             Left:    Right:
          (2, 70)    (8, 80)         (2,70)   (5,90)
          /   \        /              / \        \
       (1,30)(3,50) (7,60)        (1,30)(3,50) (8,80)
                                                 /
                                              (7,60)
```

### Merge(left, right) → combined
Merge two trees where ALL keys in `left` < ALL keys in `right`. Choose root by priority.

```
Merge(left, right):
  If priority(left.root) > priority(right.root):
    left.root becomes root, merge(left.right, right) becomes right child
  Else:
    right.root becomes root, merge(left, right.left) becomes left child
```

---

## 3. Implementation — Key-Based Treap

```cpp
#include <bits/stdc++.h>
using namespace std;

mt19937 rng(chrono::steady_clock::now().time_since_epoch().count());

struct Node {
    int key, priority, size;
    Node *left, *right;
    
    Node(int key) : key(key), priority(rng()), size(1), 
                    left(nullptr), right(nullptr) {}
};

int getSize(Node* t) { return t ? t->size : 0; }

void update(Node* t) {
    if (t) t->size = 1 + getSize(t->left) + getSize(t->right);
}

// ─── SPLIT: split by key ─────────────────────────────────────────
// left gets keys ≤ key, right gets keys > key
void split(Node* t, int key, Node*& left, Node*& right) {
    if (!t) {
        left = right = nullptr;
        return;
    }
    if (t->key <= key) {
        split(t->right, key, t->right, right);
        left = t;
    } else {
        split(t->left, key, left, t->left);
        right = t;
    }
    update(t);
}

// ─── MERGE: merge two trees (all keys in l < all keys in r) ─────
Node* merge(Node* l, Node* r) {
    if (!l) return r;
    if (!r) return l;
    
    if (l->priority > r->priority) {
        l->right = merge(l->right, r);
        update(l);
        return l;
    } else {
        r->left = merge(l, r->left);
        update(r);
        return r;
    }
}

// ─── INSERT ──────────────────────────────────────────────────────
void insert(Node*& t, int key) {
    Node *l, *r;
    split(t, key, l, r);
    t = merge(merge(l, new Node(key)), r);
}

// ─── ERASE ───────────────────────────────────────────────────────
void erase(Node*& t, int key) {
    Node *l, *mid, *r;
    split(t, key - 1, l, mid);   // l has keys < key
    split(mid, key, mid, r);     // mid has keys == key, r has keys > key
    // Remove one occurrence: merge mid's children (skip root)
    if (mid) mid = merge(mid->left, mid->right);
    t = merge(merge(l, mid), r);
}

// ─── KTH ELEMENT (1-indexed) ─────────────────────────────────────
int kth(Node* t, int k) {
    int leftSize = getSize(t->left);
    if (k <= leftSize) return kth(t->left, k);
    if (k == leftSize + 1) return t->key;
    return kth(t->right, k - leftSize - 1);
}
```

---

## 4. Implicit Treap — The Power Tool

Instead of storing actual keys, use the **position** (size of left subtree) as the implicit key. This turns the treap into a sequence/array with O(log N) operations!

```
╔══════════════════════════════════════════════════════════════════╗
║  IMPLICIT TREAP:                                                 ║
║  - No explicit keys stored                                      ║
║  - "Key" of a node = 1 + size of its left subtree              ║
║    (its 1-based position in the sequence)                       ║
║                                                                  ║
║  This enables:                                                   ║
║  - Insert at position i: O(log N)                               ║
║  - Delete at position i: O(log N)                               ║
║  - Reverse subarray [l, r]: O(log N) ← impossible with arrays! ║
║  - Cyclic shift: O(log N)                                       ║
║  - Cut and paste: O(log N)                                      ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 5. Implicit Treap Implementation

```cpp
struct ImplicitTreap {
    struct Node {
        int val, priority, size;
        bool rev;  // lazy reverse flag
        Node *left, *right;
        
        Node(int val) : val(val), priority(rng()), size(1), 
                        rev(false), left(nullptr), right(nullptr) {}
    };
    
    Node* root = nullptr;
    
    int getSize(Node* t) { return t ? t->size : 0; }
    
    void update(Node* t) {
        if (t) t->size = 1 + getSize(t->left) + getSize(t->right);
    }
    
    // Push lazy reverse flag down
    void pushDown(Node* t) {
        if (t && t->rev) {
            swap(t->left, t->right);
            if (t->left) t->left->rev ^= true;
            if (t->right) t->right->rev ^= true;
            t->rev = false;
        }
    }
    
    // Split: first `pos` elements go to left, rest to right
    void split(Node* t, int pos, Node*& left, Node*& right) {
        if (!t) { left = right = nullptr; return; }
        pushDown(t);
        
        int leftSize = getSize(t->left);
        if (leftSize >= pos) {
            split(t->left, pos, left, t->left);
            right = t;
        } else {
            split(t->right, pos - leftSize - 1, t->right, right);
            left = t;
        }
        update(t);
    }
    
    Node* merge(Node* l, Node* r) {
        if (!l) return r;
        if (!r) return l;
        pushDown(l);
        pushDown(r);
        
        if (l->priority > r->priority) {
            l->right = merge(l->right, r);
            update(l);
            return l;
        } else {
            r->left = merge(l, r->left);
            update(r);
            return r;
        }
    }
    
    // ─── Insert value at position pos (0-indexed) ────────────────
    void insertAt(int pos, int val) {
        Node *l, *r;
        split(root, pos, l, r);
        root = merge(merge(l, new Node(val)), r);
    }
    
    // ─── Delete element at position pos (0-indexed) ──────────────
    void eraseAt(int pos) {
        Node *l, *mid, *r;
        split(root, pos, l, mid);
        split(mid, 1, mid, r);
        // mid is the single element to delete
        root = merge(l, r);
        delete mid;
    }
    
    // ─── Reverse subarray [l, r] (0-indexed) ────────────────────
    void reverse(int l, int r) {
        Node *a, *b, *c;
        split(root, l, a, b);       // a = [0, l), b = [l, end)
        split(b, r - l + 1, b, c);  // b = [l, r], c = (r, end)
        b->rev ^= true;             // lazy reverse!
        root = merge(merge(a, b), c);
    }
    
    // ─── Get value at position pos ───────────────────────────────
    int getAt(int pos) {
        Node *l, *mid, *r;
        split(root, pos, l, mid);
        split(mid, 1, mid, r);
        int val = mid->val;
        root = merge(merge(l, mid), r);
        return val;
    }
    
    // ─── Print sequence (in-order traversal) ─────────────────────
    void print(Node* t) {
        if (!t) return;
        pushDown(t);
        print(t->left);
        cout << t->val << " ";
        print(t->right);
    }
};
```

---

## 6. Walkthrough: Sequence Operations

```
Start: array = [10, 20, 30, 40, 50]

Build treap (insert each element at end):
  insertAt(0, 10) → [10]
  insertAt(1, 20) → [10, 20]
  insertAt(2, 30) → [10, 20, 30]
  insertAt(3, 40) → [10, 20, 30, 40]
  insertAt(4, 50) → [10, 20, 30, 40, 50]

Operation: reverse(1, 3)  (reverse positions 1..3)
  split(root, 1): a=[10], b=[20,30,40,50]
  split(b, 3):    b=[20,30,40], c=[50]
  b->rev = true   (lazy: b represents [40,30,20] now)
  merge: root = [10] + [40,30,20] + [50] = [10, 40, 30, 20, 50]

Operation: insertAt(2, 99)
  split(root, 2): l=[10,40], r=[30,20,50]
  merge: root = [10,40] + [99] + [30,20,50] = [10, 40, 99, 30, 20, 50]

Operation: eraseAt(0)
  split(root, 0): l=[], mid_r=[10,40,99,30,20,50]
  split(mid_r, 1): mid=[10], r=[40,99,30,20,50]
  merge: root = [] + [40,99,30,20,50] = [40, 99, 30, 20, 50]
```

---

## 7. Augmenting the Treap (Range Queries)

Add aggregate values to each node (like a segment tree):

```cpp
struct Node {
    int val, priority, size;
    long long sum;  // sum of values in subtree
    int mn;         // min value in subtree
    bool rev;
    Node *left, *right;
};

void update(Node* t) {
    if (t) {
        t->size = 1 + getSize(t->left) + getSize(t->right);
        t->sum = t->val + getSum(t->left) + getSum(t->right);
        t->mn = min({t->val, getMin(t->left), getMin(t->right)});
    }
}

// Range sum query [l, r]:
long long rangeSum(int l, int r) {
    Node *a, *b, *c;
    split(root, l, a, b);
    split(b, r - l + 1, b, c);
    long long ans = b->sum;
    root = merge(merge(a, b), c);
    return ans;
}
```

---

## 8. Treap vs Other BSTs

| | Treap | AVL | Red-Black | Splay |
|---|---|---|---|---|
| Balance guarantee | Probabilistic O(log N) | Strict O(log N) | Strict O(log N) | Amortized O(log N) |
| Code complexity | Simple | Complex | Very complex | Medium |
| Split/Merge | Natural! | Hard | Hard | Natural |
| Persistent version | Easy | Hard | Hard | Hard |
| Constant factor | Small | Small | Small | Variable |

---

## 9. Complexity

| Operation | Expected Time |
|-----------|---------------|
| Insert | O(log N) |
| Delete | O(log N) |
| Find/Access | O(log N) |
| Split | O(log N) |
| Merge | O(log N) |
| Reverse range | O(log N) |
| Range query | O(log N) |

All operations are O(log N) in expectation (randomized).

---

## 10. Common Mistakes

1. **Forgetting pushDown before accessing children** — The lazy reverse flag must be pushed down before any split/merge accesses children.

2. **Not calling update after modifying children** — After every split/merge, the node's size/sum/min must be recalculated.

3. **Split position off-by-one** — `split(t, pos, l, r)` puts the first `pos` elements in `l`. Position is count-based, not index-based.

4. **Memory leaks with delete** — When erasing, remember to free the deleted node.

5. **Using weak random priorities** — Use a good RNG (mt19937). Weak randomness → unbalanced tree.

---

## 11. Decision Guide

```
╔══════════════════════════════════════════════════════════════════╗
║  WHEN TO USE TREAP:                                             ║
║                                                                  ║
║  ✓ Need split/merge (cut array, paste elsewhere)               ║
║  ✓ Reverse a subarray in O(log N)                              ║
║  ✓ Insert/delete at arbitrary position in sequence             ║
║  ✓ Need a balanced BST with simple code                        ║
║  ✓ Persistent data structure (copy-on-write with merge/split)  ║
║                                                                  ║
║  ✗ When segment tree suffices (simpler, faster constant)       ║
║  ✗ When array operations don't need insert/delete/reverse      ║
║                                                                  ║
║  IMPLICIT TREAP = "array on steroids"                           ║
║    Everything a segment tree can do PLUS:                        ║
║    - Insert/delete at any position                              ║
║    - Reverse any subarray                                        ║
║    - Move/copy subarrays                                         ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Related Problems
- [CF 863D — Yet Another Array Queries Problem](https://codeforces.com/contest/863/problem/D) — Implicit treap operations
- [SPOJ ADALIST](https://www.spoj.com/problems/ADALIST/) — Insert, delete, access by position
- [CF 197E — Opening Portals](https://codeforces.com/contest/197/problem/E) — Treap with merge
- [Luogu P3391 — Reverse](https://www.luogu.com.cn/problem/P3391) — Template reverse subarray

## Related Files
- [Persistent Segment Tree](Persistent_Segment_Tree.md) — Another persistent structure
- [Segment Tree Lazy](Segment_Tree_Lazy_Propagation.md) — Range operations (no insert/delete)

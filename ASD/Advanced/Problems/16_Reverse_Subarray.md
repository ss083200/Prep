# Problem 16: Reverse Subarray (Implicit Treap)

## Problem Statement
Given an array of N elements, process Q operations:
1. **Reverse(l, r):** Reverse the subarray from position l to r
2. **Query(i):** Output the element at position i

**Constraints:** N, Q ≤ 10⁵

---

## Why Implicit Treap?
No standard data structure supports O(log N) arbitrary subarray reversal. An implicit treap (treap indexed by position, not value) supports split/merge operations that enable reverse in O(log N) using a lazy "flip" flag.

---

## Approach

```
╔══════════════════════════════════════════════════════════════════╗
║  IMPLICIT TREAP:                                                ║
║                                                                  ║
║  • Each node stores: value, priority (random), size, lazy_flip ║
║  • Position = "size of left subtree + 1" (implicit key)        ║
║  • Split(treap, k): split into first k elements and rest       ║
║  • Merge(left, right): merge two treaps preserving order       ║
║                                                                  ║
║  REVERSE(l, r):                                                 ║
║    1. Split into [1..l-1], [l..r], [r+1..n]                   ║
║    2. Mark middle treap with "lazy_flip = true"                ║
║    3. Merge all three back together                            ║
║                                                                  ║
║  When a node has lazy_flip=true: swap its left and right       ║
║  children, toggle flip on children, clear own flip.            ║
║  This lazily reverses the subtree!                             ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Visualization

```
Array: [1, 2, 3, 4, 5]

Treap (by position):
        3 (pos=3, priority=0.9)
       / \
      2    4 (pos=4, pri=0.7)
     /      \
    1        5

Reverse [2, 4]:
  Step 1: Split at position 1 → left=[1], rest=[2,3,4,5]
  Step 2: Split rest at position 3 → mid=[2,3,4], right=[5]
  Step 3: Set mid.flip = true

  Mid treap (before flip propagation):
      3 [flip=true]
     / \
    2    4
  
  After pushing flip down:
      3
     / \
    4    2    ← children swapped!
  
  Reading in-order: 4, 3, 2 → reversed!
  
  Step 4: Merge: [1] + [4,3,2] + [5] = [1, 4, 3, 2, 5] ✓
```

---

## Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

mt19937 rng(chrono::steady_clock::now().time_since_epoch().count());

struct Node {
    int val, priority, size;
    bool flip;
    Node *left, *right;
    
    Node(int v) : val(v), priority(rng()), size(1), flip(false), left(nullptr), right(nullptr) {}
};

int sz(Node* t) { return t ? t->size : 0; }

void update(Node* t) {
    if (t) t->size = 1 + sz(t->left) + sz(t->right);
}

void pushDown(Node* t) {
    if (t && t->flip) {
        swap(t->left, t->right);
        if (t->left) t->left->flip ^= true;
        if (t->right) t->right->flip ^= true;
        t->flip = false;
    }
}

// Split treap into first k elements (left) and rest (right)
void split(Node* t, int k, Node*& left, Node*& right) {
    if (!t) { left = right = nullptr; return; }
    pushDown(t);
    
    int leftSize = sz(t->left);
    if (leftSize >= k) {
        split(t->left, k, left, t->left);
        right = t;
    } else {
        split(t->right, k - leftSize - 1, t->right, right);
        left = t;
    }
    update(t);
}

// Merge two treaps (all elements in left come before right)
Node* merge(Node* left, Node* right) {
    if (!left) return right;
    if (!right) return left;
    
    pushDown(left);
    pushDown(right);
    
    if (left->priority > right->priority) {
        left->right = merge(left->right, right);
        update(left);
        return left;
    } else {
        right->left = merge(left, right->left);
        update(right);
        return right;
    }
}

// Reverse subarray [l, r] (1-indexed)
void reverse(Node*& root, int l, int r) {
    Node *a, *b, *c;
    split(root, l - 1, a, b);   // a = [1..l-1], b = [l..n]
    split(b, r - l + 1, b, c);  // b = [l..r], c = [r+1..n]
    b->flip ^= true;            // lazy reverse
    root = merge(merge(a, b), c);
}

// Get element at position k (1-indexed)
int getAt(Node* t, int k) {
    pushDown(t);
    int leftSize = sz(t->left);
    if (k <= leftSize) return getAt(t->left, k);
    if (k == leftSize + 1) return t->val;
    return getAt(t->right, k - leftSize - 1);
}

// Print entire array (in-order traversal)
void print(Node* t) {
    if (!t) return;
    pushDown(t);
    print(t->left);
    cout << t->val << " ";
    print(t->right);
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int n, q;
    cin >> n >> q;
    
    Node* root = nullptr;
    for (int i = 1; i <= n; i++) {
        int x; cin >> x;
        root = merge(root, new Node(x));
    }
    
    while (q--) {
        int type;
        cin >> type;
        if (type == 1) {
            int l, r;
            cin >> l >> r;
            reverse(root, l, r);
        } else {
            int i;
            cin >> i;
            cout << getAt(root, i) << "\n";
        }
    }
    
    // Or print final array:
    // print(root); cout << "\n";
    
    return 0;
}
```

---

## Complexity
| Operation | Time |
|-----------|------|
| Build | O(N) |
| Reverse [l,r] | O(log N) expected |
| Query position i | O(log N) expected |
| **Total** | **O(N + Q log N)** |

Space: O(N)

---

## Key Takeaways
- Implicit treap = BST where keys are positions (computed from subtree sizes)
- Split + merge are the fundamental operations; everything else builds on them
- Lazy flip: just toggle the flag and swap children during pushDown
- Also supports: insert at position, delete at position, cyclic shift, cut-and-paste
- Random priorities ensure O(log N) expected height

## Related
- [Treap / RBST Concept](../Concepts/Treap_RBST.md)
- [Problem 17: Kth Smallest in Range](17_Kth_Smallest_Range.md)

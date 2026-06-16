# Segment Tree with Lazy Propagation

> **When to use:** Range queries + **range updates** in O(log N) each. Without lazy propagation, range update is O(N log N). With it, O(log N).

---

## 1. The Problem Lazy Propagation Solves

You already know a basic segment tree handles:
- **Point update** + Range query → O(log N) each ✓

But what if you need:
- **Range update** (add 5 to ALL elements in [L, R]) + Range query?

Without lazy: updating [L, R] means updating each of the R-L+1 leaves → O(N) worst case.

```
╔══════════════════════════════════════════════════════════════════╗
║  THE INSIGHT: "Don't update children until you absolutely       ║
║  HAVE to. Store pending updates in parent nodes (LAZY)."        ║
║                                                                  ║
║  When someone QUERIES a node, THEN push the pending update     ║
║  down to its children. This is called "lazy propagation."       ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 2. How Lazy Propagation Works — Visual

### Without Lazy (Range update [2,5] += 3):
```
          [0,7]=28
        /          \
    [0,3]=10        [4,7]=18
    /    \          /     \
  [0,1]=3 [2,3]=7  [4,5]=9  [6,7]=9
  / \    / \      / \      / \
 1  2  3  4    5  4    3  6

Update indices 2,3,4,5 one by one → 4 leaf updates → recalculate parents
= O(N) work per range update 😢
```

### With Lazy (Range update [2,5] += 3):
```
          [0,7]=28+?
        /          \
    [0,3]=10       [4,7]=18
    lazy=0          lazy=0
    /    \          /     \
  [0,1]=3 [2,3]=7  [4,5]=9  [6,7]=9
  lazy=0  lazy=3✓  lazy=3✓  lazy=0
  / \    / \      / \      / \
 1  2  3  4    5  4    3  6

STEP 1: [2,5] overlaps [2,3] fully → mark lazy[2,3] += 3, update sum: 7+3*2=13
STEP 2: [2,5] overlaps [4,5] fully → mark lazy[4,5] += 3, update sum: 9+3*2=15
STEP 3: Recalculate parents up

Result: Only O(log N) nodes touched! 🎉

Later when we QUERY a child of [2,3], we "push down" the lazy value first.
```

---

## 3. The Lazy Array — What It Stores

```
╔══════════════════════════════════════════════════════════════════╗
║  Two arrays:                                                     ║
║    tree[node] = actual aggregate (sum/min/max) for this range   ║
║    lazy[node] = PENDING update that hasn't been pushed to       ║
║                 children yet                                     ║
║                                                                  ║
║  Invariant:                                                      ║
║    tree[node] is ALWAYS correct for the range it represents    ║
║    (lazy is already factored into tree[node] itself)            ║
║    BUT children may be OUTDATED until we push_down              ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 4. Push Down (The Heart of Lazy Propagation)

Before accessing children of a node, push its lazy value down:

```
push_down(node):
    if lazy[node] != 0:
        // Apply to left child
        tree[left] += lazy[node] * size_of_left_range
        lazy[left] += lazy[node]
        
        // Apply to right child
        tree[right] += lazy[node] * size_of_right_range
        lazy[right] += lazy[node]
        
        // Clear parent's lazy
        lazy[node] = 0
```

```
BEFORE push_down(node=2):           AFTER push_down(node=2):
                                     
     [2,3] sum=13                        [2,3] sum=13
     lazy=3                              lazy=0          ← cleared!
    /      \                            /      \
[2,2]=3   [3,3]=4                  [2,2]=6   [3,3]=7    ← updated!
lazy=0    lazy=0                   lazy=3    lazy=3      ← received!
```

---

## 5. Complete Implementation — Range Add + Range Sum Query

```cpp
struct LazySegTree {
    int n;
    vector<long long> tree, lazy;
    
    LazySegTree(vector<int>& arr) {
        n = arr.size();
        tree.assign(4 * n, 0);
        lazy.assign(4 * n, 0);
        build(arr, 1, 0, n - 1);
    }
    
    // ─── BUILD ───────────────────────────────────────────────────────
    void build(vector<int>& arr, int node, int start, int end) {
        if (start == end) {
            tree[node] = arr[start];
            return;
        }
        int mid = (start + end) / 2;
        build(arr, 2*node, start, mid);
        build(arr, 2*node+1, mid+1, end);
        tree[node] = tree[2*node] + tree[2*node+1];
    }
    
    // ─── PUSH DOWN ──────────────────────────────────────────────────
    // Push pending lazy value to children
    void pushDown(int node, int start, int end) {
        if (lazy[node] != 0) {
            int mid = (start + end) / 2;
            // Apply to left child
            tree[2*node] += lazy[node] * (mid - start + 1);
            lazy[2*node] += lazy[node];
            // Apply to right child
            tree[2*node+1] += lazy[node] * (end - mid);
            lazy[2*node+1] += lazy[node];
            // Clear
            lazy[node] = 0;
        }
    }
    
    // ─── RANGE UPDATE: add val to all elements in [l, r] ───────────
    void update(int node, int start, int end, int l, int r, long long val) {
        if (r < start || end < l) return;          // No overlap
        
        if (l <= start && end <= r) {              // Full overlap
            tree[node] += val * (end - start + 1); // Update this node's sum
            lazy[node] += val;                     // Mark for children later
            return;
        }
        
        // Partial overlap → must go deeper → push down first!
        pushDown(node, start, end);
        int mid = (start + end) / 2;
        update(2*node, start, mid, l, r, val);
        update(2*node+1, mid+1, end, l, r, val);
        tree[node] = tree[2*node] + tree[2*node+1];
    }
    
    // ─── RANGE QUERY: sum of elements in [l, r] ────────────────────
    long long query(int node, int start, int end, int l, int r) {
        if (r < start || end < l) return 0;        // No overlap
        
        if (l <= start && end <= r) return tree[node]; // Full overlap
        
        // Partial overlap → push down before accessing children
        pushDown(node, start, end);
        int mid = (start + end) / 2;
        return query(2*node, start, mid, l, r) +
               query(2*node+1, mid+1, end, l, r);
    }
    
    // ─── PUBLIC INTERFACE ───────────────────────────────────────────
    void update(int l, int r, long long val) { update(1, 0, n-1, l, r, val); }
    long long query(int l, int r) { return query(1, 0, n-1, l, r); }
};
```

---

## 6. Step-by-Step Walkthrough

```
Array: [1, 3, 5, 7, 9, 11]   (n=6)

BUILD:
              [0,5]=36
            /          \
       [0,2]=9        [3,5]=27
       /    \         /     \
   [0,1]=4  [2,2]=5  [3,4]=16  [5,5]=11
   / \                / \
 [0]=1 [1]=3       [3]=7 [4]=9

All lazy = 0 initially.

─────────────────────────────────────────────────────
OPERATION: update(1, 4, +10)  (add 10 to indices 1..4)
─────────────────────────────────────────────────────

At root [0,5]: partial overlap (1..4 vs 0..5) → pushDown (lazy=0, nothing) → go both sides

Left child [0,2]: partial overlap (1..4 vs 0..2) → pushDown → go both sides
  Left-left [0,1]: partial overlap (1..4 vs 0..1) → pushDown → go both sides
    [0,0]: NO overlap (1..4 vs 0..0) → return
    [1,1]: FULL overlap → tree[1,1] = 3 + 10*1 = 13, lazy[1,1] = 10 → return
  [0,1] recalc: tree = 1 + 13 = 14
  Left-right [2,2]: FULL overlap → tree[2,2] = 5 + 10*1 = 15, lazy = 10 → return
[0,2] recalc: tree = 14 + 15 = 29

Right child [3,5]: partial overlap (1..4 vs 3..5) → pushDown → go both sides
  Right-left [3,4]: FULL overlap → tree = 16 + 10*2 = 36, lazy = 10 → return
  Right-right [5,5]: NO overlap → return
[3,5] recalc: tree = 36 + 11 = 47

Root recalc: tree = 29 + 47 = 76

Final tree:    [0,5]=76
              /          \
         [0,2]=29       [3,5]=47
         /    \         /     \
     [0,1]=14 [2,2]=15 [3,4]=36  [5,5]=11
     / \       lazy=10  lazy=10
   [0]=1 [1]=13
         lazy=10

─────────────────────────────────────────────────────
OPERATION: query(2, 4)  (sum of indices 2..4)
─────────────────────────────────────────────────────

At root [0,5]: partial → pushDown(root, lazy=0) → go both sides

Left [0,2]: partial (2..4 vs 0..2) → pushDown(lazy=0) → go both sides
  [0,1]: NO overlap → return 0
  [2,2]: FULL overlap → return 15 ← (already has lazy factored in from update)

Right [3,5]: partial → pushDown(lazy=0) → go both sides
  [3,4]: FULL overlap → return 36 ← (lazy=10 factored into tree value)
  [5,5]: NO overlap → return 0

Answer = 15 + 36 = 51 ✓
Original values at indices 2,3,4 were 5,7,9. After +10: 15,17,19. Sum = 51 ✓
```

---

## 7. Range Assignment (Set all to value) — Different Lazy Type

For "set all elements in [L,R] to value X" (overwrite, not add):

```cpp
// Key difference: lazy means "set children to this value" not "add this"
// Use a sentinel (e.g., LLONG_MIN) to mean "no pending assignment"

void pushDown(int node, int start, int end) {
    if (lazy[node] != LLONG_MIN) {  // Has pending assignment
        int mid = (start + end) / 2;
        tree[2*node] = lazy[node] * (mid - start + 1);
        lazy[2*node] = lazy[node];  // Override (not add!)
        tree[2*node+1] = lazy[node] * (end - mid);
        lazy[2*node+1] = lazy[node];
        lazy[node] = LLONG_MIN;     // Clear
    }
}
```

```
╔══════════════════════════════════════════════════════════════════╗
║  KEY DIFFERENCE: Add vs Set                                     ║
║                                                                  ║
║  Range ADD:  lazy[child] += lazy[parent]   (accumulate)         ║
║  Range SET:  lazy[child] = lazy[parent]    (override)           ║
║                                                                  ║
║  If combining both (add + set in same tree):                    ║
║  - Set overrides any pending add                                 ║
║  - Add after set: add to the current set value                  ║
║  - Need two lazy values: lazy_set, lazy_add                     ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 8. Range Min/Max with Lazy Propagation

```cpp
// For range-add + range-min-query:
// tree[node] = minimum in range
// lazy[node] = pending value to add to entire range

void pushDown(int node) {
    if (lazy[node] != 0) {
        tree[2*node] += lazy[node];     // min shifts by same amount
        lazy[2*node] += lazy[node];
        tree[2*node+1] += lazy[node];
        lazy[2*node+1] += lazy[node];
        lazy[node] = 0;
    }
}

// Merge for min: tree[node] = min(tree[2*node], tree[2*node+1])
```

---

## 9. Common Patterns & When To Use

| Operation | Without Lazy | With Lazy |
|-----------|-------------|-----------|
| Point update + range query | O(log N) | Not needed |
| Range update + point query | O(N) | O(log N) ✓ |
| Range update + range query | O(N) | O(log N) ✓ |

### Classic Problems Requiring Lazy:
1. **Range add + range sum** — most common
2. **Range set + range sum** — assignment variant
3. **Range add + range min/max** — competitive programming staple
4. **Painting segments** — set intervals to colors, count distinct
5. **Flip operations on binary array** — XOR lazy

---

## 10. Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Build | O(N) | O(4N) |
| Range Update | O(log N) | — |
| Range Query | O(log N) | — |

---

## 11. Common Mistakes

1. **Forgetting pushDown before accessing children** — Most common bug. Any time you recurse into children during update OR query, push down first.

2. **Wrong pushDown for your operation** — Add uses `+=`, Set uses `=`. Mixing them up gives wrong answers.

3. **Not updating tree[node] after recursing** — After updating children, recalculate `tree[node] = tree[left] + tree[right]`.

4. **Lazy sentinel for SET** — Use a value impossible in your problem domain (INT_MIN, -1 for non-negative data, etc.)

---

## 12. Template Decision Guide

```
╔══════════════════════════════════════════════════════════════════╗
║  Do I need Lazy Propagation?                                    ║
║                                                                  ║
║  Q1: Do I have RANGE updates (not just point updates)?          ║
║      NO  → Plain segment tree is enough                         ║
║      YES → Continue                                              ║
║                                                                  ║
║  Q2: Do I also need RANGE queries?                              ║
║      NO (only point queries) → Difference array might suffice   ║
║      YES → Lazy propagation needed ✓                            ║
║                                                                  ║
║  Q3: What's the update operation?                               ║
║      ADD  → lazy[child] += lazy[parent]                         ║
║      SET  → lazy[child] = lazy[parent], use sentinel            ║
║      XOR  → lazy[child] ^= lazy[parent]                        ║
║      BOTH → Two lazy values, careful ordering                   ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Related Problems
- [CF 52C — Circular RMQ](https://codeforces.com/contest/52/problem/C) — Range add + range min
- [CF 580E — Kefa and Watch](https://codeforces.com/contest/580/problem/E) — Range set + hashing
- [SPOJ HORRIBLE](https://www.spoj.com/problems/HORRIBLE/) — Range add + range sum (classic template)
- [LC 699 — Falling Squares](https://leetcode.com/problems/falling-squares/) — Coordinate compression + lazy

## Related Files
- [Segment Trees (Concepts)](../../Concepts/Segment_Trees.md) — Basic segment tree without lazy
- [Persistent Segment Tree](Persistent_Segment_Tree.md) — Version history

# Fenwick Tree (Binary Indexed Tree) — C++ Internals

> **Goal:** Understand the Fenwick tree — a compact O(n) structure giving prefix-sum queries and point updates in O(log n) using a clever low-bit trick. Plus range-update variants and the 2D version.

---

## 1. Why It Exists

A Fenwick tree (BIT) solves **prefix sum + point update** with much less code and memory than a segment tree:

| Approach | Prefix sum | Point update |
|---|---|---|
| Prefix array | O(1) | O(n) rebuild |
| **Fenwick** | **O(log n)** | **O(log n)** |
| Segment tree | O(log n) | O(log n) (but 4n memory, more code) |

When you only need **sums** (not min/max), a BIT is the lighter choice.

---

## 2. The Core Trick: Low Bit

Each index `i` is responsible for a range of length `i & (-i)` — the value of its **lowest set bit**. `i & -i` isolates that bit (two's complement magic).

```mermaid
flowchart TD
    note["i & -i isolates lowest set bit:<br/>6 = 110 → 6 &amp; -6 = 010 = 2 → covers 2 elements<br/>4 = 100 → 4 &amp; -4 = 100 = 4 → covers 4 elements<br/>5 = 101 → 5 &amp; -5 = 001 = 1 → covers 1 element"]
```

```mermaid
flowchart LR
    subgraph Coverage["tree[i] covers (i - lowbit, i]"]
    t1["tree[1] → {1}"]
    t2["tree[2] → {1,2}"]
    t3["tree[3] → {3}"]
    t4["tree[4] → {1,2,3,4}"]
    t6["tree[6] → {5,6}"]
    t8["tree[8] → {1..8}"]
    end
```

This overlapping coverage lets any prefix [1..i] be assembled from O(log n) nodes by repeatedly stripping the low bit.

---

## 3. Update & Query

```cpp
struct BIT {
    vector<long long> tree;
    int n;
    BIT(int size) : n(size) { tree.assign(n + 1, 0); }  // 1-indexed

    // add 'delta' to element at index i
    void update(int i, long long delta) {
        for (; i <= n; i += i & (-i))      // climb: add low bit
            tree[i] += delta;
    }
    // prefix sum of [1..i]
    long long query(int i) {
        long long sum = 0;
        for (; i > 0; i -= i & (-i))        // descend: strip low bit
            sum += tree[i];
        return sum;
    }
    // range sum [l..r]
    long long query(int l, int r) {
        return query(r) - query(l - 1);
    }
};
```

```mermaid
flowchart LR
    subgraph QueryPath["query(6): 6 → 4 → 0"]
    q6["tree[6] = {5,6}"] --> q4["tree[4] = {1,2,3,4}"] --> done["sum {1..6}"]
    end
    subgraph UpdatePath["update(5): 5 → 6 → 8 → ..."]
    u5["tree[5]"] --> u6["tree[6]"] --> u8["tree[8]"]
    end
```

> **Mnemonic:** **query strips** the low bit (`i -= i & -i`, walks toward 0); **update adds** the low bit (`i += i & -i`, walks toward n). Both visit ≤ log₂ n nodes.

---

## 4. Build in O(n)

Instead of n updates (O(n log n)), build directly by pushing each node's value to its parent:

```cpp
void buildFast(vector<int>& a) {            // a is 1-indexed input
    for (int i = 1; i <= n; i++) {
        tree[i] += a[i];
        int parent = i + (i & -i);
        if (parent <= n) tree[parent] += tree[i];
    }
}
```

---

## 5. Range Update + Point Query

Use a **difference-array** idea on the BIT: to add `val` over [l, r], do `update(l, +val)` and `update(r+1, -val)`. Then `query(i)` gives the *current value* at index i.

```cpp
void rangeUpdate(BIT& bit, int l, int r, long long val) {
    bit.update(l, val);
    bit.update(r + 1, -val);
}
long long pointQuery(BIT& bit, int i) { return bit.query(i); }
```

---

## 6. Range Update + Range Query

Maintain **two BITs** (B1, B2) so that a range update and a range sum both stay O(log n). The prefix sum becomes `query(i) = B1.query(i)*i - B2.query(i)`.

```cpp
struct RangeBIT {
    BIT b1, b2;
    RangeBIT(int n) : b1(n), b2(n) {}
    void update(int l, int r, long long val) {
        b1.update(l, val);
        b1.update(r + 1, -val);
        b2.update(l, val * (l - 1));
        b2.update(r + 1, -val * r);
    }
    long long prefix(int i) { return b1.query(i) * i - b2.query(i); }
    long long rangeSum(int l, int r) { return prefix(r) - prefix(l - 1); }
};
```

---

## 7. 2D Fenwick Tree

For grids — point update + sub-rectangle sum in O(log n · log m). Nest the low-bit loop over rows and columns.

```cpp
struct BIT2D {
    int R, C;
    vector<vector<long long>> tree;
    BIT2D(int r, int c) : R(r), C(c), tree(r + 1, vector<long long>(c + 1, 0)) {}
    void update(int x, int y, long long delta) {
        for (int i = x; i <= R; i += i & -i)
            for (int j = y; j <= C; j += j & -j)
                tree[i][j] += delta;
    }
    long long query(int x, int y) {           // sum of rectangle (1,1)..(x,y)
        long long s = 0;
        for (int i = x; i > 0; i -= i & -i)
            for (int j = y; j > 0; j -= j & -j)
                s += tree[i][j];
        return s;
    }
    long long rect(int x1, int y1, int x2, int y2) {
        return query(x2,y2) - query(x1-1,y2) - query(x2,y1-1) + query(x1-1,y1-1);
    }
};
```

---

## 8. Common Applications

```mermaid
flowchart TD
    BIT["Fenwick Tree"] --> A["Dynamic prefix sums"]
    BIT --> B["Count inversions<br/>(compress + count smaller-after)"]
    BIT --> C["Count smaller numbers after self (LC #315)"]
    BIT --> D["Range sum with updates (LC #307)"]
    BIT --> E["2D sub-matrix sum with updates (LC #308)"]
```

> **Inversion counting** is the classic non-obvious use: iterate right-to-left, query how many already-seen values are smaller, then insert the current value. Requires coordinate compression first.

---

## 9. BIT vs Segment Tree

| Feature | Fenwick | Segment Tree |
|---|---|---|
| Code size | ~10 lines | ~40 lines |
| Memory | n | 4n |
| Sum / point update | ✅ | ✅ |
| Min / max queries | ❌ hard | ✅ |
| Lazy range update | possible (2 BITs) | natural |
| Constant factor | smaller (faster) | larger |

**Default:** BIT for sums, [segment tree](Segment_Trees.md) for min/max/gcd or complex lazy updates.

---

## 10. Complexity Recap

| Operation | Time |
|---|---|
| Build | O(n) |
| Point update | O(log n) |
| Prefix / range query | O(log n) |
| 2D update / query | O(log n · log m) |
| Space | O(n) (or O(n·m) for 2D) |

---

## Related Files
- Patterns: [Prefix Sum / Difference Array](../Patterns/04_Prefix_Sum_Difference_Array.md)
- Concepts: [Segment Trees](Segment_Trees.md), [Prefix Sum idea in Arrays](Arrays_and_Strings.md)
- Problems: [Range Queries](../Problems/Trees/README.md)

# Segment Trees — C++ Internals

> **Goal:** Understand the segment tree — a binary tree over array ranges that answers range queries (sum/min/max/gcd) and point updates in O(log n), plus range updates via lazy propagation.

---

## 1. The Problem It Solves

Given an array, support **both**:
- **Range query**: e.g. "sum of elements in [L, R]"
- **Update**: change an element (point) or a whole range.

| Approach | Query | Update |
|---|---|---|
| Plain array | O(n) | O(1) |
| Prefix sums | O(1) | O(n) (rebuild) |
| **Segment tree** | **O(log n)** | **O(log n)** |

Segment trees win when **both** queries and updates are frequent.

---

## 2. The Structure

Each node represents a **range**; leaves are single elements, internal nodes store the merge (sum/min/...) of their two children's ranges.

```mermaid
flowchart TD
    R["[0,3] sum=10"] --> A["[0,1] sum=3"]
    R --> B["[2,3] sum=7"]
    A --> A0["[0,0]=1"]
    A --> A1["[1,1]=2"]
    B --> B2["[2,2]=3"]
    B --> B3["[3,3]=4"]
    note["Array {1,2,3,4}. Root holds total; each node = sum of its segment."]
```

Stored in a flat array of size **4n** (safe upper bound). For node at index `i`: left child = `2i`, right child = `2i+1` (1-indexed).

---

## 3. Build — O(n)

```cpp
vector<long long> tree;
vector<int> arr;
int n;

void build(int node, int start, int end) {
    if (start == end) {
        tree[node] = arr[start];                 // leaf
        return;
    }
    int mid = (start + end) / 2;
    build(2*node,   start,   mid);
    build(2*node+1, mid + 1, end);
    tree[node] = tree[2*node] + tree[2*node+1];  // merge children
}

void init(vector<int>& a) {
    arr = a; n = a.size();
    tree.assign(4 * n, 0);
    build(1, 0, n - 1);
}
```

---

## 4. Range Query — O(log n)

Three cases at each node: range fully inside query (take it), fully outside (skip), or partial (recurse both children).

```mermaid
flowchart TD
    Q["query(node, L, R)"] --> C1{"node range ∩ [L,R] = ∅?"}
    C1 -->|yes| Z["return identity (0 for sum)"]
    C1 -->|no| C2{"node range ⊆ [L,R]?"}
    C2 -->|yes| T["return tree[node]"]
    C2 -->|partial| Rec["recurse both children, merge"]
```

```cpp
long long query(int node, int start, int end, int L, int R) {
    if (R < start || end < L) return 0;              // no overlap
    if (L <= start && end <= R) return tree[node];   // total overlap
    int mid = (start + end) / 2;                      // partial overlap
    return query(2*node,   start,   mid, L, R)
         + query(2*node+1, mid + 1, end, L, R);
}
// public: query(1, 0, n-1, L, R)
```

---

## 5. Point Update — O(log n)

Update one leaf, then fix every ancestor on the way back up.

```cpp
void update(int node, int start, int end, int idx, int val) {
    if (start == end) {
        tree[node] = val;                             // update leaf
        return;
    }
    int mid = (start + end) / 2;
    if (idx <= mid) update(2*node,   start,   mid, idx, val);
    else            update(2*node+1, mid + 1, end, idx, val);
    tree[node] = tree[2*node] + tree[2*node+1];       // recompute ancestor
}
```

---

## 6. Range Update with Lazy Propagation — O(log n)

Updating a whole range naïvely is O(n). **Lazy propagation** defers updates: mark a node as "pending +x for my whole range" and only push the update to children when a later query/update actually needs to descend.

```mermaid
flowchart TD
    N["node covering [L,R] fully in update range"] --> Mark["apply to tree[node],<br/>store lazy[node] += x,<br/>DON'T touch children yet"]
    Later["later query descends here"] --> Push["push lazy to children,<br/>clear lazy[node]"]
```

```cpp
vector<long long> tree, lazy;

void push(int node, int start, int end) {
    if (lazy[node] != 0) {
        tree[node] += (end - start + 1) * lazy[node];  // apply to this range
        if (start != end) {                            // propagate to children
            lazy[2*node]   += lazy[node];
            lazy[2*node+1] += lazy[node];
        }
        lazy[node] = 0;
    }
}
void updateRange(int node, int start, int end, int L, int R, int val) {
    push(node, start, end);
    if (R < start || end < L) return;                  // no overlap
    if (L <= start && end <= R) {                      // total overlap
        lazy[node] += val;
        push(node, start, end);
        return;
    }
    int mid = (start + end) / 2;                        // partial
    updateRange(2*node,   start,   mid, L, R, val);
    updateRange(2*node+1, mid + 1, end, L, R, val);
    tree[node] = tree[2*node] + tree[2*node+1];
}
long long queryRange(int node, int start, int end, int L, int R) {
    if (R < start || end < L) return 0;
    push(node, start, end);                            // resolve pending first
    if (L <= start && end <= R) return tree[node];
    int mid = (start + end) / 2;
    return queryRange(2*node,   start,   mid, L, R)
         + queryRange(2*node+1, mid + 1, end, L, R);
}
```

> **The lazy idea:** never update children you might never visit. Push the pending value down **only** when you're forced to descend. This keeps range updates at O(log n).

---

## 7. Generalizing the Merge

Swap the `+` operation and identity to get different segment trees:

| Query type | Merge op | Identity |
|---|---|---|
| Range sum | `a + b` | 0 |
| Range min | `min(a,b)` | +∞ |
| Range max | `max(a,b)` | −∞ |
| Range gcd | `gcd(a,b)` | 0 |
| Range XOR | `a ^ b` | 0 |

Any **associative** operation works.

---

## 8. Segment Tree vs Fenwick Tree (BIT)

| | Segment Tree | Fenwick (BIT) |
|---|---|---|
| Range sum/update | ✅ | ✅ |
| Range min/max | ✅ | ❌ (hard) |
| Range update + lazy | ✅ | trickier |
| Code length | Longer | Short |
| Memory | 4n | n |

Use a [Fenwick tree](Fenwick_Tree_BIT.md) for simple prefix sums; reach for a segment tree when you need min/max/gcd or lazy range updates.

---

## 9. Complexity Recap

| Operation | Time |
|---|---|
| Build | O(n) |
| Point update | O(log n) |
| Range query | O(log n) |
| Range update (lazy) | O(log n) |
| Space | O(n) (4n array) |

---

## Related Files
- Patterns: [Prefix Sum / Difference Array](../Patterns/04_Prefix_Sum_Difference_Array.md)
- Concepts: [Fenwick Tree (BIT)](Fenwick_Tree_BIT.md), [Trees & BST](Trees_Binary_Trees_BST.md)
- Problems: [Range Queries](../Problems/Trees/README.md)

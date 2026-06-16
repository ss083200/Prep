# Divide and Conquer — Concept & Theory

> **Goal:** Understand the Divide & Conquer paradigm — how to split problems, solve subproblems recursively, and combine results. Master the Master Theorem for complexity analysis.

---

## 1. The Three Steps

```
╔══════════════════════════════════════════════════════════════╗
║  DIVIDE AND CONQUER:                                         ║
║                                                              ║
║  1. DIVIDE  — Split problem into smaller subproblems        ║
║  2. CONQUER — Solve subproblems recursively                 ║
║  3. COMBINE — Merge subproblem solutions into final answer  ║
║                                                              ║
║  Base case: problem small enough to solve directly          ║
╚══════════════════════════════════════════════════════════════╝
```

```
                    Problem (size n)
                   /               \
          Subproblem (n/2)    Subproblem (n/2)     ← DIVIDE
          /          \        /          \
       (n/4)       (n/4)  (n/4)       (n/4)       ← CONQUER
         ↓           ↓      ↓           ↓
      [base]      [base] [base]      [base]       ← BASE CASES
         ↓           ↓      ↓           ↓
          \         /        \          /
           Combined           Combined              ← COMBINE
                \                /
                 Final Answer
```

---

## 2. Classic Example: Merge Sort

```
Array: [38, 27, 43, 3, 9, 82, 10]

DIVIDE:     [38, 27, 43, 3] | [9, 82, 10]
            [38, 27] [43, 3] | [9, 82] [10]
            [38][27] [43][3] | [9][82] [10]

CONQUER:    Each single element is sorted (base case)

COMBINE:    [27,38] [3,43] | [9,82] [10]
            [3, 27, 38, 43] | [9, 10, 82]
            [3, 9, 10, 27, 38, 43, 82]

Key insight: MERGING two sorted halves takes O(n)
             We do O(log n) levels of merging
             Total: O(n log n)
```

```cpp
void mergeSort(vector<int>& arr, int l, int r) {
    if (l >= r) return;  // base case
    
    int mid = (l + r) / 2;
    mergeSort(arr, l, mid);       // DIVIDE + CONQUER left
    mergeSort(arr, mid + 1, r);   // DIVIDE + CONQUER right
    merge(arr, l, mid, r);        // COMBINE
}

void merge(vector<int>& arr, int l, int mid, int r) {
    vector<int> temp;
    int i = l, j = mid + 1;
    while (i <= mid && j <= r) {
        if (arr[i] <= arr[j]) temp.push_back(arr[i++]);
        else temp.push_back(arr[j++]);
    }
    while (i <= mid) temp.push_back(arr[i++]);
    while (j <= r) temp.push_back(arr[j++]);
    for (int k = l; k <= r; k++) arr[k] = temp[k - l];
}
```

---

## 3. The Master Theorem

For recurrences of the form: **T(n) = a·T(n/b) + O(n^d)**

Where:
- a = number of subproblems
- b = factor by which problem size shrinks
- d = exponent of the combine/divide work

```
┌─────────────────────────────────────────────────────────────┐
│  MASTER THEOREM:                                             │
│                                                              │
│  Compare log_b(a) with d:                                   │
│                                                              │
│  Case 1: log_b(a) > d  →  T(n) = O(n^(log_b(a)))          │
│          "Recursion dominates" (many subproblems)           │
│                                                              │
│  Case 2: log_b(a) = d  →  T(n) = O(n^d · log n)           │
│          "Balanced" (work at each level is same)            │
│                                                              │
│  Case 3: log_b(a) < d  →  T(n) = O(n^d)                   │
│          "Combine dominates" (expensive merge step)         │
└─────────────────────────────────────────────────────────────┘
```

### Examples

```
Merge Sort: T(n) = 2T(n/2) + O(n)
  a=2, b=2, d=1 → log₂(2)=1=d → Case 2 → O(n log n) ✓

Binary Search: T(n) = T(n/2) + O(1)
  a=1, b=2, d=0 → log₂(1)=0=d → Case 2 → O(log n) ✓

Karatsuba (fast multiply): T(n) = 3T(n/2) + O(n)
  a=3, b=2, d=1 → log₂(3)≈1.58>1 → Case 1 → O(n^1.58) ✓

Strassen (matrix multiply): T(n) = 7T(n/2) + O(n²)
  a=7, b=2, d=2 → log₂(7)≈2.81>2 → Case 1 → O(n^2.81) ✓

Naive matrix multiply: T(n) = 8T(n/2) + O(n²)
  a=8, b=2, d=2 → log₂(8)=3>2 → Case 1 → O(n³) 
  (no improvement over naive!)
```

---

## 4. Common D&C Algorithms

### Binary Search
```
Divide: check middle element
Conquer: search left or right half
Combine: nothing (answer is from one subproblem)
T(n) = T(n/2) + O(1) = O(log n)
```

### Quick Sort
```
Divide: partition around pivot
Conquer: sort two halves recursively
Combine: nothing (in-place)
T(n) = 2T(n/2) + O(n) = O(n log n) average
        T(n-1) + O(n) = O(n²) worst (bad pivot)
```

### Counting Inversions (Modified Merge Sort)
```
Count pairs (i,j) where i < j but arr[i] > arr[j]

Insight: during merge step, when taking from right half,
all remaining elements in left half form inversions!

Array: [2, 4, 1, 3, 5]
       [2, 4] [1, 3, 5]    ← sort each half + count
       Merging: take 1 from right → 2 inversions (2>1, 4>1)
                take 2 from left  → 0
                take 3 from right → 1 inversion (4>3)
                take 4 from left  → 0
                take 5 from right → 0
       Total inversions: 2 + 1 = 3 + inversions within halves
```

```cpp
long long mergeCount(vector<int>& arr, int l, int r) {
    if (l >= r) return 0;
    int mid = (l + r) / 2;
    long long count = mergeCount(arr, l, mid) + mergeCount(arr, mid+1, r);
    
    vector<int> temp;
    int i = l, j = mid + 1;
    while (i <= mid && j <= r) {
        if (arr[i] <= arr[j]) {
            temp.push_back(arr[i++]);
        } else {
            count += (mid - i + 1);  // all remaining left elements are inversions
            temp.push_back(arr[j++]);
        }
    }
    while (i <= mid) temp.push_back(arr[i++]);
    while (j <= r) temp.push_back(arr[j++]);
    for (int k = l; k <= r; k++) arr[k] = temp[k-l];
    return count;
}
```

### Closest Pair of Points
```
Given n points, find minimum distance between any two.

Divide: sort by x, split into left/right halves
Conquer: find closest pair in each half → d1, d2
Combine: check pairs crossing the midline within strip of width 2×min(d1,d2)
  Key insight: only O(n) points in the strip, and for each point 
  only need to check ≤ 7 neighbors → combine is O(n log n) or O(n)

T(n) = 2T(n/2) + O(n log n) = O(n log²n)  [or O(n log n) with optimization]
```

### Maximum Subarray (D&C approach)
```
Divide: split array in half
Conquer: max subarray entirely in left, entirely in right
Combine: max subarray CROSSING the midpoint

Crossing max: expand left from mid, expand right from mid+1
  This is O(n) → T(n) = 2T(n/2) + O(n) = O(n log n)
  (Note: Kadane's is O(n), but this teaches D&C thinking)
```

```cpp
int maxCrossing(vector<int>& arr, int l, int mid, int r) {
    int leftMax = INT_MIN, sum = 0;
    for (int i = mid; i >= l; i--) {
        sum += arr[i];
        leftMax = max(leftMax, sum);
    }
    int rightMax = INT_MIN;
    sum = 0;
    for (int i = mid+1; i <= r; i++) {
        sum += arr[i];
        rightMax = max(rightMax, sum);
    }
    return leftMax + rightMax;
}

int maxSubarray(vector<int>& arr, int l, int r) {
    if (l == r) return arr[l];
    int mid = (l + r) / 2;
    int leftMax = maxSubarray(arr, l, mid);
    int rightMax = maxSubarray(arr, mid+1, r);
    int crossMax = maxCrossing(arr, l, mid, r);
    return max({leftMax, rightMax, crossMax});
}
```

---

## 5. D&C vs DP vs Greedy

```
┌──────────────┬──────────────────────┬──────────────────────┐
│              │ Divide & Conquer     │ Dynamic Programming  │
├──────────────┼──────────────────────┼──────────────────────┤
│ Subproblems  │ Independent          │ Overlapping          │
│ Approach     │ Top-down recursion   │ Bottom-up table      │
│ Redundancy   │ No repeated work     │ Saves repeated work  │
│ Example      │ Merge Sort           │ Fibonacci            │
└──────────────┴──────────────────────┴──────────────────────┘

If subproblems OVERLAP → D&C wastes time → use DP (memoization)
If subproblems are INDEPENDENT → D&C is perfect

Greedy: doesn't solve all subproblems, just picks locally best
D&C: solves ALL subproblems, combines their answers
```

---

## 6. Advanced D&C Patterns

### Karatsuba Multiplication
```
Multiply two n-digit numbers in O(n^1.58) instead of O(n²):

x = a×10^(n/2) + b
y = c×10^(n/2) + d

Naive: x×y = ac×10^n + (ad+bc)×10^(n/2) + bd  (4 multiplications)

Karatsuba trick: 
  Compute: p1=ac, p2=bd, p3=(a+b)(c+d)
  Then: ad+bc = p3 - p1 - p2  (only 3 multiplications!)

T(n) = 3T(n/2) + O(n) = O(n^log₂3) ≈ O(n^1.585)
```

### Quick Select (Kth Smallest)
```
Like quicksort but only recurse into ONE half:
  Partition → pivot lands at position p
  If p == k: found it!
  If p > k: recurse left
  If p < k: recurse right

T(n) = T(n/2) + O(n) = O(n) average (!)
Worst case: O(n²) (can fix with median-of-medians → O(n) guaranteed)
```

```cpp
int quickSelect(vector<int>& arr, int l, int r, int k) {
    if (l == r) return arr[l];
    
    int pivotIdx = partition(arr, l, r);
    
    if (k == pivotIdx) return arr[k];
    if (k < pivotIdx) return quickSelect(arr, l, pivotIdx - 1, k);
    return quickSelect(arr, pivotIdx + 1, r, k);
}
```

---

## 7. When to Use D&C

```
Good candidates for D&C:
✓ Problem can be split into INDEPENDENT subproblems
✓ Subproblems are the same TYPE as the original
✓ Results can be COMBINED efficiently
✓ Recursion depth is O(log n) or manageable

Not good for D&C:
✗ Subproblems overlap (use DP instead)
✗ No natural way to split the problem
✗ Combining is as expensive as solving directly
```

---

## 8. Complexity Summary

| Algorithm | Recurrence | Complexity |
|-----------|-----------|------------|
| Binary Search | T(n/2) + O(1) | O(log n) |
| Merge Sort | 2T(n/2) + O(n) | O(n log n) |
| Quick Sort (avg) | 2T(n/2) + O(n) | O(n log n) |
| Quick Select | T(n/2) + O(n) | O(n) |
| Karatsuba | 3T(n/2) + O(n) | O(n^1.58) |
| Strassen | 7T(n/2) + O(n²) | O(n^2.81) |
| Closest Pair | 2T(n/2) + O(n) | O(n log n) |
| Count Inversions | 2T(n/2) + O(n) | O(n log n) |

---

## 9. Key Takeaways

- D&C = divide + conquer recursively + combine — three distinct steps
- Use **Master Theorem** to analyze complexity: T(n) = aT(n/b) + O(n^d)
- Best when subproblems are **independent** (no overlapping work)
- The "combine" step is where the magic happens (merging in merge sort, counting inversions, etc.)
- Can turn O(n²) algorithms into O(n log n) by clever splitting
- If you find yourself re-solving the same subproblem → switch to DP
- Interview classics: merge sort, count inversions, closest pair, quick select

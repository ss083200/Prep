# Recursion & Backtracking — Foundations

> **Goal:** Understand recursion at a deep level — how the call stack works, how to think recursively, common patterns, and how backtracking extends recursion to explore all possibilities efficiently.

---

## 1. What is Recursion?

A function that calls itself to solve a smaller version of the same problem.

```
┌─────────────────────────────────────────────────────────┐
│  Every recursive solution has:                           │
│                                                          │
│  1. BASE CASE — when to stop (prevents infinite loop)   │
│  2. RECURSIVE CASE — break problem into smaller piece   │
│  3. PROGRESS — each call must move toward base case     │
└─────────────────────────────────────────────────────────┘
```

### The Call Stack — How It Actually Works

```
factorial(4) calls:

┌─────────────────────┐
│ factorial(1) → 1    │ ← base case hit, returns
├─────────────────────┤
│ factorial(2) → 2×1  │ ← gets result from above
├─────────────────────┤
│ factorial(3) → 3×2  │ ← gets result from above
├─────────────────────┤
│ factorial(4) → 4×6  │ ← gets result from above
└─────────────────────┘
  Stack grows DOWN (each call adds a frame)
  Returns propagate UP (from base case back to original call)
```

```cpp
int factorial(int n) {
    if (n <= 1) return 1;           // base case
    return n * factorial(n - 1);    // recursive case
}
```

---

## 2. Thinking Recursively — The Leap of Faith

```
KEY INSIGHT: Don't trace the full recursion!
Instead, ASSUME the recursive call works correctly,
and just handle the current level.

Example: Reverse a linked list
  "If I assume reverse(head->next) correctly reverses the rest,
   I just need to attach head at the end."

  1 → 2 → 3 → 4 → NULL
  
  Trust: reverse(2→3→4) gives 4→3→2→NULL
  My job: make 2→next = 1, and 1→next = NULL
  Result: 4→3→2→1→NULL ✓
```

---

## 3. Common Recursion Patterns

### Pattern 1: Linear Recursion (reduce by 1)
```cpp
int sum(vector<int>& arr, int n) {
    if (n == 0) return 0;
    return arr[n-1] + sum(arr, n-1);
}
```

### Pattern 2: Divide & Conquer (reduce by half)
```cpp
int binarySearch(vector<int>& arr, int lo, int hi, int target) {
    if (lo > hi) return -1;
    int mid = (lo + hi) / 2;
    if (arr[mid] == target) return mid;
    if (arr[mid] < target) return binarySearch(arr, mid+1, hi, target);
    return binarySearch(arr, lo, mid-1, target);
}
```

### Pattern 3: Tree Recursion (multiple branches)
```cpp
int fib(int n) {
    if (n <= 1) return n;
    return fib(n-1) + fib(n-2);  // two recursive calls → tree
}
// O(2^n) without memoization! → this is why DP exists
```

### Pattern 4: Accumulator Pattern (tail recursion)
```cpp
int factorial_tail(int n, int acc = 1) {
    if (n <= 1) return acc;
    return factorial_tail(n-1, n * acc);  // nothing to do after call
}
```

---

## 4. Recursion on Trees

Trees are the most natural recursive data structure:

```
         1
        / \
       2   3
      / \
     4   5

Height: "my height = 1 + max(left height, right height)"
Count:  "my count = 1 + left count + right count"
Sum:    "my sum = my value + left sum + right sum"
```

```cpp
int height(TreeNode* root) {
    if (!root) return 0;                              // base case
    return 1 + max(height(root->left), height(root->right));  // trust children
}

bool isSymmetric(TreeNode* left, TreeNode* right) {
    if (!left && !right) return true;               // base: both null
    if (!left || !right) return false;              // base: one null
    return left->val == right->val                  // current level
        && isSymmetric(left->left, right->right)    // trust
        && isSymmetric(left->right, right->left);   // trust
}
```

---

## 5. Backtracking — Recursion + Choices + Undo

```
╔══════════════════════════════════════════════════════════════╗
║  BACKTRACKING TEMPLATE:                                      ║
║                                                              ║
║  void backtrack(state, choices) {                           ║
║      if (goal reached) {                                    ║
║          record solution;                                   ║
║          return;                                             ║
║      }                                                       ║
║      for (each choice in choices) {                         ║
║          if (choice is valid) {                             ║
║              MAKE the choice (modify state)                 ║
║              backtrack(new state, remaining choices)        ║
║              UNDO the choice (restore state) ← KEY!        ║
║          }                                                   ║
║      }                                                       ║
║  }                                                           ║
╚══════════════════════════════════════════════════════════════╝
```

### Visualization: Generating All Subsets of {1, 2, 3}

```
                          []
                    /            \
               [1]                []
             /     \           /     \
          [1,2]   [1]      [2]      []
          / \     / \      / \      / \
      [1,2,3][1,2][1,3][1] [2,3][2] [3] []

Decision tree: for each element, choose INCLUDE or EXCLUDE
Each leaf is a valid subset → 2³ = 8 subsets total
```

```cpp
void subsets(vector<int>& nums, int idx, vector<int>& current, 
             vector<vector<int>>& result) {
    if (idx == nums.size()) {
        result.push_back(current);  // reached a leaf
        return;
    }
    // Choice 1: include nums[idx]
    current.push_back(nums[idx]);
    subsets(nums, idx + 1, current, result);
    current.pop_back();  // UNDO (backtrack)
    
    // Choice 2: exclude nums[idx]
    subsets(nums, idx + 1, current, result);
}
```

---

## 6. Backtracking: Permutations

```
Generate all permutations of [1, 2, 3]:

                    []
              /      |      \
           [1]      [2]     [3]
          /   \    /   \   /   \
       [1,2] [1,3][2,1][2,3][3,1][3,2]
         |     |    |    |    |    |
      [1,2,3] ... [2,1,3] ...

At each level: choose from REMAINING elements
Use visited[] or swap to track what's available
```

```cpp
void permute(vector<int>& nums, int start, vector<vector<int>>& result) {
    if (start == nums.size()) {
        result.push_back(nums);
        return;
    }
    for (int i = start; i < nums.size(); i++) {
        swap(nums[start], nums[i]);          // MAKE choice
        permute(nums, start + 1, result);
        swap(nums[start], nums[i]);          // UNDO choice
    }
}
```

---

## 7. Backtracking with Pruning — N-Queens

```
Place N queens on N×N board so none attack each other.

Board for N=4 (one solution):
  . Q . .     Q at (0,1)
  . . . Q     Q at (1,3)  
  Q . . .     Q at (2,0)
  . . Q .     Q at (3,2)

Pruning: before placing queen in column c at row r:
  - Check column: no queen in column c above
  - Check diagonal ↗: no queen at (r-k, c+k)  
  - Check diagonal ↖: no queen at (r-k, c-k)
  If invalid → SKIP (don't recurse) → massive time savings!
```

```cpp
class NQueens {
    int n;
    vector<bool> cols, diag1, diag2;
    vector<vector<string>> results;
    vector<string> board;
    
public:
    vector<vector<string>> solve(int n) {
        this->n = n;
        cols.assign(n, false);
        diag1.assign(2*n, false);  // row - col + n
        diag2.assign(2*n, false);  // row + col
        board.assign(n, string(n, '.'));
        backtrack(0);
        return results;
    }
    
    void backtrack(int row) {
        if (row == n) {
            results.push_back(board);
            return;
        }
        for (int col = 0; col < n; col++) {
            if (cols[col] || diag1[row-col+n] || diag2[row+col])
                continue;  // PRUNE — invalid position
            
            // Make choice
            board[row][col] = 'Q';
            cols[col] = diag1[row-col+n] = diag2[row+col] = true;
            
            backtrack(row + 1);
            
            // Undo choice
            board[row][col] = '.';
            cols[col] = diag1[row-col+n] = diag2[row+col] = false;
        }
    }
};
```

---

## 8. Recursion vs Iteration

```
┌─────────────────┬──────────────────┬─────────────────────┐
│                 │ Recursion        │ Iteration           │
├─────────────────┼──────────────────┼─────────────────────┤
│ Clarity         │ Natural for trees│ Natural for linear  │
│ Space           │ O(depth) stack   │ O(1) usually        │
│ Stack overflow  │ Possible         │ Not a concern       │
│ Convert to iter │ Use explicit     │ —                   │
│                 │ stack            │                     │
│ Performance     │ Function call    │ Slightly faster     │
│                 │ overhead         │                     │
└─────────────────┴──────────────────┴─────────────────────┘

Rule of thumb: 
  - Trees/graphs → recursion (natural structure)
  - Simple loops → iteration
  - If depth > 10⁴ → convert to iterative (stack overflow risk)
```

---

## 9. Common Mistakes

1. **Missing base case** → infinite recursion → stack overflow
2. **Not making progress** → calling with same parameters → infinite loop
3. **Forgetting to undo** in backtracking → corrupted state
4. **Redundant work** → same subproblem solved multiple times → add memoization (→ DP)
5. **Modifying shared state** without undoing → use pass-by-value or explicit undo

---

## 10. Complexity of Recursive Solutions

| Problem | Branches | Depth | Time | Space (stack) |
|---------|----------|-------|------|---------------|
| Factorial | 1 | n | O(n) | O(n) |
| Binary search | 1 | log n | O(log n) | O(log n) |
| Fibonacci (naive) | 2 | n | O(2ⁿ) | O(n) |
| Subsets | 2 | n | O(2ⁿ) | O(n) |
| Permutations | n, n-1, ... | n | O(n!) | O(n) |
| N-Queens | ≤n (pruned) | n | O(n!) worst | O(n) |

**Formula:** Time = O(branches^depth) for tree recursion without pruning.

---

## 11. Key Takeaways

- Recursion = break problem into smaller self-similar subproblems
- Always have a base case + make progress toward it
- **Leap of faith:** assume recursive call works, handle current level
- **Backtracking** = recursion + make choice + recurse + undo choice
- **Pruning** = skip invalid choices early → dramatically faster
- If overlapping subproblems exist → add memoization → becomes DP
- For interviews: master subsets, permutations, and N-Queens as templates

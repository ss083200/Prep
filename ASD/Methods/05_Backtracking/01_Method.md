# Backtracking — The Method

> **When to use:** Generate all combinations/permutations/subsets, or find one valid configuration satisfying constraints. "All possible", "generate", "return all", "can you partition" = backtracking.

---

## The Core Template

```
╔════════════════════════════════════════════════════════════════════════╗
║  BACKTRACKING = DFS + UNDO                                            ║
║                                                                        ║
║  1. CHOOSE: Pick a candidate from remaining options                  ║
║  2. EXPLORE: Recurse with the choice made                            ║
║  3. UNCHOOSE: Undo the choice (backtrack)                            ║
║                                                                        ║
║  Tree visualization:                                                  ║
║                    []                                                  ║
║           /        |        \                                         ║
║         [1]      [2]      [3]         ← choose                      ║
║        / \       |                                                    ║
║     [1,2] [1,3] [2,3]                ← explore deeper               ║
║       |                                                               ║
║    [1,2,3]                            ← base case or prune           ║
╚════════════════════════════════════════════════════════════════════════╝
```

```cpp
void backtrack(vector<result>& results, currentState, choices) {
    // BASE CASE: found a valid solution
    if (isComplete(currentState)) {
        results.push_back(currentState);
        return;
    }
    
    for (auto& choice : choices) {
        // PRUNE: skip invalid choices early
        if (!isValid(choice, currentState)) continue;
        
        // CHOOSE
        makeChoice(currentState, choice);
        
        // EXPLORE
        backtrack(results, currentState, remainingChoices);
        
        // UNCHOOSE (backtrack)
        undoChoice(currentState, choice);
    }
}
```

---

## The Three Types

### Type 1: Subsets — Pick or Don't Pick

Decision at each element: include it or skip it.

```mermaid
flowchart TD
    A["{}"] --> B["{1}"]
    A --> C["{}"]
    B --> D["{1,2}"]
    B --> E["{1}"]
    C --> F["{2}"]
    C --> G["{}"]
    D --> H["{1,2,3}"]
    D --> I["{1,2}"]
    E --> J["{1,3}"]
    E --> K["{1}"]
```

### Type 2: Permutations — Place Each Element in Each Position

All orderings of elements.

### Type 3: Combinations — Choose k from n

Like subsets but fixed size.

---

## Decision Framework

```mermaid
flowchart TD
    A["'Generate ALL ...'"] --> B{"What to generate?"}
    B -->|"All subsets"| C["Subset pattern<br/>include/exclude each"]
    B -->|"All permutations"| D["Permutation pattern<br/>swap or used[] array"]
    B -->|"Combinations of size k"| E["Combination pattern<br/>start index + size limit"]
    B -->|"Valid configurations"| F["Constraint satisfaction<br/>N-Queens, Sudoku"]
    B -->|"Partitions"| G["Partition pattern<br/>Each element in exactly one group"]
```

---

## Example 1: Subsets (LC 78) — The Foundation

```cpp
vector<vector<int>> subsets(vector<int>& nums) {
    vector<vector<int>> result;
    vector<int> current;
    
    function<void(int)> backtrack = [&](int start) {
        result.push_back(current);  // every state is a valid subset
        
        for (int i = start; i < nums.size(); i++) {
            current.push_back(nums[i]);   // CHOOSE
            backtrack(i + 1);              // EXPLORE (i+1 avoids reuse)
            current.pop_back();            // UNCHOOSE
        }
    };
    
    backtrack(0);
    return result;
}
```

**Time:** O(n × 2^n) — 2^n subsets, each takes O(n) to copy.

---

## Example 2: Subsets II (LC 90) — Handling Duplicates

**Problem:** Generate subsets without duplicate subsets, given array may have duplicates.

**Key trick:** Sort first, then skip consecutive duplicates at the same level.

```cpp
vector<vector<int>> subsetsWithDup(vector<int>& nums) {
    sort(nums.begin(), nums.end());  // CRITICAL: sort to group duplicates
    vector<vector<int>> result;
    vector<int> current;
    
    function<void(int)> backtrack = [&](int start) {
        result.push_back(current);
        
        for (int i = start; i < nums.size(); i++) {
            // SKIP DUPLICATES at same decision level
            if (i > start && nums[i] == nums[i - 1]) continue;
            
            current.push_back(nums[i]);
            backtrack(i + 1);
            current.pop_back();
        }
    };
    
    backtrack(0);
    return result;
}
```

```
╔════════════════════════════════════════════════════════════════════════╗
║  WHY "i > start" and not "i > 0"?                                    ║
║                                                                        ║
║  nums = [1, 2, 2]                                                     ║
║                                                                        ║
║  At start=0: We process 1, then 2(idx1), then 2(idx2)               ║
║    → idx2 skipped because i=2 > start=0 AND nums[2]==nums[1]        ║
║    → This prevents {2} from appearing twice at top level              ║
║                                                                        ║
║  At start=1 (inside [1,_]): We process 2(idx1), then 2(idx2)        ║
║    → idx2 skipped because i=2 > start=1 AND nums[2]==nums[1]        ║
║    → This prevents [1,2,_] from branching to same 2 twice           ║
║                                                                        ║
║  But at start=2: i=2 is NOT > start=2, so we CAN use nums[2]        ║
║    → [1,2,2] is still generated correctly ✓                         ║
╚════════════════════════════════════════════════════════════════════════╝
```

---

## Example 3: Permutations (LC 46)

```cpp
vector<vector<int>> permute(vector<int>& nums) {
    vector<vector<int>> result;
    
    function<void(int)> backtrack = [&](int start) {
        if (start == nums.size()) {
            result.push_back(nums);
            return;
        }
        
        for (int i = start; i < nums.size(); i++) {
            swap(nums[start], nums[i]);   // CHOOSE: place nums[i] at position start
            backtrack(start + 1);          // EXPLORE
            swap(nums[start], nums[i]);   // UNCHOOSE
        }
    };
    
    backtrack(0);
    return result;
}
```

---

## Example 4: Combination Sum (LC 39) — Unlimited Reuse

**Problem:** Find combinations summing to target; each number can be used unlimited times.

```cpp
vector<vector<int>> combinationSum(vector<int>& candidates, int target) {
    vector<vector<int>> result;
    vector<int> current;
    
    function<void(int, int)> backtrack = [&](int start, int remaining) {
        if (remaining == 0) {
            result.push_back(current);
            return;
        }
        
        for (int i = start; i < candidates.size(); i++) {
            if (candidates[i] > remaining) continue;  // PRUNE
            
            current.push_back(candidates[i]);
            backtrack(i, remaining - candidates[i]);  // i, NOT i+1 (reuse allowed)
            current.pop_back();
        }
    };
    
    sort(candidates.begin(), candidates.end());  // sort for pruning
    backtrack(0, target);
    return result;
}
```

**Variation (LC 40 — each number once):** Change `backtrack(i, ...)` to `backtrack(i+1, ...)` + skip duplicates.

---

## Example 5: N-Queens (LC 51) — Constraint Satisfaction

```cpp
vector<vector<string>> solveNQueens(int n) {
    vector<vector<string>> results;
    vector<string> board(n, string(n, '.'));
    
    // Track attacked columns and diagonals
    vector<bool> cols(n, false);
    vector<bool> diag1(2 * n, false);  // row - col + n
    vector<bool> diag2(2 * n, false);  // row + col
    
    function<void(int)> backtrack = [&](int row) {
        if (row == n) {
            results.push_back(board);
            return;
        }
        
        for (int col = 0; col < n; col++) {
            // PRUNE: skip attacked positions
            if (cols[col] || diag1[row - col + n] || diag2[row + col]) continue;
            
            // CHOOSE
            board[row][col] = 'Q';
            cols[col] = diag1[row - col + n] = diag2[row + col] = true;
            
            // EXPLORE
            backtrack(row + 1);
            
            // UNCHOOSE
            board[row][col] = '.';
            cols[col] = diag1[row - col + n] = diag2[row + col] = false;
        }
    };
    
    backtrack(0);
    return results;
}
```

---

## Example 6: Word Search (LC 79) — Grid Backtracking

```cpp
bool exist(vector<vector<char>>& board, string word) {
    int m = board.size(), n = board[0].size();
    
    function<bool(int, int, int)> backtrack = [&](int r, int c, int idx) -> bool {
        if (idx == word.size()) return true;  // found entire word
        
        if (r < 0 || r >= m || c < 0 || c >= n) return false;
        if (board[r][c] != word[idx]) return false;
        
        // CHOOSE: mark visited
        char temp = board[r][c];
        board[r][c] = '#';
        
        // EXPLORE: 4 directions
        bool found = backtrack(r + 1, c, idx + 1) ||
                     backtrack(r - 1, c, idx + 1) ||
                     backtrack(r, c + 1, idx + 1) ||
                     backtrack(r, c - 1, idx + 1);
        
        // UNCHOOSE: restore
        board[r][c] = temp;
        
        return found;
    };
    
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++)
            if (backtrack(i, j, 0)) return true;
    
    return false;
}
```

---

## Pruning Strategies (The Key to Performance)

| Strategy | When | Example |
|----------|------|---------|
| Sort + skip duplicates | Duplicates in input | Subsets II, Combination Sum II |
| Remaining < needed | Sum problems | `if (candidates[i] > remaining) break;` |
| Column/diagonal check | Placement problems | N-Queens |
| Visited array/marking | Grid traversal | Word Search |
| Early termination | Find ANY valid solution | Return true immediately |
| Constraint propagation | Complex constraints | Sudoku (eliminate possibilities) |

---

## Backtracking vs DP

| Backtracking | DP |
|:---:|:---:|
| Generate ALL solutions | Count solutions or find optimal |
| Exponential, can't avoid | Polynomial via overlapping subproblems |
| "Return all combinations" | "How many ways" / "minimum cost" |
| Tree of choices | DAG of states |

---

## Problem List for Backtracking

| Problem | Type | Key Trick | Link |
|---------|------|-----------|------|
| Subsets | Subset | Start index | [Problem](../Problems/Backtracking/Subsets.md) |
| Subsets II | Subset + dedup | Sort + skip i > start | [Problem](../Problems/Backtracking/Subsets_II.md) |
| Permutations | Permutation | Swap positions | [Problem](../Problems/Backtracking/Permutations.md) |
| Combination Sum | Combination | i (not i+1) for reuse | [Problem](../Problems/Backtracking/Combination_Sum.md) |
| Combination Sum II | Combo + dedup | Sort + skip + i+1 | [Problem](../Problems/Backtracking/Combination_Sum_II.md) |
| N-Queens | Constraint | Column + diagonal tracking | [Problem](../Problems/Backtracking/N_Queens.md) |
| Word Search | Grid | 4-dir + mark visited | [Problem](../Problems/Backtracking/Word_Search.md) |
| Palindrome Partition | Partition | isPalindrome check | [Problem](../Problems/Backtracking/Palindrome_Partition.md) |
| Letter Combinations | Product | Phone pad mapping | [Problem](../Problems/Backtracking/Letter_Combinations.md) |
| Generate Parentheses | Constraint | open < n, close < open | [Problem](../Problems/Backtracking/Generate_Parentheses.md) |

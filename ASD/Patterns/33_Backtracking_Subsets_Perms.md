# 33 — Backtracking: Subsets, Permutations & Combinations

> **Recognize me when:** you must **enumerate all** valid configurations — every subset, permutation, combination, or partition — and the answer set is exponential. Backtracking builds a candidate incrementally and **undoes (backtracks)** the last choice to explore alternatives. The skeleton is always *choose → recurse → un-choose*.

---

## The Idea

Think of a **decision tree**: at each step you choose to include/exclude or pick which element comes next. DFS the tree; on the way back, **revert** the choice so the next branch starts clean.

```mermaid
flowchart TD
    root["[]"] --> a["[1]"]
    root --> b["[2]"]
    a --> ab["[1,2]"]
    a --> ac["[1,3]"]
    b --> bc["[2,3]"]
    note["Each node is a partial candidate.<br/>Going down = make a choice; returning up = undo it."]
```

> **The universal skeleton:** `path.push_back(choice); dfs(...); path.pop_back();`. The `pop_back` is the "un-choose" — forgetting it is the #1 backtracking bug.

---

## Template A — Subsets (LC #78)

Each element is independently **in or out**, so there are 2ⁿ subsets.

```cpp
void dfs(int start, vector<int>& nums, vector<int>& path, vector<vector<int>>& res) {
    res.push_back(path);                       // every node is a valid subset
    for (int i = start; i < (int)nums.size(); i++) {
        path.push_back(nums[i]);               // choose
        dfs(i + 1, nums, path, res);           // explore (i+1 → no reuse)
        path.pop_back();                       // un-choose (backtrack)
    }
}
vector<vector<int>> subsets(vector<int>& nums) {
    vector<vector<int>> res; vector<int> path;
    dfs(0, nums, path, res);
    return res;
}
```

> **`start` index = no duplicates by order:** passing `i + 1` ensures each subset is generated once in increasing index order, avoiding `[1,2]` and `[2,1]` both appearing.

---

## Template B — Permutations (LC #46)

Order matters; every position can be any **unused** element, so there are n! permutations.

```cpp
void dfs(vector<int>& nums, vector<bool>& used, vector<int>& path, vector<vector<int>>& res) {
    if (path.size() == nums.size()) { res.push_back(path); return; }
    for (int i = 0; i < (int)nums.size(); i++) {
        if (used[i]) continue;                 // skip already-placed
        used[i] = true; path.push_back(nums[i]);   // choose
        dfs(nums, used, path, res);                // explore
        path.pop_back(); used[i] = false;          // un-choose
    }
}
```

```mermaid
flowchart LR
    note["Subsets/combinations use a 'start' index (forward only).<br/>Permutations use a 'used[]' flag (any unused element, full restart each level)."]
```

---

## Template C — Combinations (LC #77) & Combination Sum (LC #39)

Pick `k` of `n` (combinations), or pick numbers summing to a target (combination sum, **reuse allowed** → recurse with `i` not `i+1`).

```cpp
void dfs(int start, int target, vector<int>& cand, vector<int>& path, vector<vector<int>>& res) {
    if (target == 0) { res.push_back(path); return; }
    for (int i = start; i < (int)cand.size(); i++) {
        if (cand[i] > target) continue;        // prune (sort cand for best effect)
        path.push_back(cand[i]);
        dfs(i, target - cand[i], cand, path, res);   // i (not i+1) → reuse allowed
        path.pop_back();
    }
}
```

---

## Handling Duplicates

Sort first, then **skip equal siblings** at the same recursion depth: `if (i > start && nums[i] == nums[i-1]) continue;` (used in Subsets II / Combination Sum II / Permutations II).

```mermaid
flowchart LR
    note["Sort + 'skip if same as previous sibling' prevents duplicate branches<br/>while still allowing the value to appear deeper in the tree."]
```

---

## Recognition Signals

- "Find / return **all** subsets / permutations / combinations / partitions."
- "All ways to reach a target sum" with given numbers.
- Answer size is exponential and you must enumerate, not just count.
- "Generate parentheses," "letter combinations of a phone number," "palindrome partitioning."

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Subsets (LC #78) | Medium | In/out, `start` index |
| Permutations (LC #46) | Medium | `used[]` flag |
| Combinations (LC #77) | Medium | Pick k of n |
| Combination Sum (LC #39) | Medium | Reuse allowed |
| Subsets II / Combination Sum II (LC #90 / #40) | Medium | Skip duplicates |
| Palindrome Partitioning (LC #131) | Medium | Partition + check |
| Generate Parentheses (LC #22) | Medium | Constrained build |

---

## Related Files
- Patterns: [Backtracking on Grid/Board](34_Backtracking_Grid_Board.md), [DFS](15_Tree_DFS.md)
- Concepts: [Dynamic Programming Concepts](../Concepts/Dynamic_Programming_Concepts.md) (when to memoize vs enumerate)
- Problems: [Backtracking](../Problems/Backtracking/README.md)

# Satisfiability of Equality Equations — LC #990

**Pattern:** Union Find  
**Difficulty:** Medium  
**Companies:** Google  
**Link:** [LeetCode #990](https://leetcode.com/problems/satisfiability-of-equality-equations/)

---

## Problem Statement

Given string equations like `"a==b"` or `"a!=b"`, return true if all equations can be satisfied simultaneously.

### Examples

```
Input: ["a==b","b!=a"]  → Output: false
Input: ["a==b","b==c","a==c"]  → Output: true
```

---

## 🔑 Hook
> "Process == first (union equal vars). Then check != (if both in same set → contradiction → false)."

---

## Approach 1 — Union Find — O(N) ⭐

```cpp
bool equationsPossible(vector<string>& equations) {
    vector<int> parent(26);
    iota(parent.begin(), parent.end(), 0);
    
    function<int(int)> find = [&](int x) {
        return parent[x] == x ? x : parent[x] = find(parent[x]);
    };
    
    // Pass 1: Process equalities
    for (auto& eq : equations) {
        if (eq[1] == '=') {
            parent[find(eq[0] - 'a')] = find(eq[3] - 'a');
        }
    }
    
    // Pass 2: Check inequalities
    for (auto& eq : equations) {
        if (eq[1] == '!') {
            if (find(eq[0] - 'a') == find(eq[3] - 'a'))
                return false;  // Contradiction!
        }
    }
    
    return true;
}
```

| Time | Space |
|------|-------|
| O(N × α(26)) = O(N) | O(1) (26 chars) |

---

## Why DSU is perfect here

- Equality is transitive: a==b, b==c → a==c. DSU handles transitivity naturally.
- Two passes separate the problem cleanly.

## Related Patterns
- [Union Find / DSU](../../Patterns/21_Union_Find_DSU.md)

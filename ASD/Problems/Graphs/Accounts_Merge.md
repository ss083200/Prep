# Accounts Merge — LC #721

**Pattern:** DSU / DFS  
**Difficulty:** Medium  
**Companies:** Meta, Amazon, Google  
**Link:** [LeetCode #721](https://leetcode.com/problems/accounts-merge/)

---

## Problem Statement

Given a list of accounts where `accounts[i] = [name, email1, email2, ...]`, merge accounts that share at least one common email. Two accounts belong to the same person if they share an email. Return merged accounts with emails sorted.

### Examples

```
Input: accounts = [
  ["John", "johnsmith@mail.com", "john_newyork@mail.com"],
  ["John", "johnsmith@mail.com", "john00@mail.com"],
  ["Mary", "mary@mail.com"],
  ["John", "johnnybravo@mail.com"]
]
Output: [
  ["John", "john00@mail.com", "john_newyork@mail.com", "johnsmith@mail.com"],
  ["Mary", "mary@mail.com"],
  ["John", "johnnybravo@mail.com"]
]
```

### Constraints
- `1 <= accounts.length <= 1000`
- `2 <= accounts[i].length <= 10`
- `1 <= accounts[i][j].length <= 30`

---

## Intuition

> **🔑 Hook: "Union-Find on emails — union all emails within same account. Same connected component = same person."**

Think of emails as nodes. Within each account, all emails are connected (same person). If email X appears in accounts A and B, those accounts merge.

```
╔═══════════════════════════════════════════════════════════════════╗
║  DSU APPROACH                                                     ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  Account 0: [johnsmith, john_newyork]  → union them              ║
║  Account 1: [johnsmith, john00]        → union them              ║
║                                                                   ║
║  "johnsmith" appears in both → accounts 0 and 1 merge!          ║
║                                                                   ║
║  Components:                                                      ║
║    {johnsmith, john_newyork, john00} → one "John"                ║
║    {mary}                            → "Mary"                    ║
║    {johnnybravo}                     → another "John"            ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Optimal — Union Find (DSU)

```cpp
class DSU {
    unordered_map<string, string> parent;
public:
    string find(string x) {
        if (parent.find(x) == parent.end()) parent[x] = x;
        if (parent[x] != x) parent[x] = find(parent[x]);
        return parent[x];
    }
    void unite(string x, string y) {
        parent[find(x)] = find(y);
    }
};

vector<vector<string>> accountsMerge(vector<vector<string>>& accounts) {
    DSU dsu;
    unordered_map<string, string> emailToName;  // email → owner name
    
    // Step 1: Union all emails within same account
    for (auto& acc : accounts) {
        string name = acc[0];
        for (int i = 1; i < acc.size(); i++) {
            emailToName[acc[i]] = name;
            dsu.unite(acc[1], acc[i]);  // Union with first email in account
        }
    }
    
    // Step 2: Group emails by their root representative
    unordered_map<string, set<string>> groups;
    for (auto& [email, name] : emailToName) {
        groups[dsu.find(email)].insert(email);
    }
    
    // Step 3: Build result
    vector<vector<string>> result;
    for (auto& [root, emails] : groups) {
        vector<string> merged = {emailToName[root]};
        merged.insert(merged.end(), emails.begin(), emails.end());
        result.push_back(merged);
    }
    
    return result;
}
```

---

## Complexity

| Approach | Time | Space |
|----------|------|-------|
| DSU | O(N × α(N)) ≈ O(N) | O(N) |
| DFS | O(N log N) | O(N) |

Where N = total number of emails.

---

## Similar Problems
- [Redundant Connection (LC #684)](https://leetcode.com/problems/redundant-connection/)
- [Number of Provinces (LC #547)](https://leetcode.com/problems/number-of-provinces/)

## Related Patterns
- [Union Find / DSU](../../Patterns/21_Union_Find_DSU.md)

# Accounts Merge — LC #721

**Pattern:** Union Find  
**Difficulty:** Medium  
**Companies:** Meta, Google, Amazon  
**Link:** [LeetCode #721](https://leetcode.com/problems/accounts-merge/)

---

## Problem Statement

Given list of accounts where each account has a name and list of emails, merge accounts belonging to the same person (share common email).

---

## 🔑 Hook
> "Emails are nodes, accounts connect their emails. Union all emails in same account together. Group by root parent → merged accounts. Map email→name for output."

---

## Approach 1 — DFS on Email Graph — O(N × K × log(NK))

Build graph of emails (edges between emails in same account), DFS to find components.

```cpp
vector<vector<string>> accountsMerge(vector<vector<string>>& accounts) {
    unordered_map<string, vector<string>> graph;  // email → adjacent emails
    unordered_map<string, string> emailToName;
    
    for (auto& acc : accounts) {
        string name = acc[0];
        for (int i = 1; i < acc.size(); i++) {
            emailToName[acc[i]] = name;
            if (i > 1) {
                graph[acc[1]].push_back(acc[i]);
                graph[acc[i]].push_back(acc[1]);
            }
        }
    }
    
    unordered_set<string> visited;
    vector<vector<string>> result;
    
    for (auto& [email, name] : emailToName) {
        if (visited.count(email)) continue;
        vector<string> component;
        // DFS
        stack<string> st;
        st.push(email);
        while (!st.empty()) {
            string curr = st.top(); st.pop();
            if (visited.count(curr)) continue;
            visited.insert(curr);
            component.push_back(curr);
            for (auto& nei : graph[curr])
                if (!visited.count(nei)) st.push(nei);
        }
        sort(component.begin(), component.end());
        component.insert(component.begin(), emailToName[email]);
        result.push_back(component);
    }
    return result;
}
```

---

## Approach 2 — Union Find — O(NK × α(NK)) ⭐

```cpp
class DSU {
    unordered_map<string, string> parent;
public:
    string find(string x) {
        if (parent.find(x) == parent.end()) parent[x] = x;
        return parent[x] == x ? x : parent[x] = find(parent[x]);
    }
    void unite(string x, string y) {
        parent[find(x)] = find(y);
    }
};

vector<vector<string>> accountsMerge(vector<vector<string>>& accounts) {
    DSU dsu;
    unordered_map<string, string> emailToName;
    
    // Union all emails in the same account
    for (auto& acc : accounts) {
        string name = acc[0];
        for (int i = 1; i < acc.size(); i++) {
            emailToName[acc[i]] = name;
            dsu.unite(acc[1], acc[i]);  // Union with first email
        }
    }
    
    // Group emails by root
    unordered_map<string, set<string>> groups;
    for (auto& [email, name] : emailToName) {
        groups[dsu.find(email)].insert(email);
    }
    
    // Build result
    vector<vector<string>> result;
    for (auto& [root, emails] : groups) {
        vector<string> merged = {emailToName[root]};
        merged.insert(merged.end(), emails.begin(), emails.end());
        result.push_back(merged);
    }
    return result;
}
```

| Time | Space |
|------|-------|
| O(NK × α(NK) + NK log(NK)) | O(NK) |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| DFS graph | O(NK log NK) | O(NK) | Build email graph |
| Union Find | O(NK log NK) | O(NK) | Cleaner for merging |

## Related Patterns
- [Union Find / DSU](../../Patterns/21_Union_Find_DSU.md)

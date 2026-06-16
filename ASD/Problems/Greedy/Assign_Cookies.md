# Assign Cookies — LC #455

**Pattern:** Sort + Greedy  
**Difficulty:** Easy  
**Companies:** Amazon  
**Link:** [LeetCode #455](https://leetcode.com/problems/assign-cookies/)

---

## Problem Statement

Children have greed factors `g[i]`, cookies have sizes `s[j]`. Cookie `j` satisfies child `i` only if `s[j] >= g[i]`. Maximize content children.

---

## Optimal — Sort + Two Pointers — O(N log N)

```cpp
int findContentChildren(vector<int>& g, vector<int>& s) {
    sort(g.begin(), g.end());
    sort(s.begin(), s.end());
    int child = 0, cookie = 0;
    while (child < g.size() && cookie < s.size()) {
        if (s[cookie] >= g[child]) child++;  // Satisfy this child
        cookie++;  // Use or skip this cookie
    }
    return child;
}
```

| Time | Space |
|------|-------|
| O(N log N) | O(1) |

## Related Patterns
- [Greedy General](../../Patterns/36_Greedy_General.md)

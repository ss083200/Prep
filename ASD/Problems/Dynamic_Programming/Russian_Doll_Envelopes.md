# Russian Doll Envelopes — LC #354

**Pattern:** LIS (2D)  
**Difficulty:** Hard  
**Companies:** Google, Amazon  
**Link:** [LeetCode #354](https://leetcode.com/problems/russian-doll-envelopes/)

---

## Problem Statement

Given 2D array of envelopes `[width, height]`, find the maximum number of envelopes you can nest (Russian doll style). An envelope fits if both width and height are strictly smaller.

### Examples

```
Input: envelopes = [[5,4],[6,4],[6,7],[2,3]]   Output: 3  ([2,3]→[5,4]→[6,7])
```

---

## Intuition

> **🔑 Hook: "Reduce 2D nesting to 1D LIS. Sort by width ASC so you only need to worry about height. For same width, sort height DESC — this prevents two same-width envelopes from both appearing in the LIS."**

```
╔══════════════════════════════════════════════════════════════════╗
║  STEP 1: Why sort by width ASC?                                 ║
║                                                                  ║
║  Nesting requires BOTH dimensions strictly increasing.          ║
║  If we sort by width, envelope i's width < envelope j's width   ║
║  whenever i comes before j in the sorted order.                 ║
║  So width constraint is "baked in" by the sort.                 ║
║  → We only need to ensure HEIGHTS are strictly increasing!      ║
║                                                                  ║
║  STEP 2: Why height DESC for equal widths?                      ║
║                                                                  ║
║  Two envelopes with same width CANNOT nest (need strict <).     ║
║  If we sorted heights ASC for same width, the heights would     ║
║  look like [..., 4, 7, ...] for width=6, and LIS might pick     ║
║  BOTH (4 < 7 is increasing) → WRONG! Same-width can't nest.    ║
║                                                                  ║
║  With DESC: heights look like [..., 7, 4, ...] for width=6.     ║
║  LIS will NEVER pick both (4 < 7 fails in both directions).    ║
║  At most one same-width envelope enters the LIS. ✓              ║
║                                                                  ║
║  CONCRETE EXAMPLE:                                               ║
║  Original: [5,4],[6,4],[6,7],[2,3]                              ║
║                                                                  ║
║  ❌ Wrong sort (heights ASC same width):                        ║
║     [2,3],[5,4],[6,4],[6,7]  →  heights: 3,4,4,7               ║
║     LIS could pick [3,4,4,7]? No, 4<4 fails. But LIS [3,4,7]  ║
║     picks both [6,4] and [6,7] → INVALID nesting!              ║
║                                                                  ║
║  ✅ Correct sort (heights DESC same width):                     ║
║     [2,3],[5,4],[6,7],[6,4]  →  heights: 3,4,7,4               ║
║     LIS = [3,4,7] → picks [2,3],[5,4],[6,7] = 3 envelopes ✓   ║
║     Cannot pick [6,7] AND [6,4] since 7→4 is decreasing.      ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — Brute Force (Sort + N² LIS) — O(N²)

```cpp
int maxEnvelopes(vector<vector<int>>& envelopes) {
    sort(envelopes.begin(), envelopes.end(), [](auto& a, auto& b) {
        return a[0] == b[0] ? a[1] > b[1] : a[0] < b[0];
    });
    
    int n = envelopes.size(), res = 1;
    vector<int> dp(n, 1);
    
    for (int i = 1; i < n; i++) {
        for (int j = 0; j < i; j++) {
            if (envelopes[j][1] < envelopes[i][1])
                dp[i] = max(dp[i], dp[j] + 1);
        }
        res = max(res, dp[i]);
    }
    return res;
}
```

| Time | Space |
|------|-------|
| O(N²) | O(N) |

---

## Approach 2 — Sort + LIS Binary Search — O(N log N) ⭐ OPTIMAL

**Key insight:** Sort by width ASC, height DESC for same width. Then LIS on heights only.

```cpp
int maxEnvelopes(vector<vector<int>>& envelopes) {
    // Sort: width ASC, height DESC for same width
    sort(envelopes.begin(), envelopes.end(), [](auto& a, auto& b) {
        return a[0] == b[0] ? a[1] > b[1] : a[0] < b[0];
    });
    
    // LIS on heights using patience sorting (O(N log N))
    vector<int> tails;
    
    for (auto& e : envelopes) {
        int h = e[1];
        auto it = lower_bound(tails.begin(), tails.end(), h);
        if (it == tails.end()) tails.push_back(h);
        else *it = h;
    }
    
    return tails.size();
}
```

| Time | Space |
|------|-------|
| O(N log N) | O(N) |

**Why DESC for same width?** Prevents picking two envelopes with same width in the LIS (since heights go decreasing, LIS won't pick both).

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Sort + N² DP | O(N²) | O(N) | TLE for large N |
| Sort + binary search LIS | O(N log N) | O(N) | Optimal ⭐ |

---

## Similar Problems
- [Longest Increasing Subsequence (LC #300)](https://leetcode.com/problems/longest-increasing-subsequence/)
- [Longest String Chain (LC #1048)](https://leetcode.com/problems/longest-string-chain/)

## Related Patterns
- [LIS Pattern](../../Patterns/48_LIS.md)

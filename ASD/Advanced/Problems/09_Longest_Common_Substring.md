# Problem 9: Longest Common Substring (Suffix Array + LCP)

## Problem Statement
Given two strings S and T, find the length of their **longest common substring**.

**Constraints:** |S|, |T| ≤ 10⁵

---

## Why Suffix Array?
The classic O(N log N) approach: concatenate the strings with a separator, build suffix array + LCP array, and scan for adjacent suffixes from different strings with maximum LCP.

---

## Approach

```
╔══════════════════════════════════════════════════════════════════╗
║  ALGORITHM:                                                      ║
║                                                                  ║
║  1. Create combined string: T = S + '#' + T + '$'              ║
║     (separators ensure no suffix crosses the boundary)         ║
║                                                                  ║
║  2. Build suffix array of T → sorted order of all suffixes     ║
║                                                                  ║
║  3. Build LCP array (Kasai's algorithm)                        ║
║     LCP[i] = length of longest common prefix between           ║
║     suffix at SA[i] and SA[i-1]                                ║
║                                                                  ║
║  4. Scan: find max LCP[i] where SA[i] and SA[i-1] belong      ║
║     to DIFFERENT original strings                               ║
║     (one starts in S region, other in T region)                ║
║                                                                  ║
║  Answer = that maximum LCP value                                ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Visualization

```
S = "abcab", T = "cab"
Combined = "abcab#cab$"  (positions 0-9)
            01234 5 678 9

Suffixes (sorted):
  SA[0] = 9: "$"
  SA[1] = 5: "#cab$"
  SA[2] = 0: "abcab#cab$"     ← from S
  SA[3] = 3: "ab#cab$"        ← from S
  SA[4] = 7: "ab$"            ← from T (pos 7 > 5, so in T region)
  SA[5] = 1: "bcab#cab$"      ← from S
  SA[6] = 6: "cab$"           ← from T
  SA[7] = 2: "cab#cab$"       ← from S
  SA[8] = 8: "b$"             ← from T
  SA[9] = 4: "b#cab$"         ← from S

LCP array:
  LCP[0] = 0
  LCP[1] = 0
  LCP[2] = 0
  LCP[3] = 2  (ab... vs ab...)   S vs S
  LCP[4] = 2  (ab... vs ab...)   S vs T ← candidate! 
  LCP[5] = 0
  LCP[6] = 3  (cab... vs cab...) T vs S ← candidate! BEST!
  LCP[7] = 0  
  LCP[8] = 1  (b... vs b...)     T vs S ← candidate
  LCP[9] = 0

Max LCP where adjacent suffixes are from different strings:
  LCP[4]=2 (S,T), LCP[6]=3 (T,S), LCP[8]=1 (T,S)
  Maximum = 3 → "cab"

Answer: 3 (the substring "cab" appears in both)
```

---

## Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

// Build suffix array in O(N log N)
vector<int> buildSA(const string& s) {
    int n = s.size();
    vector<int> sa(n), rank_(n), tmp(n);
    
    iota(sa.begin(), sa.end(), 0);
    for (int i = 0; i < n; i++) rank_[i] = s[i];
    
    for (int gap = 1; gap < n; gap <<= 1) {
        auto cmp = [&](int posA, int posB) {
            if (rank_[posA] != rank_[posB]) return rank_[posA] < rank_[posB];
            int rankA2 = posA + gap < n ? rank_[posA + gap] : -1;
            int rankB2 = posB + gap < n ? rank_[posB + gap] : -1;
            return rankA2 < rankB2;
        };
        sort(sa.begin(), sa.end(), cmp);
        
        tmp[sa[0]] = 0;
        for (int i = 1; i < n; i++)
            tmp[sa[i]] = tmp[sa[i-1]] + (cmp(sa[i-1], sa[i]) ? 1 : 0);
        rank_ = tmp;
        
        if (rank_[sa[n-1]] == n - 1) break;
    }
    return sa;
}

// Kasai's algorithm: build LCP array in O(N)
vector<int> buildLCP(const string& s, const vector<int>& sa) {
    int n = s.size();
    vector<int> rank_(n), lcp(n, 0);
    
    for (int i = 0; i < n; i++) rank_[sa[i]] = i;
    
    int h = 0;
    for (int i = 0; i < n; i++) {
        if (rank_[i] > 0) {
            int j = sa[rank_[i] - 1];
            while (i + h < n && j + h < n && s[i + h] == s[j + h]) h++;
            lcp[rank_[i]] = h;
            if (h > 0) h--;
        }
    }
    return lcp;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    string S, T;
    cin >> S >> T;
    
    int lenS = S.size();
    string combined = S + "#" + T + "$";
    int n = combined.size();
    
    vector<int> sa = buildSA(combined);
    vector<int> lcp = buildLCP(combined, sa);
    
    int answer = 0;
    
    for (int i = 1; i < n; i++) {
        // Check if SA[i] and SA[i-1] are from different strings
        bool prev_in_S = (sa[i-1] < lenS);
        bool curr_in_S = (sa[i] < lenS);
        bool prev_in_T = (sa[i-1] > lenS);  // after the '#'
        bool curr_in_T = (sa[i] > lenS);
        
        if ((prev_in_S && curr_in_T) || (prev_in_T && curr_in_S)) {
            answer = max(answer, lcp[i]);
        }
    }
    
    cout << answer << "\n";
    return 0;
}
```

---

## Complexity
| Step | Time | Space |
|------|------|-------|
| Suffix Array | O(N log N) | O(N) |
| LCP (Kasai) | O(N) | O(N) |
| Scan for answer | O(N) | O(1) |
| **Total** | **O(N log N)** | **O(N)** |

Where N = |S| + |T| + 2.

---

## Key Takeaways
- Concatenate strings with unique separators to avoid false matches across boundaries
- After sorting suffixes, adjacent ones in SA order are "most similar" → LCP captures similarity
- Check that the two adjacent suffixes come from different original strings
- This generalizes to K strings: find LCS of K strings using suffix array + sliding window on LCP

## Related
- [Suffix Array & LCP Concept](../Concepts/Suffix_Array_LCP.md)
- [Problem 10: Count Distinct Substrings](10_Count_Distinct_Substrings.md)

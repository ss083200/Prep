# Suffix Array & LCP Array

> **When to use:** Efficient string processing — find all occurrences of a pattern, count distinct substrings, longest repeated substring, longest common substring of two strings. Suffix Array is the "sorted array of all suffixes" and LCP tracks shared prefixes between adjacent sorted suffixes.

---

## 1. What Is a Suffix Array?

The **suffix array** SA[] is the array of starting indices of all suffixes of a string, **sorted lexicographically**.

```
String: "banana"  (indices 0-5)

All suffixes:
  0: banana
  1: anana
  2: nana
  3: ana
  4: na
  5: a

Sorted lexicographically:
  5: a          ← smallest
  3: ana
  1: anana
  0: banana
  4: na
  2: nana       ← largest

Suffix Array SA = [5, 3, 1, 0, 4, 2]
```

```
╔══════════════════════════════════════════════════════════════════╗
║  WHY IS THIS USEFUL?                                            ║
║                                                                  ║
║  All occurrences of any pattern P appear as a CONTIGUOUS RANGE ║
║  in the suffix array (because sorted suffixes that start with  ║
║  P are adjacent). Binary search finds this range in O(|P|logN).║
║                                                                  ║
║  Pattern "an" in "banana":                                      ║
║  SA = [a, ana, anana, banana, na, nana]                         ║
║             ^^^  ^^^^^                                          ║
║  Suffixes starting with "an": indices 3, 1 → "an" appears at  ║
║  positions 3 and 1 in the original string.                     ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 2. Building Suffix Array — O(N log N) with Radix Sort

### The Idea: Sort by Doubling

Instead of comparing full suffixes (expensive), compare by increasingly longer prefixes:
- Round 0: Sort by first 1 character
- Round 1: Sort by first 2 characters
- Round 2: Sort by first 4 characters
- ...
- Round k: Sort by first 2^k characters

After ⌈log N⌉ rounds, sorting by 2^k ≥ N characters = sorting full suffixes.

```
String: "banana$" ($ = sentinel, smallest character)

Round 0 (sort by 1 char):
  Ranks: b=1, a=0, n=2, a=0, n=2, a=0, $=-1
  
Round 1 (sort by 2 chars → use pairs (rank[i], rank[i+1])):
  Pairs: (1,0) (0,2) (2,0) (0,2) (2,0) (0,-1) (-1,_)
  After sorting → new ranks
  
Round 2 (sort by 4 chars → use pairs (rank[i], rank[i+2])):
  ...

After log(7) = 3 rounds → suffix array complete!
```

### Key trick: Each round uses the PREVIOUS round's ranks to form comparison keys (pairs). Radix sort on pairs = O(N) per round. Total: O(N log N).

---

## 3. Implementation — O(N log N)

```cpp
#include <bits/stdc++.h>
using namespace std;

// Build suffix array in O(N log N)
vector<int> buildSuffixArray(string& s) {
    int n = s.size();
    vector<int> sa(n), rank_(n), tmp(n);
    
    // Initial ranking by single character
    iota(sa.begin(), sa.end(), 0);
    for (int i = 0; i < n; i++) rank_[i] = s[i];
    
    for (int gap = 1; gap < n; gap <<= 1) {
        // Comparator: sort by (rank[i], rank[i+gap])
        auto cmp = [&](int a, int b) {
            if (rank_[a] != rank_[b]) return rank_[a] < rank_[b];
            int ra = (a + gap < n) ? rank_[a + gap] : -1;
            int rb = (b + gap < n) ? rank_[b + gap] : -1;
            return ra < rb;
        };
        
        sort(sa.begin(), sa.end(), cmp);
        
        // Compute new ranks
        tmp[sa[0]] = 0;
        for (int i = 1; i < n; i++)
            tmp[sa[i]] = tmp[sa[i-1]] + (cmp(sa[i-1], sa[i]) ? 1 : 0);
        rank_ = tmp;
        
        // Early termination: all ranks distinct
        if (rank_[sa[n-1]] == n - 1) break;
    }
    
    return sa;
}
```

**Note:** Using `sort()` makes this O(N log²N). For true O(N log N), replace with radix sort on the pairs. The above is simpler and fast enough for most competitive programming.

---

## 4. What Is the LCP Array?

**LCP[i]** = length of the Longest Common Prefix between suffix `SA[i]` and suffix `SA[i-1]` (adjacent suffixes in sorted order).

```
String: "banana"
Sorted suffixes with SA = [5, 3, 1, 0, 4, 2]:

  SA[0] = 5: a
  SA[1] = 3: ana       LCP[1] = 1 (share "a" with previous)
  SA[2] = 1: anana     LCP[2] = 3 (share "ana" with previous)
  SA[3] = 0: banana    LCP[3] = 0 (share nothing with previous)
  SA[4] = 4: na        LCP[4] = 0 (share nothing with previous)
  SA[5] = 2: nana      LCP[5] = 2 (share "na" with previous)

LCP = [0, 1, 3, 0, 0, 2]  (LCP[0] = 0 by convention)
```

---

## 5. Building LCP Array — Kasai's Algorithm O(N)

```
╔══════════════════════════════════════════════════════════════════╗
║  KASAI'S INSIGHT:                                               ║
║                                                                  ║
║  If suffix at position i has LCP = h with its SA-neighbor,     ║
║  then suffix at position i+1 has LCP ≥ h-1 with ITS neighbor. ║
║                                                                  ║
║  Why? Removing the first character of both suffixes that share  ║
║  h characters gives two suffixes that still share h-1 chars.   ║
║                                                                  ║
║  So we can compute LCPs in order of original position (not     ║
║  SA order) and never decrease h by more than 1 per step.       ║
║  Total work: O(N).                                              ║
╚══════════════════════════════════════════════════════════════════╝
```

```cpp
// Kasai's algorithm: compute LCP array in O(N)
vector<int> buildLCP(string& s, vector<int>& sa) {
    int n = s.size();
    vector<int> rank_(n), lcp(n, 0);
    
    // rank_[i] = position of suffix i in SA
    for (int i = 0; i < n; i++) rank_[sa[i]] = i;
    
    int h = 0;  // current LCP length
    for (int i = 0; i < n; i++) {
        if (rank_[i] > 0) {
            int j = sa[rank_[i] - 1];  // previous suffix in SA order
            // Compare characters starting from position h
            while (i + h < n && j + h < n && s[i + h] == s[j + h])
                h++;
            lcp[rank_[i]] = h;
            if (h > 0) h--;  // Key: LCP decreases by at most 1
        }
    }
    
    return lcp;
}
```

---

## 6. Application: Pattern Searching — O(|P| log N)

All occurrences of pattern P form a contiguous range in SA. Binary search for bounds:

```cpp
// Find range [lo, hi] in SA where suffixes start with pattern P
pair<int,int> findPattern(string& s, vector<int>& sa, string& P) {
    int n = s.size(), m = P.size();
    
    // Lower bound: first suffix ≥ P
    int lo = 0, hi = n - 1, left = n;
    while (lo <= hi) {
        int mid = (lo + hi) / 2;
        if (s.compare(sa[mid], m, P) >= 0) {
            left = mid;
            hi = mid - 1;
        } else lo = mid + 1;
    }
    
    // Upper bound: last suffix starting with P
    lo = 0; hi = n - 1;
    int right = -1;
    while (lo <= hi) {
        int mid = (lo + hi) / 2;
        if (s.compare(sa[mid], min(m, n - sa[mid]), P) <= 0) {
            right = mid;
            lo = mid + 1;
        } else hi = mid - 1;
    }
    
    return {left, right};  // occurrences at SA[left..right]
}
```

---

## 7. Application: Number of Distinct Substrings

```
╔══════════════════════════════════════════════════════════════════╗
║  Total substrings = N*(N+1)/2                                   ║
║  Duplicate substrings = sum of LCP values                       ║
║                                                                  ║
║  Distinct substrings = N*(N+1)/2 - Σ LCP[i]                   ║
║                                                                  ║
║  WHY? Each suffix of length L contributes L new substrings     ║
║  (its prefixes). But LCP[i] of them are shared with the        ║
║  previous suffix in SA. So unique contribution = L - LCP[i].   ║
╚══════════════════════════════════════════════════════════════════╝

Example: "banana" (N=6)
  Total substrings = 6*7/2 = 21
  LCP = [0, 1, 3, 0, 0, 2], sum = 6
  Distinct substrings = 21 - 6 = 15

Verification: {a, an, ana, anan, anana, b, ba, ban, bana, banan, 
               banana, n, na, nan, nana} = 15 ✓
```

```cpp
long long countDistinctSubstrings(string& s) {
    int n = s.size();
    vector<int> sa = buildSuffixArray(s);
    vector<int> lcp = buildLCP(s, sa);
    
    long long total = (long long)n * (n + 1) / 2;
    for (int i = 0; i < n; i++) total -= lcp[i];
    return total;
}
```

---

## 8. Application: Longest Repeated Substring

The longest substring that appears at least twice = max value in LCP array!

```
"banana": LCP = [0, 1, 3, 0, 0, 2]
Max LCP = 3 (between "ana|na" and "ana") → longest repeated substring = "ana"
```

For longest substring appearing at least K times: sliding window of size K on LCP, take minimum in each window, answer = max of all these minimums.

---

## 9. Application: Longest Common Substring of Two Strings

Concatenate: `s = A + "$" + B + "#"` where $ and # are sentinels not in A or B.

Build suffix array and LCP. The answer = maximum LCP[i] where SA[i] and SA[i-1] come from **different** strings.

```
A = "abcde", B = "cdefg"
s = "abcde$cdefg#"

Find max LCP where one suffix starts in A (pos < 5) and 
the other starts in B (pos > 5).

Max such LCP = 3 ("cde" — common to both)
```

---

## 10. Walkthrough: Complete Example

```
String s = "abcab" (N=5)

All suffixes:
  0: abcab
  1: bcab
  2: cab
  3: ab
  4: b

Sorted:
  3: ab      ← SA[0]=3
  0: abcab   ← SA[1]=0
  4: b       ← SA[2]=4
  1: bcab    ← SA[3]=1
  2: cab     ← SA[4]=2

SA = [3, 0, 4, 1, 2]

LCP (Kasai's):
  Process in order of original position (i=0,1,2,3,4):
  
  i=0 (suffix "abcab", rank=1):
    Compare with SA[0]=3: "ab" vs "abcab"
    h=0: s[0]='a'==s[3]='a' → h=1
    h=1: s[1]='b'==s[4]='b' → h=2
    h=2: s[2]='c', but 3+2=5 ≥ n → stop
    LCP[1] = 2
    h becomes 2-1=1
    
  i=1 (suffix "bcab", rank=3):
    Compare with SA[2]=4: "b" vs "bcab"
    Start with h=1: s[1+1]='c', s[4+1] → 4+1=5 ≥ n → stop
    LCP[3] = 1
    h becomes 1-1=0
    
  i=2 (suffix "cab", rank=4):
    Compare with SA[3]=1: "bcab" vs "cab"
    h=0: s[2]='c'==s[1]='b'? NO → stop
    LCP[4] = 0
    h stays 0
    
  i=3 (suffix "ab", rank=0):
    rank=0, skip (no previous in SA)
    
  i=4 (suffix "b", rank=2):
    Compare with SA[1]=0: "abcab" vs "b"
    h=0: s[4]='b'==s[0]='a'? NO → stop
    LCP[2] = 0

LCP = [0, 2, 0, 1, 0]

Verification:
  SA[0]=3: "ab"
  SA[1]=0: "abcab"   LCP[1]=2 ("ab" shared) ✓
  SA[2]=4: "b"       LCP[2]=0 ✓
  SA[3]=1: "bcab"    LCP[3]=1 ("b" shared) ✓
  SA[4]=2: "cab"     LCP[4]=0 ✓
```

---

## 11. Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Build SA (with sort) | O(N log²N) | O(N) |
| Build SA (with radix sort) | O(N log N) | O(N) |
| Build LCP (Kasai) | O(N) | O(N) |
| Pattern search | O(\|P\| log N) | — |
| Count distinct substrings | O(N) after build | — |

---

## 12. Common Mistakes

1. **Forgetting the sentinel character** — When comparing suffixes at the end of string, need s[i+gap] = -1 (or append '$').

2. **Off-by-one in Kasai's** — The rank[i] > 0 check is essential (rank 0 has no previous suffix).

3. **Using wrong string comparison** — `s.compare(sa[mid], m, P)` compares substring of length m, NOT the full suffix.

4. **Not handling equal suffixes in SA construction** — When two suffixes have equal comparison key, their relative order doesn't matter but ranks must reflect ties.

---

## 13. Suffix Array vs Alternatives

```
╔══════════════════════════════════════════════════════════════════╗
║  Suffix Array vs Suffix Tree:                                    ║
║  - SA: O(N) space, simpler, cache-friendly                     ║
║  - Suffix Tree: O(N) but large constant, complex               ║
║  - SA + LCP = same power as Suffix Tree                        ║
║                                                                  ║
║  Suffix Array vs KMP/Z-function:                                 ║
║  - Single pattern search: KMP is simpler O(N+M)                ║
║  - Multiple pattern searches on same text: SA wins             ║
║  - Substring counting/distinct: SA wins                         ║
║                                                                  ║
║  Suffix Array vs Suffix Automaton:                               ║
║  - SA: better for sorted-suffix problems, LCP queries           ║
║  - Suffix Automaton: better for online substring matching       ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Related Problems
- [SPOJ SUBST1](https://www.spoj.com/problems/SUBST1/) — Count distinct substrings
- [CF 271D — Good Substrings](https://codeforces.com/contest/271/problem/D) — SA + LCP filtering
- [SPOJ LCS](https://www.spoj.com/problems/LCS/) — Longest common substring
- [POJ 3693 — Maximum Repetition Factor](http://poj.org/problem?id=3693) — SA + LCP application

## Related Files
- [Suffix Automaton](Suffix_Automaton.md) — Alternative string structure
- [Aho-Corasick](Aho_Corasick.md) — Multi-pattern matching

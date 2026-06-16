# Problem 10: Count Distinct Substrings (Suffix Automaton)

## Problem Statement
Given a string S, count the total number of **distinct substrings** of S (including the empty string, or not — problem-dependent).

**Constraints:** |S| ≤ 10⁵

---

## Why Suffix Automaton?
A suffix automaton (SAM) is the smallest DFA that accepts all suffixes of S. Each path from the initial state spells a distinct substring. The count is simply the number of distinct paths!

---

## Approach

```
╔══════════════════════════════════════════════════════════════════╗
║  SUFFIX AUTOMATON APPROACH:                                     ║
║                                                                  ║
║  Build SAM for string S. Each state represents a set of        ║
║  substrings (an "endpos class").                                ║
║                                                                  ║
║  For each state u (except initial):                             ║
║    The number of distinct substrings it represents =            ║
║    len[u] - len[link[u]]                                        ║
║                                                                  ║
║  Where:                                                          ║
║    len[u] = length of the LONGEST substring in state u         ║
║    link[u] = suffix link (parent in the suffix link tree)      ║
║    len[link[u]] = length of longest substring in parent state  ║
║                                                                  ║
║  TOTAL DISTINCT SUBSTRINGS = Σ (len[u] - len[link[u]])        ║
║                              for all states u ≠ initial        ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Visualization

```
String S = "abab"

SAM construction (states with len and suffix links):
  State 0: initial, len=0
  State 1: after 'a', len=1, link→0     (substrings: "a")
  State 2: after 'ab', len=2, link→0    (substrings: "ab", "b")
  State 3: after 'aba', len=3, link→1   (substrings: "aba", "ba")
  State 4: after 'abab', len=4, link→2  (substrings: "abab", "bab")
  (Clone state might be created for 'ab')

Actually let's trace carefully:
  After "a":   states: 0→1, len[1]=1, link[1]=0
  After "ab":  states: 0→1→2, len[2]=2, link[2]=0
  After "aba": states: 0→1→2→3, len[3]=3, link[3]=1
               (1 is cloned or reused for "a" pattern)
  After "abab": len[4]=4, link[4]=2 (since "ab" repeats)
               Clone state 5 from 2: len[5]=2, link[5]=0
               Update: link[2]=5, link[4]=5

Final states: 0, 1, 2, 3, 4, 5
  State 1: len=1, link→0 → contributes 1-0 = 1 substring
  State 2: len=2, link→5 → contributes 2-2 = 0? No...
  
Let me use the formula directly:
  Distinct substrings of "abab":
  a, b, ab, ba, aba, bab, abab = 7

  Using SAM: Σ(len[u] - len[link[u]]) for all u≠0
  = (1-0) + (2-0) + (3-1) + (4-2) = 1+2+2+2 = 7 ✓
  (States: "a"→1, "b"/"ab"→2?, "ba"/"aba"→3, "bab"/"abab"→4)
```

---

## Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

struct SuffixAutomaton {
    struct State {
        int len, link;
        map<char, int> next;
    };
    
    vector<State> st;
    int last;
    
    void init() {
        st.push_back({0, -1, {}});
        last = 0;
    }
    
    void extend(char c) {
        int cur = st.size();
        st.push_back({st[last].len + 1, -1, {}});
        
        int p = last;
        while (p != -1 && !st[p].next.count(c)) {
            st[p].next[c] = cur;
            p = st[p].link;
        }
        
        if (p == -1) {
            st[cur].link = 0;
        } else {
            int q = st[p].next[c];
            if (st[p].len + 1 == st[q].len) {
                st[cur].link = q;
            } else {
                int clone = st.size();
                st.push_back({st[p].len + 1, st[q].link, st[q].next});
                while (p != -1 && st[p].next[c] == q) {
                    st[p].next[c] = clone;
                    p = st[p].link;
                }
                st[q].link = clone;
                st[cur].link = clone;
            }
        }
        
        last = cur;
    }
    
    long long countDistinct() {
        long long count = 0;
        for (int i = 1; i < (int)st.size(); i++) {
            count += st[i].len - st[st[i].link].len;
        }
        return count;
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    string s;
    cin >> s;
    
    SuffixAutomaton sam;
    sam.init();
    
    for (char c : s) {
        sam.extend(c);
    }
    
    // Count distinct substrings (excluding empty string)
    cout << sam.countDistinct() << "\n";
    
    return 0;
}
```

---

## Alternative: Count via number of paths in DAG

```cpp
// Each distinct path from state 0 = one distinct substring
// paths(u) = 1 + Σ paths(v) for each transition u→v
long long countPaths(int u, vector<long long>& dp, vector<SuffixAutomaton::State>& st) {
    if (dp[u] != -1) return dp[u];
    dp[u] = 1;  // the empty continuation (this state itself represents substrings)
    for (auto& [c, v] : st[u].next) {
        dp[u] += countPaths(v, dp, st);
    }
    return dp[u];
}

// Total distinct substrings = countPaths(0) - 1 (subtract empty string)
```

---

## Complexity
| Operation | Time | Space |
|-----------|------|-------|
| Build SAM | O(N) amortized | O(N) states |
| Count substrings | O(N) scan | O(1) |
| **Total** | **O(N)** | **O(N)** |

The SAM has at most 2N-1 states and 3N-4 transitions.

---

## Comparison: Suffix Array vs Suffix Automaton

```
╔═══════════════════════════════════════════════════════════╗
║  Suffix Array approach:                                   ║
║    Distinct substrings = N(N+1)/2 - Σ LCP[i]            ║
║    Time: O(N log N), Space: O(N)                         ║
║                                                           ║
║  Suffix Automaton approach:                               ║
║    Distinct substrings = Σ (len[u] - len[link[u]])       ║
║    Time: O(N), Space: O(N)                               ║
║                                                           ║
║  SAM is faster and supports ONLINE construction!         ║
║  (can add characters one by one and answer at any point) ║
╚═══════════════════════════════════════════════════════════╝
```

---

## Key Takeaways
- SAM state u represents all substrings of length in range (len[link[u]], len[u]]
- Count of distinct substrings from state u = len[u] - len[link[u]]
- Total = sum over all non-initial states
- SAM also supports: longest common substring of 2 strings, k-th smallest substring, etc.

## Related
- [Suffix Automaton Concept](../Concepts/Suffix_Automaton.md)
- [Suffix Array & LCP Concept](../Concepts/Suffix_Array_LCP.md)
- [Problem 9: Longest Common Substring](09_Longest_Common_Substring.md)

# Suffix Automaton (SAM)

> **When to use:** The most powerful string data structure — answers almost any substring-related question in O(N) space. Count distinct substrings, find longest common substring, check if pattern is a substring, count occurrences, and more — all in linear or near-linear time.

---

## 1. What Is a Suffix Automaton?

A Suffix Automaton is the **smallest directed acyclic graph (DAG)** that accepts all suffixes of a string. Equivalently, it recognizes ALL substrings of the string.

```
╔══════════════════════════════════════════════════════════════════╗
║  KEY FACTS:                                                      ║
║  - Has at most 2N-1 states (nodes) and 3N-4 transitions (edges)║
║  - Built ONLINE: add one character at a time in O(1) amortized ║
║  - Each state represents a set of substrings (equivalence class)║
║  - Every path from initial state = a substring of original text ║
║  - Accepting states = states reachable from initial that        ║
║    correspond to suffixes                                        ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 2. The Core Concept: Endpos Equivalence Classes

Two substrings are in the same **equivalence class** if they always appear at the same set of ending positions.

```
String: "abcbc"

endpos("bc") = {2, 4}     (ends at positions 2 and 4)
endpos("c")  = {2, 4}     (ends at positions 2 and 4)
→ "bc" and "c" are in the SAME equivalence class!

endpos("b")  = {1, 3}     (ends at positions 1 and 3)  
endpos("ab") = {1}        (ends only at position 1)
→ "b" and "ab" are in DIFFERENT classes

Each STATE in the suffix automaton = one equivalence class.
The class contains ALL substrings with the same endpos set.
```

### Within one class, substrings form a chain of suffixes:
```
State with endpos={2,4}: contains substrings "c", "bc"
  "bc" is the longest, "c" is the shortest
  Everything between them (in this case nothing else) is also in this class
  
In general: if longest has length L and shortest has length l,
  ALL substrings of lengths l, l+1, ..., L are in this class.
```

---

## 3. Suffix Link — The Parent Relationship

Each state has a **suffix link** pointing to the state representing the longest proper suffix that belongs to a DIFFERENT equivalence class.

```
╔══════════════════════════════════════════════════════════════════╗
║  Suffix link structure forms a TREE (called the "parent tree") ║
║                                                                  ║
║  If state v has longest string of length len[v]:                ║
║  Then suffix_link[v] = state u where len[u] + 1 = length of   ║
║  shortest string in state v.                                    ║
║                                                                  ║
║  In other words: strings in state v are the strings in state u ║
║  with some character(s) prepended.                              ║
╚══════════════════════════════════════════════════════════════════╝
```

Visual for "abcbc":
```
State 0 (initial): len=0, link=-1
  Represents: empty string ""
  
State 1: len=1, link→0
  Longest: "a", endpos={0}
  
State 2: len=2, link→0  
  Longest: "ab", endpos={1}
  Shortest: "b"  (link points to state 0 where len=0, so shortest=0+1=1)
  Contains: "b", "ab"
  Wait — "b" has endpos={1,3}, different! Let me recalculate...
```

Actually let me show a simpler example:

```
String: "aab"

States:
  s0: "" (initial), len=0
  s1: "a", len=1, endpos={0,1}
  s2: "aa", len=2, endpos={1}  — "aa" only at position 1
  s3: "aab"/"ab"/"b", len=3, endpos={2}
      Actually endpos("b")={2}, endpos("ab")={2}, endpos("aab")={2}
      All same endpos! → same state, longest="aab", len=3

Suffix links:
  s3 → s0 (shortest in s3 is "b" with length 1; link to state with len=0)
  s2 → s1 (shortest in s2 is "aa"... wait, len[s2]=2, link to s1 with len=1)
           (so shortest in s2 = len[link]+1 = 2, meaning only "aa" is there)
  s1 → s0
```

---

## 4. Building the Suffix Automaton — Online Algorithm

We add characters one at a time. When adding character `c` after building SAM for `s[0..i-1]`:

```
Algorithm (adding character c):
1. Create new state "cur" with len[cur] = len[last] + 1
2. Walk up suffix links from "last":
   - For each state p on the path:
     - If p has no transition for c: add transition p→cur for c
     - If p already has transition for c to state q:
       - If len[q] == len[p] + 1: set link[cur] = q, DONE
       - Else: CLONE q into q' (copy transitions and link),
               set len[q'] = len[p] + 1, 
               redirect p's (and ancestors') transitions from q to q',
               set link[q] = link[cur] = q', DONE
3. If reached root without finding transition: link[cur] = root
4. Set last = cur
```

---

## 5. Complete Implementation

```cpp
struct SuffixAutomaton {
    struct State {
        int len, link;
        map<char, int> next;  // Use array[26] for lowercase only
        // For counting: 
        long long cnt;   // number of times this state's endpos set appears
        bool isClone;
    };
    
    vector<State> st;
    int last;
    
    void init() {
        st.push_back({0, -1, {}, 0, false});  // initial state
        last = 0;
    }
    
    void extend(char c) {
        // Check if transition already exists (for building on string with repeats)
        if (st[last].next.count(c)) {
            int q = st[last].next[c];
            if (st[q].len == st[last].len + 1) {
                last = q;
                st[last].cnt++;
                return;
            }
            // Clone
            int clone = st.size();
            st.push_back({st[last].len + 1, st[q].link, st[q].next, 0, true});
            while (last != -1 && st[last].next.count(c) && st[last].next[c] == q) {
                st[last].next[c] = clone;
                last = st[last].link;
            }
            st[q].link = clone;
            last = clone;
            st[last].cnt++;
            return;
        }
        
        int cur = st.size();
        st.push_back({st[last].len + 1, -1, {}, 1, false});
        
        int p = last;
        while (p != -1 && !st[p].next.count(c)) {
            st[p].next[c] = cur;
            p = st[p].link;
        }
        
        if (p == -1) {
            st[cur].link = 0;  // link to initial state
        } else {
            int q = st[p].next[c];
            if (st[q].len == st[p].len + 1) {
                st[cur].link = q;
            } else {
                // Clone state q
                int clone = st.size();
                st.push_back({st[p].len + 1, st[q].link, st[q].next, 0, true});
                // Redirect transitions
                while (p != -1 && st[p].next.count(c) && st[p].next[c] == q) {
                    st[p].next[c] = clone;
                    p = st[p].link;
                }
                st[q].link = clone;
                st[cur].link = clone;
            }
        }
        
        last = cur;
    }
    
    void build(const string& s) {
        init();
        for (char c : s) extend(c);
    }
};
```

---

## 6. Application: Count Distinct Substrings

Each state represents a unique set of substrings. The number of distinct substrings represented by state v = `len[v] - len[link[v]]`.

```cpp
long long countDistinct(SuffixAutomaton& sam) {
    long long count = 0;
    for (int i = 1; i < (int)sam.st.size(); i++) {
        count += sam.st[i].len - sam.st[sam.st[i].link].len;
    }
    return count;
}
```

```
String "aab": states have len = [0, 1, 2, 3]
  State 1: len=1, link→0(len=0): contributes 1-0 = 1 substring ("a")
  State 2: len=2, link→1(len=1): contributes 2-1 = 1 substring ("aa")  
  State 3: len=3, link→0(len=0): contributes 3-0 = 3 substrings ("b","ab","aab")
  Total = 1+1+3 = 5
  
Verify: substrings of "aab" = {a, aa, aab, ab, b} = 5 ✓
```

---

## 7. Application: Check if Pattern is a Substring — O(|P|)

Simply follow transitions from the initial state. If you can consume all characters of the pattern, it's a substring.

```cpp
bool isSubstring(SuffixAutomaton& sam, const string& pattern) {
    int cur = 0;
    for (char c : pattern) {
        if (!sam.st[cur].next.count(c)) return false;
        cur = sam.st[cur].next[c];
    }
    return true;
}
```

---

## 8. Application: Count Occurrences of Pattern

Count how many times pattern appears = size of endpos set for the state we land on.

To compute endpos sizes: propagate counts up suffix links (topological order by len).

```cpp
// After building SAM, compute occurrence count for each state
void computeCounts(SuffixAutomaton& sam) {
    int sz = sam.st.size();
    
    // Topological sort by len (use counting sort)
    vector<int> order(sz), bucket(sam.st.back().len + 1, 0);
    for (int i = 0; i < sz; i++) bucket[sam.st[i].len]++;
    for (int i = 1; i < (int)bucket.size(); i++) bucket[i] += bucket[i-1];
    for (int i = sz - 1; i >= 0; i--) order[--bucket[sam.st[i].len]] = i;
    
    // Propagate counts from longer to shorter (children to parents in suffix link tree)
    for (int i = sz - 1; i >= 1; i--) {
        int v = order[i];
        if (sam.st[v].link >= 0)
            sam.st[sam.st[v].link].cnt += sam.st[v].cnt;
    }
    // Now st[v].cnt = number of times the longest string of state v appears
}
```

---

## 9. Application: Longest Common Substring of Two Strings

Build SAM for string A. Then traverse string B through the SAM, tracking the longest match.

```cpp
int longestCommonSubstring(const string& A, const string& B) {
    SuffixAutomaton sam;
    sam.build(A);
    
    int cur = 0, len = 0, best = 0;
    
    for (char c : B) {
        while (cur != 0 && !sam.st[cur].next.count(c)) {
            cur = sam.st[cur].link;
            len = sam.st[cur].len;
        }
        if (sam.st[cur].next.count(c)) {
            cur = sam.st[cur].next[c];
            len++;
        }
        best = max(best, len);
    }
    
    return best;
}
```

---

## 10. Walkthrough: Building SAM for "abab"

```
Initial: state 0 (len=0, link=-1)
last = 0

─── Add 'a' ───
cur=1, len[1]=1
Walk from last=0: no 'a' transition → add 0→1(a)
Reached -1 → link[1]=0
last=1

States: 0(len=0) → 1(len=1,link=0)
Transitions: 0-a→1

─── Add 'b' ───
cur=2, len[2]=2
Walk from last=1: no 'b' → add 1→2(b)
Walk to link[1]=0: no 'b' → add 0→2(b)
Reached -1 → link[2]=0
last=2

States: 0 → 1(link=0) → 2(link=0)
Transitions: 0-a→1, 0-b→2, 1-b→2

─── Add 'a' ───
cur=3, len[3]=3
Walk from last=2: no 'a' → add 2→3(a)
Walk to link[2]=0: HAS 'a' transition to state 1!
  q=1, len[q]=1, len[p]+1=0+1=1 → len[q]==len[p]+1 ✓
  So link[3]=1
last=3

States: 0, 1(link=0), 2(link=0), 3(len=3,link=1)
Transitions: 0-a→1, 0-b→2, 1-b→2, 2-a→3

─── Add 'b' ───
cur=4, len[4]=4
Walk from last=3: no 'b' → add 3→4(b)
Walk to link[3]=1: HAS 'b' transition to state 2!
  q=2, len[q]=2, len[p]+1=1+1=2 → len[q]==len[p]+1 ✓
  So link[4]=2
last=4

Final SAM for "abab":
  State 0: len=0, link=-1, transitions: a→1, b→2
  State 1: len=1, link=0,  transitions: b→2
  State 2: len=2, link=0,  transitions: a→3
  State 3: len=3, link=1,  transitions: b→4
  State 4: len=4, link=2,  transitions: (none)

Distinct substrings = (1-0)+(2-0)+(3-1)+(4-2) = 1+2+2+2 = 7
Verify: {a, b, ab, ba, aba, bab, abab} = 7 ✓
```

---

## 11. Visualization of SAM Structure

```
"abab" Suffix Automaton:

    ┌───── a ─────┐     ┌──── b ────┐
    ↓              |     ↓            |
   [0] ──a──→ [1] ──b──→ [2] ──a──→ [3] ──b──→ [4]
    |                                              
    └────── b ──→ [2]                              

Suffix links (dashed):
    [4] ╌╌╌→ [2] ╌╌╌→ [0]
    [3] ╌╌╌→ [1] ╌╌╌→ [0]

Each state's longest string:
  [0]: ""
  [1]: "a"     (also represents just "a")
  [2]: "ab"    (also represents "b")
  [3]: "aba"   (also represents "ba") — wait, let me verify endpos
  [4]: "abab"  (also represents "bab")
  
Actually: 
  [1]: endpos = {0, 2} → substrings ending at 0,2 of len ≤ 1: "a"
  [2]: endpos = {1, 3} → substrings: "b"(len 1), "ab"(len 2)
  [3]: endpos = {2} → substrings: "a"(len 1)? No...
  
Hmm, let me reconsider. State 3 has len=3, link to state 1 (len=1),
so it represents substrings of length 2 and 3: "ba" and "aba"
endpos("aba")={2}, endpos("ba")={2} → both end at position 2 only ✓
```

---

## 12. Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Build SAM | O(N) amortized | O(N) states, O(N) transitions |
| Check substring | O(\|P\|) | — |
| Count distinct substrings | O(N) | — |
| Longest common substring | O(\|A\| + \|B\|) | O(\|A\|) |
| Count occurrences | O(\|P\| + N) | — |

---

## 13. Common Mistakes

1. **Not handling the clone correctly** — When cloning, copy ALL transitions and the suffix link. Set len[clone] = len[p] + 1, NOT len[q].

2. **Forgetting to redirect transitions during clone** — Walk up from p and redirect ALL states whose 'c' transition points to q (while they have len < len[clone]).

3. **Confusing cnt with endpos size** — cnt counts only non-clone states initially. After propagation, it gives the full endpos size.

4. **Using map<char,int> for transitions when speed matters** — Use `int next[26]` for lowercase-only strings.

---

## 14. Decision Guide

```
╔══════════════════════════════════════════════════════════════════╗
║  SUFFIX AUTOMATON vs SUFFIX ARRAY:                              ║
║                                                                  ║
║  Online construction (char by char) → SAM                       ║
║  Need sorted order of suffixes → Suffix Array                   ║
║  Count distinct substrings → Both work, SAM is simpler         ║
║  Pattern counting/searching → Both work                         ║
║  Longest common substring → SAM (simple traversal)             ║
║  Need LCP between arbitrary suffixes → SA + LCP array          ║
║                                                                  ║
║  In practice: SAM is more versatile but harder to code.         ║
║  SA is more common in competitive programming.                   ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Related Problems
- [SPOJ SUBST1](https://www.spoj.com/problems/SUBST1/) — Count distinct substrings
- [SPOJ LCS](https://www.spoj.com/problems/LCS/) — Longest common substring
- [CF 235C — Cyclical Quest](https://codeforces.com/contest/235/problem/C) — SAM + cyclic shifts
- [CF 427D — Match & Catch](https://codeforces.com/contest/427/problem/D) — SAM on concatenated strings

## Related Files
- [Suffix Array & LCP](Suffix_Array_LCP.md) — Alternative approach
- [Aho-Corasick](Aho_Corasick.md) — Multi-pattern matching

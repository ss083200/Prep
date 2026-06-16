# Aho-Corasick Algorithm

> **When to use:** Search for **multiple patterns simultaneously** in a text. While KMP finds one pattern in O(N+M), Aho-Corasick finds ALL K patterns in O(N + M₁ + M₂ + ... + Mₖ + total_matches). It's like building a "multi-pattern KMP" using a trie + failure links.

---

## 1. The Problem It Solves

Given text T and patterns P₁, P₂, ..., Pₖ, find all occurrences of ALL patterns.

| Approach | Time |
|----------|------|
| Run KMP for each pattern separately | O(N×K) — too slow |
| Build suffix automaton of text | O(N + ΣMᵢ) but complex |
| **Aho-Corasick** | **O(N + ΣMᵢ + matches)** ✓ |

```
╔══════════════════════════════════════════════════════════════════╗
║  AHO-CORASICK = TRIE + FAILURE LINKS                           ║
║                                                                  ║
║  1. Build a TRIE of all patterns                                ║
║  2. Add "failure links" (like KMP's failure function, but on   ║
║     a trie — points to longest proper suffix that is also a    ║
║     prefix of some pattern)                                     ║
║  3. Traverse text character by character through the trie       ║
║     → when stuck, follow failure link (just like KMP)          ║
║     → when at a marked node, pattern found!                    ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 2. Step 1: Build the Trie

```
Patterns: {"he", "she", "his", "hers"}

Trie:
         (root)
        / |   \
       h   s    
      / \   \
     e   i    h
     |   |     \
     r   s      e
     |
     s

More precisely (with node numbers):
         [0] root
       /      \
     [1]h     [5]s
    /    \       \
  [2]e  [3]i   [6]h
   |      |       \
  [7]r  [4]s    [8]e
   |
  [9]s

Marked (pattern-end) nodes: 
  [2] → "he"
  [4] → "his"  
  [8] → "she"
  [9] → "hers"
```

---

## 3. Step 2: Failure Links

A **failure link** from node v points to the node representing the **longest proper suffix of v's string that is also a prefix of some pattern in the trie**.

```
╔══════════════════════════════════════════════════════════════════╗
║  Failure link is exactly KMP's failure function, but on a trie.║
║                                                                  ║
║  If we're at node representing string "she" and the next char  ║
║  doesn't match any child → follow failure link to "he" (or "e" ║
║  or root) — the longest suffix that's also in the trie.        ║
╚══════════════════════════════════════════════════════════════════╝
```

Computing failure links with BFS (level by level):

```
Node [0] (root): fail = root (by definition)
Level 1 (depth 1): h[1], s[5]
  fail[1] = root (no proper suffix of "h" is a trie prefix, besides empty)
  fail[5] = root

Level 2 (depth 2): e[2], i[3], h[6]
  For [2] ("he"): longest suffix of "he" that's in trie? 
    "e" — is 'e' a child of root? No → fail[2] = root
  For [3] ("hi"): "i" — not in trie → fail[3] = root
  For [6] ("sh"): "h" — YES! 'h' is child of root → node [1]
    fail[6] = [1]

Level 3: r[7], s[4], e[8]
  For [7] ("her"): suffix "er"? No. "r"? No → fail[7] = root
  For [4] ("his"): suffix "is"? No. "s"? Yes! → node [5]
    Wait, is 's' a child of root? Yes, node [5]! → fail[4] = [5]
  For [8] ("she"): suffix "he"? YES! → node [2]
    fail[8] = [2]  ← THIS IS POWERFUL! When we match "she", 
                      we also know "he" is matched (via fail link)

Level 4: s[9]
  For [9] ("hers"): suffix "ers"? No. "rs"? No. "s"? Yes → node [5]
    fail[9] = [5]

Failure links:
  [0]→[0], [1]→[0], [2]→[0], [3]→[0], [4]→[5], 
  [5]→[0], [6]→[1], [7]→[0], [8]→[2], [9]→[5]
```

---

## 4. Step 3: Search — Traverse Text Through the Automaton

```
Text: "ahishers"
Patterns: {"he", "she", "his", "hers"}

Processing character by character:

Char 'a': root has no 'a' child → stay at root
Char 'h': root has 'h' child → go to [1] ("h")
Char 'i': [1] has 'i' child → go to [3] ("hi")
Char 's': [3] has 's' child → go to [4] ("his") ← MATCH "his"!
          Also check fail[4]=[5] ("s") — not a pattern end
Char 'h': [4] has no 'h' child → follow fail[4]=[5]
          [5] has 'h' child → go to [6] ("sh")
Char 'e': [6] has 'e' child → go to [8] ("she") ← MATCH "she"!
          Check fail[8]=[2] ("he") ← MATCH "he" too!
Char 'r': [8] has no 'r' child → follow fail[8]=[2]
          [2] has 'r' child → go to [7] ("her")
Char 's': [7] has 's' child → go to [9] ("hers") ← MATCH "hers"!
          Check fail[9]=[5] ("s") — not a pattern end

Found: "his" at pos 1, "she" at pos 3, "he" at pos 4, "hers" at pos 4
```

---

## 5. Complete Implementation

```cpp
#include <bits/stdc++.h>
using namespace std;

struct AhoCorasick {
    static const int ALPHA = 26;
    
    struct Node {
        int children[ALPHA];
        int fail;        // failure link
        int output;      // link to next node that is a pattern end (output link)
        int patternIdx;  // which pattern ends here (-1 if none)
        
        Node() {
            memset(children, -1, sizeof(children));
            fail = 0;
            output = -1;
            patternIdx = -1;
        }
    };
    
    vector<Node> trie;
    
    AhoCorasick() { trie.emplace_back(); }  // root node
    
    // ─── Build trie from patterns ────────────────────────────────
    void addPattern(const string& s, int idx) {
        int cur = 0;
        for (char c : s) {
            int ch = c - 'a';
            if (trie[cur].children[ch] == -1) {
                trie[cur].children[ch] = trie.size();
                trie.emplace_back();
            }
            cur = trie[cur].children[ch];
        }
        trie[cur].patternIdx = idx;
    }
    
    // ─── Build failure links using BFS ───────────────────────────
    void build() {
        queue<int> q;
        
        // Initialize: depth-1 nodes have fail = root
        for (int c = 0; c < ALPHA; c++) {
            if (trie[0].children[c] != -1) {
                trie[trie[0].children[c]].fail = 0;
                q.push(trie[0].children[c]);
            } else {
                trie[0].children[c] = 0;  // Point missing children to root
            }
        }
        
        while (!q.empty()) {
            int u = q.front(); q.pop();
            
            // Output link: nearest ancestor (via fail) that is a pattern end
            trie[u].output = (trie[trie[u].fail].patternIdx != -1) 
                            ? trie[u].fail 
                            : trie[trie[u].fail].output;
            
            for (int c = 0; c < ALPHA; c++) {
                if (trie[u].children[c] != -1) {
                    trie[trie[u].children[c]].fail = trie[trie[u].fail].children[c];
                    q.push(trie[u].children[c]);
                } else {
                    // GOTO function: if no child for c, follow fail link's child
                    trie[u].children[c] = trie[trie[u].fail].children[c];
                }
            }
        }
    }
    
    // ─── Search text for all pattern occurrences ─────────────────
    vector<pair<int,int>> search(const string& text) {
        vector<pair<int,int>> matches;  // {position, pattern_index}
        int cur = 0;
        
        for (int i = 0; i < (int)text.size(); i++) {
            cur = trie[cur].children[text[i] - 'a'];
            
            // Check if current node is a pattern end
            if (trie[cur].patternIdx != -1)
                matches.push_back({i, trie[cur].patternIdx});
            
            // Follow output links to find shorter patterns that also end here
            int temp = trie[cur].output;
            while (temp != -1) {
                matches.push_back({i, trie[temp].patternIdx});
                temp = trie[temp].output;
            }
        }
        
        return matches;
    }
};

// Usage:
int main() {
    AhoCorasick ac;
    vector<string> patterns = {"he", "she", "his", "hers"};
    
    for (int i = 0; i < (int)patterns.size(); i++)
        ac.addPattern(patterns[i], i);
    
    ac.build();
    
    string text = "ahishers";
    auto matches = ac.search(text);
    
    for (auto [pos, idx] : matches)
        cout << "Pattern \"" << patterns[idx] << "\" found ending at position " << pos << "\n";
    
    return 0;
}
```

---

## 6. The GOTO Optimization (Key Trick)

```
╔══════════════════════════════════════════════════════════════════╗
║  THE GOTO TRICK (makes search O(1) per character):             ║
║                                                                  ║
║  For any node u and character c:                                ║
║  If u has no child for c, instead of following fail links at   ║
║  search time, we PRE-COMPUTE where to go:                      ║
║                                                                  ║
║    trie[u].children[c] = trie[trie[u].fail].children[c]        ║
║                                                                  ║
║  This makes children[c] a "goto" function — always valid!      ║
║  During search: just do cur = trie[cur].children[c]            ║
║  No need to follow fail links manually during search.          ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 7. Output Links (Dictionary Suffix Links)

```
The "output link" is separate from the failure link. It points to the 
nearest ANCESTOR (via fail chain) that is a pattern endpoint.

Why? When we're at a node, multiple patterns might end there:
- The pattern ending at this exact node
- Shorter patterns whose ends we'd find by following fail links

Output links let us quickly enumerate ALL patterns ending at position i
without walking the entire fail chain.

Example:
  At node [8] ("she"): patternIdx = "she"
  Output link → [2] ("he"): patternIdx = "he"  
  Output link of [2] → -1 (none)
  
  So at position where "she" matches, we also report "he".
```

---

## 8. Counting Total Occurrences (Without Enumerating)

If you only need COUNT of occurrences (not positions), you can propagate counts after the search:

```cpp
// Count how many times each pattern appears
vector<int> countOccurrences(const string& text, int numPatterns) {
    vector<int> cnt(numPatterns, 0);
    vector<int> nodeCnt(trie.size(), 0);
    int cur = 0;
    
    for (char c : text) {
        cur = trie[cur].children[c - 'a'];
        nodeCnt[cur]++;
    }
    
    // Propagate counts up fail links (in reverse BFS order)
    // Each node's count += sum of counts of nodes that fail to it
    // Process nodes in reverse BFS order (deepest first)
    vector<int> order;
    queue<int> q;
    q.push(0);
    while (!q.empty()) {
        int u = q.front(); q.pop();
        order.push_back(u);
        for (int c = 0; c < ALPHA; c++)
            if (trie[u].children[c] != -1 && /* is real child */)
                q.push(trie[u].children[c]);
    }
    
    // Process in reverse order
    for (int i = (int)order.size() - 1; i >= 0; i--) {
        int u = order[i];
        nodeCnt[trie[u].fail] += nodeCnt[u];
        if (trie[u].patternIdx != -1)
            cnt[trie[u].patternIdx] = nodeCnt[u];
    }
    
    return cnt;
}
```

---

## 9. Walkthrough: Full Example

```
Patterns: {"abc", "bc", "c"}
Text: "abcbc"

TRIE:
     [0]root
      |
     [1] 'a'
      |
     [2] 'b'      [4] 'b'
      |             |
     [3] 'c'      [5] 'c'      [6] 'c'
     
Actually: root → a[1] → b[2] → c[3](pattern "abc")
          root → b[4] → c[5](pattern "bc")
          root → c[6](pattern "c")

Failure links (after BFS):
  [1]→[0] (no suffix of "a" in trie other than "")
  [4]→[0] 
  [6]→[0]
  [2]→[4] ("ab" → suffix "b" → node [4])
  [5]→[6] ("bc" → suffix "c" → node [6])
  [3]→[5] ("abc" → suffix "bc" → node [5])

GOTO optimization fills missing children:
  [3].children['anything'] → follows fail to [5], then [6], then [0]...

Search "abcbc":
  i=0, c='a': cur = 0→1 ("a"). Not pattern end.
  i=1, c='b': cur = 1→2 ("ab"). Not pattern end.
  i=2, c='c': cur = 2→3 ("abc"). Pattern "abc" found at pos 2!
              Output link: [3].output → [5] (pattern "bc")? 
              Let's check: fail[3]=[5], patternIdx[5]="bc" → yes!
              Output: "bc" at pos 2!
              [5].output → [6] (pattern "c")? fail[5]=[6], patternIdx[6]="c" → yes!
              Output: "c" at pos 2!
  i=3, c='b': cur = 3's child 'b'? No → use goto: trie[3].children['b'] 
              = trie[fail[3]].children['b'] = trie[5].children['b']
              = ... eventually reaches [4] ("b"). Not pattern end.
  i=4, c='c': cur = 4→5 ("bc"). Pattern "bc" found at pos 4!
              Output: check [5].output → [6] "c" → "c" at pos 4!

Results: "abc"@2, "bc"@2, "c"@2, "bc"@4, "c"@4 ✓
```

---

## 10. Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Build trie | O(Σ\|Pᵢ\|) | O(Σ\|Pᵢ\| × ALPHA) |
| Build failure links | O(Σ\|Pᵢ\| × ALPHA) | — |
| Search text | O(\|T\| + matches) | — |
| Total | O(Σ\|Pᵢ\| × ALPHA + \|T\| + matches) | — |

---

## 11. Common Applications

| Problem | How |
|---------|-----|
| Find which patterns appear in text | Standard AC search |
| Count occurrences of each pattern | Propagate counts on fail tree |
| Replace banned words | Track current state, output when matched |
| DNA sequence analysis | Use ALPHA=4 (A,C,G,T) |
| Forbidden substrings in DP | States of AC are DP states |
| Find shortest string containing all patterns | BFS on AC states |

---

## 12. Common Mistakes

1. **Not filling missing children with goto** — Without the goto optimization, you need a while loop following fail links during search. With it, search is just `cur = children[c]`.

2. **Forgetting output links** — A match at node v doesn't mean only v's pattern matched. Check output links for shorter patterns!

3. **Off-by-one in match position** — The position reported is where the pattern ENDS. Start position = end - pattern_length + 1.

4. **Memory with large alphabet** — For ALPHA=26, each node uses 26 ints. For Unicode, use map<char,int> instead.

---

## 13. Decision Guide

```
╔══════════════════════════════════════════════════════════════════╗
║  WHICH STRING MATCHING ALGORITHM?                               ║
║                                                                  ║
║  Single pattern, single text → KMP O(N+M)                      ║
║  Single pattern, many texts → KMP (rebuild per text)           ║
║  Multiple patterns, single text → AHO-CORASICK ✓              ║
║  Pattern with wildcards → Bitap / FFT-based                    ║
║  All substrings of text → Suffix Array/Automaton               ║
║                                                                  ║
║  Aho-Corasick is essentially:                                    ║
║    TRIE (for multiple patterns) + KMP failure links (for fast  ║
║    fallback when mismatch occurs)                               ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Related Problems
- [CF 710F — String Set Queries](https://codeforces.com/contest/710/problem/F) — Dynamic AC (add/remove patterns)
- [CF 163E — e-Government](https://codeforces.com/contest/163/problem/E) — AC + counting
- [UVa 11468 — Substring](https://onlinejudge.org/index.php?option=com_onlinejudge&Itemid=8&page=show_problem&problem=2463) — AC + probability DP
- [SPOJ AHOCUR](https://www.spoj.com/problems/AHOCUR/) — Classic multi-pattern

## Related Files
- [Suffix Array & LCP](Suffix_Array_LCP.md) — Substring queries
- [Suffix Automaton](Suffix_Automaton.md) — All substrings of text

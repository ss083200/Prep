# Problem 11: Multi-Pattern Search (Aho-Corasick)

## Problem Statement
Given a text string T and K pattern strings P₁, P₂, ..., Pₖ, find how many times EACH pattern occurs in the text. (Or: find total occurrences of all patterns combined.)

**Constraints:** |T| ≤ 10⁶, Σ|Pᵢ| ≤ 10⁶, K ≤ 10⁵

---

## Why Aho-Corasick?
Searching K patterns individually with KMP: O(K × |T|) — too slow.
Aho-Corasick builds a single automaton from ALL patterns, then scans the text ONCE in O(|T| + Σ|Pᵢ| + matches).

---

## Approach

```
╔══════════════════════════════════════════════════════════════════╗
║  AHO-CORASICK ALGORITHM:                                       ║
║                                                                  ║
║  1. BUILD: Insert all patterns into a trie                     ║
║  2. FAILURE LINKS: BFS from root, compute fail[u] =           ║
║     longest proper suffix of u's string that is also a prefix  ║
║     of some pattern (like KMP failure function, but on trie)   ║
║  3. SEARCH: Walk through text character by character:           ║
║     - If current_state has transition on char → follow it      ║
║     - Else follow failure links until transition found (or root)║
║     - At each state, follow "output links" to count matches   ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Visualization

```
Patterns: ["he", "she", "his", "hers"]

TRIE:
        (root)
       / |   \
      h   s    (no more from root for these patterns)
      |   |
      e   h
      |   |
      r   e
      |
      s

Actually let me draw properly:
            (0) root
           /    \
         h(1)    s(5)
        / \       |
      e(2) i(3)  h(6)
       |    |     |
      r(4)  s(7) e(8)
       |
      s(9)

Pattern endings: node 2→"he", node 7→"his", node 9→"hers", node 8→"she"

FAILURE LINKS (BFS):
  fail[1]=0 (h: no proper suffix that's a trie prefix)
  fail[5]=0 (s: same)
  fail[2]=0 (he: suffix "e" not in trie... actually check)
  fail[3]=0 (hi: suffix "i" not in trie)
  fail[6]=1 (sh: suffix "h" IS in trie at node 1!)
  fail[4]=0 (her: ...)
  fail[7]=5 (his: suffix "s" is in trie at node 5? No... "is"→no, "s"→node 5!)
  fail[8]=2 (she: suffix "he" IS in trie at node 2!)
  
  ← This means when we match "she" at node 8, the fail link
     points to node 2 ("he"), so "he" is also a match!

SEARCH in text "ahishers":
  a → root (no transition on 'a')
  h → node 1
  i → node 3
  s → node 7 → MATCH "his"! Also follow fail[7]→5 (no output there)
  h → from 5, transition h → node 6
  e → node 8 → MATCH "she"! Follow fail[8]→2 → MATCH "he"!
  r → node 4 (from node 2? Actually from 8, need to handle...)
  s → node 9 → MATCH "hers"!

Total matches: "his" at pos 2, "she" at pos 4, "he" at pos 5, "hers" at pos 4
```

---

## Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

struct AhoCorasick {
    static const int ALPHA = 26;
    
    struct Node {
        int children[26];
        int fail;        // failure link
        int output;      // output link (next node with a pattern ending)
        int patternId;   // -1 if no pattern ends here
        
        Node() {
            memset(children, -1, sizeof(children));
            fail = 0;
            output = -1;
            patternId = -1;
        }
    };
    
    vector<Node> trie;
    
    AhoCorasick() { trie.emplace_back(); }  // root = node 0
    
    // Insert pattern into trie
    void addPattern(const string& pat, int id) {
        int cur = 0;
        for (char c : pat) {
            int ch = c - 'a';
            if (trie[cur].children[ch] == -1) {
                trie[cur].children[ch] = trie.size();
                trie.emplace_back();
            }
            cur = trie[cur].children[ch];
        }
        trie[cur].patternId = id;
    }
    
    // Build failure links and output links via BFS
    void build() {
        queue<int> q;
        
        // Initialize: children of root that exist have fail=0
        for (int c = 0; c < ALPHA; c++) {
            if (trie[0].children[c] == -1) {
                trie[0].children[c] = 0;  // redirect missing to root
            } else {
                trie[trie[0].children[c]].fail = 0;
                q.push(trie[0].children[c]);
            }
        }
        
        while (!q.empty()) {
            int u = q.front(); q.pop();
            
            // Output link: nearest ancestor with a pattern
            if (trie[trie[u].fail].patternId != -1)
                trie[u].output = trie[u].fail;
            else
                trie[u].output = trie[trie[u].fail].output;
            
            for (int c = 0; c < ALPHA; c++) {
                int v = trie[u].children[c];
                if (v == -1) {
                    // Goto optimization: redirect to fail's child
                    trie[u].children[c] = trie[trie[u].fail].children[c];
                } else {
                    trie[v].fail = trie[trie[u].fail].children[c];
                    q.push(v);
                }
            }
        }
    }
    
    // Search text, return count for each pattern
    vector<int> search(const string& text, int numPatterns) {
        vector<int> count(numPatterns, 0);
        int cur = 0;
        
        for (char c : text) {
            cur = trie[cur].children[c - 'a'];
            
            // Check all patterns ending at this state
            if (trie[cur].patternId != -1)
                count[trie[cur].patternId]++;
            
            // Follow output links to find shorter patterns
            int temp = trie[cur].output;
            while (temp != -1) {
                count[trie[temp].patternId]++;
                temp = trie[temp].output;
            }
        }
        
        return count;
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    string text;
    cin >> text;
    
    int k;
    cin >> k;
    
    AhoCorasick ac;
    vector<string> patterns(k);
    for (int i = 0; i < k; i++) {
        cin >> patterns[i];
        ac.addPattern(patterns[i], i);
    }
    
    ac.build();
    
    vector<int> counts = ac.search(text, k);
    
    for (int i = 0; i < k; i++) {
        cout << counts[i] << "\n";
    }
    
    return 0;
}
```

---

## Complexity
| Phase | Time | Space |
|-------|------|-------|
| Build trie | O(Σ\|Pᵢ\|) | O(Σ\|Pᵢ\| × ALPHA) |
| Build failure links | O(Σ\|Pᵢ\| × ALPHA) | - |
| Search text | O(\|T\| + matches) | O(K) for counts |
| **Total** | **O(Σ\|Pᵢ\| + \|T\| + matches)** | **O(Σ\|Pᵢ\|)** |

---

## Key Takeaways
- Aho-Corasick = "KMP for multiple patterns simultaneously"
- The goto optimization (`trie[u].children[c] = trie[fail].children[c]`) makes transitions O(1) — no fail-link chasing during search
- Output links chain together all patterns that end at the current position
- Worst case for output-link traversal: O(matches), which can be O(K) per position. For counting only, use suffix-link DFS to propagate counts in O(total states)

## Related
- [Aho-Corasick Concept](../Concepts/Aho_Corasick.md)
- [Problem 9: Longest Common Substring](09_Longest_Common_Substring.md)

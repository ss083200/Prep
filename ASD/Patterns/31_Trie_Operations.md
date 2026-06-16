# 31 — Trie Operations (Prefix Tree)

> **Recognize me when:** you must store/search many strings by **shared prefix** — autocomplete, dictionary lookup, prefix counting, word search on a board, or "starts-with" queries. A trie gives O(L) insert/search where L = word length, independent of the number of words.

---

## The Idea

A **trie** is a tree where each edge is a character and each root-to-node path spells a prefix. Shared prefixes share nodes, so lookups follow one character at a time.

```mermaid
flowchart TD
    root(( )) -->|c| c((c))
    c -->|a| ca((a))
    ca -->|t| cat(("t ✓"))
    ca -->|r| car(("r ✓"))
    cat -->|s| cats(("s ✓"))
    note["✓ = end-of-word. 'cat','cats','car' share the 'ca' prefix path."]
```

> **Trie vs hash set:** a hash set answers "is this exact word present?" in O(L) too, but a trie *also* answers prefix queries ("how many words start with 'ca'?") and supports ordered traversal — that's its edge.

---

## Template — Implement Trie (LC #208)

```cpp
class Trie {
    struct Node {
        Node* child[26] = {};        // pointers per lowercase letter
        bool isEnd = false;          // marks a complete word
    };
    Node* root;
public:
    Trie() { root = new Node(); }

    void insert(const string& word) {
        Node* cur = root;
        for (char ch : word) {
            int i = ch - 'a';
            if (!cur->child[i]) cur->child[i] = new Node();   // create path
            cur = cur->child[i];
        }
        cur->isEnd = true;                                    // end of word
    }

    bool search(const string& word) {
        Node* n = find(word);
        return n && n->isEnd;                                 // must be a full word
    }

    bool startsWith(const string& prefix) {
        return find(prefix) != nullptr;                       // any path suffices
    }
private:
    Node* find(const string& s) {
        Node* cur = root;
        for (char ch : s) {
            int i = ch - 'a';
            if (!cur->child[i]) return nullptr;               // missing edge
            cur = cur->child[i];
        }
        return cur;
    }
};
```

```mermaid
flowchart LR
    Ins["insert: walk/create char path, set isEnd"]
    Search["search: walk path, require isEnd at the last node"]
    Prefix["startsWith: walk path, success = path exists"]
```

> **search vs startsWith — the one-line difference:** both walk the path; `search` additionally requires `isEnd == true` at the final node, while `startsWith` only needs the path to exist. Mixing these up is the classic trie bug.

---

## Variant — Wildcard Search (LC #211)

`addWord` like a normal trie; `search` supports `.` matching any letter → recurse over all children when you hit a `.`.

```cpp
bool dfs(const string& w, int i, Node* cur) {
    if (!cur) return false;
    if (i == (int)w.size()) return cur->isEnd;
    if (w[i] == '.') {                                  // try every child
        for (int c = 0; c < 26; c++)
            if (dfs(w, i + 1, cur->child[c])) return true;
        return false;
    }
    return dfs(w, i + 1, cur->child[w[i] - 'a']);       // exact letter
}
```

---

## Variant — Word Search II (LC #212)

Build a trie of the dictionary, then **DFS the board** following trie edges — prune instantly when no child matches the current cell. This beats searching each word independently.

```mermaid
flowchart LR
    note["Trie + board DFS: a cell can only continue if the trie has that child.<br/>Dead branches are pruned the moment a prefix can't extend."]
```

---

## Recognition Signals

- "Autocomplete / type-ahead / prefix suggestions."
- "Insert, search, startsWith" or "dictionary with wildcard `.`"
- "Count words with a given prefix."
- "Find all dictionary words present on a board / in a grid."
- "Replace words with their shortest root prefix" (LC #648).

---

## Problems

| Problem | Difficulty | Variant |
|---|---|---|
| Implement Trie (Prefix Tree) (LC #208) | Medium | Core insert/search/prefix |
| Add and Search Word — wildcard (LC #211) | Medium | `.` DFS |
| Replace Words (LC #648) | Medium | Shortest root prefix |
| Word Search II (LC #212) | Hard | Trie + board DFS |
| Longest Word in Dictionary (LC #720) | Medium | Trie + buildability |

---

## Related Files
- Patterns: [XOR Trie](32_XOR_Trie.md), [Backtracking on Grid/Board](34_Backtracking_Grid_Board.md)
- Concepts: [Tries](../Concepts/Tries.md), [Hash Tables](../Concepts/Hash_Tables.md)
- Problems: [Tries](../Problems/Tries/README.md)

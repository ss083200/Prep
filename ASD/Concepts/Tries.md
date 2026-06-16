# Tries (Prefix Trees) — C++ Internals

> **Goal:** Understand the trie data structure, implement insert/search/delete/prefix-match, know when a trie beats a hash set, and meet the bitwise trie used for XOR problems.

---

## 1. What Is a Trie?

A **trie** (pronounced "try", from re**trie**val) is a tree where each **edge represents a character** and each root-to-node path spells a prefix. Words sharing a prefix share the same path → fast prefix queries.

```mermaid
flowchart TD
    Root["(root)"] --> C["c"]
    C --> A["a"]
    A --> T["t ✓ (cat)"]
    A --> R["r ✓ (car)"]
    R --> D["d ✓ (card)"]
    C --> O["o"]
    O --> W["w ✓ (cow)"]
    note["✓ = isEnd. Words: cat, car, card, cow.<br/>'cat' and 'car' share prefix 'ca'."]
```

**Why a trie?** Operations cost **O(L)** where L = word length — *independent of how many words are stored*. A hash set is O(L) too for exact match, but the trie also gives **prefix queries** (autocomplete, "starts-with") that a hash set can't do efficiently.

---

## 2. Node Structure

```cpp
struct TrieNode {
    TrieNode* children[26];     // lowercase a-z; use map for larger alphabets
    bool isEnd;
    TrieNode() : isEnd(false) {
        for (int i = 0; i < 26; i++) children[i] = nullptr;
    }
};
```

```mermaid
classDiagram
    class TrieNode {
        +TrieNode* children[26]
        +bool isEnd
    }
    TrieNode --> TrieNode : children point to next level
```

For Unicode or large alphabets, use `unordered_map<char, TrieNode*> children` instead of a fixed array (saves memory when sparse).

---

## 3. Insert, Search, StartsWith

```cpp
class Trie {
    TrieNode* root;
public:
    Trie() { root = new TrieNode(); }

    void insert(const string& word) {
        TrieNode* cur = root;
        for (char c : word) {
            int i = c - 'a';
            if (!cur->children[i]) cur->children[i] = new TrieNode();
            cur = cur->children[i];
        }
        cur->isEnd = true;                 // mark end of a complete word
    }

    bool search(const string& word) {
        TrieNode* node = find(word);
        return node && node->isEnd;        // must be a COMPLETE word
    }

    bool startsWith(const string& prefix) {
        return find(prefix) != nullptr;    // any path is enough
    }
private:
    TrieNode* find(const string& s) {      // walk the path, null if missing
        TrieNode* cur = root;
        for (char c : s) {
            int i = c - 'a';
            if (!cur->children[i]) return nullptr;
            cur = cur->children[i];
        }
        return cur;
    }
};
```

```mermaid
flowchart LR
    Start["search('car')"] --> C["root→c"] --> A["c→a"] --> R["a→r"] --> Check{"r.isEnd?"}
    Check -->|true| Found["return true"]
    Check -->|false| NotWord["prefix exists but not a word → false"]
```

> **The `isEnd` distinction:** `search("car")` requires the final node's `isEnd == true`. `startsWith("car")` only needs the path to exist. Forgetting `isEnd` is the classic trie bug — "ca" would falsely match if you only check path existence.

---

## 4. Delete from a Trie

Walk to the word's end, unset `isEnd`, then prune nodes that are now childless and not the end of another word.

```cpp
bool deleteWord(TrieNode* node, const string& word, int depth) {
    if (!node) return false;
    if (depth == (int)word.size()) {
        if (!node->isEnd) return false;        // word not present
        node->isEnd = false;                   // unmark
        return isEmpty(node);                  // prune if no children
    }
    int i = word[depth] - 'a';
    if (deleteWord(node->children[i], word, depth + 1)) {
        delete node->children[i];
        node->children[i] = nullptr;
        return !node->isEnd && isEmpty(node);  // prune up the chain
    }
    return false;
}
bool isEmpty(TrieNode* node) {
    for (int i = 0; i < 26; i++) if (node->children[i]) return false;
    return true;
}
```

> **Pruning rule:** only delete a node if it has **no children** *and* is **not the end of another word**. "car" must survive when you delete "card".

---

## 5. When a Trie Beats a Hash Set

| Need | Trie | Hash Set |
|---|---|---|
| Exact lookup | O(L) | O(L) |
| Prefix query ("starts with") | **O(L)** ✅ | O(n·L) scan ❌ |
| Autocomplete (all words with prefix) | O(prefix + results) ✅ | infeasible ❌ |
| Lexicographic ordering | Natural (DFS) ✅ | needs sort ❌ |
| Memory | Higher (pointers) | Lower |

**Use a trie when prefixes matter:** autocomplete, spell-check, IP routing, word games (Boggle / Word Search II), longest-common-prefix across many words.

---

## 6. Bitwise Trie — For XOR Problems

Store numbers as **fixed-width binary strings** (e.g. 32 bits) in a trie with two children (0 and 1). To **maximize XOR** with a query number, greedily walk toward the *opposite* bit at each level.

```mermaid
flowchart TD
    Root["(root)"] --> Z["bit 0"]
    Root --> O["bit 1"]
    note["Insert numbers MSB→LSB.<br/>Max XOR: at each bit, go to the OPPOSITE child if it exists<br/>(opposite bits make XOR's bit = 1)."]
```

```cpp
struct BitTrie {
    BitTrie* child[2] = {nullptr, nullptr};
};
class MaxXor {
    BitTrie* root = new BitTrie();
    static const int BITS = 31;
public:
    void insert(int num) {
        BitTrie* cur = root;
        for (int b = BITS; b >= 0; b--) {
            int bit = (num >> b) & 1;
            if (!cur->child[bit]) cur->child[bit] = new BitTrie();
            cur = cur->child[bit];
        }
    }
    int maxXor(int num) {                  // best XOR of num with inserted set
        BitTrie* cur = root;
        int res = 0;
        for (int b = BITS; b >= 0; b--) {
            int bit = (num >> b) & 1;
            if (cur->child[bit ^ 1]) {     // opposite bit → set this XOR bit
                res |= (1 << b);
                cur = cur->child[bit ^ 1];
            } else {
                cur = cur->child[bit];
            }
        }
        return res;
    }
};
```

Powers LC #421 (Maximum XOR of Two Numbers) in O(n·32) instead of O(n²). See [XOR Trie pattern](../Patterns/32_XOR_Trie.md).

---

## 7. Compressed Trie & Ternary Search Tree (Concepts)

- **Compressed trie (radix tree):** merge chains of single-child nodes into one edge labeled with a substring → less memory for sparse tries. Used in routing tables.
- **Ternary Search Tree (TST):** each node has 3 children (less / equal / greater) and stores one character → balances trie speed with BST-like memory efficiency for large alphabets.

These are rarely implemented in interviews but worth naming as memory-optimization alternatives.

---

## 8. Complexity Recap

| Operation | Trie | Notes |
|---|---|---|
| Insert | O(L) | L = word length |
| Search (exact) | O(L) | needs `isEnd` |
| StartsWith | O(L) | path existence |
| Delete | O(L) | with pruning |
| Space | O(total chars × alphabet) | array version is memory-heavy |
| Collect all with prefix | O(prefix + output) | DFS from prefix node |

---

## Related Files
- Patterns: [Trie Operations](../Patterns/31_Trie_Operations.md), [XOR Trie](../Patterns/32_XOR_Trie.md)
- Concepts: [Hash Tables](Hash_Tables.md)
- Problems: [Tries](../Problems/Tries/README.md)

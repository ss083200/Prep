# Implement Trie (Prefix Tree) — LC #208

**Pattern:** Trie Design  
**Difficulty:** Medium  
**Companies:** Amazon, Google, Microsoft  
**Link:** [LeetCode #208](https://leetcode.com/problems/implement-trie-prefix-tree/)

---

## Problem Statement

Implement a Trie with `insert`, `search`, and `startsWith` methods.

### Examples

```
Trie trie = new Trie();
trie.insert("apple");
trie.search("apple");   // true
trie.search("app");     // false
trie.startsWith("app"); // true
trie.insert("app");
trie.search("app");     // true
```

---

## 🔑 Hook
> "Tree where each edge is a character. Shared prefixes share nodes. Mark end-of-word. Insert/Search/Prefix all O(L) where L=word length."

```
         root
        / | \
       a  b  c
       |
       p
       |
       p
      / \
     l   (end)
     |
     e
     |
    (end)

Words: "apple", "app"
```

---

## Approach 1 — Array-based Children (26 letters) — O(L) per operation ⭐

Each node has array of 26 children. Fast access (O(1) child lookup) but uses more memory.

```cpp
struct TrieNode {
    TrieNode* children[26] = {};  // null = no child for that letter
    bool isEnd = false;           // marks end of a complete word
};

class Trie {
    TrieNode* root;
    
public:
    Trie() { root = new TrieNode(); }
    
    // Insert word into trie — O(L)
    void insert(string word) {
        TrieNode* node = root;
        for (char c : word) {
            int idx = c - 'a';
            if (!node->children[idx]) {
                node->children[idx] = new TrieNode();
            }
            node = node->children[idx];
        }
        node->isEnd = true;  // Mark end of word
    }
    
    // Search for exact word — O(L)
    bool search(string word) {
        TrieNode* node = traverse(word);
        return node != nullptr && node->isEnd;
    }
    
    // Check if any word starts with prefix — O(L)
    bool startsWith(string prefix) {
        return traverse(prefix) != nullptr;
    }
    
private:
    // Helper: traverse trie following characters
    TrieNode* traverse(string& s) {
        TrieNode* node = root;
        for (char c : s) {
            int idx = c - 'a';
            if (!node->children[idx]) return nullptr;
            node = node->children[idx];
        }
        return node;
    }
};
```

| Operation | Time | Space per node |
|-----------|------|----------------|
| insert | O(L) | O(26) = O(1) |
| search | O(L) | — |
| startsWith | O(L) | — |
| Total space | — | O(N × L × 26) worst |

---

## Approach 2 — HashMap-based Children — O(L) per operation

Saves memory when alphabet is large or sparse.

```cpp
struct TrieNode {
    unordered_map<char, TrieNode*> children;
    bool isEnd = false;
};

class Trie {
    TrieNode* root;
    
public:
    Trie() { root = new TrieNode(); }
    
    void insert(string word) {
        TrieNode* node = root;
        for (char c : word) {
            if (!node->children.count(c)) {
                node->children[c] = new TrieNode();
            }
            node = node->children[c];
        }
        node->isEnd = true;
    }
    
    bool search(string word) {
        TrieNode* node = traverse(word);
        return node && node->isEnd;
    }
    
    bool startsWith(string prefix) {
        return traverse(prefix) != nullptr;
    }
    
private:
    TrieNode* traverse(string& s) {
        TrieNode* node = root;
        for (char c : s) {
            if (!node->children.count(c)) return nullptr;
            node = node->children[c];
        }
        return node;
    }
};
```

| Operation | Time | Space per node |
|-----------|------|----------------|
| insert | O(L) average | O(actual children) |
| search | O(L) average | — |
| Total space | — | O(total chars across all words) |

---

## Comparison

| Implementation | Child Lookup | Memory | Best For |
|----------------|-------------|--------|----------|
| Array[26] | O(1) | More (26 per node) | Lowercase English only |
| HashMap | O(1) avg | Less (sparse) | Large/Unicode alphabets |

---

## Visual Dry Run

```
Insert "apple":
  root → 'a' → 'p' → 'p' → 'l' → 'e'(end)

Insert "app":
  root → 'a' → 'p' → 'p'(end) → 'l' → 'e'(end)
  (reuses existing path, just marks 'p' as end)

Search "app": traverse to 'p', isEnd=true → TRUE
Search "ap": traverse to 'p', isEnd=false → FALSE
StartsWith "ap": traverse to 'p', not null → TRUE
```

---

## Similar Problems
- [Design Add and Search Words (LC #211)](https://leetcode.com/problems/design-add-and-search-words-data-structure/)
- [Replace Words (LC #648)](https://leetcode.com/problems/replace-words/)
- [Word Search II (LC #212)](https://leetcode.com/problems/word-search-ii/)

## Related Patterns
- [Trie Operations](../../Patterns/31_Trie_Operations.md)

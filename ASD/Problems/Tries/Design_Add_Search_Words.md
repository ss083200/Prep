# Design Add and Search Words — LC #211

**Pattern:** Trie + DFS (Wildcard)  
**Difficulty:** Medium  
**Companies:** Amazon, Meta  
**Link:** [LeetCode #211](https://leetcode.com/problems/design-add-and-search-words-data-structure/)

---

## Problem Statement

Design a data structure supporting `addWord(word)` and `search(word)` where search can contain `.` matching any letter.

### Examples

```
addWord("bad"), addWord("dad"), addWord("mad")
search("pad") → false
search("bad") → true
search(".ad") → true  (matches bad, dad, mad)
search("b..") → true  (matches bad)
```

---

## 🔑 Hook
> "Trie for storage. On search, '.' means branch to ALL children (DFS). Regular chars follow single path. DFS handles wildcards naturally."

---

## Approach 1 — HashSet (Brute force for wildcard) — O(N × L) per search

Store words in set, check each word against pattern. Too slow.

---

## Approach 2 — Trie + DFS for wildcard — O(26^dots × L) ⭐

```cpp
struct TrieNode {
    TrieNode* children[26] = {};
    bool isEnd = false;
};

class WordDictionary {
    TrieNode* root;
    
public:
    WordDictionary() { root = new TrieNode(); }
    
    void addWord(string word) {
        TrieNode* node = root;
        for (char c : word) {
            int idx = c - 'a';
            if (!node->children[idx])
                node->children[idx] = new TrieNode();
            node = node->children[idx];
        }
        node->isEnd = true;
    }
    
    bool search(string word) {
        return dfs(root, word, 0);
    }
    
private:
    bool dfs(TrieNode* node, string& word, int idx) {
        if (!node) return false;
        if (idx == word.size()) return node->isEnd;
        
        char c = word[idx];
        
        if (c == '.') {
            // Wildcard: try ALL 26 children
            for (int i = 0; i < 26; i++) {
                if (node->children[i] && dfs(node->children[i], word, idx + 1))
                    return true;
            }
            return false;
        } else {
            // Regular char: follow single path
            return dfs(node->children[c - 'a'], word, idx + 1);
        }
    }
};
```

| Operation | Time | Space |
|-----------|------|-------|
| addWord | O(L) | O(L) new nodes |
| search (no dots) | O(L) | O(L) stack |
| search (with dots) | O(26^D × L) where D=dot count | O(L) stack |

---

## Visual Dry Run

```
After adding: "bad", "dad", "mad"

        root
       / | \
      b  d  m
      |  |  |
      a  a  a
      |  |  |
      d* d* d*

search(".ad"):
  '.' at root → try all children: b, d, m
    b → 'a' → match → 'd' → isEnd=true → FOUND ✓

search("b.."):
  'b' → follow b
    '.' → try all children of b's child: only 'a'
      'a' → '.' → try all children: only 'd'
        'd' → idx=3=end, isEnd=true → FOUND ✓
```

---

## Complexity Summary

| Approach | Time (search) | Space |
|----------|---------------|-------|
| HashSet brute | O(N × L) | O(N × L) |
| Trie + DFS | O(L) best, O(26^D × L) worst | O(total chars) |

---

## Similar Problems
- [Implement Trie (LC #208)](https://leetcode.com/problems/implement-trie-prefix-tree/)
- [Word Search II (LC #212)](https://leetcode.com/problems/word-search-ii/)

## Related Patterns
- [Trie Operations](../../Patterns/31_Trie_Operations.md)

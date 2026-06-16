# Replace Words — LC #648

**Pattern:** Trie Prefix Matching  
**Difficulty:** Medium  
**Companies:** Amazon  
**Link:** [LeetCode #648](https://leetcode.com/problems/replace-words/)

---

## Problem Statement

Given a list of `roots` (dictionary) and a sentence, replace each word with its shortest root (prefix). If no root matches, keep the word.

### Examples

```
Input: dictionary=["cat","bat","rat"], sentence="the cattle was rattled by the battery"
Output: "the cat was rat by the bat"
```

---

## 🔑 Hook
> "Build Trie from roots. For each word in sentence, traverse Trie — first time you hit an end-of-word node, that's the shortest root."

---

## Approach 1 — Brute Force (Check all roots) — O(W × D × L)

For each word, check all roots if they're a prefix.

```cpp
string replaceWords(vector<string>& dictionary, string sentence) {
    unordered_set<string> roots(dictionary.begin(), dictionary.end());
    istringstream iss(sentence);
    string word, result;
    
    while (iss >> word) {
        string prefix;
        bool found = false;
        for (int i = 1; i <= word.size(); i++) {
            prefix = word.substr(0, i);
            if (roots.count(prefix)) { found = true; break; }
        }
        if (!result.empty()) result += " ";
        result += found ? prefix : word;
    }
    return result;
}
```

| Time | Space |
|------|-------|
| O(W × L²) for substr checks | O(D × L) for set |

---

## Approach 2 — Trie — O(W × L) ⭐

```cpp
struct TrieNode {
    TrieNode* children[26] = {};
    bool isEnd = false;
};

string replaceWords(vector<string>& dictionary, string sentence) {
    // Build Trie from dictionary roots
    TrieNode* root = new TrieNode();
    for (auto& word : dictionary) {
        TrieNode* node = root;
        for (char c : word) {
            int idx = c - 'a';
            if (!node->children[idx])
                node->children[idx] = new TrieNode();
            node = node->children[idx];
        }
        node->isEnd = true;
    }
    
    // Process sentence
    istringstream iss(sentence);
    string word, result;
    
    while (iss >> word) {
        if (!result.empty()) result += " ";
        
        // Find shortest root for this word
        TrieNode* node = root;
        int i;
        for (i = 0; i < word.size(); i++) {
            int idx = word[i] - 'a';
            if (!node->children[idx]) break;  // No matching root
            node = node->children[idx];
            if (node->isEnd) { i++; break; }  // Found shortest root
        }
        
        result += node->isEnd ? word.substr(0, i) : word;
    }
    
    return result;
}
```

| Time | Space |
|------|-------|
| O(D×L + W×L) | O(D × L) for Trie |

---

## Complexity Summary

| Approach | Time | Space |
|----------|------|-------|
| Brute force | O(W × L²) | O(D × L) |
| Trie | O((D + W) × L) | O(D × L) |

---

## Similar Problems
- [Implement Trie (LC #208)](https://leetcode.com/problems/implement-trie-prefix-tree/)
- [Longest Word in Dictionary (LC #720)](https://leetcode.com/problems/longest-word-in-dictionary/)

## Related Patterns
- [Trie Operations](../../Patterns/31_Trie_Operations.md)

# Stream of Characters — LC #1032

**Pattern:** Reverse Trie  
**Difficulty:** Hard  
**Companies:** Google  
**Link:** [LeetCode #1032](https://leetcode.com/problems/stream-of-characters/)

---

## Problem Statement

Design a class that receives characters one by one and checks if any suffix of the received stream matches a word from a given list.

### Examples

```
StreamChecker sc(["cd","f","kl"]);
sc.query('a'); // false
sc.query('b'); // false
sc.query('c'); // false
sc.query('d'); // true (stream "abcd" ends with "cd")
sc.query('e'); // false
sc.query('f'); // true (ends with "f")
```

---

## 🔑 Hook
> "Store REVERSED words in Trie. On each query, search the reversed stream buffer against the Trie. This checks all suffixes efficiently."

---

## Approach 1 — Check all words each query — O(Q × W × L)

For each query, check if stream ends with any word. Too slow.

---

## Approach 2 — Reverse Trie — O(L per query) ⭐

```cpp
struct TrieNode {
    TrieNode* children[26] = {};
    bool isEnd = false;
};

class StreamChecker {
    TrieNode* root;
    deque<char> stream;  // Recent characters
    int maxLen;          // Max word length (don't need more history)
    
public:
    StreamChecker(vector<string>& words) {
        root = new TrieNode();
        maxLen = 0;
        
        // Insert REVERSED words into Trie
        for (auto& word : words) {
            maxLen = max(maxLen, (int)word.size());
            TrieNode* node = root;
            for (int i = word.size() - 1; i >= 0; i--) {
                int idx = word[i] - 'a';
                if (!node->children[idx])
                    node->children[idx] = new TrieNode();
                node = node->children[idx];
            }
            node->isEnd = true;
        }
    }
    
    bool query(char letter) {
        stream.push_front(letter);  // Add to front (most recent first)
        if (stream.size() > maxLen) stream.pop_back();  // Trim old chars
        
        // Search reversed Trie from most recent character
        TrieNode* node = root;
        for (char c : stream) {
            int idx = c - 'a';
            if (!node->children[idx]) return false;
            node = node->children[idx];
            if (node->isEnd) return true;  // Found matching word
        }
        return false;
    }
};
```

| Operation | Time | Space |
|-----------|------|-------|
| Constructor | O(W × L) | O(W × L) Trie |
| query | O(L) worst | O(L) stream buffer |

---

## Complexity Summary

| Approach | Time (per query) | Space |
|----------|-----------------|-------|
| Brute check | O(W × L) | O(stream length) |
| Reverse Trie | O(L) | O(W×L + L) |

## Related Patterns
- [Trie Operations](../../Patterns/31_Trie_Operations.md)

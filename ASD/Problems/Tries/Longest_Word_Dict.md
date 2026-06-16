# Longest Word in Dictionary — LC #720

**Pattern:** Trie + BFS/DFS  
**Difficulty:** Medium  
**Companies:** Amazon  
**Link:** [LeetCode #720](https://leetcode.com/problems/longest-word-in-dictionary/)

---

## Problem Statement

Given an array of strings `words`, find the longest word that can be built one character at a time by other words in the array. If multiple answers, return lexicographically smallest.

### Examples

```
Input: words = ["w","wo","wor","worl","world"]   Output: "world"
Input: words = ["a","banana","app","appl","ap","apply","apple"]   Output: "apple"
```

---

## 🔑 Hook
> "Build Trie, then BFS/DFS only through nodes that are end-of-word (each prefix must be a valid word). Longest valid path = answer."

---

## Approach 1 — Sort + HashSet — O(N × L²)

Sort words. A word is buildable if its prefix (minus last char) is already in our set.

```cpp
string longestWord(vector<string>& words) {
    sort(words.begin(), words.end());
    unordered_set<string> built = {""};
    string result;
    
    for (auto& word : words) {
        string prefix = word.substr(0, word.size() - 1);
        if (built.count(prefix)) {
            built.insert(word);
            if (word.size() > result.size()) result = word;
        }
    }
    return result;
}
```

| Time | Space |
|------|-------|
| O(N log N + N × L) | O(N × L) |

---

## Approach 2 — Trie + BFS — O(N × L) ⭐

```cpp
struct TrieNode {
    TrieNode* children[26] = {};
    bool isEnd = false;
    string word;
};

string longestWord(vector<string>& words) {
    TrieNode* root = new TrieNode();
    
    // Build Trie
    for (auto& w : words) {
        TrieNode* node = root;
        for (char c : w) {
            int idx = c - 'a';
            if (!node->children[idx])
                node->children[idx] = new TrieNode();
            node = node->children[idx];
        }
        node->isEnd = true;
        node->word = w;
    }
    
    // BFS: only follow children that are end-of-word
    string result;
    queue<TrieNode*> q;
    q.push(root);
    
    while (!q.empty()) {
        TrieNode* node = q.front(); q.pop();
        for (int i = 0; i < 26; i++) {
            if (node->children[i] && node->children[i]->isEnd) {
                q.push(node->children[i]);
                // Update result (BFS ensures we check shorter first,
                // iteration 0-25 ensures lexicographic order)
                if (node->children[i]->word.size() > result.size())
                    result = node->children[i]->word;
            }
        }
    }
    
    return result;
}
```

| Time | Space |
|------|-------|
| O(N × L) | O(N × L) Trie |

---

## Complexity Summary

| Approach | Time | Space |
|----------|------|-------|
| Sort + HashSet | O(N log N + N×L) | O(N×L) |
| Trie + BFS | O(N × L) | O(N × L) |

## Related Patterns
- [Trie Operations](../../Patterns/31_Trie_Operations.md)

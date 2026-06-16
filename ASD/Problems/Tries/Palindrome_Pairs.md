# Palindrome Pairs — LC #336

**Pattern:** Trie + Palindrome  
**Difficulty:** Hard  
**Companies:** Amazon, Google  
**Link:** [LeetCode #336](https://leetcode.com/problems/palindrome-pairs/)

---

## Problem Statement

Given a list of unique words, find all pairs `(i, j)` where `words[i] + words[j]` is a palindrome.

### Examples

```
Input: words = ["abcd","dcba","lls","s","sssll"]
Output: [[0,1],[1,0],[3,2],[2,4]]
  "abcddcba", "dcbaabcd", "slls", "llssssll"
```

---

## 🔑 Hook
> "For word[i]+word[j] to be palindrome: either j's reverse is a prefix of i (remaining suffix is palindrome), or i's reverse is a suffix of j. Trie of reversed words enables efficient prefix matching."

---

## Approach 1 — Brute Force — O(N² × L)

Check all pairs, verify palindrome.

```cpp
vector<vector<int>> palindromePairs(vector<string>& words) {
    vector<vector<int>> result;
    for (int i = 0; i < words.size(); i++)
        for (int j = 0; j < words.size(); j++) {
            if (i == j) continue;
            string s = words[i] + words[j];
            if (isPalin(s)) result.push_back({i, j});
        }
    return result;
}
```

| Time | Space |
|------|-------|
| O(N² × L) | O(L) |

---

## Approach 2 — HashMap of Reverses — O(N × L²) ⭐

**Idea:** For each word, check all possible splits. If left part's reverse exists in map AND right part is palindrome → valid pair.

```cpp
vector<vector<int>> palindromePairs(vector<string>& words) {
    unordered_map<string, int> map;
    for (int i = 0; i < words.size(); i++) {
        string rev = words[i];
        reverse(rev.begin(), rev.end());
        map[rev] = i;
    }
    
    vector<vector<int>> result;
    
    for (int i = 0; i < words.size(); i++) {
        string& w = words[i];
        
        for (int j = 0; j <= w.size(); j++) {
            string left = w.substr(0, j);
            string right = w.substr(j);
            
            // Case 1: left matches reverse of another word, right is palindrome
            // → other_word + w is palindrome
            if (map.count(left) && map[left] != i && isPalin(right)) {
                result.push_back({i, map[left]});
            }
            
            // Case 2: right matches reverse of another word, left is palindrome
            // → w + other_word is palindrome
            if (j > 0 && map.count(right) && map[right] != i && isPalin(left)) {
                result.push_back({map[right], i});
            }
        }
    }
    
    return result;
}

bool isPalin(string& s) {
    int l = 0, r = s.size() - 1;
    while (l < r) if (s[l++] != s[r--]) return false;
    return true;
}
```

| Time | Space |
|------|-------|
| O(N × L²) | O(N × L) |

---

## Approach 3 — Trie of Reversed Words — O(N × L²)

Build Trie from reversed words. For each word, traverse Trie and check palindrome conditions at each node.

```cpp
struct TrieNode {
    TrieNode* children[26] = {};
    int wordIdx = -1;          // Index if this is end of a word
    vector<int> palindromes;   // Indices whose remaining suffix is palindrome
};

class Solution {
public:
    vector<vector<int>> palindromePairs(vector<string>& words) {
        TrieNode* root = new TrieNode();
        
        // Insert reversed words into Trie
        for (int i = 0; i < words.size(); i++) {
            TrieNode* node = root;
            string rev = words[i];
            reverse(rev.begin(), rev.end());
            
            for (int j = 0; j < rev.size(); j++) {
                // If remaining suffix is palindrome, record it
                if (isPalin(rev, j, rev.size() - 1))
                    node->palindromes.push_back(i);
                    
                int idx = rev[j] - 'a';
                if (!node->children[idx])
                    node->children[idx] = new TrieNode();
                node = node->children[idx];
            }
            node->wordIdx = i;
            node->palindromes.push_back(i);  // Empty suffix is palindrome
        }
        
        // Search
        vector<vector<int>> result;
        for (int i = 0; i < words.size(); i++) {
            TrieNode* node = root;
            for (int j = 0; j < words[i].size(); j++) {
                // Word[i] is longer: check if remaining is palindrome
                if (node->wordIdx >= 0 && node->wordIdx != i 
                    && isPalin(words[i], j, words[i].size() - 1))
                    result.push_back({i, node->wordIdx});
                
                int idx = words[i][j] - 'a';
                if (!node->children[idx]) { node = nullptr; break; }
                node = node->children[idx];
            }
            
            if (!node) continue;
            
            // Reversed word is longer: palindrome suffixes stored in node
            for (int k : node->palindromes) {
                if (k != i) result.push_back({i, k});
            }
        }
        
        return result;
    }
    
    bool isPalin(string& s, int l, int r) {
        while (l < r) if (s[l++] != s[r--]) return false;
        return true;
    }
};
```

| Time | Space |
|------|-------|
| O(N × L²) | O(N × L) Trie |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute force | O(N² × L) | O(L) | Check all pairs |
| HashMap | O(N × L²) | O(N × L) | Split + reverse lookup |
| Trie | O(N × L²) | O(N × L) | Reversed Trie |

---

## Similar Problems
- [Longest Palindromic Substring (LC #5)](https://leetcode.com/problems/longest-palindromic-substring/)
- [Shortest Palindrome (LC #214)](https://leetcode.com/problems/shortest-palindrome/)

## Related Patterns
- [Trie Operations](../../Patterns/31_Trie_Operations.md)

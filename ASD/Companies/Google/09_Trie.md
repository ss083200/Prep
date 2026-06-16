# Google — Trie / Prefix Tree (10 Problems)

---

## Core Template: Trie Implementation

```cpp
struct TrieNode {
    TrieNode* children[26] = {};
    bool isEnd = false;
    int count = 0;  // Optional: prefix count
};

class Trie {
    TrieNode* root;
public:
    Trie() : root(new TrieNode()) {}
    
    void insert(string& word) {
        TrieNode* node = root;
        for (char c : word) {
            if (!node->children[c-'a']) node->children[c-'a'] = new TrieNode();
            node = node->children[c-'a'];
            node->count++;
        }
        node->isEnd = true;
    }
    
    bool search(string& word) {
        TrieNode* node = traverse(word);
        return node && node->isEnd;
    }
    
    bool startsWith(string& prefix) {
        return traverse(prefix) != nullptr;
    }
    
    TrieNode* traverse(string& s) {
        TrieNode* node = root;
        for (char c : s) {
            if (!node->children[c-'a']) return nullptr;
            node = node->children[c-'a'];
        }
        return node;
    }
};
```

```
╔══════════════════════════════════════════════════════════════════╗
║  WHY Trie?                                                       ║
║                                                                  ║
║  • Prefix lookup in O(L) regardless of dictionary size          ║
║  • HashSet can do exact match O(L), but NOT prefix queries      ║
║  • Trie enables: autocomplete, prefix counting, wildcard search ║
║                                                                  ║
║  Structure for ["app", "apple", "apt", "bat"]:                  ║
║                                                                  ║
║       root                                                       ║
║      /    \                                                      ║
║     a      b                                                     ║
║     |      |                                                     ║
║     p      a                                                     ║
║    / \     |                                                     ║
║   p   t*  t*                                                    ║
║   |                                                              ║
║   l                                                              ║
║   |                                                              ║
║   e*     (* = word end)                                         ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Problem 1: Word Search II (LC #212) ⭐⭐⭐⭐⭐

**Frequency:** Top Trie problem at Google

### Problem
Given a 2D board and a list of words, find all words on the board (adjacent cells, no reuse).

### Intuition
> "Naive: run Word Search I for each word → O(words × M×N × 4^L). Optimized: build Trie from words, then single DFS on board following Trie paths. Prune: if current path not in Trie, stop."

```cpp
struct TrieNode {
    TrieNode* children[26] = {};
    string word = "";  // Store complete word at leaf
};

class Solution {
public:
    vector<string> findWords(vector<vector<char>>& board, vector<string>& words) {
        TrieNode* root = new TrieNode();
        for (auto& w : words) {
            TrieNode* node = root;
            for (char c : w) {
                if (!node->children[c-'a']) node->children[c-'a'] = new TrieNode();
                node = node->children[c-'a'];
            }
            node->word = w;
        }
        
        vector<string> result;
        for (int i = 0; i < board.size(); i++)
            for (int j = 0; j < board[0].size(); j++)
                dfs(board, i, j, root, result);
        return result;
    }
    
    void dfs(vector<vector<char>>& board, int i, int j, TrieNode* node, vector<string>& result) {
        if (i<0||i>=board.size()||j<0||j>=board[0].size()||board[i][j]=='#') return;
        char c = board[i][j];
        if (!node->children[c-'a']) return;  // Trie prune
        node = node->children[c-'a'];
        
        if (!node->word.empty()) {
            result.push_back(node->word);
            node->word = "";  // Avoid duplicates
        }
        
        board[i][j] = '#';  // Mark visited
        dfs(board,i+1,j,node,result); dfs(board,i-1,j,node,result);
        dfs(board,i,j+1,node,result); dfs(board,i,j-1,node,result);
        board[i][j] = c;    // Restore
    }
};
```

| Time: O(M×N × 4^L) | Space: O(total chars in words) |

**Optimization:** After finding all words through a path, prune dead Trie branches.

---

## Problem 2: Design Add and Search Words (LC #211) ⭐⭐⭐⭐

### Problem
Implement `addWord(word)` and `search(word)` where search can contain `.` (matches any letter).

### Intuition
> "Standard Trie insert. For search with '.': at each '.', try ALL 26 children recursively."

```cpp
class WordDictionary {
    struct TrieNode {
        TrieNode* children[26] = {};
        bool isEnd = false;
    };
    TrieNode* root;
    
public:
    WordDictionary() : root(new TrieNode()) {}
    
    void addWord(string word) {
        TrieNode* node = root;
        for (char c : word) {
            if (!node->children[c-'a']) node->children[c-'a'] = new TrieNode();
            node = node->children[c-'a'];
        }
        node->isEnd = true;
    }
    
    bool search(string word) { return dfs(word, 0, root); }
    
    bool dfs(string& word, int idx, TrieNode* node) {
        if (!node) return false;
        if (idx == word.size()) return node->isEnd;
        
        if (word[idx] == '.') {
            for (int i = 0; i < 26; i++)
                if (dfs(word, idx+1, node->children[i])) return true;
            return false;
        }
        return dfs(word, idx+1, node->children[word[idx]-'a']);
    }
};
```

---

## Problem 3: Implement Trie (LC #208) ⭐⭐⭐

**Foundation — asked as warm-up**

```cpp
class Trie {
    struct TrieNode { TrieNode* children[26] = {}; bool isEnd = false; };
    TrieNode* root;
public:
    Trie() : root(new TrieNode()) {}
    
    void insert(string word) {
        TrieNode* node = root;
        for (char c : word) { if (!node->children[c-'a']) node->children[c-'a'] = new TrieNode(); node = node->children[c-'a']; }
        node->isEnd = true;
    }
    
    bool search(string word) {
        TrieNode* node = root;
        for (char c : word) { if (!node->children[c-'a']) return false; node = node->children[c-'a']; }
        return node->isEnd;
    }
    
    bool startsWith(string prefix) {
        TrieNode* node = root;
        for (char c : prefix) { if (!node->children[c-'a']) return false; node = node->children[c-'a']; }
        return true;
    }
};
```

---

## Problem 4: Word Break (LC #139) — Trie approach ⭐⭐⭐⭐

### Intuition
> "Build Trie from dictionary. DP where dp[i] = can s[0..i-1] be segmented. For each dp[i] = true, walk the Trie from position i. When you hit a word end, mark that position as true."

```cpp
bool wordBreak(string s, vector<string>& wordDict) {
    TrieNode* root = new TrieNode();
    for (auto& w : wordDict) {
        TrieNode* node = root;
        for (char c : w) { if (!node->children[c-'a']) node->children[c-'a'] = new TrieNode(); node = node->children[c-'a']; }
        node->isEnd = true;
    }
    
    int n = s.size();
    vector<bool> dp(n + 1, false);
    dp[0] = true;
    
    for (int i = 0; i < n; i++) {
        if (!dp[i]) continue;
        TrieNode* node = root;
        for (int j = i; j < n; j++) {
            if (!node->children[s[j]-'a']) break;
            node = node->children[s[j]-'a'];
            if (node->isEnd) dp[j+1] = true;
        }
    }
    return dp[n];
}
```

---

## Problem 5: Design Search Autocomplete System (LC #642) ⭐⭐⭐⭐⭐

**Classic Google problem** — autocomplete is literally what Google does

### Intuition
> "Trie where each node stores top-3 sentences passing through it. On input: traverse Trie, return stored top-3."

```cpp
class AutocompleteSystem {
    struct TrieNode {
        TrieNode* children[27] = {};  // 26 letters + space
        vector<pair<int,string>> top3;  // (-freq, sentence)
    };
    TrieNode* root;
    TrieNode* curr;
    string input;
    unordered_map<string, int> freq;
    
    int idx(char c) { return c == ' ' ? 26 : c - 'a'; }
    
    void insertAll(string& sentence) {
        TrieNode* node = root;
        for (char c : sentence) {
            if (!node->children[idx(c)]) node->children[idx(c)] = new TrieNode();
            node = node->children[idx(c)];
            updateTop3(node, sentence);
        }
    }
    
    void updateTop3(TrieNode* node, string& sentence) {
        // Remove old entry if exists, add new, keep only top 3
        auto& v = node->top3;
        for (auto it = v.begin(); it != v.end(); it++)
            if (it->second == sentence) { v.erase(it); break; }
        v.push_back({-freq[sentence], sentence});
        sort(v.begin(), v.end());
        if (v.size() > 3) v.resize(3);
    }
    
public:
    AutocompleteSystem(vector<string>& sentences, vector<int>& times) {
        root = new TrieNode(); curr = root;
        for (int i = 0; i < sentences.size(); i++) {
            freq[sentences[i]] = times[i];
            insertAll(sentences[i]);
        }
    }
    
    vector<string> input(char c) {
        if (c == '#') {
            freq[input]++;
            insertAll(input);
            input = ""; curr = root;
            return {};
        }
        input += c;
        if (curr) curr = curr->children[idx(c)];
        if (!curr) return {};
        vector<string> result;
        for (auto& [f, s] : curr->top3) result.push_back(s);
        return result;
    }
};
```

---

## Problem 6: Replace Words (LC #648) ⭐⭐⭐

### Intuition
> "Build Trie from dictionary roots. For each word in sentence, traverse Trie — if you hit a word end, that's the shortest root (replace). Otherwise keep original."

```cpp
string replaceWords(vector<string>& dictionary, string sentence) {
    TrieNode* root = new TrieNode();
    for (auto& word : dictionary) {
        TrieNode* node = root;
        for (char c : word) { if (!node->children[c-'a']) node->children[c-'a'] = new TrieNode(); node = node->children[c-'a']; }
        node->isEnd = true;
    }
    
    istringstream ss(sentence);
    string word, result;
    while (ss >> word) {
        TrieNode* node = root;
        string prefix;
        bool found = false;
        for (char c : word) {
            if (!node->children[c-'a'] || node->isEnd) break;
            node = node->children[c-'a'];
            prefix += c;
            if (node->isEnd) { found = true; break; }
        }
        if (!result.empty()) result += " ";
        result += found ? prefix : word;
    }
    return result;
}
```

---

## Problem 7: Maximum XOR of Two Numbers (LC #421) ⭐⭐⭐⭐⭐

### Intuition
> "Binary Trie (bit by bit from MSB). For each number, greedily take the OPPOSITE bit at each level to maximize XOR."

```
╔══════════════════════════════════════════════════════════════╗
║  To maximize XOR, at each bit position we want DIFFERENT bits║
║                                                              ║
║  For number 5 (101), at each bit:                           ║
║    Bit 2: we have 1, want path with 0 (XOR gives 1)        ║
║    Bit 1: we have 0, want path with 1                       ║
║    Bit 0: we have 1, want path with 0                       ║
║                                                              ║
║  Binary Trie stores all numbers by their bits.              ║
║  For each number, traverse greedily picking opposite bits.  ║
╚══════════════════════════════════════════════════════════════╝
```

```cpp
struct BitTrieNode { BitTrieNode* children[2] = {}; };

int findMaximumXOR(vector<int>& nums) {
    BitTrieNode* root = new BitTrieNode();
    
    // Insert all numbers (32-bit)
    for (int num : nums) {
        BitTrieNode* node = root;
        for (int i = 31; i >= 0; i--) {
            int bit = (num >> i) & 1;
            if (!node->children[bit]) node->children[bit] = new BitTrieNode();
            node = node->children[bit];
        }
    }
    
    // For each number, find max XOR
    int maxXor = 0;
    for (int num : nums) {
        BitTrieNode* node = root;
        int xorVal = 0;
        for (int i = 31; i >= 0; i--) {
            int bit = (num >> i) & 1;
            int want = 1 - bit;  // Opposite bit
            if (node->children[want]) { xorVal |= (1 << i); node = node->children[want]; }
            else node = node->children[bit];
        }
        maxXor = max(maxXor, xorVal);
    }
    return maxXor;
}
```

| Time: O(N × 32) | Space: O(N × 32) |

---

## Problem 8: Palindrome Pairs (LC #336) ⭐⭐⭐⭐⭐

### Intuition
> "Insert REVERSED words into Trie. For each word, traverse Trie. Case 1: word is longer than Trie word — check if remaining suffix is palindrome. Case 2: Trie word is longer — check if remaining Trie path is palindrome."

```cpp
vector<vector<int>> palindromePairs(vector<string>& words) {
    unordered_map<string, int> wordMap;
    for (int i = 0; i < words.size(); i++) wordMap[words[i]] = i;
    
    vector<vector<int>> result;
    for (int i = 0; i < words.size(); i++) {
        string word = words[i];
        for (int j = 0; j <= word.size(); j++) {
            string left = word.substr(0, j), right = word.substr(j);
            
            // If left is palindrome, check if reverse(right) exists
            if (isPalin(left)) {
                string rev = right; reverse(rev.begin(), rev.end());
                if (wordMap.count(rev) && wordMap[rev] != i)
                    result.push_back({wordMap[rev], i});
            }
            // If right is palindrome, check if reverse(left) exists
            if (!right.empty() && isPalin(right)) {
                string rev = left; reverse(rev.begin(), rev.end());
                if (wordMap.count(rev) && wordMap[rev] != i)
                    result.push_back({i, wordMap[rev]});
            }
        }
    }
    return result;
}

bool isPalin(string& s) {
    int l = 0, r = s.size()-1;
    while (l < r) if (s[l++] != s[r--]) return false;
    return true;
}
```

---

## Problem 9: Stream of Characters (LC #1032) ⭐⭐⭐⭐

### Intuition
> "Insert words REVERSED into Trie. On each new char, search the Trie backward through recent chars. If any word ends → return true."

```cpp
class StreamChecker {
    struct TrieNode { TrieNode* children[26] = {}; bool isEnd = false; };
    TrieNode* root;
    string stream;
    
public:
    StreamChecker(vector<string>& words) {
        root = new TrieNode();
        for (auto& w : words) {
            TrieNode* node = root;
            for (int i = w.size()-1; i >= 0; i--) {
                if (!node->children[w[i]-'a']) node->children[w[i]-'a'] = new TrieNode();
                node = node->children[w[i]-'a'];
            }
            node->isEnd = true;
        }
    }
    
    bool query(char letter) {
        stream += letter;
        TrieNode* node = root;
        for (int i = stream.size()-1; i >= 0; i--) {
            if (!node->children[stream[i]-'a']) return false;
            node = node->children[stream[i]-'a'];
            if (node->isEnd) return true;
        }
        return false;
    }
};
```

---

## Problem 10: Search Suggestions System (LC #1268) ⭐⭐⭐⭐

**Google autocomplete** — directly relevant

### Intuition
> "Build Trie. At each node, store up to 3 lexicographically smallest words passing through it. For each prefix typed, return stored suggestions."

```cpp
vector<vector<string>> suggestedProducts(vector<string>& products, string searchWord) {
    sort(products.begin(), products.end());
    
    struct TrieNode {
        TrieNode* children[26] = {};
        vector<string> suggestions;
    };
    
    TrieNode* root = new TrieNode();
    for (auto& p : products) {
        TrieNode* node = root;
        for (char c : p) {
            if (!node->children[c-'a']) node->children[c-'a'] = new TrieNode();
            node = node->children[c-'a'];
            if (node->suggestions.size() < 3) node->suggestions.push_back(p);
        }
    }
    
    vector<vector<string>> result;
    TrieNode* node = root;
    bool broken = false;
    for (char c : searchWord) {
        if (!broken && node->children[c-'a']) {
            node = node->children[c-'a'];
            result.push_back(node->suggestions);
        } else {
            broken = true;
            result.push_back({});
        }
    }
    return result;
}
```

---

## 🧠 When to Use Trie vs HashMap

| Scenario | Trie | HashMap |
|----------|------|---------|
| Prefix queries ("starts with") | ✅ O(L) | ❌ O(N×L) |
| Exact match only | Works but overkill | ✅ O(L) |
| Autocomplete / suggestions | ✅ | ❌ |
| Wildcard search (`.` = any char) | ✅ | ❌ |
| XOR maximization | ✅ (Binary Trie) | ❌ |
| Dictionary with many shared prefixes | ✅ space efficient | ❌ |
| Small dictionary, exact lookups | Overkill | ✅ |

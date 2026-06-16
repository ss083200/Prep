# Word Search II — LC #212

**Pattern:** Trie + Backtracking  
**Difficulty:** Hard  
**Companies:** Amazon, Google, Microsoft  
**Link:** [LeetCode #212](https://leetcode.com/problems/word-search-ii/)

---

## Problem Statement

Given an `m x n` board of characters and a list of `words`, return all words found on the board. Each word must be formed from adjacent cells, each cell used at most once per word.

### Examples

```
Input: board = [["o","a","a","n"],["e","t","a","e"],["i","h","k","r"],["i","f","l","v"]]
       words = ["oath","pea","eat","rain"]
Output: ["eat","oath"]
```

---

## 🔑 Hook
> "Build Trie from words. DFS on board while traversing Trie simultaneously. If Trie node has no children left, prune it (backtrack optimization)."

---

## Approach 1 — Naive (Word Search for each word) — O(W × M×N × 3^L)

Run LC#79 Word Search for each word separately. Very slow for large word lists.

```cpp
// Reuse Word Search (LC#79) for each word
vector<string> findWords(vector<vector<char>>& board, vector<string>& words) {
    vector<string> result;
    for (auto& word : words) {
        if (exist(board, word)) result.push_back(word);
    }
    return result;
}
```

| Time | Space |
|------|-------|
| O(W × M×N × 3^L) | O(L) per word |

---

## Approach 2 — Trie + DFS — O(M×N × 3^L) ⭐ OPTIMAL

**Idea:** 
1. Build Trie from all words
2. Start DFS from every cell
3. Traverse Trie alongside board DFS
4. When Trie node has a complete word → add to result
5. **Prune:** Remove Trie leaf nodes after finding words (avoids re-searching)

```cpp
struct TrieNode {
    TrieNode* children[26] = {};
    string* word = nullptr;  // Points to word if this is end
    int childCount = 0;
};

class Solution {
public:
    vector<string> findWords(vector<vector<char>>& board, vector<string>& words) {
        // Build Trie
        TrieNode root;
        for (auto& w : words) {
            TrieNode* node = &root;
            for (char c : w) {
                int idx = c - 'a';
                if (!node->children[idx]) {
                    node->children[idx] = new TrieNode();
                    node->childCount++;
                }
                node = node->children[idx];
            }
            node->word = &w;
        }
        
        vector<string> result;
        int m = board.size(), n = board[0].size();
        
        for (int i = 0; i < m; i++)
            for (int j = 0; j < n; j++)
                dfs(board, i, j, &root, result);
        
        return result;
    }
    
private:
    void dfs(vector<vector<char>>& board, int r, int c, 
             TrieNode* node, vector<string>& result) {
        int m = board.size(), n = board[0].size();
        if (r < 0 || r >= m || c < 0 || c >= n) return;
        
        char ch = board[r][c];
        if (ch == '#' || !node->children[ch - 'a']) return;
        
        TrieNode* next = node->children[ch - 'a'];
        
        // Found a word
        if (next->word) {
            result.push_back(*next->word);
            next->word = nullptr;  // Avoid duplicate
        }
        
        // DFS in 4 directions
        board[r][c] = '#';  // Mark visited
        dfs(board, r+1, c, next, result);
        dfs(board, r-1, c, next, result);
        dfs(board, r, c+1, next, result);
        dfs(board, r, c-1, next, result);
        board[r][c] = ch;   // Restore
        
        // Pruning: remove leaf nodes (optimization)
        if (next->childCount == 0 && !next->word) {
            delete next;
            node->children[ch - 'a'] = nullptr;
            node->childCount--;
        }
    }
};
```

| Time | Space |
|------|-------|
| O(M × N × 3^L) | O(W × L) for Trie |

---

## Complexity Summary

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Naive per-word | O(W × M×N × 3^L) | O(L) | Too slow |
| Trie + DFS | O(M×N × 3^L) | O(W×L) | Trie prunes shared prefixes |

---

## Similar Problems
- [Word Search (LC #79)](https://leetcode.com/problems/word-search/)
- [Implement Trie (LC #208)](https://leetcode.com/problems/implement-trie-prefix-tree/)

## Related Patterns
- [Trie Operations](../../Patterns/31_Trie_Operations.md)
- [Backtracking Grid/Board](../../Patterns/34_Backtracking_Grid_Board.md)

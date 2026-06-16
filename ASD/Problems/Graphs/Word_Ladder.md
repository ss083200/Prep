# Word Ladder — LC #127

**Pattern:** BFS  
**Difficulty:** Hard  
**Companies:** Amazon, Google, Meta  
**Link:** [LeetCode #127](https://leetcode.com/problems/word-ladder/)

---

## Problem Statement

Given two words `beginWord` and `endWord`, and a dictionary `wordList`, return the number of words in the shortest transformation sequence from `beginWord` to `endWord` (or 0 if impossible).

Rules:
- Only one letter can be changed at a time
- Each transformed word must exist in the word list

### Examples

**Example 1:**
```
Input:  beginWord = "hit", endWord = "cog", wordList = ["hot","dot","dog","lot","log","cog"]
Output: 5
Explanation: "hit" → "hot" → "dot" → "dog" → "cog"
```

**Example 2:**
```
Input:  beginWord = "hit", endWord = "cog", wordList = ["hot","dot","dog","lot","log"]
Output: 0 (endWord not in wordList)
```

### Constraints
- `1 <= beginWord.length <= 10`
- `endWord.length == beginWord.length`
- `1 <= wordList.length <= 5000`
- All words are same length, lowercase English letters

---

## Intuition

> **🔑 Hook: "BFS on an implicit graph where nodes are words and edges connect words differing by one letter. BFS gives shortest path."**

Each word is a node. An edge exists between two words if they differ by exactly one character. We want the shortest path from `beginWord` to `endWord` → BFS!

```
╔═══════════════════════════════════════════════════════════════════╗
║  WORD GRAPH — BFS SHORTEST PATH                                   ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  hit → hot → dot → dog → cog                                    ║
║              ↘             ↗                                      ║
║               lot → log                                           ║
║                                                                   ║
║  BFS from "hit":                                                 ║
║  Level 1: {hit}                                                  ║
║  Level 2: {hot}                                                  ║
║  Level 3: {dot, lot}                                             ║
║  Level 4: {dog, log}                                             ║
║  Level 5: {cog}  ← FOUND! Answer = 5                            ║
║                                                                   ║
║  ─────────────────────────────────────────────────────────────── ║
║                                                                   ║
║  Finding neighbors efficiently:                                  ║
║  For "hot" (3 chars): try all 26 replacements at each position   ║
║    ?ot: aot, bot, ... dot ✓, ... lot ✓, ... zot                ║
║    h?t: hat, hbt, ... hit(visited), ... hzt                     ║
║    ho?: hoa, hob, ... hog, ... hoz                               ║
║                                                                   ║
║  Using wildcard patterns (optimization for large dicts):         ║
║    "hot" → patterns: "*ot", "h*t", "ho*"                       ║
║    Pre-build: pattern → [list of words matching it]             ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Approach 1 — BFS with char replacement (Simple)

```cpp
int ladderLength(string beginWord, string endWord, vector<string>& wordList) {
    unordered_set<string> dict(wordList.begin(), wordList.end());
    
    if (dict.find(endWord) == dict.end()) return 0;
    
    queue<string> q;
    q.push(beginWord);
    dict.erase(beginWord);  // Mark as visited
    int level = 1;
    
    while (!q.empty()) {
        int size = q.size();
        
        for (int i = 0; i < size; i++) {
            string word = q.front(); q.pop();
            
            // Try changing each character to a-z
            for (int j = 0; j < word.size(); j++) {
                char original = word[j];
                
                for (char c = 'a'; c <= 'z'; c++) {
                    if (c == original) continue;
                    word[j] = c;
                    
                    if (word == endWord) return level + 1;
                    
                    if (dict.count(word)) {
                        q.push(word);
                        dict.erase(word);  // Mark visited (remove from dict)
                    }
                }
                
                word[j] = original;  // Restore
            }
        }
        
        level++;
    }
    
    return 0;  // endWord not reachable
}
```

## Approach 2 — Bidirectional BFS (Faster)

```cpp
int ladderLength(string beginWord, string endWord, vector<string>& wordList) {
    unordered_set<string> dict(wordList.begin(), wordList.end());
    if (!dict.count(endWord)) return 0;
    
    unordered_set<string> front = {beginWord};
    unordered_set<string> back = {endWord};
    int level = 1;
    
    while (!front.empty() && !back.empty()) {
        // Always expand the smaller frontier
        if (front.size() > back.size()) swap(front, back);
        
        unordered_set<string> nextFront;
        
        for (string word : front) {
            for (int i = 0; i < word.size(); i++) {
                char orig = word[i];
                for (char c = 'a'; c <= 'z'; c++) {
                    word[i] = c;
                    
                    if (back.count(word)) return level + 1;  // Frontiers meet!
                    
                    if (dict.count(word)) {
                        nextFront.insert(word);
                        dict.erase(word);
                    }
                }
                word[i] = orig;
            }
        }
        
        front = nextFront;
        level++;
    }
    
    return 0;
}
```

---

## Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| BFS | O(N × M × 26) | O(N × M) | N=words, M=word length |
| Bidirectional BFS | O(N × M × 26) | O(N × M) | ~2× faster in practice |

Where N = number of words in dictionary, M = length of each word.

---

## Similar Problems
- [Word Ladder II (LC #126)](https://leetcode.com/problems/word-ladder-ii/) — find all shortest paths
- [Minimum Genetic Mutation (LC #433)](https://leetcode.com/problems/minimum-genetic-mutation/)

## Related Patterns
- [Graph BFS/DFS](../../Patterns/19_Graph_BFS_DFS.md)

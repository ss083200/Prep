# First Non-Repeating Character in Stream — GFG

**Pattern:** Queue + Hash  
**Difficulty:** Medium  
**Companies:** Amazon, Microsoft  
**Link:** [GFG](https://www.geeksforgeeks.org/problems/first-non-repeating-character-in-a-stream1702/1)

---

## Problem Statement

Given stream of characters, find first non-repeating character at each point. Return '#' if none exists.

---

## 🔑 Hook
> "Queue holds candidates in order. Frequency map tracks counts. Pop from front while freq > 1. Front of queue = answer."

---

## Approach 1 — Scan Array Each Time — O(N × 26)

For each new character, scan frequency array and find first with count 1.

---

## Approach 2 — Queue + Frequency — O(N) ⭐

```cpp
string firstNonRepeating(string& stream) {
    queue<char> q;
    int freq[26] = {};
    string result;
    
    for (char ch : stream) {
        freq[ch - 'a']++;
        q.push(ch);
        
        // Pop from front while character has repeated
        while (!q.empty() && freq[q.front() - 'a'] > 1)
            q.pop();
        
        result += q.empty() ? '#' : q.front();
    }
    return result;
}
```

| Time | Space |
|------|-------|
| O(N) amortized | O(N) for queue (at most 26 unique) |

---

## Why Queue Works

- Queue maintains insertion order (FIFO).
- We only care about the FIRST non-repeating → front of queue.
- Characters popped are never needed again (they've repeated).

## Related Patterns
- [Hashing](../../Patterns/05_Hashing.md)

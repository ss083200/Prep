# Substring with Concatenation of All Words — LC #30

**Pattern:** Fixed Sliding Window + Hashing  
**Difficulty:** Hard  
**Companies:** Amazon, Google  
**Link:** [LeetCode #30](https://leetcode.com/problems/substring-with-concatenation-of-all-words/)

---

## Problem Statement

You are given a string `s` and an array of strings `words`. All the strings of `words` are of the **same length**.

A **concatenated string** is a string that exactly contains all the strings of any permutation of `words` concatenated.

Return an array of the starting indices of all the concatenated substrings in `s`. You can return the answer in **any order**.

### Examples

**Example 1:**
```
Input: s = "barfoothefoobarman", words = ["foo","bar"]
Output: [0, 9]
Explanation:
- Substring starting at 0: "barfoo" = "bar" + "foo" → permutation of words ✓
- Substring starting at 9: "foobar" = "foo" + "bar" → permutation of words ✓
```

**Example 2:**
```
Input: s = "wordgoodgoodgoodbestword", words = ["word","good","best","word"]
Output: []
Explanation: No substring of length 16 is a concatenation of all 4 words.
```

**Example 3:**
```
Input: s = "barfoofoobarthefoobarman", words = ["bar","foo","the"]
Output: [6, 9, 12]
```

### Constraints
- `1 <= s.length <= 10⁴`
- `1 <= words.length <= 5000`
- `1 <= words[i].length <= 30`

---

## Intuition

Since all words have the **same length** (`wordLen`), the target window has a fixed size = `wordLen × numWords`. We need to check if this window contains each word exactly the right number of times (matching the `words` multiset).

**Naive approach:** For each starting index, extract `numWords` chunks and compare to the required frequency map. This is O(N × numWords × wordLen).

**Optimized approach:** Sliding window at the **word level**. Key insight: try each starting offset in `[0, wordLen)`. For each offset, slide a word-level window:
- Move right by one word at a time.
- If the word is valid, add it to `seen` map.
- If over-counted, shrink from left until valid.
- If the word isn't in `words` at all, reset the window.
- When `count == numWords`, record the start index.

---

## Optimal — O(N × wordLen) time

```cpp
vector<int> findSubstring(string s, vector<string>& words) {
    vector<int> res;
    if (words.empty() || s.empty()) return res;
    int wordLen = words[0].size(), numWords = words.size();
    int windowLen = wordLen * numWords;
    unordered_map<string, int> wordCount;
    for (auto& w : words) wordCount[w]++;

    for (int offset = 0; offset < wordLen; offset++) {
        unordered_map<string, int> seen;
        int count = 0, l = offset;
        for (int r = offset; r + wordLen <= (int)s.size(); r += wordLen) {
            string w = s.substr(r, wordLen);
            if (wordCount.count(w)) {
                seen[w]++;
                count++;
                while (seen[w] > wordCount[w]) {     // over-counted
                    string lw = s.substr(l, wordLen);
                    seen[lw]--;
                    count--;
                    l += wordLen;
                }
                if (count == numWords) res.push_back(l);
            } else {
                seen.clear();   // invalid word breaks the chain
                count = 0;
                l = r + wordLen;
            }
        }
    }
    return res;
}
```

### Dry Run
```
s = "barfoothefoobarman", words = ["foo","bar"]
wordLen=3, numWords=2, windowLen=6
wordCount = {foo:1, bar:1}

offset=0:
  r=0: w="bar" ✓, seen={bar:1}, count=1
  r=3: w="foo" ✓, seen={bar:1,foo:1}, count=2 == numWords → res=[0]
  r=6: w="the" ✗ → reset. l=9, count=0
  r=9: w="foo" ✓, seen={foo:1}, count=1
  r=12: w="bar" ✓, seen={foo:1,bar:1}, count=2 → res=[0,9]
  r=15: w="man" ✗ → reset.

offset=1, offset=2: no valid concatenations found.

Result: [0, 9] ✓
```

### Why loop over offsets?
Words can start at any alignment. By trying each offset in `[0, wordLen)`, we cover all possible starting positions without missing any.

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Optimal | O(N × wordLen) | O(numWords) |

The outer loop runs `wordLen` times. The inner loop processes ~`N/wordLen` words per offset. Total = O(N) per offset × `wordLen` offsets... but substr is O(wordLen), so total = O(N × wordLen).

---

## Similar Problems
- Minimum Window Substring (LC #76)
- Find All Anagrams in a String (LC #438)

---

## Related Patterns
- [Sliding Window](../../Patterns/02_Sliding_Window.md)
- Minimum Window Substring (LC #76)
- Find All Anagrams in a String (LC #438)

---

## Related Patterns
- [Sliding Window](../../Patterns/02_Sliding_Window.md)

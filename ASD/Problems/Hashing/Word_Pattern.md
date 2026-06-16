# Word Pattern — LC #290

**Pattern:** Two Hash Maps (Bijection)  
**Difficulty:** Easy  
**Companies:** Amazon  
**Link:** [LeetCode #290](https://leetcode.com/problems/word-pattern/)

---

## Problem Statement

Given a `pattern` and a string `s`, find if `s` follows the same pattern.

Here **follow** means a full match, such that there is a **bijection** between a letter in `pattern` and a non-empty word in `s`.

### Examples

**Example 1:**
```
Input: pattern = "abba", s = "dog cat cat dog"
Output: true
Explanation: a→dog, b→cat, and consistently back.
```

**Example 2:**
```
Input: pattern = "abba", s = "dog cat cat fish"
Output: false   (a maps to both dog and fish)
```

**Example 3:**
```
Input: pattern = "aaaa", s = "dog cat cat dog"
Output: false   (a can't map to dog AND cat)
```

### Constraints
- `1 <= pattern.length <= 300`
- `pattern` contains only lowercase English letters.
- `1 <= s.length <= 3000`
- `s` contains only lowercase English letters and spaces `' '`.
- `s` does not contain leading/trailing spaces and words are separated by a single space.

---

## Intuition

> **🔑 Hook: "Same as Isomorphic Strings, but words instead of letters."**
> Build a two-way mapping `char ↔ word`. Both directions must stay consistent. Also the counts must match: 4 pattern letters need exactly 4 words.

```
pattern = a   b   b   a
s       = dog cat cat dog
          │   │   │   │
  char→word : a→dog, b→cat            (forward map)
  word→char : dog→a, cat→b            (reverse map)

fail case:  pattern="abba", s="dog cat cat fish"
  last a should map to dog, but word is fish → char→word conflict → false
```

We split `s` into words with a stream, walk pattern and words together, and reject on any conflict or length mismatch.

---

## Optimal — O(N) time

```cpp
bool wordPattern(string pattern, string s) {
    unordered_map<char, string> charToWord;   // forward: pattern letter -> word
    unordered_map<string, char> wordToChar;   // reverse: word -> pattern letter
    istringstream ss(s);
    string word;
    int i = 0;
    for (; ss >> word; i++) {                  // pull words one at a time
        if (i >= (int)pattern.size()) return false;  // more words than letters
        char c = pattern[i];
        // If either mapping exists and disagrees → not a bijection.
        if (charToWord.count(c) && charToWord[c] != word) return false;
        if (wordToChar.count(word) && wordToChar[word] != c) return false;
        charToWord[c] = word;
        wordToChar[word] = c;
    }
    return i == (int)pattern.size();           // counts must match exactly
}
```

**Why check `i == pattern.size()` at the end?** The loop counts words. If there are fewer words than pattern letters, `i` ends short → false. The earlier `i >= pattern.size()` guard catches too many words.

### Dry Run — `pattern="abba"`, `s="dog cat cat fish"`
```
i=0 c=a w=dog  → maps a→dog, dog→a
i=1 c=b w=cat  → maps b→cat, cat→b
i=2 c=b w=cat  → charToWord[b]=cat == cat ✓, wordToChar[cat]=b == b ✓
i=3 c=a w=fish → charToWord[a]=dog != fish → return false ✓
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Two maps | O(N) | O(N) |

---

## Similar Problems
- Isomorphic Strings (LC #205) — character-level version
- Find and Replace Pattern (LC #890)

---

## Related Patterns
- [Hashing](../../Patterns/05_Hashing.md)

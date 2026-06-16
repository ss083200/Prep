# Group Anagrams — LC #49

**Pattern:** Hash Map + Canonical Key  
**Difficulty:** Medium  
**Companies:** Amazon, Meta, Google  
**Link:** [LeetCode #49](https://leetcode.com/problems/group-anagrams/)

---

## Problem Statement

Given an array of strings `strs`, group the **anagrams** together. You can return the answer in **any order**.

An **Anagram** is a word or phrase formed by rearranging the letters of a different word or phrase, typically using all the original letters exactly once.

### Examples

**Example 1:**
```
Input: strs = ["eat","tea","tan","ate","nat","bat"]
Output: [["bat"],["nat","tan"],["ate","eat","tea"]]
```

**Example 2:**
```
Input: strs = [""]
Output: [[""]]
```

**Example 3:**
```
Input: strs = ["a"]
Output: [["a"]]
```

### Constraints
- `1 <= strs.length <= 10⁴`
- `0 <= strs[i].length <= 100`
- `strs[i]` consists of lowercase English letters.

---

## Intuition

> **🔑 Hook: "Anagrams share a fingerprint."**
> Any two anagrams become *identical* once you sort their letters (`eat` & `tea` → both `aet`). Use that sorted form (or a letter-count signature) as a **map key**; all words with the same key land in the same bucket.

```
  "eat"  sort → "aet"  ┐
  "tea"  sort → "aet"  ├→ bucket "aet" = [eat, tea, ate]
  "ate"  sort → "aet"  ┘
  "tan"  sort → "ant"  ┐
  "nat"  sort → "ant"  ├→ bucket "ant" = [tan, nat]
  "bat"  sort → "abt"   → bucket "abt" = [bat]
```

---

## Approach 1 — Sorted-string key, O(N·K log K)

```cpp
vector<vector<string>> groupAnagrams(vector<string>& strs) {
    unordered_map<string, vector<string>> mp;   // sorted form -> list of originals
    for (auto& s : strs) {
        string key = s;
        sort(key.begin(), key.end());           // canonical fingerprint
        mp[key].push_back(s);                    // drop original into its bucket
    }
    vector<vector<string>> res;
    for (auto& [k, v] : mp) res.push_back(v);    // collect buckets
    return res;
}
```
K = max word length. Sorting each word costs K log K.

## Approach 2 — Letter-count key, O(N·K)

> Avoid sorting: build a 26-length count string as the key. Same counts ⇒ anagrams.

```cpp
vector<vector<string>> groupAnagrams(vector<string>& strs) {
    unordered_map<string, vector<string>> mp;
    for (auto& s : strs) {
        string key(26, '0');                     // 26 slots, one per letter a..z
        for (char c : s) key[c - 'a']++;          // tally letter frequencies
        mp[key].push_back(s);                     // identical tallies group together
    }
    vector<vector<string>> res;
    for (auto& [k, v] : mp) res.push_back(v);
    return res;
}
```
Building the count key is O(K), faster than sorting when words are long.

### Dry Run (Approach 1) — first three words
```
"eat" key="aet" → mp{aet:[eat]}
"tea" key="aet" → mp{aet:[eat,tea]}
"tan" key="ant" → mp{aet:[eat,tea], ant:[tan]}
... and so on
```

---

## Complexity
| Approach | Time | Space |
|---|---|---|
| Sorted key | O(N·K log K) | O(N·K) |
| Count key | O(N·K) | O(N·K) |

---

## Similar Problems
- Valid Anagram (LC #242)
- Find All Anagrams in a String (LC #438)

---

## Related Patterns
- [Hashing](../../Patterns/05_Hashing.md)
